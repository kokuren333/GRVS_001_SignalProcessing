---
title: "フィルタの基本：LPF/HPF/BPF/Notch"
description: "カットオフ、レゾナンス、Q、スロープ、位相応答を、シンセの音作りとDSP設計の両面から整理する。"
aliases:
  - "フィルタの基本：LPF/HPF/BPF/Notch"
  - "LPF/HPF/BPF/Notch"
  - "フィルタの基本"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - 信号処理
  - シンセサイザー
research_question: "カットオフ、レゾナンス、Q、スロープ、位相応答を、シンセの音作りとDSP設計の両面でどう整理できるか。"
source_policy: "DSP教科書・CCRMA公開教材・W3C/Web Audio仕様・SciPy公式実装資料を軸にし、日本語確認はYamaha/Apple/Analog Devicesなどの公式資料を優先した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# フィルタの基本：LPF/HPF/BPF/Notch

## このノートの問い

LPF、HPF、BPF、Notchは、音のスペクトルを「どの帯域を通し、どの帯域を削るか」で整理する基本フィルタである。このノートでは、シンセの音作りで使うカットオフ、レゾナンス、スロープ、Qという操作語と、DSP設計で使う周波数応答、伝達関数、位相応答、群遅延という設計語を対応させる。

## 先に要点

- LPFは低域を通して高域を減衰、HPFは高域を通して低域を減衰、BPFは中心周波数付近だけを通し、Notchは中心周波数付近だけを落とすフィルタである[1][2]。
- シンセでいうカットオフは、LPF/HPFでは境界周波数、BPF/Notchでは中心周波数に近い意味で使われることが多い[6][7]。
- レゾナンスはカットオフ付近を強調する音作り上のパラメータで、強くするとピーク、ワウ感、機種によっては自己発振につながる[6][7]。
- Qは品質係数で、BPF/Notchでは概ね「中心周波数 ÷ 帯域幅」と読める。Qが高いほど帯域は狭く鋭くなる[4][5]。
- スロープは遮断帯域へ向かう減衰の急さで、1次あたりおおむね6 dB/oct、2次で12 dB/oct、4次で24 dB/octと表現される。シンセの「12 dB」「24 dB」フィルタはこの感覚に近い[2][8]。
- 一般的なIIRフィルタは振幅だけでなく位相も変える。位相応答や群遅延は、音色の丸まり、トランジェント、レイヤー時の干渉、並列処理のキャンセルに関係する[1][3]。

## 背景

減算合成では、倍音を多く含むオシレーター音をフィルタで削り、明るさや癖を作る。LPFのカットオフを下げると高域倍音が減って丸い音になり、レゾナンスを上げるとカットオフ周辺が強調され、シンセらしい鼻にかかったピークやワウ感が出る[6][7]。

DSP設計では、同じ現象を周波数応答 $H(e^{j\omega})$ として見る。振幅応答は各周波数をどれだけ増減するか、位相応答は各周波数をどれだけ遅らせるかを表す。フィルタは「EQカーブ」だけでなく、時間領域での応答も同時に持つシステムである[1][3]。

## 基本概念

### LPF、HPF、BPF、Notch

LPF（ローパスフィルタ）は、カットオフより低い成分を通し、高い成分を減衰させる。シンセでは明るい波形を暗くする基本操作であり、アンチエイリアシングやスムージングにも使われる[1][8]。

HPF（ハイパスフィルタ）は、カットオフより高い成分を通し、低い成分を減衰させる。ミックスでは不要な低域整理、シンセでは細い音、電話的な音、低域を抜いたレイヤー作りに使える[2][6]。

BPF（バンドパスフィルタ）は、中心周波数付近の帯域を通し、その上下を減衰させる。狭いBPFを動かすと、母音的なピークやワウに近い音色変化を作れる[2][5]。

Notch（ノッチフィルタ）は、BPFの逆で、中心周波数付近だけを落とす。電源ハムなど特定周波数の除去、フェイザー的な色づき、狭帯域の共鳴抑制に使われる。SciPyの `iirnotch` は、Notchを狭い帯域を除去する2次IIRフィルタとして実装し、Qを中心周波数と-3 dB帯域幅の比として説明している[5]。

### カットオフ周波数

