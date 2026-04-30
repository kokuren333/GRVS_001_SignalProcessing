---
title: "C++で音声プラグインを学ぶ道筋"
description: "C++基礎、メモリ、テンプレート、CMake、JUCE、VST3 SDK、デバッグ、テストまでを、音声プラグイン制作に必要な順番で整理する。"
aliases:
  - "C++で音声プラグインを学ぶ道筋"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/audio-plugin
  - topic/cpp
  - topic/JUCE
  - topic/VST3
research_question: "C++基礎、メモリ、テンプレート、CMake、JUCE、VST3 SDK、デバッグ、テストまでを、音声プラグイン制作に必要な学習順としてどう整理すればよいか。"
source_policy: "C++はCore Guidelines、cppreference、cpprefjpを基礎資料とし、ビルドはCMake公式、JUCEとVST3は各公式ドキュメントと公式サンプルを優先する。日本語資料はSteinberg日本語ページ、cpprefjp、Microsoft Learn日本語を補助的に確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# C++で音声プラグインを学ぶ道筋

## このノートの問い

C++で音声プラグインを作りたい人は、C++文法、メモリ管理、テンプレート、CMake、JUCE、VST3 SDK、デバッグ、テストをどの順番で学ぶとよいか。ここでは「最短で音が出る」だけでなく、DAW上で落ちにくく、将来の保守や配布に耐えるプラグインを書くための学習順として整理する。

## 先に要点

- 学習順は、C++基礎 -> 所有権とRAII -> 標準ライブラリとテンプレート -> CMake -> 音声DSPの最小単位 -> JUCE -> VST3 SDKの概念 -> デバッグ -> テスト/検証、の順がよい。
- 音声プラグインでは、C++の「書ける文法」より先に、オブジェクト寿命、所有権、例外安全、リソースリークを避ける設計を理解する必要がある。C++ Core Guidelinesは、現代C++を安全・単純・保守可能に使うための指針として、リソース管理と静的型安全を重視している[1]。
- メモリ管理は `new/delete` を暗記する段階で止めず、RAII、`std::unique_ptr`、`std::shared_ptr`、コンテナ、ムーブ、参照の寿命まで進める。RAIIは、リソースの寿命をオブジェクト寿命に結びつけ、例外や早期returnでも解放を成立させる考え方である[2]。
- CMakeは「ビルドできればよい」ではなく、ターゲット、依存関係、include path、compile definitions、テスト実行をコード化する道具として学ぶ。CMake公式チュートリアルは、最小プロジェクトからライブラリ、インストール、テストへ段階的に進む構成になっている[4]。
- JUCEは、VST3、AU、AAX、LV2、Standaloneなどのプラグイン形式をC++の共通抽象に寄せるフレームワークであり、C++17とCMake 3.22以上を前提にできる[5]。ただしJUCEを使っても、リアルタイム処理、パラメータ設計、ホスト差、検証は自動的には消えない。
- VST3 SDKは、ホストとプラグインの契約、バス、イベント、パラメータ、validator、サンプル実装を理解する一次資料である。VST3 Developer Portalは、VST3プラグイン開発に必要なSDK、CMake、サンプル、技術文書、validatorへの入口をまとめている[8]。
- テストはC++単体テストだけでは足りない。DSP関数の数値テスト、JUCE/GoogleTest等の単体テスト、VST3 validator、複数DAWでのロード/保存/自動化/バイパス検証を分ける必要がある[8][10]。

## 背景

音声プラグイン開発は、C++学習、DSP、GUI、ビルド、OS固有の配布、DAWホストとの互換性が重なる。初心者が詰まりやすいのは、いきなりJUCEのテンプレートから入るか、逆にC++文法だけを長く学びすぎて音が出るところまで到達しないことである。

音声プラグインで必要なC++は、競技プログラミング的なアルゴリズム知識よりも、次の能力に寄る。

