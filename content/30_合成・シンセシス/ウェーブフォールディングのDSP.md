---
title: "ウェーブフォールディングのDSP"
description: "折り返し非線形としてのウェーブフォールディングを、倍音生成、エイリアシング、オーバーサンプリング、音作り、モジュラーシンセ資料の観点から整理する。"
aliases:
  - "ウェーブフォールディング"
  - "wavefolding"
  - "wavefolder"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - DSP
  - シンセサイザー
  - 非線形処理
research_question: "折り返し非線形、倍音、エイリアシング、オーバーサンプリング、音作りを整理し、DSP文献とモジュラー/シンセ資料から何を設計指針として読めるか。"
source_policy: "DAFx、JAES、IEEE系のDSP文献を主軸にし、Buchla/Serge/Mutable/Intellijelなどの公式・準公式資料と、日本語ではモジュラー販売店解説およびヤマハ公式のシンセ基礎資料を補助資料として確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# ウェーブフォールディングのDSP

## このノートの問い

ウェーブフォールディングは、クリッピングのように波形を上限で平らに潰すだけでなく、しきい値を越えた部分を内側へ「折り返す」非線形処理である。このノートでは、折り返し写像がなぜ倍音を増やすのか、なぜデジタル実装でエイリアシングが問題になるのか、オーバーサンプリングやADAA/BLAMP系の手法をどのように読むべきかを整理する。あわせて、Serge/Buchla系のモジュラー資料で語られる「音作り」とDSP文献の用語を接続する。

## 先に要点

- ウェーブフォールディングは広い意味では[[ウェーブシェーピング合成]]の一種で、入力サンプルまたは入力電圧に対して非線形な入出力写像をかける処理である。初期のデジタルwaveshaping研究は、非線形写像で複雑な音色を作る枠組みを1970年代末に整理していた[1]。
- クリッピングがしきい値を越えた波形を飽和させるのに対し、フォールディングは越えた部分を折り返すため、単純なサイン波からでも多数の折り目を持つ波形を作り、倍音を強く増やせる[2][3]。
- 非線形処理は入力にない高次成分を作る。デジタルで生成された成分がナイキスト周波数を越えると可聴域に折り返し、元の倍音列と無関係なエイリアシング成分として混入する[4]。これは[[サンプリング定理とエイリアシング]]の応用問題である。
- 実装では、単に「4xにする」と決めるだけでは不十分で、アップサンプル/ダウンサンプル用フィルタ、遷移帯域、阻止帯域減衰、レイテンシ、CPU負荷を含めて設計する必要がある[5]。詳細は[[オーバーサンプリングの設計]]と接続する。
- 近年の研究では、連続時間畳み込み、antiderivative antialiasing、BLAMPなど、単純な高倍率オーバーサンプリングだけに頼らない方法も提案されている[4][6][7]。
- 音作りでは、入力レベル、フォールド量、対称性/バイアス、原音ブレンド、段数、フィードバック、後段フィルタが音色を大きく変える。モジュラー資料でも、Serge型、Buchla型、並列/直列、CV制御、フィードバックの差が音色幅として説明されている[8][9]。

## 背景

ウェーブフォールディングは「West Coast synthesis」の文脈で語られることが多い。Buchla 259やSerge Wave Multipliersのような複雑波形生成器では、比較的単純な発振波形をフォールダーや波形変形回路へ通し、フィルタで倍音を削るよりも、非線形変形で倍音を作る方向に音色設計を進める[2][8]。

DSPの視点では、この処理は特殊な神秘的回路というより、入力 $x$ に対して出力 $y=f(x)$ を返す非線形写像、または複数段の非線形写像として扱える。Buchla 259のモデル化研究では、回路内の入出力電圧関係をメモリレス写像として近似し、SPICEシミュレーションや高オーバーサンプリングモデルと比較している[3]。Serge/Lockhart系の研究でも、アナログwavefolder回路をLambert W関数などで解析し、エイリアシング抑制のために反導関数法を使う方向が示されている[2]。

## 基本概念

### 折り返し非線形

最も単純には、入力 $x$ が範囲 $[-1,1]$ に収まる間はほぼ線形に通し、範囲を越えたら三角波状に折り返す関数として考えられる。

$$
y = \mathrm{fold}(g x + b)
$$

ここで $g$ は入力ゲインまたはフォールド量、$b$ はバイアス/オフセットである。$g$ を上げるほど入力がしきい値を何度も越え、折り返し回数が増える。$b$ を加えると正負対称性が崩れ、偶数次成分やDC成分も増えやすくなる。

クリッピングでは波形の先端が平らになりやすいが、フォールディングでは先端が内側へ戻る。したがって同じ「歪み」でも、飽和感よりも、細かい山折り・谷折りによる明るさ、金属感、鼻にかかるような倍音の動きとして聴こえることが多い。

