---
title: "プラグインUIとDSPスレッドの分離"
description: "VST3/JUCEの資料をもとに、UI threadとaudio thread、パラメータキュー、atomic、double buffering、メーター値共有を整理する。"
aliases:
  - "プラグインUIとDSPスレッドの分離"
  - "UI threadとaudio thread"
  - "audio thread safe parameter sharing"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/audio-plugin
  - topic/vst3
  - topic/juce
  - topic/real-time
research_question: "UI threadとaudio thread、パラメータキュー、atomic、double buffering、メーター値共有をどのように分離して設計すべきか。JUCE/VST3資料と実装例から整理する。"
source_policy: "Steinberg VST3 Developer PortalとJUCE公式API/tutorialを一次資料として優先し、C++ atomicの参照資料とリアルタイム音声処理の専門家記事で補強する。日本語資料はJUCE/APVTS実装手順の補助確認として扱い、仕様判断の主根拠にはしない。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# プラグインUIとDSPスレッドの分離

## このノートの問い

オーディオプラグインでは、GUIのスライダー、ボタン、メーター描画と、実際のDSP処理が同じ時間感覚で動いていない。UI threadは人間の操作や描画に合わせて動き、audio threadは数ms単位の締め切りでバッファを埋め続ける。このノートでは、VST3とJUCEの資料をもとに、UI threadとaudio threadをどう分離し、パラメータキュー、`std::atomic`、double buffering、メーター値共有をどう使い分けるかを整理する。

## 先に要点

- audio threadでは、ロック、メモリ確保、ファイルI/O、OS呼び出し、GUI呼び出しのような「完了時間が読めない処理」を避ける。VST3も `process` と `setProcessing` がaudio threadで呼ばれ得ること、`process` 内ではメモリ確保を避けることを明示している[1]。
- VST3では、UI側の変更は直接DSPオブジェクトへ書き込むのではなく、`beginEdit` / `performEdit` / `endEdit` でホストへ渡し、ホストが `IParameterChanges` / `IParamValueQueue` として `process` に届けるのが標準経路である[1][2]。
- サンプル精度が必要なオートメーションは、ブロック先頭の1値だけでなく、キュー内の複数点と `sampleOffset` を読んで処理する。VST3のAdvanced tutorialは、最後の点だけ読む単純実装と、全点を使う実装の差を示している[3]。
- JUCEのAPVTSでは、DSPから現在値を読む用途に `getRawParameterValue()` が `std::atomic<float>*` を返す。これは軽量な読み取りには便利だが、状態全体の `copyState()` / `replaceState()` はロックを使うためrealtime-safeではなく、audio processing内で呼ばない[4]。
- 単一のfloat、int、bool程度ならatomicで共有できる。複数値の一貫したスナップショット、波形テーブル、FFT結果、ルーティング表、フィルタ係数セットのような複合データは、atomicを値ごとに並べるだけでは不十分で、double buffering、immutable snapshot、SPSC FIFOなどを使う。
- メーター値は「音を変える制御値」ではなく「audio threadからUIへ出す観測値」である。VST3ではexported parameterと `outputParameterChanges` を使う方法が示され、より大きな解析データはprocessから直接送らずtimer threadなどを介するよう注意されている[2]。

## 背景

オーディオプラグインの失敗は、多くの場合「UIでできることをDSPでもできる」と考えるところから始まる。UI threadでは、描画、文字列生成、ファイルダイアログ、プリセット読み込み、Undo、ログ出力、WebView通信などを扱える。一方でaudio threadは、ホストから渡された入力バッファを、次の締め切りまでに出力バッファへ変換するための経路である。たとえば128 samples / 44.1 kHzでは約2.9 msしかない[7]。

VST3はこの分離を仕様上の設計として持つ。VST3の基本構造は、処理側の `IAudioProcessor` + `IComponent` と、編集側の `IEditController` に分かれ、パラメータ変更は標準通信としてホストを介して同期される[1]。これは [[VST3 SDKの基本構造]] のprocessor/controller separationと同じ話題だが、本ノートでは特にスレッド境界と実装上の共有方法に絞る。

JUCEはVST3、AU、AAXなどを横断するフレームワークなので、VST3の生APIより抽象化されている。典型的には `AudioProcessor` がDSP、`AudioProcessorEditor` がUI、`AudioProcessorValueTreeState` がパラメータと状態管理の中心になる。日本語のJUCE実装記事でも、APVTSをProcessorとEditorの両方から参照し、SliderAttachmentでGUIとパラメータを結ぶ手順が紹介されている[9][10]。ただし、実装の安全性を判断するときはJUCE公式APIと各プラグイン形式の仕様へ戻る必要がある。

