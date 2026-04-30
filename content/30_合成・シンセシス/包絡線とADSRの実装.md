---
title: "包絡線とADSRの実装"
description: "シンセサイザーのADSR包絡線を、状態遷移、指数カーブ、リトリガー、サンプル単位の更新という実装観点から整理する。"
aliases:
  - "ADSRエンベロープ"
  - "エンベロープジェネレータ"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - 音響信号処理
  - シンセサイザー
research_question: "Attack、Decay、Sustain、Release、指数カーブ、リトリガー、サンプル単位のパラメータ更新を、シンセ実装資料とSDKサンプルからどう整理できるか。"
source_policy: "Web Audio API仕様、JUCE/VST 3 SDK公式資料、Apple/KORGの公式シンセ資料を優先し、実装式はEarLevel Engineeringの実装解説を補助資料として扱う。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# 包絡線とADSRの実装

## このノートの問い

Attack、Decay、Sustain、Releaseを持つADSR包絡線を、音色パラメータとしてではなく、実装対象としてどう設計すべきかを整理する。特に、指数カーブの係数化、リトリガー時の状態遷移、ノートイベントやホストオートメーションをサンプル単位で反映する方法、リアルタイム処理スレッドで避けるべき更新を扱う。

## 先に要点

- ADSRは通常、Attack、Decay、Sustain、Releaseの4制御で、Attack/Decay/Releaseは時間、Sustainはキー保持中のレベルとして扱う。[7][8]
- 実装上は `idle -> attack -> decay -> sustain -> release -> idle` の状態機械として考えると、ノートオン、ノートオフ、リトリガー、中断リリースを整理しやすい。[4][10]
- Decay/Releaseの指数カーブは「目標値へ指数的に近づく」一次系として表せる。Web Audio APIの `setTargetAtTime()` もADSRのdecay/release用途を明記し、式 \(v(t)=V_1+(V_0-V_1)e^{-(t-T_0)/\tau}\) を定義している。[1]
- 指数カーブは理論上、目標値に有限時間で完全到達しない。そのため実装では「しきい値で打ち切る」「目標を少し超えた値に置き、境界を越えたら次状態へ進む」などの終端条件が必要になる。[1][9]
- サンプル単位更新が必要な場合、ブロック先頭の値だけを見るとMIDI/オートメーションのタイミングが荒くなる。VST 3 SDKは `inputParameterChanges` のキューと `SampleAccurate::Parameter::advance(numSamples)` により、ブロック内のサンプル位置に沿って値を進める設計を示している。[5][6]
- JUCEの `juce::ADSR` は `getNextSample()` で各サンプルの包絡線値を返すが、公式ドキュメントは再生中のパラメータ変更を避け、変更後に必要なら `reset()` するよう注意している。[4]

## 背景

シンセサイザーでは、オシレータそのものが持続的な周期波形を出していても、実際の楽音は時間とともに立ち上がり、減衰し、鍵盤を離すと消える。AppleのLogic Proユーザガイドは、エンベロープを「レベルを時間の関数として表示した図」と説明し、その形を設定するものをエンベロープジェネレータとしている。[8]

KORG microKORG2の公式マニュアルでは、AMP EGは音量に時間変化を与えるもの、FILTER EGは音色に時間変化を与えるものとして説明され、同じADSRパラメータが音量、フィルタ、ピッチなどの変調源として使われうることが示されている。[7] したがってADSR実装は単なる音量フェードではなく、任意のモジュレーション値を生成する制御信号処理として設計するのがよい。

## 基本概念

ADSRの最小状態は次の5つでよい。

| 状態 | 入力イベント | 出力の目標 | 次状態 |
|---|---|---|---|
| Idle | note on | 0からピークへ | Attack |
| Attack | 包絡線がピーク到達 | 最大値、典型的には1.0 | Decay |
| Decay | Sustainレベル到達 | Sustainレベル | Sustain |
| Sustain | note off | キー保持中の一定値 | Release |
| Release | ほぼ0到達 | 0 | Idle |