### 倍音との関係

サイン波 $x(t)=\sin(2\pi f_0 t)$ を非線形関数に入れると、出力は一般に基本周波数 $f_0$ の整数倍成分を含む。奇関数に近い対称的なシェイパーなら奇数次が目立ち、バイアスや非対称性を入れると偶数次やDCが増える。これは[[倍音列と音色の基礎]]で扱う「倍音の比率」と音色の関係に直結する。

Serge Wave Multipliersの資料では、中段がサイン波入力に対して奇数倍音を掃引する効果、下段が全波整流系として偶数倍音を作る効果として説明されている[8]。このような記述は厳密なDSPモデルそのものではないが、音作り上は「対称性を保つと奇数系、整流やバイアスで偶数系が出る」という設計感覚に対応する。

### エイリアシング

非線形処理は、入力帯域が安全でも処理後に高域成分を作る。たとえば48 kHz動作ではナイキスト周波数は24 kHzだが、10 kHz入力を強くフォールドすれば、30 kHz、50 kHz、70 kHz相当の成分が発生しうる。離散時間ではそれらを正しく表せないため、低い周波数へ折り返す。

この折り返しは、アナログ回路の「波形が折れる」こととは別物である。wavefolderの狙いの折り返しは振幅軸上の非線形変形であり、エイリアシングは周波数軸上でナイキストを越えた成分が離散時間表現に混入する現象である[4]。両方とも「fold」と呼ばれうるため、DSP実装では混同しない方がよい。

### オーバーサンプリング

オーバーサンプリングは、非線形処理の前に内部サンプルレートを $L$ 倍に上げ、処理後にローパスして元のレートへ戻す方法である。内部ナイキスト周波数は

$$
f_{N,\mathrm{internal}} = \frac{L f_s}{2}
$$

になるため、非線形処理で発生した高域成分をすぐに可聴域へ折り返さず、ダウンサンプル前のローパスで捨てやすくなる。実用上は2x、4x、8xがよく使われるが、必要倍率は入力帯域、fold量、関数の鋭さ、許容CPU、許容レイテンシで変わる[5]。

## 主要論点

### 1. wavefolderは「倍音を増やすフィルタ」ではなく、非線形な波形変換である

フィルタは通常、入力にある周波数成分の振幅や位相を変える。一方、wavefolderは入力にない成分を作る。したがって、サブトラクティブなフィルタリングだけでは得にくい、入力レベルに応じて動く倍音構造を作れる。

Mutable Instruments Warpsの公式マニュアルでは、carrierとmodulatorを足し、少量の相互変調を加え、その信号をwavefolderへ送るcrossfoldingアルゴリズムが説明されている[8]。これは、wavefolderが単独のサイン波だけでなく、複数信号の混合や相互変調と相性がよいことを示す実例である。

### 2. 入力レベルは単なる音量ではなく音色パラメータである

フォールダーでは、入力レベルがしきい値を何回越えるかが折り返し回数を決める。つまり、VCAやエンベロープをwavefolderの前に置くと、音量だけでなく倍音量と倍音構造も時間変化する。モジュラーで「VCA → wavefolder」や「complex oscillatorのtimbre CV」が重要になる理由はここにある。

Clockface ModularのIntellijel Bifold解説では、Buchlaスタイルの並列deadbandフォールディング回路とSergeタイプの直列フォールディング回路、原音ブレンド、クロスフェード、リングモジュレーション、フィードバックが音色幅として説明されている[9]。これは、実機では「fold量」だけでなく、ルーティングと前後段のゲイン設計が音色を決めることを示している。

### 3. エイリアシングは音色の一部にもノイズにもなる

エイリアシングは必ずしも聴感上ただちに悪とは限らない。Buchla 259eの製品資料では、デジタル波形整形のaliasing noiseやfoldover frequenciesがキャラクターの一部として明示されている[8]。ただし、プラグインやデジタル楽器で「アナログwavefolder風」を狙う場合、意図しないエイリアシングは倍音列と無関係な成分になり、音程感の濁り、ざらつき、ミックス内での硬さとして現れやすい[4]。

したがって、制作ツールとしては「エイリアシングを消すか残すか」ではなく、「どの成分を音色として残し、どの成分を実装副作用として抑えるか」を決める方が実践的である。クリーンなfoldモードとlo-fi/aliasモードを分ける設計もありうる。

### 4. オーバーサンプリングは必要条件に近いが十分条件ではない

非線形wavefolderを1xでそのまま動かすと、強いfold量ではほぼ確実にエイリアシングが出る。とはいえ、倍率を上げるだけではなく、ダウンサンプル前にどれだけ急峻で副作用の少ないローパスを入れるかが効く。Kahles、Esqueda、Välimäkiは、非線形waveshapingにおけるオーバーサンプリングでフィルタ選択が重要であることを比較している[5]。