カットオフ周波数は、通す帯域と減衰させる帯域の境界を表す代表値である。ただし「どこをカットオフと呼ぶか」は設計によって異なる。Butterworth型では通過域が平坦で、カットオフを-3 dB点として扱う説明が多いが、Chebyshevや楕円型ではリップルや阻止域仕様も絡む[8]。

シンセのUIでは、数学的な-3 dB点よりも「音色の中心的な明るさを動かすノブ」として扱われることが多い。Apple Logicの日本語資料も、LPではカットオフを上げるほど高域が通り、HPではカットオフより低い成分が遮断され、BP/Notchでは中心周波数を決める、と説明している[6]。

### レゾナンスとQ

レゾナンスは、カットオフや中心周波数付近を強調する音作り上の概念である。LPFでレゾナンスを上げると、カットオフ付近に山ができ、さらに強いアナログ/アナログモデリング系では自己発振に近づくことがある[7]。

QはDSPや回路設計で使う品質係数で、2次フィルタの鋭さや帯域幅に関係する。BPF/Notchでは、中心周波数を $f_0$、帯域幅を $BW$ とすれば、近似的に次のように読める[4][5]。

$$
Q = \frac{f_0}{BW}
$$

ただし、シンセの「Resonance」と実装APIの「Q」は常に同じではない。W3CのAudio EQ Cookbookでは、biquadの設計パラメータとして $Q$、帯域幅、shelf slopeを分けて扱う[4]。Web Audio APIでも、BPF/Notch/peakingではQが帯域幅に関係する一方、LPF/HPFではQが通常の品質係数ではなく共振量に近い値として扱われる実装上の注意がある[2][9]。

### スロープ

スロープは、カットオフを越えたあとにどれくらい急に減衰するかを表す。オーディオでは dB/oct、つまり1オクターブあたり何dB落ちるかで呼ぶことが多い。1次フィルタはおおむね6 dB/oct、2次は12 dB/oct、4次は24 dB/octである。

シンセでは、12 dB/octのLPFは比較的なだらかで、倍音を残しやすい。24 dB/octのLPFは高域を強く削り、カットオフとレゾナンスの動きがはっきり出やすい。YamahaのCS6R製品資料でも、24 dB/octのLPF/HPFやBPF、バンドエリミネートなどが音作り上のフィルタバリエーションとして扱われている[10]。

### 位相応答と群遅延

フィルタは振幅応答だけでなく位相応答を持つ。位相応答 $\angle H(e^{j\omega})$ は周波数ごとの位相のずれ、群遅延は位相応答の傾きとして周波数成分の遅れを表す量である[3]。

最低限の実務感覚としては、IIRのLPF/HPF/BPF/Notchはカットオフや中心周波数付近で位相が大きく変わりやすい。単独トラックでは音色変化として自然に聞こえることも多いが、ドライ信号と並列で混ぜたり、似たレイヤーを重ねたりすると、位相差によって加算・キャンセルが起こる。これは [[位相・極性・干渉の音楽制作への影響]] と直結する。

## 主要論点

### 1. 音作りでは「削る帯域」より「動かした時の軌跡」が重要になる

静止したLPFは高域を削るだけだが、LFOやエンベロープでカットオフを動かすと、音色の時間変化が生まれる。[[包絡線とADSRの実装]] と組み合わせれば、アタックだけ明るく後で丸くなる音、ベースの開閉感、プラックの短いピークを作れる。[[LFOと周期的モジュレーション]] と組み合わせれば、周期的なワウやスイープになる。

DSP設計側では、カットオフを時間変化させることは係数を時間変化させることである。急な係数変更はクリックやジッパーノイズを生みうるため、パラメータ平滑化、サンプル単位/ブロック単位更新、安定性の確認が必要になる。

### 2. レゾナンスは「Qを上げる」とだけ覚えると危ない

BPFやNotchでは、Qを上げるほど帯域が狭くなる、と覚えてよい場面が多い[4][5]。しかしシンセのレゾナンスは、フィードバック、非線形飽和、ゲイン補償、自己発振、キーボードトラッキングと結びつくことがある。したがって、音作りでは「Q値」よりも、ピークの高さ、発振するか、低域が痩せるか、ドライブ時にどう歪むかを見るほうが実用的である。

設計時には、ユーザーに見せる `Resonance` ノブと内部の $Q$、極半径、フィードバック係数を同一視しないほうがよい。音楽的な可動範囲、クリップ前のヘッドルーム、自己発振の有無、サンプルレート変更時の挙動を別々に決める必要がある。