## 基本概念

### UI thread / message thread

UI threadは、スライダー移動、ボタン押下、メニュー、描画、タイマー、ホストとのUI通信などを扱う。VST3では、プラグインがホストへ公開する関数の多くはUI threadで呼ばれる前提で、UI操作によるパラメータ変更は `IComponentHandler` へ報告する[1]。JUCEでは「message thread」と呼ばれることが多く、EditorやTimer、AsyncUpdaterなどがこの側に属する。

### audio thread / realtime processing thread

audio threadは `processBlock()` や `IAudioProcessor::process()` が走る場所である。VST3は `process` がaudio threadで呼ばれ得るとし、ここではメモリ確保を避けるよう明示している[1]。Ross BencinaやTimur Doumlerのリアルタイム音声処理記事も、メモリ確保、I/O、mutex待ち、OSスケジューラ依存の処理をaudio callbackに入れないことを強調している[7][8]。

### パラメータキュー

パラメータキューは、ホストが「このブロック中のどのサンプル位置で、どのパラメータが、どの値へ変わるか」を渡す構造である。VST3では `ProcessData::inputParameterChanges` に `IParameterChanges` が入り、各パラメータの `IParamValueQueue` から点列を読む[1][2]。オートメーションやUI操作は同じ仕組みでprocessorへ渡される[1]。

### atomic

`std::atomic<T>` は、複数スレッドから同じ値を読み書きするときのデータ競合を避けるためのC++標準ライブラリ機能である。`memory_order_relaxed` は順序制約を置かずatomic性だけを保証し、release/acquireは別メモリへの書き込みの可視性も結びつける[6]。単一のメーター値や最新パラメータ値ならrelaxed load/storeで十分なことが多いが、ポインタで新しいテーブルを公開するような場合はrelease/acquireの検討が必要になる。

### double buffering

double bufferingは、UI側やbackground threadが「次のデータ」を別バッファに構築し、audio threadは「現在公開済みのデータ」だけを読む設計である。完成後にatomicなインデックスやポインタを切り替えると、audio threadはロックなしで一貫したスナップショットを読める。Timur Doumlerは、大きなデータ構造をaudio threadと他スレッドが同時変更しない設計として、immutable data structureやコピーを公開する考え方を説明している[8]。

## 主要論点

### 1. UIからDSPへ直接書かない

VST3の標準経路では、UI操作はcontrollerからhostへ報告され、hostがprocessorへ `IParameterChanges` として渡す[1][2]。この構造を無視して、EditorがProcessorのDSP変数へ直接書き込むと、ホストのオートメーション、Undo、リモートコントロール、オフラインレンダー、パラメータflushと衝突しやすい。

JUCEでも、Editorからパラメータを変更するときはAttachmentや `setValueNotifyingHost()` 系の経路を使うのが基本である。`AudioProcessorParameter::setValue()` はホストが呼ぶ低レベル関数であり、JUCE公式APIは、内部から直接呼ぶのではなくhost通知を伴う方法を使うよう説明している[5]。

### 2. audio threadで読む値は「そのブロックで使う形」に落とす

単純なgainやmix量なら、`processBlock()` の先頭でatomic値をloadし、必要ならスムージングして使う。JUCEのAPVTSチュートリアルも `getRawParameterValue()` で得たatomic parameterをprocess内で読み、gain変化にはrampを使ってクリックを避ける例を示している[4]。

ただし、VST3のサンプル精度オートメーションでは、ブロック先頭で1回読むだけでは不足する。`IParamValueQueue` に複数点がある場合、点ごとの `sampleOffset` に合わせて小区間処理するか、少なくとも補間やスムージングで急変を処理する[3]。これは [[バッファサイズ・レイテンシ・リアルタイム処理]] とも関係する。ブロックサイズが大きいほど、ブロック内の時間差も無視しにくくなる。

### 3. atomicは万能な同期機構ではない

`std::atomic<float>` は、最新値を破綻なく読むには便利である。たとえばUIのスライダー値、bypass状態、簡単なメーターのpeak値などはatomicで足りることが多い[6][8]。しかし、複数のatomicを別々に読むと、UI側が途中まで更新した組み合わせをaudio threadが見る可能性がある。

