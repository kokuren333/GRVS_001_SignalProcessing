---
title: "JUCEでプラグインを作ると何が抽象化されるか"
description: "AudioProcessor、AudioProcessorValueTreeState、マルチフォーマット出力、CMake/Projucerを軸に、JUCEが隠す部分と隠さない注意点を整理する。"
aliases:
  - "JUCEでプラグインを作ると何が抽象化されるか"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/audio-plugin
  - topic/JUCE
research_question: "AudioProcessor、AudioProcessorValueTreeState、マルチフォーマット出力、CMake/Projucerを通じて、JUCEはオーディオプラグイン開発の何を抽象化し、何を開発者に残すのか。"
source_policy: "JUCE公式チュートリアル/API/CMake文書を一次資料として最優先し、VST3/Audio Unit/AAXなどフォーマット固有の事項は各ベンダー公式文書で補う。日本語資料は公式チュートリアル翻訳を補助的に確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# JUCEでプラグインを作ると何が抽象化されるか

## このノートの問い

JUCEでVST3、Audio Unit、AAX、LV2、Standaloneなどのオーディオプラグインを作るとき、開発者は何をJUCEに任せられ、何を自分で理解して実装しなければならないのか。特に、`AudioProcessor`、`AudioProcessorValueTreeState`、マルチフォーマット出力、CMake/Projucerの役割を、公式チュートリアルとフォーマット仕様の注意点から整理する。

## 先に要点

- JUCEの中心的な抽象化は「1つのC++処理クラスを、複数のホスト/プラグイン形式から呼べる形に包む」ことである。`AudioProcessor`は、VST、VST3、AU、AAXなどにラップできる汎用的な音声処理基底クラスとして設計されている[1]。
- `processBlock()`、バス構成、MIDI入出力、エディタ生成、状態保存などはJUCE側の共通インターフェースに集約されるが、DSPの正しさ、リアルタイム安全性、パラメータ平滑化、ホストごとの差異検証までは自動化されない[2][3]。
- `AudioProcessorValueTreeState`、通称APVTSは、パラメータ、状態ツリー、GUIアタッチメント、XML系の保存復元をまとめるための道具であり、DAWオートメーション可能なパラメータとUI部品を接続しやすくする[4][5]。
- マルチフォーマット出力は、ProjucerならPlugin Formats設定、CMakeなら`juce_add_plugin()`の`FORMATS`などで指定する。ただし、VST3、AU、AAXなどの配布場所、署名、SDK、ライセンス、カテゴリ、バンドル構造はフォーマットごとに残る[6][7][8]。
- ProjucerはGUIでプロジェクトとIDE exporterを生成する入口、CMakeは現代的なビルドシステム連携やCIに向いた入口である。どちらもJUCEモジュールとプラグイン設定を生成・管理するが、ビルドツールチェーンそのものはXcode、MSVC、Make/Ninjaなど外部に依存する[6][9]。
- JUCE公式チュートリアルは「まずProjucerでAudio Plug-Inプロジェクトを作り、`PluginProcessor`と`PluginEditor`を編集し、必要ならAudioPluginHostでデバッグする」という学習順を示している[2][3]。

## 背景

DAWプラグイン開発は、単に「音を加工する関数」を書くだけでは終わらない。ホストはプラグインを検索し、読み込み、チャンネル構成を問い合わせ、サンプルブロックとMIDIイベントを渡し、GUIを表示し、パラメータをオートメーションし、プリセットやセッション保存時に状態を保存する。さらに、その契約はVST3、Audio Unit、AAXなどで異なる。

JUCEはこの差異を完全に消すのではなく、共通化できる面をC++クラス、モジュール、ビルド設定に寄せる。したがってJUCEを使う意味は「フォーマットごとのSDKを直接触らなくて済む」だけではなく、「プラグインを、処理本体、GUI、パラメータ、状態、ビルドターゲットに分けて考えやすくする」ことにある。

## 基本概念

### AudioProcessor

`AudioProcessor`はJUCEプラグインの処理本体である。JUCE公式APIは、これを「VST、AU、AAXなどにラップでき、内部利用にも使える十分に一般的なオーディオ処理基底クラス」と説明している[1]。ProjucerのAudio Plug-Inテンプレートでは、通常`PluginProcessor`が`AudioProcessor`を継承し、`PluginEditor`が画面側を担当する[3]。

重要なのは、`AudioProcessor`が「音声アルゴリズム」そのものではなく、「ホストと音声アルゴリズムの接点」を表す点である。代表的には次を扱う。