1. オブジェクト寿命と所有権を読む。
2. ヒープ確保、コピー、ムーブ、参照、ポインタの危険箇所を見抜く。
3. `std::vector`、`std::array`、`std::span`、`std::unique_ptr`、`std::atomic` などを目的別に使う。
4. テンプレートや型推論を、JUCEや標準ライブラリのAPIを読むために理解する。
5. CMakeで依存関係とビルド設定を再現可能にする。
6. 音声スレッドで避けるべき処理を判断する。

## 基本概念

### 推奨する学習順

| 段階 | 学ぶこと | 到達目標 | 音声プラグインでの意味 |
|---|---|---|---|
| 1 | C++基礎 | 関数、クラス、参照、const、ヘッダ/ソース分割が読める | `PluginProcessor` と `PluginEditor` の責務を追える |
| 2 | メモリと所有権 | RAII、スマートポインタ、コンテナ、ムーブを説明できる | リーク、dangling pointer、不要なコピーを減らす |
| 3 | テンプレート | `template`、型推論、関数オブジェクト、標準アルゴリズムを読む | JUCE/GoogleTest/CMake連携コードを読める |
| 4 | CMake | target、依存、compile definitions、CTestを扱う | サンプルから自分のプロジェクトへ移れる |
| 5 | DSP最小単位 | バッファ、サンプルレート、ゲイン、フィルタ、MIDIイベント | `processBlock()` の処理単位を理解する |
| 6 | JUCE | `AudioProcessor`、APVTS、CMake API、Standalone/VST3出力 | 最初のプラグインを安全に組み立てる |
| 7 | VST3 SDK | processor/controller分離、バス、イベント、validator | JUCEの下で何が起きるかを理解する |
| 8 | デバッグ | ネイティブデバッガ、assert、sanitizer、クラッシュログ | DAW上のクラッシュ原因を狭める |
| 9 | テスト | DSP単体テスト、ホスト互換性、validator、回帰テスト | 更新で音や状態保存を壊さない |

### C++基礎

最初に必要なのは、C++の全機能ではなく「既存コードを読んで変更できる最小語彙」である。具体的には、値/参照/ポインタ、`const`、クラス、コンストラクタ/デストラクタ、継承、仮想関数、名前空間、ヘッダ分割を先に押さえる。JUCEの `AudioProcessor` は仮想関数をオーバーライドしてホストから呼ばれる形なので、継承と仮想関数を理解していないと、どこが自分の処理入口か見えにくい[7]。

### メモリ、RAII、所有権

音声プラグインでは、クラッシュやリークだけでなく、処理中の動的確保が音切れの原因になる。したがって、C++初学段階でも、`new/delete` を直接使う前に、RAII、スマートポインタ、コンテナを学ぶ方が実用的である。cppreferenceはRAIIを、リソース取得をオブジェクト初期化に結びつけ、スコープ終了時に逆順で解放する技法として説明している[2]。日本語ではcpprefjpの `<memory>` ページで、`unique_ptr`、`shared_ptr`、`weak_ptr`、`make_unique`、`make_shared` などの対応バージョンと役割を確認できる[3]。

音声プラグインでの目安は次の通り。

- 所有者が一つなら `std::unique_ptr`。
- 共有所有が本当に必要なときだけ `std::shared_ptr`。
- 連続したサンプル列は `std::vector<float>`、固定長なら `std::array`。
- `processBlock()` 中に伸びる可能性のあるコンテナ操作を置かない。
- GUIとDSP間で共有する値は、所有権、寿命、スレッド境界を明示する。

### テンプレート

テンプレートは、メタプログラミングを極めるより先に、ライブラリAPIを読めることを目標にする。`std::vector<T>`、`std::unique_ptr<T>`、`std::function<R(Args...)>`、GoogleTestの `TEST()` マクロ、JUCEのテンプレート付きヘルパを読めれば、初期の音声プラグイン制作には十分である。C++ Core Guidelinesはテンプレートを抽象化の道具として扱い、設計意図を直接コードに表すことや、コンパイル時チェックを重視している[1]。

