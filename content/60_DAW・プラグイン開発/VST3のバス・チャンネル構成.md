---
title: "VST3のバス・チャンネル構成"
description: "VST3のmain/aux bus、mono/stereo/surround、sidechain、speaker arrangementを整理し、エフェクトプラグイン設計上の判断点につなげる。"
aliases:
  - "VST3のバス・チャンネル構成"
  - "VST3 bus and speaker arrangement"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - VST3
  - プラグイン開発
  - 音響信号処理
research_question: "VST3ではmono/stereo/surround、sidechain、aux bus、speaker arrangementをどの単位で扱い、エフェクトプラグイン設計では何を固定し何をホスト交渉に委ねるべきか。"
source_policy: "Steinberg公式のVST 3 Developer PortalとVST 3.8 SDK API documentationを一次資料として優先し、日本語ではSteinberg Japan/Yamaha系の公式ページを補助資料として確認する。WindowsのWAVEFORMATEXTENSIBLE資料はspeaker/channel maskという隣接概念の比較用に限定して使う。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VST3のバス・チャンネル構成

## このノートの問い

VST3のエフェクトプラグインを設計するとき、mono/stereo/surround、sidechain、aux bus、speaker arrangementをどの粒度で考えればよいのか。特に、単に「2ch入力のプラグイン」と考えるのではなく、VST3が `bus`、`channel`、`SpeakerArrangement`、`setBusArrangements()` をどう分けているかを整理し、コンプレッサー、ゲート、ダッカー、サラウンド対応エフェクトの設計判断に結びつける。

## 先に要点

- VST3の `bus` は「一緒に扱われるデータチャンネルの集合」であり、プラグインの入力または出力を表す。各busは `kInput`/`kOutput`、`kAudio`/`kEvent`、`kMain`/`kAux` という属性で説明される[1][2]。
- mono/stereo/surroundは、単なるチャンネル数ではなく `SpeakerArrangement` として表される。たとえば `kStereo` は L/R のビット集合、`k51` は L/R/C/Lfe/Ls/Rs の集合である[3]。
- sidechainはVST3では特別な信号型ではなく、通常は `kAux` の追加audio input busとして公開する。ホストが対応していれば、ユーザーは別トラックや別バスをそのaux inputへルーティングできる[1][7]。
- aux busはsidechain入力だけではない。インストゥルメントの追加出力、FX return/send、補助event busなどにも使われる。ただしVST3 APIの `BusTypes` では `kAux` が「auxiliary bus (sidechain)」として定義され、main busより後に並べる必要がある[1][2]。
- VST3のI/O構成は固定宣言だけで終わらない。ホストは `IAudioProcessor::setBusArrangements()` で現在のトラック構成に合うspeaker arrangementを提案し、プラグインは受け入れるか、代替案を返す[4][5]。
- エフェクト設計では「処理アルゴリズムが何chに対応するか」と「外部にどういうbus/speaker arrangementを公開するか」を分ける。たとえば内部はNチャンネル独立処理でも、sidechainは常にmonoにする、main input/outputは同じarrangementにする、mono入力からstereo出力を作る、などを明示的に決める必要がある[1][4]。

## 背景

VST2時代のプラグイン設計では、「入力数」「出力数」を固定的に考えがちだった。VST3では、プラグインが複数のaudio/event busを公開でき、ホストがそれらを有効化・無効化し、さらにspeaker arrangementを交渉する構造になっている[1][2]。Steinbergの日本語ページも、VST3の「マルチ ダイナミック I/O」により、挿入されたチャンネル設定に合わせてオーディオI/O数が可変し、モノラルからマルチチャンネルサラウンドまで対応できると説明している[8]。

この設計は、プラグイン開発ではかなり実務的な意味を持つ。stereo専用エフェクトなら `kStereo` 固定でよい場合もあるが、DAWのmono track、stereo track、5.1/7.1 bus、Atmos系やambisonics系の文脈に入ると、「2チャンネル配列」と「左右スピーカーを持つstereo arrangement」は同じではない。さらに、サイドチェイン対応コンプレッサーやゲートでは、処理対象のmain input/outputとは別に、検出信号用のaux input busをどう公開するかが設計上の論点になる。

