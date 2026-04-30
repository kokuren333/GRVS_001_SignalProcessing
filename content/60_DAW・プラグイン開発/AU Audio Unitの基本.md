---
title: "AU Audio Unitの基本"
description: "Apple Audio Unit、AUv3 extension、Core Audio、macOS/iOSでのプラグイン配布の関係を整理する。"
aliases:
  - "Audio Unit"
  - "AU"
  - "AUv3"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - topic/audio-plugin
  - topic/core-audio
research_question: "Apple Audio Unit、AUv3 extension、Core Audioとの関係、macOS/iOSのプラグイン配布をどう整理すればよいか。"
source_policy: "Apple Developer DocumentationとAppleサポートを一次資料として優先し、日本語資料はAppleサポート日本語版と日本のApp Store上のAUv3実例で補助確認した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# AU Audio Unitの基本

## このノートの問い

AppleのAudio Unit、AUv3 extension、Core Audioはそれぞれ何を指し、DAWやホストアプリ、macOS/iOSでの配布とどう関係するのか。特に、従来のmacOS向けAUプラグイン、iOS/iPadOSにも広がったAUv3、Core Audioの低レイヤー機能を混同しないための見取り図を作る。

## 先に要点

- Core AudioはApple OSの音声基盤であり、ハードウェアI/O、ファイル・変換、MIDI、Audio Unitなどの複数フレームワークを含む広い層である。Audio Unitはその中の「音声処理・生成プラグイン」側の仕組みとして見ると整理しやすい[1]。
- Audio Unitは、ホストアプリの音声処理グラフに挿入され、エフェクト、音源、ジェネレータ、MIDI応答付きエフェクトなどとして音声やMIDIを処理するプラグイン形式である[2]。
- AUv2はmacOSの従来型Audio Unitで、Appleの古いProgramming GuideはAUv2中心である。Appleは新規開発ではAUv3 APIを使うよう案内している[3]。
- AUv3はApp Extensionモデルに基づくAudio Unitで、iOS/iPadOS/macOSのホストアプリから利用できる。1つのAudio Unit app extensionは原則として1つのAudio Unitを含み、UI付きでもUIなしでも作れる[2]。
- AUv3 extensionは単体でApp Storeに提出するものではなく、containing appに含めて配布する。iOSではcontaining appをApp Storeへ提出する必要があり、macOSではApp Store配布が推奨だが必須ではない[4]。
- macOSのLogic Pro日本語ヘルプでは、AUv3は「アプリケーション」フォルダにインストールされ、AUv2は`Library/Audio/Plug-ins/Components`にインストールされると説明されている[5]。iPad版Logic Pro日本語ヘルプでは、Audio Unit機能拡張はiPadにアプリとしてインストールされ、「AUv3」でApp Store検索できると説明されている[6]。

## 背景

音楽制作で「AU対応」と言うと、普通はLogic Pro、GarageBand、MainStage、AUM、Cubasisなどのホストで読み込めるApple系プラグイン形式を指す。ただし開発者目線では、少なくとも3つの層を分ける必要がある。

第一にCore Audioは、Appleプラットフォームの音声処理全般を支える基盤である。AppleのCore Audio Overviewは、Core AudioをiOSとOS Xのデジタルオーディオインフラと説明し、低レイテンシ・高性能に統合されていると述べる[1]。macOSではHALがハードウェアとの入出力を抽象化し、その上にAudio Toolbox、Audio Unitなどのアプリケーションレベルのサービスがある[1]。

第二にAudio Unitは、音声処理や音声生成を行うプラグイン部品である。AppleはAudio Unit app extensionを「音を使うiOSまたはmacOSアプリで、音声を作成または変更する便利な方法」と説明し、GarageBandやLogic Proのような制作アプリを例に挙げている[2]。

第三にAUv3は、Audio UnitをApp Extensionとして配布・実行する現行モデルである。AUv3では、DSP本体であるAudio Unitと、それを操作するUIがextension内に含まれ、ホストアプリは対応するAudio Unitを自分の音声処理パイプラインへ追加する[2]。

## 基本概念

**Core Audio**

Apple OS上の音声基盤の総称。ハードウェアとの入出力、音声ファイル、フォーマット変換、MIDI、Audio Unitホスティングなどを含む。Core AudioがAudio Unitそのものではなく、Audio Unitを含む上位概念だと考えるとよい[1]。

