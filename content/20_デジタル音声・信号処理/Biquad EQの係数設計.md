---
title: "Biquad EQの係数設計"
description: "peaking、shelf、lowpass、highpass の biquad EQ 係数を RBJ Audio EQ Cookbook を軸に整理し、サンプルレート変更時の再計算と実装上の注意をまとめる。"
aliases:
  - "Biquad EQの係数設計"
  - "RBJ Audio EQ Cookbook"
  - "双二次EQ係数"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - 信号処理
  - DSP
  - EQ
research_question: "peaking、shelf、lowpass、highpass の係数、RBJ Audio EQ Cookbook、サンプルレート変更時の注意をどう整理すればよいか。"
source_policy: "W3C版 Audio EQ Cookbook と Web Audio API 仕様を主軸にし、SciPy公式ドキュメント、MathWorks公式ドキュメント、日本語の実装解説と双一次変換解説を補助資料として確認した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# Biquad EQの係数設計

## このノートの問い

Biquad EQ を自作プラグイン、シンセ、分析ツールに実装するとき、lowpass、highpass、peaking、low shelf、high shelf の係数をどの式で設計すればよいか。特に Robert Bristow-Johnson の Audio EQ Cookbook、通称 RBJ Cookbook の式を基準にし、サンプルレート変更時に何を再計算すべきかを整理する。

## 先に要点

- RBJ Cookbook の biquad は、2次 IIR の伝達関数
  $H(z)=\frac{b_0+b_1z^{-1}+b_2z^{-2}}{a_0+a_1z^{-1}+a_2z^{-2}}$
  として書かれ、実装では通常 $a_0$ で全係数を割って $a_0=1$ に正規化する[1]。
- lowpass/highpass は $f_0$、$F_s$、$Q$ から、peaking はさらに gain、shelf は gain と shelf slope またはそれに相当する $Q$ から係数を作る[1]。
- RBJ Cookbook は双一次変換、BLT、によってアナログ・プロトタイプをデジタル IIR に写す式であり、周波数ワーピング補正を式の中に含めている[1]。
- サンプルレート $F_s$ が変わると $\omega_0=2\pi f_0/F_s$ が変わるため、同じ Hz のカットオフ/中心周波数を保ちたいなら係数を必ず再計算する[1][5]。
- 係数だけを古いサンプルレートのまま流用すると、Hz で見た cutoff/center/shelf midpoint がずれる。たとえば 48 kHz 用に作った 1 kHz の EQ 係数を 96 kHz でそのまま使うと、正規化周波数が半分になり、狙いの周波数が概ね 2 kHz 側にずれる、という見方になる。
- 実装では係数の符号規約を確認する。差分方程式を
  $y[n]=b_0x[n]+b_1x[n-1]+b_2x[n-2]-a_1y[n-1]-a_2y[n-2]$
  と書く実装では、保存する $a_1,a_2$ の符号と処理ループ内の減算が対応している必要がある[1]。

## 背景

Biquad は second-order section、SOS、とも呼ばれる2次 IIR セクションで、低次ながら lowpass、highpass、peaking EQ、shelf EQ など音楽制作でよく使うフィルタを表せる。Web Audio API の `BiquadFilterNode` も lowpass、highpass、lowshelf、highshelf、peaking などを標準フィルタ型として持ち、frequency、Q、gain の意味はフィルタ型ごとに変わる[2]。

RBJ Cookbook は、音響用 EQ の biquad 係数を実装者が直接使える形にまとめた資料である。現在は W3C Audio Working Group Note として公開され、Robert Bristow-Johnson の `Audio-EQ-Cookbook.txt` を許可を得て適用したものと説明されている[1]。規格の勧告そのものではないが、音響DSP実装の実用的な一次資料として扱える。

## 基本概念

### 係数と差分方程式

RBJ Cookbook の標準形は次の伝達関数である[1]。

$$
H(z)=\frac{b_0+b_1z^{-1}+b_2z^{-2}}{a_0+a_1z^{-1}+a_2z^{-2}}
$$

実装では、次の正規化済み係数を作っておくのが扱いやすい。

$$
\tilde{b}_i=\frac{b_i}{a_0},\quad
\tilde{a}_1=\frac{a_1}{a_0},\quad
\tilde{a}_2=\frac{a_2}{a_0}
$$

このとき Direct Form I なら次のように処理できる[1]。

