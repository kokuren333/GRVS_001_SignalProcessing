---
title: "プラグインのレイテンシ報告とPDC"
description: "lookahead、リニアフェイズ処理、VST3/JUCEのレイテンシ報告、DAW側のPlugin Delay Compensationを整理する。"
aliases:
  - "プラグインのレイテンシ報告とPDC"
  - "Plugin Delay Compensation"
  - "PDC"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - topic/audio-plugin
  - topic/latency
  - topic/daw
research_question: "lookaheadやlinear phaseで発生する遅延、hostへのlatency報告、Plugin Delay Compensationはどう関係するのか。"
source_policy: "VST3/JUCE/DAW公式資料を一次資料として優先し、DSPの基本原理は信号処理リファレンスで補強した。日本語ではAbleton/Apple/Steinbergの公式ヘルプを確認した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# プラグインのレイテンシ報告とPDC

## このノートの問い

lookaheadコンプレッサー、リニアフェイズEQ、コンボリューション、オーバーサンプリングなどのプラグインは、なぜ入力から出力までに追加の遅延を持つのか。その遅延はVST3やJUCEではどのようにhostへ報告され、DAWのPlugin Delay Compensation、つまりPDCは何を補正し、何を補正しないのか。

## 先に要点

- プラグインのレイテンシは、処理に時間がかかるから常に発生する、というより「現在の出力を決めるために未来のサンプルや中心対称のインパルス応答を必要とする」ために、信号として遅らせざるを得ない場合に明確になる。VST3公式資料は、512 samplesのlookaheadを持つコンプレッサーは512 samplesをレイテンシとして報告すべきだと説明している[1]。
- リニアフェイズFIRは、周波数ごとの位相歪みを避ける代わりに一定の群遅延を持つ。N tapsの対称FIRの遅延は概ね $(N-1)/2$ samples、秒では $(N-1)/(2F_s)$ である[2]。
- VST3では `IAudioProcessor::getLatencySamples()` が現在のレイテンシをサンプル数で返す。使用中に値が変わる場合、プラグインは `IComponentHandler::restartComponent(kLatencyChanged)` でhostへ通知し、hostは補正グラフを再計算する可能性がある[1][3]。
- JUCEでは `AudioProcessor::setLatencySamples(int)` でプラグイン側が遅延サンプル数を設定し、hostは `getLatencySamples()` を呼んでその値を得る。初期化時にできるだけ早く設定し、変化したら後から再設定できる[4]。
- PDCは「遅い経路を早める」のではなく、他の経路を遅らせたり、再生位置を内部的にずらしたりして相対的な同期を保つ仕組みである。Ableton LiveとLogic Proの公式資料はいずれも、最大レイテンシ経路に合わせて他の信号経路を遅延させる考え方を説明している[5][6]。
- PDCはミックス再生の位相・タイミング整合には有効だが、演奏者が入力してから音を聴くまでの体感レイテンシを消すわけではない。録音・ソフト音源演奏時には、CubaseのConstrain Delay Compensation、Logicの低レイテンシモニタリング、Liveのモニタリング関連設定のような別モードが必要になる[6][7]。

## 背景

DAWのトラックは、プラグイン、バス、センド、グループ、マスター、外部機器を通る。ある経路だけに重いリニアフェイズEQやlookaheadリミッターが入ると、その経路の音だけが遅れて出る。補正しなければ、ドラムのパラレル処理、マルチマイク録音、サイドチェーン、MIDI音源とオーディオの重ね合わせで位相ずれやタイミングずれが起きる。

ここで重要なのは、プラグインの遅延には少なくとも二つの性質があること。ひとつはオーディオインターフェースやバッファサイズに由来するI/Oレイテンシで、これは[[バッファサイズ・レイテンシ・リアルタイム処理]]の主題である。もうひとつは、プラグインがアルゴリズム上追加する処理レイテンシで、PDCが主に扱うのはこちらである[5]。