Attack、Decay、Releaseは時間パラメータで、Sustainは時間ではなく保持レベルである。[7][8] ただし一部製品UIでは値範囲や内部マッピングが0-127、0-1023などのノブ値になっており、実装側ではこのノブ値を秒数、サンプル数、または係数へ変換する必要がある。[7]

サンプル単位の線形ADSRなら、例えばAttackは次のように書ける。

```text
attackSamples = max(1, round(attackSeconds * sampleRate))
attackIncrement = 1.0 / attackSamples
y = min(1.0, y + attackIncrement)
```

指数型では、目標値 `target` に向かう一次再帰として実装する。

$$
y[n] = target + (y[n-1] - target)a
$$

ここで \(a\) は0から1の係数で、時間定数 \(\tau\) 秒を使うなら、おおむね次の形になる。

$$
a = e^{-1 / (\tau f_s)}
$$

Web Audio APIの `setTargetAtTime()` はこの連続時間版を仕様として定義しており、時間定数はステップ応答が約63.2%進む時間である。[1] ただし `exponentialRampToValueAtTime()` は0へ指数ランプできないため、0近傍に落とす包絡線では `setTargetAtTime()` 型の接近か、しきい値打ち切りが実装上扱いやすい。[1][3]

## 主要論点

### 指数カーブと終端条件

指数カーブは自然な減衰を作りやすい一方、数学的には目標値へ漸近するだけで有限時間に完全到達しない。[1][9] そのため、Attackでは目標を1.0より少し上に置き、1.0を越えた瞬間に1.0へクリップしてDecayへ進む設計が使える。[9] Decay/Releaseでは、十分小さい値を0と見なす、またはSustain/0を越えたらクランプする。

EarLevelの実装解説では、カーブを「target ratio」というオーバーシュート量で制御し、係数を次のように求めている。[9]

$$
rate = \exp\left(-\frac{\log((1 + targetRatio) / targetRatio)}{time}\right)
$$

ここで `time` はサンプル数であり、小さい `targetRatio` は指数的な形、大きい値はほぼ線形に近い形を作る。[9][10] 実装ではノブ変更時やプリセット読み込み時に係数を再計算し、オーディオサンプルごとの処理では乗算と加算だけにする方がリアルタイム処理に向く。[10]

### constant time と constant rate

DecayとReleaseは「指定時間で現在値から目標値へ行く」のか、「1.0から0.0へ落ちる速度を指定し、途中開始なら短く終わる」のかで挙動が変わる。EarLevelの実装はconstant rateを選び、Release設定を1.0から0.0への時間として解釈するため、Sustainが0.5なら実際のRelease完了はより短くなる。[9] 一方、DAWやユーザー向けUIでは「Release time」と表示されるため、ユーザーが常に実時間だと期待する可能性がある。仕様書、UI表示、テストケースでどちらを採用したかを明示する必要がある。

### リトリガー

リトリガーは標準化された単一挙動ではなく、実装判断が入る。EarLevelも、アイドルでない状態からの再トリガー方法は解釈の余地があると述べている。[9] 実装候補は主に次の3つ。

- ハードリセット: note onで包絡線を0に戻してAttackを始める。打鍵ごとの明瞭さは出るが、現在値から0への段差でクリックが出やすい。
- 現在値からAttack: 現在の包絡線値を維持してピークへ向かう。クリックを避けやすく、レガートや高速連打で自然になりやすい。
- ボイス再割り当て依存: ポリフォニックシンセでは新規ボイスなら0から、同一ボイス再利用なら現在値から、などボイス管理と結びつける。

Appleの日本語資料は、AttackまたはDecay中にキーを離すとSustainをスキップする通常挙動に触れている。[8] これは「どの段階でnote offが来てもReleaseへ移る」実装を支持する資料として読める。ただしnote onの再入力時の詳細までは規定しないため、リトリガー方針はプロダクト仕様として固定する。

### サンプル単位のパラメータ更新