$$
y[n]=\tilde{b}_0x[n]+\tilde{b}_1x[n-1]+\tilde{b}_2x[n-2]
-\tilde{a}_1y[n-1]-\tilde{a}_2y[n-2]
$$

実装メモ: ライブラリによっては分母係数を `[1, a1, a2]` として渡し、内部で減算する。別の実装ではフィードバック係数をすでに符号反転した値として保存することがある。式とコードの符号規約を混ぜない。

### 共通パラメータ

RBJ Cookbook では、まず次を計算する[1]。

$$
\omega_0=2\pi\frac{f_0}{F_s},\quad
c=\cos\omega_0,\quad
s=\sin\omega_0
$$

peaking と shelf では dB gain から

$$
A=10^{\mathrm{dBgain}/40}
$$

を使う。これは振幅ゲイン $10^{\mathrm{dBgain}/20}$ の平方根で、RBJ の peaking/shelving 式で numerator と denominator を対称に扱うための量である[1]。

$Q$ 指定の基本形では

$$
\alpha=\frac{\sin\omega_0}{2Q}
$$

を使う。bandwidth、BW、または shelf slope、S、で設計する場合の $\alpha$ も RBJ Cookbook に定義があるが、このノートでは実装でよく使う $Q$ 形式を中心に置く[1]。

## 主要論点

### Lowpass

lowpass は cutoff frequency 以下を通し、上側を減衰させる2次共振ローパスとして扱う。係数は次の通り[1]。

$$
\begin{aligned}
b_0&=\frac{1-c}{2},&
b_1&=1-c,&
b_2&=\frac{1-c}{2},\\
a_0&=1+\alpha,&
a_1&=-2c,&
a_2&=1-\alpha
\end{aligned}
$$

$Q=1/\sqrt{2}$ は Butterworth 的な平坦応答の目安としてよく使われる。日本語の実装解説でも、カットオフ付近を強調したくない場合の値として $1/\sqrt{2}$ が紹介されている[6]。

### Highpass

highpass は cutoff frequency 以上を通し、下側を減衰させる。係数は次の通り[1]。

$$
\begin{aligned}
b_0&=\frac{1+c}{2},&
b_1&=-(1+c),&
b_2&=\frac{1+c}{2},\\
a_0&=1+\alpha,&
a_1&=-2c,&
a_2&=1-\alpha
\end{aligned}
$$

lowpass/highpass の $Q$ は cutoff 付近のピーク、いわゆる resonance、に対応する。$Q$ を大きくすると傾きそのものが単純に急になるというより、コーナー付近の盛り上がりと減衰形状が変わる。

### Peaking EQ

peaking EQ は、中心周波数 $f_0$ の周辺だけを boost/cut し、遠い低域・高域はおおむね unity gain に戻る。係数は次の通り[1]。

$$
\begin{aligned}
b_0&=1+\alpha A,&
b_1&=-2c,&
b_2&=1-\alpha A,\\
a_0&=1+\alpha/A,&
a_1&=-2c,&
a_2&=1-\alpha/A
\end{aligned}
$$

RBJ Cookbook では、peaking EQ の $Q$ 定義を調整することで、同じ $f_0/F_s$ と $Q$ の boost と cut を連続してかけたときに完全な unity gain に戻るようにしている[1]。これはパラメトリックEQのUI設計では重要で、+6 dB のピークと -6 dB のピークを同じ設定で相殺できる、という操作感につながる。

### Low shelf

low shelf は低域側を指定 gain へ持ち上げる、または下げる EQ である。RBJ Cookbook の shelf には shelf slope $S$ があり、$S=1$ は単調性を保てる範囲で最も急な傾きとして説明されている[1]。$S$ 指定なら

$$
\alpha = \frac{\sin\omega_0}{2}
\sqrt{\left(A+\frac{1}{A}\right)\left(\frac{1}{S}-1\right)+2}
$$

を使う。係数は次の通り[1]。

$$
\begin{aligned}
b_0&=A((A+1)-(A-1)c+2\sqrt{A}\alpha),\\
b_1&=2A((A-1)-(A+1)c),\\
b_2&=A((A+1)-(A-1)c-2\sqrt{A}\alpha),\\
a_0&=(A+1)+(A-1)c+2\sqrt{A}\alpha,\\
a_1&=-2((A-1)+(A+1)c),\\
a_2&=(A+1)+(A-1)c-2\sqrt{A}\alpha
\end{aligned}
$$