**Audio Unit**

ホストアプリに読み込まれ、音声データを生成・加工するプラグイン部品。Appleの古いCore Audio Overviewでは、Audio Unit ServicesとAudio Processing Graph Servicesを使ってAudio Unit、つまりaudio plug-insをアプリにホストできると説明している[1]。制作現場では、リバーブ、EQ、コンプレッサー、シンセサイザー、サンプラー、MIDIエフェクトなどが典型例になる。

**AUv2**

従来型のAudio Unit。macOSの`.component`プラグインとして配布・登録される文脈で語られることが多い。AppleのAudio Unit Programming GuideはAUv2を扱う古い資料であり、同資料自体が、V2 Audio Unitは将来のOSリリースで非推奨予定で、新規開発はAUv3 APIを使うべきだと案内している[3]。

**AUv3 / Audio Unit app extension**

App Extensionとして実装されるAudio Unit。AppleのAudio Unit app extension資料では、extensionはAudio Unit本体とUIの2要素を持ち、Audio Unit本体は音声生成または音声処理アルゴリズムを実装するカスタムプラグインだと説明されている[2]。UIなしの場合は`NSObject`をprincipal classにし、UI付きの場合は`AUViewController`を使う構成になる[2]。

**ホストアプリ**

Audio Unitを読み込み、音声処理グラフやミキサー、トラック、エフェクトスロットへ接続するアプリ。Logic Pro、GarageBand、AUMなどが該当する。Apple資料では、ホストアプリがAudio Unitを音声処理パイプラインへ追加すると説明されている[2]。

**AudioComponentDescription**

Audio Unitを識別するための型・サブタイプ・メーカー等の記述。AUv3の`Info.plist`にも`type`、`subtype`、`manufacturer`、`name`、`version`などが現れる[2]。これはホストが「どの種類の、どのメーカーの、どのプラグインか」を発見するためのメタデータである。

## 主要論点

### 1. Audio UnitはCore Audioそのものではなく、Core Audio上のプラグイン機構である

Core Audioは、Apple OSの音声I/Oやデータ形式、MIDI、同期、Audio Unitホスティングなどを含む大きな枠組みである[1]。Audio Unitは、その中で「音声信号を生成・加工する再利用可能な部品」をホストアプリに提供する仕組みである。したがって「Core Audioで作る」と「Audio Unitとして配布する」は同じ意味ではない。

例えば、単体アプリ内で音を鳴らすだけならAVAudioEngineやAudio Queueなどを使えば足りることがある。一方、Logic ProやGarageBandなど他アプリのトラックに挿せるエフェクトや音源として提供したいなら、Audio Unit、特に現行ではAUv3 extensionを検討することになる[2][3]。

### 2. AUv3はApp ExtensionとしてのAudio Unitである

AUv3の大きな変化は、Audio UnitをApp Extensionの配布・実行モデルに載せた点である。AppleのApp Extension資料では、Audio Unit app extensionはリアルタイム音声処理を提供し、ホストへ音声ストリームを生成して送るか、ホストから受けた音声ストリームを変更して返すものと説明されている[2]。同じ箇所で、Audio Unit app extensionは録音を行うためのextension pointではないとも注意されている[2]。

AUv3 extensionの種類は、Generator、Instrument、Effect、Music Effectの4系統で整理できる。GeneratorはDSPで音声を生成し、InstrumentはMIDIイベントに応答して音声を生成する。Effectは音声をDSPで加工し、Music EffectはMIDIイベントにも応答して音声を加工する[2]。

### 3. DSP本体、UI、ホスト連携は分けて考える

AUv3では、音声処理本体は`AUAudioUnit`サブクラスとして実装し、UIは`AUViewController`側で実装するのが基本になる[2]。Apple資料は、`inputBusses`、`outputBusses`、`internalRenderBlock`、`allocateRenderResourcesAndReturnError:`、`deallocateRenderResources`などを上書きする必要があると説明している[2]。これは、プラグイン開発では「画面が作れた」だけでは足りず、リアルタイムレンダリングループ、入出力バス、パラメータ同期、リソース確保・解放が中核になるという意味である。

UIとAudio Unit本体のロード順序を仮定してはいけない点も重要である。Apple資料は、UIとAudio Unitのどちらが先にロードされるかを仮定できないため、双方が利用可能になった時点でパラメータ接続を試みる設計を示している[2]。