### CMake

CMakeは、JUCEやVST3 SDKのサンプルをビルドする時点で避けにくい。最初に覚えるべき単位は、変数よりもターゲットである。`add_library()` は静的ライブラリ、共有ライブラリ、モジュールライブラリ等のターゲットを作る基本コマンドで、CMakeのビルドシステムではターゲットにソース、include path、compile definitions、リンク依存を集める[4]。

音声プラグインでは、次を最小セットとして学ぶ。

- `cmake_minimum_required()` と `project()`
- `add_subdirectory()` / `find_package()`
- `target_sources()`
- `target_link_libraries()`
- `target_compile_definitions()`
- `add_test()` / CTest
- Debug/Release構成
- CIでの `cmake --build` とテスト実行

JUCEの公式CMake AudioPlugin例は、`juce_add_plugin()` でプラグインターゲットを作り、`FORMATS AU VST3 Standalone` のように出力形式を指定し、`target_sources()` と `target_link_libraries()` で実装ファイルとJUCEモジュールを接続する構成を示している[6]。

## 主要論点

### 1. JUCEから入るか、VST3 SDKから入るか

最初の制作物はJUCEから入るのが現実的である。JUCEは、プラグイン、ホスト、デスクトップ/モバイルアプリを作るC++フレームワークで、VST、VST3、AU、AUv3、AAX、LV2などを対象にできる[5]。また、公式リポジトリはCMake利用を明示し、C++17とCMake 3.22以上を前提としている[5]。

ただし、JUCEだけを学ぶと、VST3固有のバス、パラメータ、イベント、状態保存、validator、ホストとの契約が見えにくい。したがって、最初の音出しとUIはJUCE、次にVST3 SDKの概念を読む、という順がよい。VST3 Developer Portalは、VST3 SDKがプラグイン開発ツール一式であり、SDK、CMake、ホストアプリケーション、サンプル、技術文書が必要であると整理している[8]。

### 2. C++学習は「音声スレッドで何をしてはいけないか」と結びつける

C++のメモリ管理は、一般アプリならリークやクラッシュの問題として現れるが、音声プラグインでは音切れ、クリック、DAWフリーズにもつながる。したがって、`std::vector` や `std::string` が便利だと学んだ後に、それらがいつ動的確保を起こすかも確認する必要がある。

この点は既存ノート [[リアルタイムオーディオプログラミングの禁忌]] と強く関係する。`prepareToPlay()` や初期化時にバッファを確保し、`processBlock()` では確保済みメモリを使う、という設計に早く慣れる方がよい。

### 3. `AudioProcessor` はプラグインの入口であってDSPそのものではない

JUCEの `AudioProcessor` は、`prepareToPlay()`、`releaseResources()`、`processBlock()`、状態保存、エディタ生成など、ホストから見たプラグインの入口をまとめる抽象である[7]。ここに全DSPコードを詰め込むと、テストしにくく、UIやホスト依存と音声処理が混ざる。

学習上は、`AudioProcessor` は薄く保ち、ゲイン、フィルタ、オシレータ、エンベロープなどは独立したC++クラスに分ける。これにより、DAWを起動せずにGoogleTestやJUCE UnitTestでDSPクラスをテストできる。

### 4. VST3 SDKは「JUCEを使わない人だけの資料」ではない

JUCEを使ってVST3を出力する場合でも、VST3 SDKの概念は有用である。VST3は、ホスト、プラグイン、パラメータ、バス、イベント、状態保存、validatorといった契約の上で動く。Steinberg日本語ページでも、VST3の特徴として、サンプル精度のオートメーション、マルチダイナミックI/O、バス有効/無効、パラメータのツリー管理などが説明されている[9]。

この段階では、既存ノート [[VST3 SDKの基本構造]]、[[VSTプラグイン規格の歴史とVST3]]、[[VST3のパラメータ自動化]]、[[VST3のバス・チャンネル構成]] とつなげて読むとよい。