## 基本概念

### bus、channel、speaker arrangement

VST3のbusは、プラグインから見た入力または出力のまとまりである。SteinbergのAPI資料では、busはデータチャンネルの集合であり、VST componentは任意の数のbusを定義でき、ホストがbusをactivate/deactivateする、と説明されている[2]。ここで重要なのは、「bus数」と「channel数」と「speaker arrangement」が別物であることだ。

- bus: `Stereo In`、`Stereo Out`、`SideChain`、`Aux Out 1` のようなルーティング単位。
- channel: bus内の個々のサンプル列。stereoなら通常2本、5.1なら6本。
- speaker arrangement: そのchannel群がどのspeaker位置を意味するかの集合。`SpeakerArr::kStereo`、`SpeakerArr::kMono`、`SpeakerArr::k51` など。

VST3の `SpeakerArrangement` はspeaker bitの組み合わせとして表される。`kStereo` は `kSpeakerL | kSpeakerR`、`kMono` は `kSpeakerM`、`k51` は `kSpeakerL | kSpeakerR | kSpeakerC | kSpeakerLfe | kSpeakerLs | kSpeakerRs` という構成で定義される[3]。したがって「2chだからstereo」と短絡せず、ホストから渡されたarrangementを確認する実装が必要になる。

### main busとaux bus

VST3の `BusTypes` は `kMain` と `kAux` に分かれる。`kMain` は主入力・主出力、`kAux` は補助busで、API資料ではauxiliary bus、特にsidechain用として説明されている[2]。Steinbergの技術資料では、`kMain` busはexported bus listで `kAux` busより前に置く必要がある[1]。

典型的なエフェクトでは、main audio inputとmain audio outputを1つずつ持つ。sidechain対応なら、そこに `kAux` のaudio inputを追加する。インストゥルメントやマルチアウト系プラグインでは、main outputのほかに補助audio outputを追加して、ドラムキットの個別出力やFX return/sendを表すことがある[1]。

### activation

VST3では、busを定義しただけでは使われるとは限らない。busは初期状態ではinactiveで、プラグインは `BusInfo::kDefaultActive` によって「初期有効化してほしい」という希望を出せるが、ホストはそれに従わないことがある[1][2]。実際に使うbusは、ホストが `IComponent::activateBus()` を通じて有効化する[1][2]。

これはsidechain設計で特に重要である。sidechain busを常時処理する前提にすると、ホスト側で未接続・未有効のときに無駄な処理や不正な参照が起きる。プラグイン側は、busの有効状態、`ProcessData`内の入力数、buffer pointer、silence flagsなどを確認して、sidechainがない場合の検出信号をどう扱うかを決める必要がある。

## 主要論点

### 1. mono/stereo/surround対応は「チャンネル数対応」ではなく「arrangement交渉」

SteinbergのVST3資料では、ホストが `IAudioProcessor::setBusArrangements()` を呼び、現在のトラックに合うspeaker arrangementをプラグインへ伝える。プラグインは対応できるなら受け入れて `kResultTrue`、対応できない場合は自分が受け入れられるarrangementへ調整し `kResultFalse` を返す[4]。その後、ホストは `getBusArrangement()` でプラグイン側の希望を確認する[4][5]。

設計上は、次のように方針を分けるとよい。

- 完全固定型: mono専用、stereo専用、5.1専用など。実装は単純だが、ホスト上で使える場所が限られる。
- 対称型: main inputとmain outputは同じarrangementのみ受け入れる。EQ、コンプレッサー、サチュレーターなどのチャンネル独立処理で扱いやすい。
- 非対称型: mono inputからstereo output、mono inputから5.1 outputなどを許す。ステレオ化、アップミックス、空間系で使う。
- 適応型: ホストのarrangementをできる限り受け入れ、内部処理をチャンネル数・speaker roleに応じて切り替える。

Steinberg資料には、symmetric arrangementのみ対応する例、mono inputからstereo outputへ変換する例、mono inputから5.1などへ出力する例が示されている[1]。つまり、VST3は「ホストが勝手に変換してくれる」だけの仕組みではなく、プラグインが自分の受け入れ可能なI/O規則を明示する仕組みである。