実装時の判断軸は次のようになる。

| 設計項目 | 実装上の意味 |
|---|---|
| oversampling倍率 | 内部ナイキストをどれだけ上げるか |
| upsamplingフィルタ | イメージ成分をどれだけ抑えて非線形部へ入れるか |
| downsamplingフィルタ | 非線形部で出た高域を元レートへ戻す前にどれだけ捨てるか |
| レイテンシ | リニアフェーズFIRでは増えやすい |
| 位相特性 | dry/wetや並列処理で問題化しやすい |
| CPU | polyphonic synthでは発音数に比例して効く |

### 5. ADAA/BLAMP/連続時間近似は「高倍率化だけでは重い」問題への答えである

Parker、Zavalishin、Le Bivicは、離散サンプル列へ直接非線形関数を適用するのではなく、連続時間近似に対して非線形処理と解析的畳み込みを考えることで、低次オーバーサンプリングと組み合わせてもエイリアシングを大きく減らせると報告している[4]。

Bilbaoらのantiderivative antialiasingは、メモリレス非線形の反導関数を使ってサンプル間の振る舞いを扱う方法で、wavefolderのような関数にも応用されている[6]。Buchla 259 wavefolderの仮想アナログモデルでは、BLAMPと8倍オーバーサンプリングを組み合わせてエイリアシング抑制を行っている[3]。

ただし、これらの手法は万能ではない。関数の形、区分点、ゼロ割り回避、状態を持つ回路、フィードバック、CV変調の速さによって実装難度が変わる。実用上は「まず十分なオーバーサンプリングで基準を作る → 高負荷ならADAA/BLAMP系を検討する」という順が堅い。

### 6. 音作りでは後段のフィルタやキャラクター補正も重要である

wavefolderは高域を大量に作るため、そのままだと明るすぎる、細すぎる、硬すぎることがある。アナログ実機では回路の帯域制限、部品の非理想性、出力段、後段フィルタが自然に音を丸める。デジタル実装では、それらを何も入れないと、数式上は正しくても制作上は扱いにくい音になりやすい。

したがって、実装では次を分けて設計した方がよい。

- pre-gain: foldに入る強さを決める
- bias/symmetry: 偶数次・奇数次の比率を動かす
- fold core: 折り返し関数そのもの
- oversampling/anti-alias: 実装副作用を管理する
- post-filter: 音作りとしての明るさ、厚み、耳当たりを調整する
- dry/wet: 原音の基音感を残す

## 信頼できるソースの読み方

このテーマでは、ソースを3層に分けて読むと混乱が少ない。

1. 基礎理論: Le Brun、Roadsなどのwaveshaping古典資料は、非線形写像で音色を作る考え方の基礎として読む[1]。
2. wavefolder固有のDSP: Serge/Lockhart/Buchlaの仮想アナログモデル、ADAA、BLAMP、連続時間畳み込みの論文を、エイリアシング対策と回路モデル化の根拠として読む[2][3][4][6][7]。
3. 実機・モジュラー資料: Serge、Buchla、Mutable、Intellijelなどの資料は、ユーザー操作、音作り語彙、回路スタイルの違いを理解するために読む[8][9]。

販売店やメーカー資料は、音色説明としては有用だが、DSP上の厳密なアンチエイリアシング根拠にはしない。逆に、論文は音作り上の操作感を直接教えてくれるとは限らない。両者を分けて読むのがよい。

## 日本語ソースで確認した点

日本語では、wavefoldingそのものを査読レベルで扱う資料は見つけにくかった。そのため、モジュラーシンセの日本語資料としてClockface ModularのIntellijel Bifold解説を確認し、Buchla型/Serge型、原音ブレンド、クロスフェード、リングモジュレーション、フィードバックが音色設計上の要素として説明されている点を参照した[9]。

また、ヤマハ公式のシンセサイザー入門およびCS-80製品解説では、シンセサイザーが電気信号で音を作る楽器であること、波形と倍音が音色に関係すること、矩形波が奇数倍音を持つなどの基礎説明を確認した[10]。これはwavefolder固有の根拠ではないが、日本語で「波形・倍音・音色」を説明する補助線として使える。

## 限界と未解決問題

- このノートは、主にメモリレスまたは準メモリレスのwavefolderを対象にしている。電源レール、温度、部品ばらつき、オペアンプのスルーレート、ダイオード特性まで含む完全な回路シミュレーションは扱っていない。
- ADAAやBLAMPは強力だが、すべてのfold関数・フィードバック構成・高速CV変調にそのまま安全に適用できるわけではない。
- 「良い音」の評価は、エイリアシング量だけでは決まらない。基音の残り方、スペクトル重心、粗さ、演奏時の応答、後段フィルタ、ミックス文脈が関係する。
- 日本語の信頼ソースは、入門・製品解説・販売店解説が中心で、DSP実装の主根拠は英語の論文・公式資料に依存した。