### 3. スロープを急にすると、音は整理されるが副作用も増える

急峻なフィルタは不要帯域をよく削る。24 dB/octのLPFはサブトラクティブシンセらしい強い「閉じる」音を作りやすく、急なHPFはミックスの低域整理に効く。一方で、急峻なIIRフィルタは位相回転や群遅延の変化も強くなりやすい。

FIRで線形位相フィルタを作れば、通過帯域内の波形の相対的な時間関係を保ちやすいが、レイテンシ、長いインパルス応答、プリリンギングの問題が出る。リアルタイム楽器やシンセ内部のモジュレーション用途では、低レイテンシで安定なIIRが使いやすいことが多い。

### 4. Notchは「狭く削る道具」だが、音楽的には動かすと強い

Notchは特定周波数を狙って落とすため、ハム除去や共振抑制に向く。SciPyの `iirnotch` のような2次IIRは、中心周波数とQを指定して狭い除去帯域を作る典型例である[5]。

音作りでは、NotchをLFOで動かすとフェイザーやフォルマント的な動きに近づく。複数のNotchを並べたり、オールパスの位相変化を利用したりすると、単なる削りではなく、動く干渉パターンとして聞こえる。ここでは振幅応答だけでなく位相応答が音色の主役になる。

### 5. 同じ「LPF」でも設計法で音が違う

LPFという名前は通過/減衰の大枠を示すだけで、Butterworth、Chebyshev、楕円、Bessel、state-variable、ladder、biquad cascade、FIRなどで応答は異なる。Butterworthは通過域が平坦、Chebyshevは急峻だがリップルを持つ、Besselは位相/時間応答を重視する、という読み方が基本になる[8]。

シンセでは、モデル名や回路由来の「味」が重要になる。DSP設計では、振幅応答、位相応答、安定性、係数量子化、CPU負荷、サンプルレート依存、パラメータ変調時の挙動を仕様として明文化する必要がある。

## 信頼できるソースの読み方

このテーマでは、DSP理論、実装仕様、シンセ/DAWの操作説明を分けて読むのがよい。理論の中心にはOppenheim/SchaferのDSP教科書やJulius O. SmithのCCRMA公開教材を置く。ここでは伝達関数、周波数応答、位相応答、IIR/FIRの基本を確認する[1][3]。

オーディオ実装では、W3C Audio EQ Cookbookがbiquad係数の実用的な定義をまとめており、LPF/HPF/BPF/Notch/Allpass/peaking/shelvingの係数と $Q$、帯域幅、slopeの関係を見るのに強い[4]。SciPy公式ドキュメントは、`iirnotch` や `freqz` のような実装APIで、Q、周波数応答、位相プロットをどう扱うか確認する資料として有用である[5]。

音作りの用語確認は、メーカー公式資料を優先する。Apple Logicの日本語資料は、カットオフ、レゾナンス、LP/HP/BP/Notchの説明が制作ソフトの用語としてまとまっている[6][7]。Yamahaの日本語資料は、シンセのフィルタ操作が音色の明るさやレゾナンスにどう結びつくかを確認する入門資料として使える[10]。Analog Devicesの日本語用語集は、LPF/Notchを電子回路・信号処理側から確認する補助資料として扱える[8]。

## 日本語ソースで確認した点

Apple Logic Proの日本語資料では、LPF/HPF/BPF/Notchの基本的な通過帯域と、カットオフ/レゾナンスがシンセの主要操作子として説明されていた[6][7]。この資料は制作ソフトの公式ヘルプであり、音作り側の用語確認に向く。

Yamahaの日本語資料では、CUTOFFを下げると高域成分が削られて音が丸くなり、RESONANCEはカットオフ周波数付近を強調する操作として説明されていた[10]。また、24 dB/octのLPF/HPFやBPF、バンドエリミネートがシンセのフィルタバリエーションとして扱われていることも確認した[10]。

Analog Devicesの日本語用語集では、LPF、BPF、バンドストップ、Notch、Butterworth/Chebyshev/Besselなどの説明があり、シンセ用途だけでなく回路・信号処理側の標準的な読み方を確認できた[8]。日本語だけで位相応答や群遅延までシンセ音作りと結びつける強い資料は少なかったため、その部分はDSP教科書とCCRMA資料で補った[1][3]。

## 限界と未解決問題