### 5. デバッグはDAW外とDAW内で分ける

音声プラグインのデバッグは、普通のC++アプリより環境依存が強い。まずStandaloneや小さなテスト実行ファイルでDSPを検証し、次にJUCE AudioPluginHostやVST3PluginTestHost、最後に主要DAWで確認する。Microsoft LearnのネイティブC++デバッグ資料は、Debug構成、最適化、assert、CRTデバッグ、実行時チェックなどを扱っており、WindowsでC++プラグインを作る場合の基礎になる[11]。

最低限の確認項目は次の通り。

- Debugビルドでブレークポイントを張れる。
- Releaseビルドでもクラッシュしない。
- AddressSanitizer等を使える環境では、範囲外アクセスとuse-after-freeを検出する。
- DAWにロードした状態で、クラッシュダンプやログを回収できる。
- パラメータ自動化、プリセット保存、バイパス、サンプルレート変更、バッファサイズ変更を試す。

### 6. テストは三層に分ける

GoogleTestは、`TEST()` マクロでテスト関数を定義し、assertionで結果を判定するC++単体テストの標準的な選択肢である[10]。ただし音声プラグインでは、単体テストだけではホスト互換性を確認できない。

テストは次の三層に分ける。

1. DSP単体テスト: ゲイン、フィルタ係数、エンベロープ、MIDI変換、状態遷移を小さく検証する。
2. プラグイン形式テスト: VST3 validator、JUCE AudioPluginHost、VST3PluginTestHostでロード、パラメータ、状態保存を検証する。VST3 validatorはVST3準拠を確認する小さなコマンドラインホストで、自動ビルドサーバー統合にも向く[8]。
3. DAW実機テスト: REAPER、Cubase、Ableton Live、Logic Pro、Pro Toolsなど、対象DAWでスキャン、ロード、保存、再起動、オートメーション、オフライン書き出しを確認する。

## 信頼できるソースの読み方

この分野では、一次資料の階層を分けて読む必要がある。

- C++の設計方針: C++ Core Guidelinesを優先する。言語仕様そのものではないが、現代C++を安全に使う設計指針として強い[1]。
- C++標準ライブラリのリファレンス: cppreferenceとcpprefjpを確認する。前者は英語の網羅的リファレンス、後者は日本語で対応バージョンや要点を確認しやすい[2][3]。
- ビルド: CMake公式ドキュメントを一次資料にする。ブログ記事より、公式チュートリアルとコマンドリファレンスを優先する[4]。
- JUCE: JUCE公式ドキュメント、公式GitHub、公式サンプルを優先する。古いチュートリアルはAPI変更の影響を受ける[5][6][7]。
- VST3: Steinberg Developer Portal、VST3 SDK GitHub、VST3 API/validator資料を優先する[8]。
- テスト: GoogleTest公式と各SDKのvalidator/host資料を分けて読む[8][10]。

## 日本語ソースで確認した点

日本語では、cpprefjpでスマートポインタと `<memory>` の主要要素を確認できる[3]。またSteinberg日本語ページで、VST3の利用者向け特徴として、サンプルアキュレートオートメーション、マルチダイナミックI/O、バスの有効/無効、パラメータのツリー管理、Unicode対応などを確認した[9]。

一方で、JUCEやVST3 SDKの実装レベルの詳細は英語公式資料の方が強い。日本語チュートリアルや個人記事は、導入時の補助として有用だが、CMake API、APVTSの推奨形、VST3 validator、SDKのライセンスや配置場所などは、必ず英語の公式資料で照合する。

Microsoft Learn日本語では、C++のスマートポインターがRAIIの表現方法として重要であり、メモリリークやリソースリークをなくす助けになることを確認できる[11]。WindowsでVisual Studioを使う場合は、同じくMicrosoft LearnのネイティブC++デバッグ資料を合わせて読むとよい[11]。