オーディオコールバックは通常、64、128、512サンプルなどのブロック単位で呼ばれる。ブロック先頭だけでノートオンやオートメーションを処理すると、実際のイベントがブロック内のどこで起きたかが失われ、短いAttackや高速モジュレーションでタイミング誤差が目立つ。

Web Audio APIでは、`AudioParam` のa-rateは各サンプルフレームで値を取る一方、k-rateは128サンプルの処理ブロックで同じ初期値を使うと説明されている。[2] エンベロープを音量に直接掛ける場合やクリックを避けたい場合は、少なくとも包絡線出力自体はサンプルごとに進めるのが安全である。

VST 3 SDKのチュートリアルは、単に最後のパラメータ点だけを見る実装から、`ProcessDataSlicer` と `SampleAccurate::Parameter` を使ってブロック内を細かく進める実装へ移行する例を示している。[5] 同チュートリアルは8サンプル間隔の「ほぼサンプル正確」な例を示し、SDK内のAGain Sample Accurate例では100%サンプル正確にできると案内している。[5] さらに `SampleAccurate::Parameter` のドキュメントは、`inputParameterChanges` に変更があるとき `beginChanges()` し、処理中に必要なサンプル数だけ `advance(numSamples)` し、最後に `endChanges()` する流れを説明している。[6]

JUCEの `juce::ADSR` は `setSampleRate()`、`setParameters()`、`noteOn()`、`noteOff()`、`getNextSample()` を持つ単純なADSRクラスで、`getNextSample()` により各サンプルで包絡線値を得られる。[4] ただし公式ドキュメントは再生中のパラメータ変更を避けるよう明記しているため、リアルタイムにAttack/Decay/Sustain/Releaseを動かしたい場合は、別途スムージング、係数の安全な交換、状態遷移の再定義が必要になる。[4]

### 実装チェックリスト

- 時間パラメータは秒で受け取り、サンプルレート変更時にサンプル数または係数へ変換する。
- 0秒Attack/Releaseはクリックを許容する特殊値か、最小1サンプルの高速遷移かを決める。
- Sustain変更中のDecayは、目標値を即時変更するのか、次noteから反映するのかを決める。
- リトリガーはハードリセット、現在値Attack、レガート抑制のどれかを仕様化する。
- MIDI note on/offやホストオートメーションは、ブロック内のサンプルオフセット順に処理する。
- 係数計算、メモリ確保、ロック取得をサンプルループ内に置かない。
- テストではAttack完了、Decay到達、note off中断、Release完了、リトリガー、サンプルレート変更、0秒値、極端に長い値を確認する。

## 信頼できるソースの読み方

この分野では、音楽理論の説明資料だけでは実装細部が足りない。信頼度は、APIやSDKの仕様を確認する場合はWeb Audio API仕様、VST 3 SDK、JUCE公式ドキュメントを最上位に置く。一般的なADSRの用語確認にはAppleやKORGの公式マニュアルが有用である。指数係数、target ratio、constant rate/timeのような実装判断は標準仕様ではなく設計上の選択なので、EarLevel Engineeringのような実装者による具体コード付き解説を「実装例」として読む。

注意点として、製品マニュアルはユーザー操作の意味を説明する資料であり、内部アルゴリズムを保証しない。例えばKORGやAppleの資料から「Attackは最大値へ上がる時間」「Releaseはキーオフ後0へ下がる時間」とは言えるが、内部カーブが線形か指数か、リトリガーがどう処理されるかまでは一般に断定できない。[7][8]

## 日本語ソースで確認した点

日本語では、AppleサポートのLogic ProユーザガイドでADSRの基本定義を確認した。Attackは0から最大振幅までの時間、Decayは最大振幅からSustainレベルまでの時間、Sustainはキー保持中の一定振幅、Releaseはキーを離した後0まで減衰する時間として説明されている。[8]