- `prepareToPlay()`：サンプルレート、最大ブロックサイズなどを受け取り、内部状態を初期化する。
- `processBlock()`：音声バッファとMIDIバッファを受け取り、リアルタイムに処理する。
- `getStateInformation()` / `setStateInformation()`：DAWセッションやプリセット保存に必要な状態をバイナリとして出し入れする。
- `isBusesLayoutSupported()`など：チャンネル構成やバス構成をホストに伝える。
- `createEditor()` / `hasEditor()`：GUIエディタを作るかどうかを伝える。

この抽象化により、開発者はVST3の`process()`、AUのrender block、AAX固有のコールバックを直接書く代わりに、JUCEの`processBlock()`を中心に考えられる。ただし、ブロックサイズが一定とは限らない、サンプルレートが変わる、ホストが複数のバス構成を要求する、MIDIだけ/音声だけのプラグインがある、といった条件は残る。

### AudioProcessorValueTreeState

`AudioProcessorValueTreeState`は、`AudioProcessor`の状態全体を管理する`ValueTree`を含むクラスであり、文字列IDで識別されるパラメータとGUI部品を接続する補助クラスも提供する[5]。JUCE公式チュートリアルは、APVTSの利点として、パラメータ管理、XMLによる状態保存復元、スライダーやボタンとパラメータをスレッド安全に接続しやすいことを挙げている[4]。

APVTSで抽象化されるものは主に3つある。

1. DAWに公開するパラメータの一覧とID管理。
2. GUI部品とパラメータ値の同期。
3. プリセット/セッション保存のための状態ツリー。

現行の推奨形は、`AudioProcessorValueTreeState`のコンストラクタに`ParameterLayout`を渡して、`RangedAudioParameter`群を登録する方法である。公式APIは、旧式のコンストラクタや`createAndAddParameter()`中心の方法を非推奨・将来削除予定として扱っている[5]。

ただしAPVTSは、パラメータの音響的な補間を自動では解決しない。たとえばゲイン、カットオフ周波数、ドライ/ウェット量をブロック境界で急に変えるとクリックが出る場合がある。JUCEのパラメータチュートリアルでも、ゲイン変更時の不連続を避けるためにランプ処理を追加する例が示されている[10]。

### マルチフォーマット出力

JUCEは、同じ処理本体から複数のプラグイン形式を出力できる。JUCE公式GitHubの説明では、JUCEはVST、VST3、AU、AUv3、AAX、LV2のプラグインとホストを含むデスクトップ/モバイルアプリケーション向けC++フレームワークと説明されている[9]。

ProjucerではPlugin FormatsでVST3、AudioUnit、AAX、Standaloneなどを選ぶ。Projucer Manualは、Audio Plug-Inプロジェクトの設定として、Build VST、Build VST3、Build AudioUnit、Build AudioUnit v3、Build AAX、Build Standalone Plug-In、Plugin is a Synth、Plugin MIDI Input/Outputなどを列挙している[6]。

CMakeでは、JUCEを`add_subdirectory()`または`find_package()`で読み込み、`juce_add_plugin()`を使ってプラグインターゲットを作る。JUCE CMake API文書は、`juce_add_plugin()`が共有コード用のstatic libraryターゲットと、指定された各プラグイン形式の追加ターゲットを作ると説明している[7]。

### CMakeとProjucer

Projucerは、GUIでJUCEプロジェクトを作り、Xcode、Visual Studio、Linux MakefileなどのIDEプロジェクトを生成する道具である。学習や小規模プロジェクトでは、公式チュートリアルが示す通り、Audio Plug-Inテンプレートから始めて設定を見ながら理解しやすい[2][6]。

CMakeは、既存のC++プロジェクト、CI、パッケージ管理、複数ターゲットの自動化に向いている。JUCE CMake APIはCMake 3.22以上を要求し、各プラットフォームのビルドツールチェーン、たとえばXcodeやMSVCなどが別途必要だと明記している[7]。

## 主要論点

### 1. JUCEは「ホストとの契約」を共通化するが、ホスト差を消滅させるわけではない

JUCEの大きな価値は、処理本体を`AudioProcessor`に閉じ込め、VST3、AU、AAXなどのラッパーをJUCE側に任せられる点にある[1][9]。これにより、開発者はホストから呼ばれる処理単位を`processBlock()`として考え、GUIを`AudioProcessorEditor`として実装し、パラメータや状態保存をJUCEの型で扱える[3]。

しかし、プラグイン形式ごとの契約は残る。たとえばVST3はWindowsでも`.vst3`を単一DLLではなくバンドル風フォルダとして扱う構造があり、Steinbergは旧来の単一DLL形式をVST 3.6.10以降非推奨としている[8]。つまり、JUCEでビルドできても、配布、インストール、ホストスキャン、アーキテクチャ、署名や認証は形式ごとの確認が必要である。

### 2. AudioProcessorは「音声処理の入口」であって「正しいDSP」ではない