## 基本概念

**lookahead**

lookaheadは、現在の処理判断に未来の入力サンプルを使う設計である。たとえばリミッターやコンプレッサーで急峻なピークに先回りするには、入力を一定サンプルだけ遅延バッファに入れ、検出器はその先の信号を読む。VST3公式資料は「内部的に512 samplesのlookaheadを必要とするコンプレッサー」をレイテンシ報告の例として挙げている[1]。この話は[[コンプレッサーの動作原理]]や[[リミッターとクリッパーの違い]]と接続できる。

**リニアフェイズ処理**

リニアフェイズFIRは、全周波数成分を同じ時間だけ遅らせることで、位相歪みを避ける。対称なN taps FIRなら群遅延は概ね $(N-1)/2$ samplesであり、フィルタが長いほどレイテンシは増える[2]。これは[[IIRフィルタとFIRフィルタの違い]]、[[位相・極性・干渉の音楽制作への影響]]、[[Biquad EQの係数設計]]と関係する。

**PDC**

Plugin Delay Compensationは、各トラックや信号経路に生じるプラグイン遅延をDAWが把握し、再生時に相対的な同期を保つための補正である。Ableton Liveは、最も大きな遅延を持つ経路に合わせて他トラックを遅延させると説明している[5]。Logic Proも、最もレイテンシの大きいチャンネルストリップを検出し、他のチャンネルストリップを個別に遅延させることで同期再生する、と説明している[6]。

## 主要論点

### 1. プラグインは「実測時間」ではなく「信号上の遅延サンプル数」を報告する

VST3の `getLatencySamples()` が返すのは、CPUが処理に使った経過時間ではなく、プラグインの群遅延またはアルゴリズム上のレイテンシである[1]。CPU負荷が高いこととレイテンシがあることは関係するが同義ではない。ゼロレイテンシの歪みプラグインがCPUを重くすることもあれば、低CPUの単純なディレイが大きな遅延を持つこともある。

したがって、hostへ報告すべき値は「出力が入力に対して何サンプル遅れているか」である。サンプルレートが変わる場合は、秒単位のlookaheadやFIR長からサンプル数を再計算し、必要に応じてhostへ変更を通知する必要がある。

### 2. VST3ではレイテンシ変更通知が重い操作になり得る

VST3では、現在のレイテンシは `IAudioProcessor::getLatencySamples()` で返す。レイテンシが使用中に変わる場合、プラグインは `restartComponent(kLatencyChanged)` を呼び、hostに再問い合わせと補正更新を促す[1][3]。公式FAQも、hostが新しいレイテンシを確認して、対応していれば補正を適応すると説明している[3]。

これは軽いパラメータ変更とは扱いが違う。VST3の名前空間リファレンスでは、`kLatencyChanged` によりhostはプラグインを非アクティブ化・再アクティブ化し、その後レイテンシを問い合わせる可能性があるとされる[8]。そのため、lookahead量やリニアフェイズモードを連続的に変えるUIは、音切れや再構成を招く可能性がある。実装上は、レイテンシが変わるモードを限定する、変更を停止中・バイパス中・明示的な品質切替に寄せる、といった設計が現実的である。

### 3. JUCEでは `setLatencySamples()` が抽象化層になる

JUCEの `AudioProcessor` は、サブクラスが `setLatencySamples(newLatency)` を呼ぶことで、プラグインが導入する遅延サンプル数を設定する設計になっている。hostは `getLatencySamples()` を通じて値を取得し、JUCE文書は初期化時にできるだけ早く設定し、値が変わるなら後から呼んでよいと説明している[4]。

JUCEを使う場合も、根本の考え方はVST3と同じである。DSPエンジンが「何サンプル遅れて出るか」を決め、ラッパー層が各プラグイン形式へ伝える。JUCEを使っているから自動的に正しい値になるわけではなく、lookaheadバッファ、FIR長、FFT窓、オーバーサンプリングフィルタなどから開発者が値を決めて設定する必要がある。