たとえばフィルタ係数 `b0, b1, b2, a1, a2` を5つのatomic floatとして個別に更新すると、audio threadが旧 `b0` と新 `a1` を同じブロックで混ぜて読むかもしれない。係数セット、ウェーブテーブル、IR、モジュレーションマトリクス、ルーティング表のように「まとまりとして一貫していること」が重要なデータは、構築済みスナップショットをポインタまたはインデックスで切り替えるほうが安全である。

### 4. double bufferingは複合データの境界を作る

double bufferingの基本形は、`front` をaudio threadが読み、`back` をUI/background threadが更新し、更新完了後にatomicなフラグで次の切替を知らせる設計である。audio thread側はブロック境界など安全な時点でfront/backを入れ替える。これにより、UI側の構築途中データをDSPが読まない。

ただし、ポインタ切替型のdouble bufferingでは寿命管理が重要である。UI側が古いバッファを破棄する前に、audio threadがまだ読んでいないかを保証する必要がある。実装候補は、固定2面バッファ、3面以上のリング、参照カウントをaudio threadで触らないRCU風設計、あるいはprepareToPlay時に最大サイズを確保しておく方式である。audio threadで `shared_ptr` の増減、vector再確保、new/deleteを行う設計は避ける。

### 5. メーター値共有は制御パラメータと分けて考える

メーター値は、DSPの動作を変える入力ではなく、DSPからUIへ出る観測結果である。VST3 FAQは、ピークやメーター変化をUIに伝えるにはexported parameterを定義し、process内で `outputParameterChanges` を使ってhostへ知らせる方法を示している[2]。また、FFTやpitch analysisなど大きなデータは `IMessage` を使えるが、processから直接送らずtimer threadなどから送るよう注意している[2]。

JUCEだけで完結するプラグインでは、メーター用途に `std::atomic<float>` を使い、audio threadがpeak/RMSなどの最新値をstoreし、EditorのTimerが30-60 Hz程度でloadして描画する設計がよく使われる。この場合、UIが読み逃しても音は壊れない。したがって、制御パラメータよりも「最新の近似値でよい」「UI更新頻度に間引いてよい」という性質を活かす。メーターの意味自体は [[メータリングプラグインの読み方]] と接続して読むとよい。

### 6. 状態保存とaudio processingを混ぜない

JUCEの `AudioProcessorValueTreeState::copyState()` / `replaceState()` はスレッド安全だが、内部でロックを使うためrealtime-safeではないと公式APIが明記している[4]。これは [[VST3プラグインの状態保存]] の話題とつながる。状態保存、プリセット読み込み、XML/JSON/バイナリ変換は、audio threadではなくホストの状態保存経路またはmessage/background側で処理し、DSPへは事前構築済みの小さなスナップショットとして渡す。

## 信頼できるソースの読み方

この分野では、論文よりも仕様書、公式API、SDKチュートリアル、実装経験に基づく専門家記事が強い。VST3のprocessor/controller分離、threading model、parameter queue、meter communicationはSteinberg Developer Portalを一次資料として読む[1][2][3]。JUCEでの実装はJUCE公式APIと公式チュートリアルを優先する[4][5]。

C++のatomicやmemory orderはC++標準そのものが根拠だが、実務上の確認にはcppreferenceのような参照資料が便利である[6]。一方、audio threadでmutexやメモリ確保を避ける理由、double bufferingやimmutable snapshotの設計感覚は、Ross BencinaやTimur Doumlerの専門家記事が実装判断の補助として有用である[7][8]。ただしブログ記事は仕様ではないため、APIの呼び出し契約は公式資料へ戻って確認する。

日本語のJUCE記事は、APVTSをProcessor/Editor間の橋渡しとして使う実装手順、`getRawParameterValue()`、SliderAttachment、状態保存コードの雰囲気を把握する補助資料として読める[9][10]。ただし、スレッド安全性やrealtime-safeの最終判断はJUCE公式ドキュメントとVST3仕様に基づける。

## 日本語ソースで確認した点

日本語で確認できたJUCE/APVTS資料では、`AudioProcessorValueTreeState` を使ってProcessor側にパラメータを作り、Editor側のSliderAttachmentなどと結び、DSP側で `getRawParameterValue()` から値を読む基本手順が紹介されていた[9][10]。これはJUCE公式チュートリアルの流れと一致する。