日本語の実装解説では $Q$ 形式の shelf 係数として `beta = sqrt(A) / q` を用いた形が紹介されている[6]。これは RBJ 式の $2\sqrt{A}\alpha$ に対応する部分を、$\alpha=\sin\omega_0/(2Q)$ として書き換えた実装形として読める。

### High shelf

high shelf は高域側を指定 gain へ持ち上げる、または下げる EQ である。係数は次の通り[1]。

$$
\begin{aligned}
b_0&=A((A+1)+(A-1)c+2\sqrt{A}\alpha),\\
b_1&=-2A((A-1)+(A+1)c),\\
b_2&=A((A+1)+(A-1)c-2\sqrt{A}\alpha),\\
a_0&=(A+1)-(A-1)c+2\sqrt{A}\alpha,\\
a_1&=2((A-1)-(A+1)c),\\
a_2&=(A+1)-(A-1)c-2\sqrt{A}\alpha
\end{aligned}
$$

Web Audio API でも lowshelf/highshelf は gain を dB で指定し、frequency の意味は shelf が変化を始める側の境界として説明される[2]。ただし UI 上の「frequency」が厳密にどの応答点を指すかは実装式に依存するため、自作EQでは「shelf midpoint」「corner」「turnover」などの用語をUI仕様で固定しておくとよい。

### サンプルレート変更時の注意

RBJ 式の中心は $\omega_0=2\pi f_0/F_s$ である。したがって、ユーザーが 1000 Hz と指定していても、実際に係数が見ているのは Hz そのものではなく正規化角周波数 $\omega_0$ である[1]。

サンプルレートが変わったときの実装ルールは次の通り。

- DAW/AudioContext/オーディオデバイスの $F_s$ が変わったら、全 biquad の係数を再計算する。
- cutoff/center/shelf frequency は Hz のパラメータとして保持し、係数はキャッシュ値として扱う。
- 係数キャッシュのキーには少なくとも filter type、$F_s$、$f_0$、$Q$ または $S$、gain を含める。
- $f_0$ は Nyquist 周波数 $F_s/2$ 未満に制限する。MDN の Web Audio 解説でも BiquadFilterNode の frequency は概ね Nyquist までの値として扱われる[3]。
- 44.1 kHz、48 kHz、96 kHz の切替時には、同一プリセットを読み込んだあと周波数応答をテストする。

SciPy の IIR 設計APIでも、デジタルフィルタの critical frequency は `fs` と同じ単位で解釈され、`fs` を指定しない場合は Nyquist が 1 になる正規化単位として扱われる[4]。これは RBJ 式の係数を自前で作る場合にも同じ発想で、Hz 表示のUI値と正規化周波数の関係を取り違えないことが重要である。

### 双一次変換とワーピング

RBJ Cookbook はアナログ・プロトタイプを双一次変換でデジタル化した式で、BLT の周波数ワーピング補正を含むと説明している[1]。双一次変換は安定なアナログフィルタを安定なデジタルフィルタへ写しやすい一方で、アナログ周波数軸とデジタル周波数軸の対応が線形ではない。Analog Devices の日本語記事も、双一次変換を s 領域と z 領域をつなぐ手法として説明し、アナログ・フィルタの伝達関数をデジタルフィルタへ変換する文脈で扱っている[7]。

実務上は、RBJ 式を使うなら追加で手作業の prewarp を重ねない。Cookbook の式は $\omega_0$、$\sin\omega_0$、$\cos\omega_0$、$\alpha$ の形へ整理済みなので、同じ補正を二重に入れると狙いの周波数からずれる。

### 数値実装

高次 IIR を numerator/denominator の1本で実装すると数値的に不安定になりやすい。SciPy 公式ドキュメントは IIR 設計の出力形式として second-order sections、`sos`、を推奨しており、これは biquad セクションを直列に積む考え方と整合する[4]。単一の EQ バンドは biquad 1段でよいが、複数バンドEQ、急峻なフィルタ、固定小数点処理ではセクションごとのスケーリング、状態変数の精度、denormal 対策を確認する。

## 信頼できるソースの読み方

このテーマでは、最も強いソースは RBJ/W3C の Audio EQ Cookbook である。係数式、$A$、$\omega_0$、$\alpha$、BLT の説明を直接確認できる[1]。Web Audio API 仕様と MDN は、実際のブラウザAPIで frequency/Q/gain/type がどう露出しているかを見る補助線になる[2][3]。SciPy と MathWorks は、IIR/SOS をどういうAPIで扱うか、特に `fs` と正規化周波数の扱いを確認する資料として使える[4][5]。