### 2. speaker arrangementはビット集合だが、処理順序にも注意する

`SpeakerArrangement` はspeaker位置のbitsetである。VST3 APIには `getChannelCount()`、`getSpeakerIndex()`、`getSpeaker()`、`getSpeakerArrangementString()` など、arrangementからチャンネル数やspeaker位置を得る関数が用意されている[3]。このため、`numChannels == 6` だけで5.1と決め打ちするのではなく、`k51`、`k60Cine`、`k60Music` などの違いを確認する余地がある。

WindowsのWAVEFORMATEXTENSIBLEでも、`dwChannelMask` がマルチチャンネルstream内のchannelとspeaker位置の対応をbitmaskで示す。Microsoft資料は、channel maskの各bitがspeaker positionを表し、指定されたchannelは決められた順序でstream内に現れると説明している[10]。これはVST3そのものの仕様ではないが、マルチチャンネル音声では「チャンネル本数」だけでなく「speaker位置の意味」をAPI上に持たせるのが重要だという比較材料になる。

エフェクトプラグインでは、L/R/C/LFE/Surroundを同じように処理してよいかを判断する必要がある。たとえば、単純なゲインやリニアEQなら全チャンネル同一処理でよいことが多い。一方、ダイナミクス、ステレオリンク、低域専用処理、空間処理では、LFEをmain full-range channelと同じ扱いにするか、centerを独立検出するか、surround pairをlinkするかが音作りに直結する。

### 3. sidechainは追加audio input busとして設計する

Steinberg資料では、sidechainは処理パラメータを制御する二次信号であり、プラグインから見ればhostが有効化・無効化できる追加input/outputである[1]。実装例では、通常のstereo input/outputに加えて、`addAudioInput("Aux In", SpeakerArr::kStereo, kAux, 0)` のようにaux inputを追加する[1]。チュートリアルでも、mono sidechain inputを `kAux` のaudio input busとして追加する例が示されている[7]。

これは[[コンプレッサーの動作原理]]や[[ゲート・エキスパンダー・トランジェント処理]]で扱う「検出信号」と「処理対象信号」の分離に対応する。コンプレッサー本体がmain inputを処理し、sidechain busが検出器へ入る設計なら、ダッキング、キー入力ゲート、周波数選択型の外部トリガーが実装しやすい。

sidechain設計では、少なくとも次を決める。

- sidechain arrangementをmain inputに追従させるか、常にmonoにするか。
- sidechainが未接続・inactiveのとき、main inputを内部sidechainとして使うか、検出を無効にするか。
- stereo sidechainを受けたとき、L/Rをlinkして1つの検出レベルにするか、main L/Rへ別々に対応させるか。
- surround main inputに対して、sidechainはmono/stereo/surroundのどれを許すか。

Steinberg資料には、「side-chain input always mono」とする例と、「side-chain input following the Main Input Arrangement」とする例がある。前者はstereo sidechainを拒否してmonoを要求し、後者はmain inputとsidechainのarrangementを一致させる[1]。この2つは音響アルゴリズムの違いというより、製品仕様としてどのroutingを許すかの違いである。

### 4. aux outputはマルチアウト、FX return/send、解析出力にも使えるが、ホストUXを考える

SteinbergのMultiple Dynamic I/O資料は、複数audio outputの典型例として、instrument plug-inのmain outputとauxiliary output、FX return/send、内部ロードされた各instrumentのmain outputを挙げている[1]。したがって `kAux` はsidechain入力だけの概念ではなく、「mainではない補助的な入出力」をhostに見せるための設計単位である。

ただし、エフェクトプラグインでaux outputを増やすと、DAWのミキサーやrouting画面に追加のチャンネルが現れる。解析用、検出信号のモニター用、wet-only出力、サイドチェイン用送出などを安易にaux output化すると、ユーザーにとってroutingが複雑になる。通常のwet/dryやmonitor機能は、まずパラメータや内部ミックスで済むかを検討し、外部routingが必要な場合にaux busを使うほうがよい。