`AudioProcessor`は、入力/出力、MIDI、状態、GUI生成、バス構成などを受ける枠を提供する[1]。しかし、リアルタイムスレッドでメモリ確保やロックを避ける、ブロックサイズ変化に耐える、サンプルレート依存の係数を更新する、denormalを避ける、パラメータを平滑化する、といったDSP実装上の責任は開発者に残る。

この点は、既存ノートの [[バッファサイズ・レイテンシ・リアルタイム処理]] や [[PCMオーディオと浮動小数点処理]] と直結する。JUCEは`AudioBuffer<float>`や`AudioBuffer<double>`を渡すが、その中身をどう破綻なく処理するかは設計次第である。

### 3. APVTSは「パラメータと状態の配線」を助けるが、音の変化の設計まではしない

APVTSは、プラグインパラメータ、状態ツリー、GUIアタッチメントを一箇所で扱えるため、素朴なメンバ変数だけでパラメータを持つよりDAW連携に向いている[4][5]。特に、DAWオートメーション対象のパラメータには安定したIDが必要であり、後からIDを変えると既存プロジェクトのオートメーションやプリセット互換性を壊すことがある。

一方で、`getRawParameterValue()`で得た値をそのまま係数に使うだけでは、音響的には不十分な場合がある。ゲインやフィルタ周波数の急変には`SmoothedValue`やランプ処理を使う、UI表示値と内部正規化値の対応を明示する、離散値/ブール値/カテゴリ値をDAW上でどう見せるかを決める、といった設計は開発者側に残る[10]。

### 4. マルチフォーマット出力では「同じコードから出せる」と「同じ挙動になる」は別問題

JUCEは複数形式のターゲットを生成できるが、すべてのホストが同じ順序、同じブロックサイズ、同じパラメータ通知頻度、同じMIDIタイムスタンプ解釈で呼ぶとは限らない。AUv3はAppleのapp extensionモデルに関係し、AppleはAudio Unit app extensionを「音声生成または処理アルゴリズムを実装するカスタムプラグイン」として説明している[11]。AAXはAvidのSDKとライセンス、商用化や署名に関する条件があり、Avid公式は商用AAX開発には必要なツールやライセンスについて問い合わせる必要があるとしている[12]。

したがって、JUCEのマルチフォーマット化は「各SDKを直接実装する量を減らす」抽象化であり、「各形式での検証を不要にする」抽象化ではない。REAPER、Cubase、Logic Pro、Pro Tools、Ableton Liveなどでの読み込み、プリセット保存、オートメーション、バイパス、サイドチェイン、MIDI処理は別途確認する必要がある。

### 5. Projucerは学習しやすく、CMakeは継続開発・自動化に向く

JUCE公式の「Create a basic Audio/MIDI plugin」パート1は、ProjucerでAudio Plug-Inプロジェクトを作り、VST3やAUを選び、AudioPluginHostで読み込んでデバッグする流れを示している[2]。初学者がJUCEのプロジェクト設定、プラグイン特性、IDE exporterを理解するにはProjucerが見通しやすい。

一方、CMakeはソース管理とCIに乗せやすい。`juce_add_plugin()`で`FORMATS`、`PRODUCT_NAME`、`COMPANY_NAME`、`IS_SYNTH`、`NEEDS_MIDI_INPUT`、`COPY_PLUGIN_AFTER_BUILD`などをコードとして管理できるため、チーム開発やテンプレート化に向いている[7]。ただし、CMakeを使ってもVST3 SDKやAAX SDK、macOSの署名・notarization、WindowsのMSVC構成などの外部条件は残る。

## 信頼できるソースの読み方

このテーマでは、一次資料の優先順位を分けて読む。

- JUCEのクラスや推奨実装は、JUCE公式API、公式チュートリアル、JUCE GitHubの`docs/CMake API.md`を優先する[1][2][3][4][5][7][9]。
- VST3のファイル構造、インストール場所、SDK契約はSteinberg Developer Portalを読む。JUCEフォーラムは実務上のヒントにはなるが、仕様の根拠としてはSteinberg公式を優先する[8]。
- Audio Unit/AUv3はApple Developer Documentationを読む。JUCEがAUターゲットを生成しても、Apple側のextensionモデルや登録方式はApple文書で確認する[11]。
- AAXはAvid DeveloperのSDKページを読む。特にPro Tools向け配布や商用化はSDK入手だけでなくライセンス/署名条件が絡む[12]。
- 日本語記事や個人ブログは、用語理解や導入には有用だが、JUCEのAPI更新に追随していないことがある。パラメータ登録の旧式APIなどは、必ず現行公式APIと照合する。

## 日本語ソースで確認した点