### 4. 配布方法はmacOS AUv2、macOS AUv3、iOS/iPadOS AUv3で異なる

従来のmacOS AUv2は、`.component`や`.audiocomp`のようなロード可能バンドルとして登録され、標準検索場所は`~/Library/Audio/Plug-Ins/Components`、`/Library/Audio/Plug-Ins/Components`、`/System/Library/Components`である[7]。これはLogic Pro日本語ヘルプの「AUv2はLibrary/Audio/Plug-ins/Componentsディレクトリ」という説明とも整合する[5]。

AUv3はApp Extensionなので、単体のextensionだけをApp Storeへ提出するものではない。AppleのApp Extension Programming Guideは、App Extensionはcontaining appの中にないとApp Storeへ提出できず、iOS App Extensionを配布するにはcontaining appをApp Storeへ提出する必要があると説明している[4]。macOS App ExtensionではMac App Store配布が推奨されるが必須ではなく、Mac App Store外配布ではGatekeeperの承認が問題になる[4]。

日本語のLogic Pro資料では、MacではAudio Unit機能拡張（AUv3）は「アプリケーション」フォルダにインストールされ、AUv2は`Library/Audio/Plug-ins/Components`にインストールされると説明されている[5]。iPadでは、Audio Unit機能拡張をインストールするとホーム画面のアプリとしてインストールされ、Logic Pro上ではAudio Unitsセクションに表示される[6]。

### 5. ユーザーから見たAUv3は「アプリとして入れるプラグイン」である

iOS/iPadOSでは、ユーザーはApp StoreからAUv3対応アプリを入れ、そのアプリに含まれるAudio Unit extensionをホストアプリで使う、という体験になる。iPad版Logic Pro日本語ヘルプは、App StoreでAudio Unit機能拡張を検索でき、「AUv3」で検索しても見つかると説明している[6]。

日本のApp Storeにも、AUv3を前面に出した実例がある。例えば「Let's Unmix Audio Unit」は、Audio Unit v3 Generatorタイプのプラグインとして、AUv3 Generator対応iOSアプリやmacOS上のLogic Pro/GarageBandで動作可能と説明している[8]。これは、AUv3が「アプリ本体」と「ホストから使われるプラグイン機能」を同時に持ちうる配布形態であることを示す実例である。

### 6. AUv2互換とAUv3移行はホスト側にも関係する

AppleのAUv3 Plug-Ins資料は、AUv3ホストへの移行、AUv2 APIでAUv3 extensionをホストする方法、カスタムAudio Effectの作成などを扱っている[9]。また`AUAudioUnit`資料では、ホストはv3またはv2 Audio Unitを`AUAudioUnit`でインスタンス化でき、必要に応じてv2 APIとv3 APIの主要機能がブリッジされると説明されている[10]。つまり「プラグインを作る側」だけでなく、「プラグインを読み込むDAW/ホスト側」にもAUv3対応の設計が必要になる。

## 信頼できるソースの読み方

- 仕様・実装方針はApple Developer Documentationを最優先する。特にAudio Unit app extension、App Extension配布、Core Audio Overview、Audio Components、`AUAudioUnit`の資料は一次資料として扱う。
- 古いApple Documentation Archiveは、現在も概念整理に有用だが、AUv2中心の記述が含まれる。新規開発の判断では「AUv3を使うべき」というApple自身の注記を重視する[3]。
- 日本語でのユーザー向け動作確認は、Appleサポート日本語版のLogic Pro資料を優先する。配布・インストール・表示場所の説明は、開発API資料よりユーザー体験に近い。
- App Storeの商品説明は、Apple公式仕様ではなく個別アプリの実装・互換性説明である。AUv3が実際にどのように配布・説明されているかの補助資料として使い、仕様主張の根拠にはしない。

## 日本語ソースで確認した点

Appleサポート日本語版のMac用Logic Proユーザガイドでは、Audio UnitsプラグインとAudio Unit機能拡張はベンダーから購入可能で、インターネットでも入手できると説明されている。また、AUv3はMacの「アプリケーション」フォルダ、AUv2は`Library/Audio/Plug-ins/Components`にインストールされると明記されている[5]。