一方で、日本語資料だけでは、VST3の `IParameterChanges`、sample-accurate automation、`outputParameterChanges` によるメーター値共有、VST3 threading modelの詳細までは十分に確認しにくかった。そのため、本ノートの中心的な主張はSteinbergとJUCEの英語公式資料を主根拠にした。

## 限界と未解決問題

- ホストごとの挙動差は残る。VST3がflushやparameter queueの仕様を定めても、DAWごとのオートメーション密度、停止中flush、メーター更新、オフラインレンダーの挙動は実機検証が必要である。
- JUCE wrapperを介す場合、VST3生APIの概念がJUCEの `AudioProcessorParameter`、APVTS、Attachment、wrapper実装へどう写像されるかはJUCEバージョンに依存する。
- atomicのmemory orderは、単一値ならrelaxedで足りる場面が多いが、ポインタ公開、バッファ切替、複数データの可視性が絡むとrelease/acquire設計が必要になる。
- double bufferingはロックを避けられるが、寿命管理、最大サイズ、更新失敗時の扱い、UI側の破棄タイミングを誤ると別のバグになる。
- メーター値は更新頻度を落とせるが、peak hold、RMS窓、LUFS積分、true peakなどは計算状態を持つため、UI表示用の値とDSP内部状態を混同しない設計が必要である。

## 次に学ぶべき概念

- VST3 `IParameterChanges` / `IParamValueQueue`
- sample-accurate automation
- JUCE `AudioProcessorValueTreeState`
- `AudioProcessorParameter::setValueNotifyingHost`
- `std::atomic` と `memory_order`
- SPSC lock-free FIFO
- double buffering / immutable snapshot / RCU
- parameter smoothing / `SmoothedValue`
- メーター値のballisticsとpeak hold
- realtime-safe memory management

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` に、音楽ソフトウェア実装またはVST3/JUCE系の項目として本ノートを追加する候補。
- 近接ノートとして [[VST3 SDKの基本構造]]、[[VST3プラグインの状態保存]]、[[バッファサイズ・レイテンシ・リアルタイム処理]]、[[メータリングプラグインの読み方]] を並べる候補。
- 未作成候補として「VST3のパラメータとオートメーション」「JUCE AudioProcessorValueTreeStateの実装パターン」「audio thread safeなlock-free FIFO」をMOCへ将来追加する候補。ただし未作成なので現時点ではwikilink化しない。

## 参考文献

[1] Steinberg Media Technologies GmbH. "VST 3 API Documentation." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/API%2BDocumentation/Index.html

[2] Steinberg Media Technologies GmbH. "Communication." VST 3 Developer Portal FAQ. https://steinbergmedia.github.io/vst3_dev_portal/pages/FAQ/Communication.html

[3] Steinberg Media Technologies GmbH. "Advanced VST 3 techniques." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Tutorials/Advanced%2BVST%2B3%2Btechniques.html

[4] JUCE. "juce::AudioProcessorValueTreeState Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessorValueTreeState.html ; JUCE. "Saving and loading your plug-in state." https://juce.com/tutorials/tutorial_audio_processor_value_tree_state/

[5] JUCE. "juce::AudioProcessorParameter Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessorParameter.html

[6] cppreference.com. "std::memory_order." https://en.cppreference.com/w/cpp/atomic/memory_order

[7] Ross Bencina. (2011). "Real-time audio programming 101: time waits for nothing." https://www.rossbencina.com/code/real-time-audio-programming-101-time-waits-for-nothing

[8] Timur Doumler. (2020). "Using locks in real-time audio processing, safely." https://timur.audio/using-locks-in-real-time-audio-processing-safely

[9] perfectpanda145. (2021). "AudioProcessorValueTreeStateでのパラメータ追加手順." Qiita. https://qiita.com/perfectpanda145/items/45f637fe54a3a76e60c9

[10] ぱんだクリップ. (2021/2022). "JUCEプラグイン開発、AudioProcessorValueTreeStateの設定手順." https://panda-clip.com/juce-apvts-setting/

## 更新ログ

- 2026-04-29: 初稿作成。Steinberg VST3 Developer Portal、JUCE公式API/tutorial、C++ atomic参照、リアルタイム音声処理の専門家記事、日本語JUCE/APVTS実装記事を確認し、UI thread/audio thread分離、パラメータキュー、atomic、double buffering、メーター値共有を整理した。