## 次に学ぶべき概念

- 反導関数アンチエイリアシング（ADAA）
- BLAMPとBLEP
- メモリレス非線形と状態付き非線形
- Lambert W関数による回路近似
- Chebyshev多項式とwaveshaping
- half-band FIR/IIRによるオーバーサンプリング
- polyphase filterとmultirate DSP
- DC blockerと非対称歪み
- West Coast synthesis
- complex oscillatorのtimbre回路

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「シンセサイザー音色設計」周辺に、本ノート `[[ウェーブフォールディングのDSP]]` を追加候補とする。
- `[[ウェーブシェーピング合成]]`、`[[オーバーサンプリングの設計]]`、`[[サンプリング定理とエイリアシング]]` の近接ノートとして配置する候補。
- 将来「非線形DSP」MOCを作る場合は、`[[ディストーションとサチュレーション]]`、`[[ウェーブシェーピング合成]]`、`[[ウェーブフォールディングのDSP]]`、`[[オーバーサンプリングの設計]]` を初期リンク候補にする。

## 参考文献

[1] Marc Le Brun. "Digital Waveshaping Synthesis." *Journal of the Audio Engineering Society*, 27(4), 250-266, 1979. AES E-Library. https://secure.aes.org/forum/pubs/journal/?elib=3212 ; Curtis Roads. "A Tutorial on Non-Linear Distortion or Waveshaping Synthesis." *Computer Music Journal*, 3(2), 29-34, 1979. DOI: https://doi.org/10.2307/3680281

[2] Fabián Esqueda, Henri Pöntynen, Julian D. Parker, and Stefan Bilbao. "Virtual Analog Models of the Lockhart and Serge Wavefolders." *Applied Sciences*, 7(12), 1328, 2017. DOI: https://doi.org/10.3390/app7121328

[3] Fabián Esqueda, Henri Pöntynen, Vesa Välimäki, and Julian D. Parker. "Virtual Analog Buchla 259 Wavefolder." *Proceedings of the 20th International Conference on Digital Audio Effects (DAFx-17)*, 192-199, 2017. https://research.aalto.fi/en/publications/virtual-analog-buchla-259-wavefolder/

[4] Julian D. Parker, Vadim Zavalishin, and Efflam Le Bivic. "Reducing the Aliasing of Nonlinear Waveshaping Using Continuous-Time Convolution." *Proceedings of the 19th International Conference on Digital Audio Effects (DAFx-16)*, 2016. https://www.dafx.de/paper-archive/details.php?id=vem_XXF5qBbfiWOH2RVVAA

[5] Julen Kahles, Fabián Esqueda, and Vesa Välimäki. "Oversampling for Nonlinear Waveshaping: Choosing the Right Filters." *Journal of the Audio Engineering Society*, 67(6), 440-449, 2019. DOI: https://doi.org/10.17743/jaes.2019.0012

[6] Stefan Bilbao, Fabián Esqueda, Julian D. Parker, and Vesa Välimäki. "Antiderivative Antialiasing for Memoryless Nonlinearities." *IEEE Signal Processing Letters*, 24(7), 1049-1053, 2017. DOI: https://doi.org/10.1109/LSP.2017.2675541

[7] Vesa Välimäki, Juhan Nam, Julius O. Smith, and Jonathan S. Abel. "Alias-Suppressed Oscillators Based on Differentiated Polynomial Waveforms." *IEEE Transactions on Audio, Speech, and Language Processing*, 18(4), 786-798, 2010. DOI: https://doi.org/10.1109/TASL.2009.2026507

[8] Serge / Random*Source. "Serge Wave Multipliers (VCM) User Manual." https://www.manua.ls/serge/wave-multipliers/manual ; Mutable Instruments. "Warps Manual." https://pichenettes.github.io/mutable-instruments-documentation/modules/warps/manual/ ; Buchla. "259e Twisted Waveform Generator." https://buchla.com/product/259e/

[9] Clockface Modular. "Intellijel Designs Bifold." https://clockfacemodular.com/en/products/intellijel-designs-bifold

[10] ヤマハ株式会社. 「シンセサイザーって何？」および「CS-80 - 特長」. https://jp.yamaha.com/products/contents/music_production/guide_to_synth/001/index.html ; https://jp.yamaha.com/products/music_production/synthesizers/cs-80/features.html

## 更新ログ

- 2026-04-29: 初版作成。DSP文献、wavefolder回路モデル、アンチエイリアシング、モジュラー資料、日本語ソース確認、既存ノートリンク、MOC更新候補を整理。