日本語では、JUCE公式チュートリアルの翻訳サイト「JUCE日本語版チュートリアル」を確認した。該当ページは、公式の「Create a basic Audio/MIDI plugin, Part 1」に対応し、ProjucerでAudio Plug-Inプロジェクトを作り、VST3/AU/Standaloneのプラグイン開発を始める流れを日本語で確認できる[13]。

ただし、この翻訳は公式原文の理解補助として扱うのが安全である。JUCEはAPIや推奨パターンが変わるため、APVTSのコンストラクタ、CMake要件、対応フォーマット、AAX SDKなどの実装判断は英語の公式文書を一次資料として確認する。

## 限界と未解決問題

- JUCEのバージョン差で、推奨APIやCMake最小要件、対応フォーマット、Projucerの挙動が変わる。実プロジェクトでは使用するJUCEタグに固定して、そのバージョンのドキュメントを読む必要がある。
- VST3、AU、AAX、LV2、Standaloneで、パラメータ表示、カテゴリ、プリセット、サイドチェイン、MIDI入出力、バイパス、レイテンシ報告の扱いは異なる。JUCE抽象化の外に出る形式固有コードが必要になる場合がある。
- AAXはSDKアクセス、iLok、商用署名などが絡むため、単に`FORMATS AAX`を追加すれば配布可能になるわけではない[12]。
- AUv3はAppleのapp extensionモデルと関係し、通常のデスクトップVST3とは配布・ライフサイクルの考え方が異なる[11]。
- DAWごとの実装差は大きい。JUCEのAudioPluginHostで動いても、主要DAWでのスキャン、保存復元、オートメーション、オフラインレンダー、サンプル精度オートメーションを検証する必要がある。

## 次に学ぶべき概念

- JUCE `AudioProcessor`のライフサイクル
- `prepareToPlay()`と`processBlock()`の責務分担
- `AudioProcessorValueTreeState::ParameterLayout`
- `RangedAudioParameter`と正規化値
- パラメータスムージングとクリックノイズ
- バスレイアウトとサイドチェイン
- VST3バンドル構造とインストール場所
- AUv3 app extension
- AAX SDKと署名
- CMakeのターゲット/プロパティ設計
- pluginvalなどのプラグイン検証ツール

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「実装・制作」系または「信号処理」系候補に本ノートを追加する。
- 将来「オーディオプラグイン開発」MOCを作る場合、入口ノートとして本ノートを配置し、APVTS、VST3、AU、AAX、リアルタイム処理、pluginval検証へ展開する。
- 保存先候補は、現時点では指定通り `90_未分類・インボックス/` のまま。バッチ整理時に `30_実装・制作/` または `40_ソフトウェア音響処理/` のような分類があれば移動候補。

## 参考文献

[1] JUCE. "juce::AudioProcessor Class Reference." https://docs.juce.com/master/classAudioProcessor.html

[2] JUCE. "Tutorial: Create a basic Audio/MIDI plugin, Part 1: Setting up." https://juce.com/tutorials/tutorial_create_projucer_basic_plugin

[3] JUCE. "Tutorial: Create a basic Audio/MIDI plugin, Part 2: Coding your plug-in." https://juce.com/tutorials/tutorial_code_basic_plugin/

[4] JUCE. "Tutorial: Saving and loading your plug-in state." https://juce.com/tutorials/tutorial_audio_processor_value_tree_state/

[5] JUCE. "juce::AudioProcessorValueTreeState Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessorValueTreeState.html

[6] JUCE. "Tutorial: Projucer Manual." https://docs.juce.com/master/projucer_manual.html

[7] JUCE. "The JUCE CMake API." https://github.com/juce-framework/JUCE/blob/master/docs/CMake%20API.md

[8] Steinberg. "Plug-in Format Structure - VST 3 Developer Portal." https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Plugin%2BFormat.html

[9] JUCE Framework. "JUCE GitHub Repository." https://github.com/juce-framework/JUCE

[10] JUCE. "Tutorial: Adding plug-in parameters." https://juce.com/tutorials/tutorial_audio_parameter/

[11] Apple Developer Documentation. "Audio Unit v3 Plug-Ins." https://developer.apple.com/documentation/audiotoolbox/audio_unit_v3_plug-ins

[12] Avid Developer. "AAX SDK." https://developer.avid.com/aax

[13] JUCE日本語版チュートリアル. "基本的なAudio/MIDIプラグインを作る パート1：セットアップ." https://m1m0zzz.github.io/juce-tutorial-ja/getting-started/tutorial_create_projucer_basic_plugin/

## 更新ログ

- 2026-04-29: 初版作成。JUCE公式、VST3 Developer Portal、Apple Developer、Avid Developer、日本語版JUCEチュートリアルを確認し、AudioProcessor/APVTS/マルチフォーマット出力/CMakeとProjucerの抽象化範囲を整理。