また、MDNの日本語版 `AudioParam.setTargetAtTime()` では、このメソッドがADSRのディケイやリリース部分に使用されること、指数変化の開始時刻と時間定数を指定することを確認した。[3] ただし日本語ソースだけではVST 3 SDKのサンプル正確なパラメータ処理やJUCEのADSRクラス注意事項までは補えないため、実装細部は英語の公式資料で補った。

## 限界と未解決問題

- アナログシンセの実機ADSRは機種ごとにカーブ、終端条件、リトリガーが異なるため、ここで整理した実装は「一般的なデジタル実装の設計空間」であって、特定機種の完全再現ではない。
- VST 3の資料はゲインパラメータ更新例であり、ADSRそのもののSDKサンプルではない。包絡線実装に応用するには、noteイベントとパラメータ変更キューを同じサンプル時刻順に統合する設計が必要になる。[5][6]
- `AudioParam` のa-rate/k-rateはWeb Audio実装の概念であり、ネイティブプラグインやゲームエンジンでは処理ブロック長、イベントキュー、制御レートが別途決まる。[2]
- 指数包絡線の「自然さ」は音量、フィルタ周波数、ピッチで異なる。音量はdB感覚、周波数は比率感覚、ピッチは半音単位を考慮して、包絡線値の後段マッピングを別に設計する必要がある。

## 次に学ぶべき概念

- 一次IIRフィルタと時定数
- dBスケールと振幅比
- a-rate/k-rate制御信号
- MIDI note on/offとサンプルオフセット
- VST 3 `IParameterChanges` と `IParamValueQueue`
- ボイスアロケーションとレガート
- パラメータスムージング
- denormal対策
- エンベロープをフィルタカットオフやピッチへマッピングする方法

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「音響合成」系の項目に、本ノート「包絡線とADSRの実装」を追加する候補。
- MOC側に「シンセサイザー実装」または「制御信号・モジュレーション」の小見出しを作る候補。

## 参考文献

[1] W3C. “Web Audio API 1.1: AudioParam setTargetAtTime / exponentialRampToValueAtTime.” https://www.w3.org/TR/webaudio/

[2] MDN Web Docs. “AudioParam.” https://developer.mozilla.org/en-US/docs/Web/API/AudioParam

[3] MDN Web Docs 日本語版. “AudioParam: setTargetAtTime() メソッド.” https://developer.mozilla.org/ja/docs/Web/API/AudioParam/setTargetAtTime

[4] JUCE. “juce::ADSR Class Reference.” https://docs.juce.com/master/classjuce_1_1ADSR.html

[5] Steinberg. “Advanced VST 3 techniques: Sample-accurate parameter handling.” https://steinbergmedia.github.io/vst3_dev_portal/pages/Tutorials/Advanced%2BVST%2B3%2Btechniques.html

[6] Steinberg. “VST 3 SDK: Steinberg::Vst::SampleAccurate::Parameter Struct Reference.” https://steinbergmedia.github.io/vst3_doc/vstsdk/structSteinberg_1_1Vst_1_1SampleAccurate_1_1Parameter.html

[7] KORG. “microKORG2 Owner's Manual: AMP EG, FILTER EG.” https://www.korg.com/download/global/html_manual/microkorg2/us/Topics/5-1_Edit_synth-7.htm

[8] Apple サポート. “iPad用Logic Proユーザガイド: アタック、ディケイ、サスティン、およびリリース.” https://support.apple.com/ja-jp/guide/logicpro-ipad/lpip572a90f4/ipados

[9] Nigel Redmon. “Envelope generators--ADSR Part 2.” EarLevel Engineering, 2013. https://www.earlevel.com/main/2013/06/02/envelope-generators-adsr-part-2/

[10] Nigel Redmon. “Envelope generators--ADSR code.” EarLevel Engineering, 2013. https://www.earlevel.com/main/2013/06/03/envelope-generators-adsr-code/

## 更新ログ

- 2026-04-29: 初版作成。ADSR状態遷移、指数カーブ、リトリガー、サンプル単位更新、関連ノート候補を整理。