一方、ブログや個人解説は係数式の一次資料ではなく、実装者向けの翻訳・確認用として読む。日本語で RBJ Cookbook の式とC/C++風コードをまとめた記事は、lowpass/highpass/shelf/peaking のパラメータ名を日本語で確認するには有用だが、最終的な式の根拠は W3C/RBJ に戻す[6]。

## 日本語ソースで確認した点

日本語資料では、うつぼっくすの「簡単なデジタルフィルタの実装」で RBJ Audio EQ Cookbook が紹介され、ローパス、ハイパス、ローシェルフ、ハイシェルフ、ピーキングなどの係数が C/C++ のコードイメージで整理されていることを確認した[6]。特にサンプリング周波数、カットオフ周波数、Q、帯域幅、増幅量というパラメータ名の対応を確認する資料として有用である。

Analog Devices 日本語記事では、双一次変換がアナログフィルタの伝達関数をデジタルフィルタへ写す手法として説明されていることを確認した[7]。RBJ の各係数式そのものを証明する資料ではないが、Cookbook の背景にある BLT を日本語で理解する補助資料として使える。

MathWorks 日本語ドキュメントでは、Biquad Filter ブロックが双二次 IIR、SOS、フィルターを実装し、係数を固定値または入力端子から与えられることを確認した[5]。これは「biquad は1つのEQバンドだけでなく、SOSの構成単位でもある」という実装上の位置づけを補強する。

## 限界と未解決問題

- RBJ Cookbook は実装しやすい式を与えるが、全てのEQ製品が同じ定義の $Q$、bandwidth、shelf slope、frequency を使うわけではない。UI互換を狙う場合は対象製品の仕様確認が必要である。
- shelf の $S$ と $Q$ の扱いは混乱しやすい。RBJ の $S$ 形式、Web Audio のパラメータ、既存プラグインの「slope」ノブが同じ意味とは限らない。
- 係数補間、パラメータのリアルタイム変更、zipper noise 対策はこのノートでは深く扱っていない。音楽用途では係数の急変がクリックや不安定挙動を起こすため、別ノートで扱う価値がある。
- Direct Form I、Direct Form II、Transposed Direct Form II、state variable filter のどれがよいかは、CPU、精度、係数更新頻度、固定小数点か浮動小数点かで変わる。
- Nyquist 近傍や極端な $Q$、大きな boost/cut では数値誤差とクリッピング余裕を検証する必要がある。

## 次に学ぶべき概念

- 双一次変換
- 周波数ワーピングとプリワーピング
- IIR フィルタの極と零点
- Direct Form I / II / Transposed Direct Form II
- Second-order sections、SOS
- パラメトリックEQの $Q$ と bandwidth
- shelf slope と monotonic shelf
- 係数補間と zipper noise
- フィルタ安定性と極の半径
- denormal/subnormal 対策

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の項目に、本ノート `Biquad EQの係数設計` を追加候補とする。
- 既存ノート `サンプリング定理とエイリアシング`、`時間領域と周波数領域の考え方` から、本ノートへの逆リンク候補を検討する。
- 将来 `双一次変換` や `IIRフィルタの極と零点` を作る場合、本ノートを実装編として接続する。

## 参考文献

[1] W3C Audio Working Group. "Audio EQ Cookbook." W3C Working Group Note, 08 June 2021. https://www.w3.org/TR/audio-eq-cookbook/

[2] W3C. "Web Audio API: BiquadFilterNode." https://www.w3.org/TR/webaudio/#BiquadFilterNode

[3] MDN Web Docs. "BiquadFilterNode." https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode

[4] SciPy Developers. "`scipy.signal.iirfilter`." SciPy API Reference. https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.iirfilter.html

[5] MathWorks. "Biquad Filter - 双二次 IIR (SOS) フィルターのモデル化." https://jp.mathworks.com/help/dsp/ref/biquadfilter.html

[6] うつぼっくす. "簡単なデジタルフィルタの実装." https://www.utsbox.com/?page_id=523

[7] Analog Devices. "TNJ-096: アナログ・フィルタの伝達関数をデジタル・フィルタに変換する「双一次変換」とは." https://www.analog.com/jp/resources/technical-articles/weblab-tnj096-analog-filter-to-digital-filter-transformation-using-bilinear-transformation.html

## 更新ログ

- 2026-04-29: 初版作成。RBJ/W3C の係数式、サンプルレート変更時の再計算、日本語ソース確認、関連ノート/MOC候補を整理。