### 4. PDCはミックス整合を保つが、演奏時の体感遅延は別問題

PDCは再生中のトラック間同期には強い。Ableton Liveは、Delay Compensationを有効にすると最も遅い経路に合わせて他経路を調整し、デバイスやプラグインのレイテンシをサンプル・ミリ秒で表示できると説明している[5][9]。AppleのLogic Pro日本語ヘルプも、最もレイテンシの高いチャンネルストリップを検出し、他をリアルタイムに個別遅延させると説明している[6]。

ただし、録音者が鍵盤を弾いてから音を聴くまでの遅さは、他トラックを遅らせても改善しない。むしろ全体を最大遅延に揃えるため、モニター経路が重くなることもある。Cubaseはリアルタイム演奏や録音の追加レイテンシを避けるためにConstrain Delay Compensationを用意し、低レイテンシモードを持つVST3プラグインではそのモードを有効化し、そうでない高遅延プラグインは無効化することがある[7]。Logicも低レイテンシモニタリングモードでは、上限を超えるレイテンシを持つプラグインをバイパスし得る[6]。

### 5. 報告値が間違うと、PDCは間違った補正を正確に実行する

PDCはhostが知っている遅延量に基づく。プラグインが0 samplesと報告して実際には2048 samples遅れていれば、その経路は2048 samples遅れたまま再生される。逆に過大報告すれば、他経路が余計に遅らされ、相対的にそのプラグイン経路が早く見える。VST3が `getLatencySamples()` と `kLatencyChanged` を明示しているのは、host側の補正がプラグインから得た遅延情報に依存するためである[1][3][8]。

外部ハードウェアを使う場合も同じ問題が起きる。DAWやプラグイン規格の自動報告だけでは、AD/DA、外部機器、ドライバ、ループバック経路の実遅延を完全には知れない。Cubaseの日本語ヘルプは外部エフェクト/外部インストゥルメントのディレイ値を入力し、ユーザーディレイをチェックして自動設定できることを説明している[10]。

## 信頼できるソースの読み方

- VST3の実装判断では、SteinbergのVST3 API ReferenceとDeveloper Portal FAQを一次資料として読む。`getLatencySamples()`、`kLatencyChanged`、`restartComponent()`の意味は、一般ブログではなく公式APIの記述を優先する[1][3][9]。
- JUCE使用時は、JUCE公式の `AudioProcessor` クラスリファレンスで `setLatencySamples()` と `getLatencySamples()` の契約を確認する[4]。ただしJUCEは抽象化層なので、最終的なhost挙動はVST3/AU/AAXなど各形式とDAW実装にも依存する。
- DAW挙動はDAW公式ヘルプを読む。Ableton Live、Logic Pro、Cubaseは、PDC、低レイテンシ録音、モニタリング時の例外処理をそれぞれ異なる語彙で説明している[5][6][7][8]。
- DSPの原理は、プラグインSDK資料だけでは不足する。リニアフェイズFIRの群遅延は信号処理の基本式として確認し、N taps、サンプルレート、秒換算を分けて読む[2]。

## 日本語ソースで確認した点

Abletonの日本語ヘルプでは、Liveのディレイ補正が全トラックの同期維持のためにレイテンシを相殺し、もっともレイテンシが発生しているトラックに合わせて補正すること、またデバイスのレイテンシをサンプル数とミリ秒で表示できることを確認した[5][9]。

Appleの日本語Logic Proヘルプでは、プラグインレイテンシ補正が最もレイテンシの大きいチャンネルストリップを検出し、他のチャンネルストリップを個別に遅延させること、低レイテンシモニタリングモードでは上限を超えるレイテンシのプラグインがバイパスされる場合があることを確認した[6]。

Steinbergの日本語Cubaseヘルプでは、外部機器のディレイ値を入力・自動チェックできることを確認した[10]。Constrain Delay Compensationの詳細挙動は英語公式ヘルプで確認した[7]。