### 5. mono入力からstereo出力は「左だけを使う」か「内部でmono化する」かを決める

Steinberg資料は、mono input/stereo outputの扱いについて2つの方法を示している。1つはinitialize時にmono inputとstereo outputを追加し、Cubase/Nuendoではstereo trackへ挿したときにstereo inputの左channelがmono inputとして渡される、という方法である。もう1つはstereo input/stereo outputとして追加し、処理アルゴリズム側で左だけを使う、またはL/Rを足してmono入力を作る方法である[1]。

この違いはユーザーが聴く音に直結する。左だけを使えば右チャンネルの情報は失われる。L/Rを足せば中央成分は強まり、逆相成分は消える可能性がある。stereo widening、mono-to-stereo reverb、pitch doublerのようなエフェクトでは、仕様書段階で「入力のmono化」をどう定義するかが重要になる。

### 6. bus変更は処理中に勝手に行わず、ホストの状態遷移に乗せる

VST3のworkflow資料では、bus arrangement変更時にホストが `setProcessing(false)`、`setActive(false)` を経てから `setBusArrangements()` を呼び、再度 `setActive(true)`、`setProcessing(true)` へ戻す流れが示されている[5]。また、プリセット読み込みやユーザー操作でプラグイン側がI/O構成変更を望む場合は、controller側から `restartComponent(kIoChanged)` を呼び、ホストに再確認させると説明されている[1]。

したがって、GUIで「surround mode」や「sidechain mode」を切り替える場合も、audio thread内でbuffer配列やbus数を直接変えるのではなく、VST3の状態遷移を前提に設計する。[[バッファサイズ・レイテンシ・リアルタイム処理]]の観点でも、audio thread中のメモリアロケーションや大きな再構成は避けるべきである。

## 信頼できるソースの読み方

このテーマでは、最優先すべきソースはSteinberg公式のVST 3 Developer PortalとVST 3.8 SDK API documentationである。理由は、bus、speaker arrangement、`IAudioProcessor`、`AudioEffect::addAudioInput()` などの語義と実装契約そのものを定義している一次資料だからである[1][2][3][4][6][7]。

日本語でVST3の全APIを詳細に説明する公式資料は限られる。日本語資料は、VST3のマルチダイナミックI/O、bus有効/無効、sidechainがDAW上でどのような機能として現れるかを確認する補助資料として読むのが安全である[8][9]。個人ブログやDTM解説は操作手順の把握には有用だが、SDKの設計根拠としては公式API資料より弱い。

WindowsのWAVEFORMATEXTENSIBLE資料は、VST3 APIの説明ではない。ただし、speaker positionをbitmaskで表すという設計思想、チャンネル数とspeaker割り当てを分ける必要性、ファイル/OSレイヤーでのマルチチャンネル表現を比較するためには有用である[10]。VST3実装の根拠にするときは、必ずSteinberg側の `SpeakerArrangement` 資料へ戻る。

## 日本語ソースで確認した点

Steinberg JapanのVST3紹介ページでは、VST3の「マルチ ダイナミック I/O」により、プラグインのオーディオI/O数が挿入先チャンネルに合わせて可変し、モノラルからマルチチャンネルサラウンドまで対応できること、また全チャンネルの相互関連はプラグイン設計次第であることを確認した[8]。これは、VST3のarrangement交渉をエフェクト設計上の責任として扱う本ノートの読み方と一致する。

同じ日本語公式系資料では、VST3 interfaceが使わないbusを無効化し、必要になれば再有効化できるため、ミキサーチャンネル整理やCPU負荷低減につながると説明されている[8]。またCubase Studio 4.1の新機能ページでは、VST3プラグイン用のsidechain入力とfree routingにより、VST mixer上の多くのsignalをsidechain inputとして使えること、sidechainがduckingなどの制御用エフェクトで重要であることを確認した[9]。

日本語資料だけでは、`kMain`/`kAux` の順序、`setBusArrangements()` の戻り値、`SpeakerArrangement` のbit定義までは十分に追えない。そのため、API上の厳密な仕様は英語のSteinberg公式SDK資料を優先した。