本ノートはLPF/HPF/BPF/Notchの入口であり、各設計法の係数導出や安定性証明は扱っていない。Butterworth、Chebyshev、楕円、Bessel、linkwitz-riley、state-variable filter、ladder filter、zero-delay feedback filterは、それぞれ別ノートで深掘りする価値がある。

また、アナログモデリングシンセのフィルタは、線形フィルタだけでなく、飽和、フィードバック、自己発振、部品ばらつき、内部オーバーサンプリングを含むことがある。単純なbiquadの周波数応答だけで、実機や高品質なモデリングの音色差を説明しきることはできない。

「位相が良い/悪い」という制作現場の言い方も注意が必要である。単独で聞けば自然な最小位相EQでも、並列処理ではキャンセルを生むことがある。逆に、位相変化を積極的に使うフェイザーやオールパス系エフェクトもある。用途によって評価軸が変わる。

## 次に学ぶべき概念

- 周波数応答
- 伝達関数
- 極と零点
- IIRフィルタ
- FIRフィルタ
- biquadフィルタ
- Butterworth、Chebyshev、Bessel、楕円フィルタ
- state-variable filter
- ladder filterと自己発振
- 群遅延
- オールパスフィルタ
- ゼロディレイフィードバック

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「シンセサイザー」項目に、本ノート「フィルタの基本：LPF/HPF/BPF/Notch」を追加する候補。
- 将来「音響信号処理」MOCを作る場合、`時間領域と周波数領域の考え方`、`サンプリング定理とエイリアシング`、`位相・極性・干渉の音楽制作への影響` と並ぶ基礎ノートにする候補。
- 将来「シンセサイザー」MOCを作る場合、`サブトラクティブシンセシスの全体像`、`包絡線とADSRの実装`、`LFOと周期的モジュレーション` と接続する候補。
- 既存MOCファイルはこのジョブでは直接編集しない。

## 参考文献

[1] Oppenheim, Alan V., and Ronald W. Schafer. *Discrete-Time Signal Processing*, 3rd ed. Pearson. 公式URL: https://www.pearson.com/en-us/subject-catalog/p/discrete-time-signal-processing/P200000003226

[2] World Wide Web Consortium. "Web Audio API: BiquadFilterNode." W3C Recommendation. 公式URL: https://www.w3.org/TR/webaudio/#BiquadFilterNode

[3] Smith, Julius O. *Introduction to Digital Filters with Audio Applications*. CCRMA, Stanford University / DSPRelated. 公式URL: https://www.dsprelated.com/freebooks/filters/

[4] Bristow-Johnson, Robert; W3C Audio Working Group. "Audio EQ Cookbook." W3C Working Group Note, 2021. 公式URL: https://www.w3.org/TR/audio-eq-cookbook/

[5] SciPy Developers. "`scipy.signal.iirnotch`." SciPy official documentation. 公式URL: https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.iirnotch.html

[6] Apple. "フィルタの概要." Logic Pro for iPad User Guide. 公式URL: https://support.apple.com/ja-jp/guide/logicpro-ipad/lpipd3ece48e/ipados

[7] Apple. "フィルタのカットオフとレゾナンス." Logic Pro for iPad User Guide. 公式URL: https://support.apple.com/ja-jp/guide/logicpro-ipad/lpip904e8d0a/ipados

[8] Analog Devices. "Low-Pass Filter: ローパス・フィルタ"; "Notch Filter: ノッチ・フィルタ." 公式URL: https://www.analog.com/jp/resources/glossary/low-pass-filter.html , https://www.analog.com/jp/resources/glossary/notch-filter.html

[9] MDN Web Docs. "BiquadFilterNode: Q property"; "BiquadFilterNode." 公式URL: https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode/Q , https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode

[10] Yamaha. "音色を変化させる装置＝フィルター - シンセサイザー入門"; "CS6R - シンセサイザー - 特長." 公式URL: https://jp.yamaha.com/products/contents/music_production/guide_to_synth/004/index.html , https://jp.yamaha.com/products/music_production/synthesizers/cs6r/features.html

## 更新ログ

- 2026-04-29: 初版作成。DSP教科書、CCRMA/DSPRelated、W3C Web Audio/API資料、SciPy公式資料、Apple/Yamaha/Analog Devicesの日本語公式資料を確認し、LPF/HPF/BPF/Notch、カットオフ、レゾナンス、Q、スロープ、位相応答を整理。