## 限界と未解決問題

- このノートは学習順の整理であり、C++標準、JUCE、VST3 SDKの詳細仕様を網羅しない。
- JUCE、VST3 SDK、CMakeは更新されるため、実装時は使うバージョンの公式ドキュメントに固定して読む必要がある。
- AAX、AUv3、CLAP、LV2、署名、notarization、インストーラ、商標、ライセンスは別ノートで扱うべき範囲である。
- DSPの数値的正しさ、リアルタイム安全性、ホスト互換性は別の評価軸であり、単一のテストで完結しない。
- C++テンプレートをどこまで深く学ぶべきかは、使うライブラリ、DSP設計、チーム規模によって変わる。

## 次に学ぶべき概念

- RAIIと例外安全
- `std::unique_ptr` / `std::shared_ptr` / `std::weak_ptr`
- ムーブセマンティクス
- `std::vector` の再確保とリアルタイム処理
- CMake targetとusage requirements
- JUCE `AudioProcessor` のライフサイクル
- JUCE `AudioProcessorValueTreeState`
- VST3 processor/controller separation
- VST3 validator
- サンプル精度のオートメーション
- DSP単体テストと誤差許容
- DAWホスト互換性テスト

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「制作・実装」または「信号処理」系の入口候補として、本ノートを追加する。
- 既存の [[JUCEでプラグインを作ると何が抽象化されるか]]、[[VST3 SDKの基本構造]]、[[リアルタイムオーディオプログラミングの禁忌]] を、音声プラグイン開発の学習導線として近くに配置する。
- 将来「音声プラグイン開発」MOCを作る場合、本ノートを入口にし、JUCE、VST3、リアルタイム処理、テスト、ホスト互換性へ分岐させる。

## 参考文献

[1] Bjarne Stroustrup and Herb Sutter, editors. "C++ Core Guidelines." ISO C++ Foundation. https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

[2] cppreference.com. "RAII." https://en.cppreference.com/w/cpp/language/raii

[3] cpprefjp. "memory - C++日本語リファレンス." https://cpprefjp.github.io/reference/memory.html

[4] Kitware. "CMake Tutorial" and "add_library." CMake Documentation. https://cmake.org/cmake/help/latest/guide/tutorial/index.html / https://cmake.org/cmake/help/latest/command/add_library.html

[5] JUCE Framework. "JUCE GitHub Repository." https://github.com/juce-framework/JUCE

[6] JUCE Framework. "Example Audio Plugin CMakeLists.txt." https://github.com/juce-framework/JUCE/blob/master/examples/CMake/AudioPlugin/CMakeLists.txt

[7] JUCE. "juce::AudioProcessor Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessor.html

[8] Steinberg Media Technologies GmbH. "VST 3 Developer Portal" and "Validator command line." https://steinbergmedia.github.io/vst3_dev_portal/ / https://steinbergmedia.github.io/vst3_dev_portal/pages/What%2Bis%2Bthe%2BVST%2B3%2BSDK/Validator.html

[9] Steinberg. "VST3：更に進化した VST の最新版." Steinberg日本語公式ページ. https://japan.steinberg.net/de/company/technology/vst3.html

[10] GoogleTest. "GoogleTest Primer." https://google.github.io/googletest/primer.html

[11] Microsoft Learn. "スマート ポインター (Modern C++)" and "Debugging Native Code." https://learn.microsoft.com/ja-jp/cpp/cpp/smart-pointers-modern-cpp?view=msvc-170 / https://learn.microsoft.com/en-us/visualstudio/debugger/debugging-native-code?view=vs-2022

## 更新ログ

- 2026-04-29: 初版作成。C++ Core Guidelines、cppreference/cpprefjp、CMake公式、JUCE公式、Steinberg VST3公式、日本語Steinbergページ、GoogleTest、Microsoft Learnを確認し、C++から音声プラグイン検証までの学習順を整理した。