## 限界と未解決問題

- DAWごとの挙動差は残る。Steinberg資料はCubase/Nuendo例を含むが、REAPER、Studio One、LogicのAU wrapper、Pro Tools AAXなどで同じrouting UXになるとは限らない。
- VST3 SDKはspeaker arrangementを広く定義しているが、各ホストがどのarrangementを実際に提示・受理・表示するかは別問題である。
- Dolby Atmos、Ambisonics、Auroなどの3D/immersive構成は、通常のmono/stereo/5.1より検証範囲が広い。本ノートではVST3の基本構造に留め、個別フォーマットの制作規格までは扱わない。
- sidechainのレイテンシ補償、lookahead、oversampling、内部downmixの位相問題は、bus構成だけでは解決しない。実際のダイナミクス系設計では、検出器と処理経路の遅延整合を別途検討する必要がある。
- aux outputを使う高度なroutingは、ホストの対応状況とユーザー操作性に依存する。仕様として可能でも、製品UIとして妥当かは別に評価する必要がある。

## 次に学ぶべき概念

- VST3 `ProcessData` とaudio buffer layout
- `IAudioProcessor::setBusArrangements()` の実装パターン
- `AudioEffect::addAudioInput()` / `addAudioOutput()` の使い分け
- sidechain detectorのmono化、stereo link、surround link
- LFEとfull-range channelの処理分離
- upmix/downmixの基本
- AmbisonicsのACN/SN3D/N3D
- ホスト別VST3 sidechain routing
- `restartComponent(kIoChanged)` とホスト状態遷移
- VST3 silence flagsとCPU最適化

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の候補に、本ノート `VST3のバス・チャンネル構成` を追加する。
- 近接ノートとして、`コンプレッサーの動作原理`、`ゲート・エキスパンダー・トランジェント処理`、`PCMオーディオと浮動小数点処理`、`バッファサイズ・レイテンシ・リアルタイム処理` と同じクラスタに置く。
- 将来 `VST3` または `プラグイン開発` のMOCを作る場合の入口ノート候補にする。

## 参考文献

[1] Steinberg Media Technologies GmbH. "[3.0.0] Multiple Dynamic I/O Support." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.0.0/Multiple%2BDynamic%2BIO.html

[2] Steinberg Media Technologies GmbH. "VST busses." VST 3.8 SDK API Documentation. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/group__vstBus.html

[3] Steinberg Media Technologies GmbH. "Speaker Arrangements." VST 3.8 SDK API Documentation. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/group__speakerArrangements.html

[4] Steinberg Media Technologies GmbH. "IAudioProcessor Class Reference." VST 3.8 SDK API Documentation. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IAudioProcessor.html

[5] Steinberg Media Technologies GmbH. "Bus Arrangement Setting Sequence." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Workflow%2BDiagrams/Bus%2BArrangement%2BSetting%2BSequence.html

[6] Steinberg Media Technologies GmbH. "AudioEffect Class Reference." VST 3.8 SDK API Documentation. https://steinbergmedia.github.io/vst3_doc/vstsdk/classSteinberg_1_1Vst_1_1AudioEffect.html

[7] Steinberg Media Technologies GmbH. "Code your first plug-in." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Tutorials/Code%2Byour%2Bfirst%2Bplug-in.html

[8] Steinberg Media Technologies GmbH. "VST3：更に進化したVSTの最新版." Steinberg Japan. https://japan.steinberg.net/de/company/technology/vst3.html

[9] Steinberg Media Technologies GmbH. "Cubase Studio 4.1 の新機能: VST3 プラグイン用のサイドチェーン入力." Steinberg Japan. https://japan.steinberg.net/de/products/legacy_products/cubase_studio_4/643.html

[10] Microsoft. "WAVEFORMATEXTENSIBLE (mmreg.h)." Microsoft Learn. https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatextensible

## 更新ログ

- 2026-04-29: 初版作成。Steinberg公式VST3資料を中心に、bus、channel、speaker arrangement、sidechain、aux bus、エフェクト設計上の判断点を整理。