## 限界と未解決問題

- DAWごとのPDCは、センド、フィードバックルーティング、サイドチェーン、録音モニタリング、MIDI外部音源、外部ハードウェアで例外が多い。このノートでは各DAWの全仕様差までは扱っていない。
- AAX、Audio Unit、CLAP、LV2のレイテンシ報告APIは未整理である。既存ノートの[[AAXとPro Toolsプラグイン]]と接続して、AAX/Pro ToolsのADC仕様を別ノート化するとよい。
- 動的にレイテンシが変わるプラグインの無音化、クロスフェード、バイパス時の遅延整合、offline rendering時の高品質モードは、実装設計として別途掘る必要がある。
- プラグインが報告する遅延と、ユーザーが実測するループバック遅延が一致しない場合、どの地点間の遅延を測っているかを定義しないと議論が混乱する。

## 次に学ぶべき概念

- 群遅延
- リニアフェイズFIR
- minimum phase
- lookahead dynamics
- FFT畳み込みのブロックレイテンシ
- oversampling filter latency
- VST3 `IAudioProcessor::getLatencySamples()`
- JUCE `AudioProcessor::setLatencySamples()`
- DAWの低レイテンシモニタリング
- 外部ハードウェアインサートのループバック測定

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の項目に「プラグインのレイテンシ報告とPDC」を追加候補。
- [[バッファサイズ・レイテンシ・リアルタイム処理]] の近接ノートとして配置候補。
- VST3関連ノート群、特に[[VST3 SDKの基本構造]]と[[VSTプラグイン規格の歴史とVST3]]からの相互リンク候補。

## 参考文献

[1] Steinberg. "VST 3 Interfaces: IAudioProcessor Class Reference." VST 3 SDK Documentation. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IAudioProcessor.html

[2] Iowegian International / dspGuru. "FIR Filter Properties." https://dspguru.com/dsp/faqs/fir/properties/

[3] Steinberg. "Processing - VST 3 Developer Portal FAQ." https://steinbergmedia.github.io/vst3_dev_portal/pages/FAQ/Processing.html

[4] JUCE. "juce::AudioProcessor Class Reference." https://docs.juce.com/master/classAudioProcessor.html

[5] Ableton. "Delay Compensation FAQ." https://help.ableton.com/hc/en-us/articles/209072409-Delay-Compensation-FAQ

[6] Apple. "Mac用Logic Proでプラグインレイテンシを操作する." https://support.apple.com/ja-jp/guide/logicpro/lgcpe11997ba/mac

[7] Steinberg. "Constrain Delay Compensation - Cubase Pro 15.0." https://www.steinberg.help/r/cubase-pro/15.0/en/cubase_nuendo/topics/vst_instruments/vst_instruments_constrain_delay_compensation_c.html

[8] Steinberg. "Steinberg::Vst Namespace Reference - RestartFlags / kLatencyChanged." https://steinbergmedia.github.io/vst3_doc/vstinterfaces/namespaceSteinberg_1_1Vst.html

[9] Ableton. "プラグインまたはLiveデバイスのレイテンシーを表示する." https://help.ableton.com/hc/ja/articles/360001820360-%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%BE%E3%81%9F%E3%81%AFLive%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AE%E3%83%AC%E3%82%A4%E3%83%86%E3%83%B3%E3%82%B7%E3%83%BC%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B

[10] Steinberg. "「オーディオコネクション (Audio Connections)」ウィンドウ - Cubase Pro 15.0." https://www.steinberg.help/r/cubase-pro/15.0/ja/cubase_nuendo/topics/vst_connections/vst_connections_window_r.html

## 更新ログ

- 2026-04-29: 初版作成。VST3/JUCE/DAW公式資料を中心に、lookahead、リニアフェイズ、レイテンシ報告、PDC、低レイテンシモニタリングの関係を整理。