Appleサポート日本語版のiPad用Logic Proユーザガイドでは、iPadOSに提供されるAudio Unit Extensionsを使用でき、インストール後はホーム画面のアプリとして入ること、Logic Proでは「Audio Units」セクションに表示されること、App Storeで「AUv3」と検索できることを確認した[6]。

日本語のApp Store実例として、「Let's Unmix Audio Unit - 音源分離」は、Audio Unit v3 Generatorタイプのプラグインで、対応ホストやmacOS上のLogic Pro/GarageBandでの動作を説明している[8]。ただし、これは個別アプリの互換性表明であり、AUv3一般の仕様根拠ではない。

## 限界と未解決問題

- Apple Developer Documentationの新しいページはJavaScript前提のものが多く、本文取得できる範囲が限られる。この記事では、取得可能なArchive資料と検索スニペット、公式URLを組み合わせ、仕様主張は主に取得できたApple本文に寄せた。
- AUv3の実装詳細、たとえばリアルタイムスレッドで避けるべき処理、パラメータツリー設計、プリセット、MIDI event handling、マルチバス対応は本ノートでは入口に留めた。
- Logic Pro、GarageBand、AUM、Cubasisなどホストごとの挙動差は大きい。特にiPadOSとmacOS、Apple Silicon Macでの互換性は、各ホスト・各プラグインの最新版マニュアルで確認する必要がある。
- VST3、CLAP、AAXとの比較は扱っていない。クロスプラットフォーム配布を考える場合は、AUはApple環境向けフォーマットの一部として比較する必要がある。

## 次に学ぶべき概念

- Core Audio HAL
- AVAudioEngine
- Audio Unit v2とv3のAPI差
- AudioComponentDescription
- AUAudioUnitとinternalRenderBlock
- AUParameterTreeとオートメーション
- App Extensionとcontaining app
- リアルタイムオーディオスレッド
- AUv3プリセットと状態保存
- VST3、CLAP、AAXとのプラグイン形式比較

## 関連ノート

- [[LV2プラグイン規格とLinux audio]]

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md`に「音楽制作ソフトウェア / プラグイン形式」または「信号処理の実装・配布」カテゴリを作る候補。
- 既存ノートへの追加候補: `[[AU Audio Unitの基本]]`
- 近接配置候補: `バッファサイズ・レイテンシ・リアルタイム処理`、`PCMオーディオと浮動小数点処理`、`MIDI 1.0の基本構造`の近く。

## 参考文献

[1] Apple. "What Is Core Audio?" Core Audio Overview, Documentation Archive. https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/CoreAudioOverview/WhatisCoreAudio/WhatisCoreAudio.html

[2] Apple. "Audio Unit." App Extension Programming Guide, Documentation Archive. https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/AudioUnit.html

[3] Apple. "Introduction." Audio Unit Programming Guide, Documentation Archive. https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/AudioUnitProgrammingGuide/Introduction/Introduction.html

[4] Apple. "Creating an App Extension." App Extension Programming Guide, Documentation Archive. https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/ExtensionCreation.html

[5] Apple. "Mac用Logic ProのAudio Unitsを操作する." Apple サポート. https://support.apple.com/ja-jp/guide/logicpro/lgcp22a0dab0/mac

[6] Apple. "iPad用Logic ProのAudio Unit Extensionsを操作する." Apple サポート. https://support.apple.com/ja-jp/guide/logicpro-ipad/lpipa3df90db/ipados

[7] Apple. "Audio Components." Audio Toolbox, Apple Developer Documentation. https://developer.apple.com/documentation/audiotoolbox/audio_components

[8] Hikaru Tsuyumine. "Let's Unmix Audio Unit - 音源分離." App Store. https://apps.apple.com/jp/app/lets-unmix-audio-unit-%E9%9F%B3%E6%BA%90%E5%88%86%E9%9B%A2/id1631417268

[9] Apple. "Audio Unit v3 Plug-Ins." Audio Toolbox, Apple Developer Documentation. https://developer.apple.com/documentation/audiotoolbox/audio-unit-v3-plug-ins

[10] Apple. "AUAudioUnit." Audio Toolbox, Apple Developer Documentation. https://developer.apple.com/documentation/AudioToolbox/AUAudioUnit

## 更新ログ

- 2026-04-29: 初版作成。Apple公式資料、日本語Appleサポート、App Store上の日本語AUv3実例を確認。
