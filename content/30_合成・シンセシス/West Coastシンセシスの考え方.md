---
title: "West Coastシンセシスの考え方"
description: "ウェーブフォルダー、ローパスゲート、関数発生器、FM的発想を、East Coast的なサブトラクティブ構成と比較して整理する。"
aliases:
  - "West Coast synthesis"
  - "ウェストコーストシンセシス"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - シンセサイザー
  - 音響信号処理
research_question: "ウェーブフォルダー、ローパスゲート、関数発生器、FM的発想をEast Coastと比較してどう整理できるか。"
source_policy: "Buchla、Make Noise、Moogの公式資料を一次資料として優先し、ChowningのFM論文情報を理論背景として確認する。日本語資料はClockface Modularの製品解説を補助資料として使い、販売店資料である限界を明記する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# West Coastシンセシスの考え方

## このノートの問い

West Coastシンセシスを「変なモジュラー」「Buchlaっぽい音」としてではなく、音色を作る発想として整理する。特に、ウェーブフォルダー、ローパスゲート、関数発生器、FM的な発想が、East Coast的な `VCO -> VCF -> VCA` のサブトラクティブ構成とどう違うのかを見る。

## 先に要点

- East Coast的な基本形は、倍音を多く含むオシレーター波形を作り、フィルタで削り、アンプで音量を形作る発想である。Moogの入門資料も、サブトラクティブ合成を「複雑な波形からフィルタで特定周波数を取り除く」手法として説明している[1]。
- West Coast的な基本形は、単純な波形をそのまま削るより、波形を折る、発振器同士を変調する、制御電圧を時間関数として設計する、音量と明るさを一体で動かす、という方向に寄る[2][3][4]。
- Buchla Music Easelの208Cは、複合オシレーター、モジュレーションオシレーター、5ステージシーケンサー、エンベロープ、パルサー、デュアル・ローパスゲートをまとめた音源として説明されており、この組み合わせがWest Coast的な考え方の代表例になる[2]。
- Make Noise DPOは、Primary/Modulator oscillatorの古典的配置を拡張し、専用FMバス、双方向Dynamic FM、3パラメータの波形整形を備える複合オシレーターとして説明されている[3]。
- ローパスゲートは、VCAとVCFを別々に考えるのではなく、振幅と周波数成分を同時に制御する回路として扱う。Make Noise Optomixはこれを「classic West Coast synthesis circuit」と明記している[4]。
- 関数発生器は、ADSR専用の封筒ではなく、エンベロープ、LFO、スルー、ラグ、ポルタメント、トリガーディレイ、ロジック、加算・減算などをまたぐ制御電圧の生成・加工装置として使う[5][6]。
- FM的発想は、単に「DX7風のデジタルFM音」ではなく、発振器が発振器の周波数や波形整形量を動かし、倍音構造そのものを時間的に生成する考え方としてWest Coastの複合オシレーターと相性がよい[3][7]。

## 背景

East Coast / West Coastという対比は、厳密な学術分類というより、1960-70年代のアメリカのシンセサイザー文化を説明するための実用的なラベルである。East CoastはMoogに代表される鍵盤、安定したピッチ、オシレーター、フィルタ、アンプ、ADSRという構成で語られやすい。West CoastはBuchlaやSergeに代表され、タッチプレート、シーケンサー、ランダム電圧、複合オシレーター、ローパスゲート、関数発生器のような構成で語られやすい。

ただし、現代の楽器はこの二分法をかなり混ぜている。Make Noise 0-Coastの名前が象徴するように、現代のモジュラーではEast Coast的なフィルタやVCAも、West Coast的な波形整形やLPGも同じパッチの中で併用される。したがってこのノートでは、「どちらの陣営か」ではなく「音色を作るときの信号処理上の発想の違い」として読む。

## 基本概念

### East Coast的な削る発想

East Coast的なサブトラクティブ合成では、まず鋸歯状波、矩形波、パルス波、ノイズのように倍音を多く含む素材を用意する。その後、ローパスフィルタ、ハイパスフィルタ、バンドパスフィルタなどでスペクトルを削り、ADSRなどでフィルタやアンプを時間変化させる[1]。

信号経路としては、概念的に次のように書ける。

```text
Oscillator / Noise -> Mixer -> Filter -> Amplifier -> Output
```

この考え方では、フィルタカットオフが「明るさ」、アンプが「音量」、エンベロープが「時間変化」を担当する。既存ノートでは [[サブトラクティブシンセシスの全体像]]、[[フィルタの基本：LPF_HPF_BPF_Notch]]、[[包絡線とADSRの実装]] が近い。

### West Coast的な足す・折る・動かす発想

West Coast的な合成では、倍音が少ないサイン波や三角波から出発し、波形整形やFMで倍音を生成することが多い。音色は、フィルタで後段から削るだけでなく、発振器間の変調、波形折り返し、LPGの自然な減衰、関数発生器による制御電圧の変形で作る。

概念的には次のような流れになる。

```text
Sine / Triangle -> FM or Wavefolding -> Low Pass Gate -> Output
Control Functions -> pitch / timbre / fold / LPG / timing
```

ここで重要なのは、音声信号と制御信号の境界がEast Coast的な固定構成より柔らかいことだ。関数発生器はエンベロープにもLFOにもスルーにもなり、オシレーターは音源にも変調源にもなり、LPGはアンプとフィルタの中間的な働きをする[4][5][6]。

## 主要論点

### 1. ウェーブフォルダーは「フィルタの逆向き」ではない

ウェーブフォルダーは、入力波形がしきい値を超えた部分を折り返すことで、元の単純な波形に新しい倍音を加える非線形処理である。[[ウェーブシェーピング合成]] の一般形で書けば、出力は $y(t)=f(x(t))$ であり、$f$ が折り返しを含む非線形関数になる。

サブトラクティブ合成では「倍音の多い素材から削る」のに対して、ウェーブフォルダーは「倍音の少ない素材を曲げて増やす」。この違いは大きい。フィルタのカットオフを下げると高域成分は減るが、フォールド量を上げると新しい倍音や折り返し由来の複雑な成分が増える。DPOの公式説明も、VCO Bに3パラメータの波形整形とDynamic FMによる複合的な音色制御があると説明している[3]。

実践上は、ウェーブフォルダーを「歪み」とだけ見ると狭い。West Coast的には、フォールド量をエンベロープやランダム電圧で動かし、音量とは別に倍音の開閉を作る。これはフィルタエンベロープに似て聞こえる場合もあるが、スペクトルの生成原理は削減ではなく非線形生成である。

### 2. ローパスゲートは音量と明るさを一体で動かす

ローパスゲートは、VCAとローパスフィルタを完全に分離しない。Make Noise Optomixの公式説明では、LPGは信号の振幅と周波数成分を同時に電圧制御する二チャンネル回路で、VCFA、つまりVoltage Controlled Filter Amplifierのようなものだと説明されている[4]。

このため、LPGで音を短く鳴らすと、音量が下がるだけでなく高域も自然に減る。アコースティック楽器で、強く弾いた瞬間は明るく、減衰とともに暗くなる感覚に近い。Buchla 208Cのデュアル・ローパスゲートも、音のトーンと振幅を動的に制御し、自然な減衰とサステインを与えるものとして説明されている[2]。

East Coast的に考えると、これは「フィルタエンベロープとアンプエンベロープを似た形で動かす」処理に近い。しかしLPGでは、その結合が回路やモジュールの性格として最初から入っている。Optomixの日本語解説でも、マイルドなLPF感、独特のRinging、弦を弾いたようなエンベロープが説明されている[9]。

### 3. 関数発生器はADSRの代用品ではない

ADSRは、鍵盤を押す、保持する、離す、という演奏モデルに合っている。East Coast的なシンセでは、フィルタ用ADSRとアンプ用ADSRが典型的な時間制御になる。

一方、West Coast的な関数発生器は、もっと汎用的な制御電圧処理器として見るべきである。Make Noise MATHSは、線形・対数・指数のトリガー型または連続型関数の生成、入力信号の積分、加算・減算・OR、Gate/Clockからアナログ信号への変換、アナログ信号からGate/Clockへの変換、トリガーディレイ、スルー、ポルタメントなどを扱う「musical purposesのためのanalog computer」と説明されている[5]。

Functionも同じ系列の小型モジュールで、2msから25分までの関数、トリガー型エンベロープ、連続型LFO、ラグ、スルー、ポルタメント、S&H/T&H、End of Rise / End of Cycleを備える[6]。日本語のClockface解説でも、Functionは「西海岸スタイルのファンクションジェネレーター・スルーリミッター」と説明されている[10]。

つまり関数発生器は、単に「ADエンベロープが出る装置」ではなく、時間をパッチ可能な信号として扱う装置である。既存ノートでは [[LFOと周期的モジュレーション]]、[[モジュレーションマトリクスの設計思想]]、[[エンベロープフォロワーと検出器]] と接続できる。

### 4. FM的発想は「音色を後で加工する」より「発振条件を音色にする」

West Coastの複合オシレーターでは、1つのオシレーターが音源で、もう1つが変調源になる構成が重要である。Buchla 208Cも、複合オシレーターとモジュレーションオシレーターを持ち、後者は別声部にもなりうると説明されている[2]。Make Noise DPOも、Primary/Modulator oscillatorの古典的配置を拡張し、専用FMバス、Mod Bus、双方向Dynamic FMを持つ[3]。

FMの理論的背景として、Chowningの1973年論文は、可聴域の周波数変調によって複雑で時間変化するスペクトルを簡潔に制御できることを示した基礎文献である[7]。単純化すれば、正弦波FMは次の形で表せる。

$$
y(t)=A\sin\left(2\pi f_c t + I\sin(2\pi f_m t)\right)
$$

ここで $f_c$ はキャリア周波数、$f_m$ はモジュレーター周波数、$I$ は変調指数である。FMでは、単にフィルタで高域を削るのではなく、$f_c \pm n f_m$ の位置に側波帯が生じ、変調指数によってスペクトルの広がりが変わる。これは [[FM合成の基礎]]、[[位相変調とFMの違い]] と直接つながる。

West Coast的なFMは、DX7のようなアルゴリズム式デジタルFMそのものではない。むしろ、音源オシレーター、変調オシレーター、波形整形、LPGをパッチで結び、発振器同士の関係を音色の中心に置く発想である。

### 5. 「ピッチを弾く」より「関係を演奏する」

Buchla Music Easelの218eは、鍵盤風のレイアウトを持ちながら、タッチ、圧力、ポルタメント、アルペジエーター、プリセット電圧などを含むコントローラーとして説明されている[2]。これは、12平均律の鍵盤で固定音高を弾くというより、ピッチ、音色、圧力、タイミング、電圧の関係を演奏する方向に寄っている。

West Coast的なパッチでは、同じトリガーが関数発生器を動かし、その関数がフォールド量、FM量、LPG開度、ピッチのスルー時間を同時に変えることがある。すると「1音」は、単なるノートオンではなく、複数の関係が同時に始まるイベントになる。

## 信頼できるソースの読み方

この分野では、学術論文だけでは実装文化を十分に説明できない。BuchlaやMake Noiseの公式製品説明・マニュアルは、回路やパッチ思想を確認する一次資料として価値が高い[2][3][4][5][6]。Moogの公式入門資料は、East Coast的なサブトラクティブ構成の比較対象として使える[1]。

FMについては、Chowningの1973年JAES論文が理論的な一次資料である[7]。ただし、この論文はデジタルFMのスペクトル生成を扱うもので、West Coast全体の歴史を説明する資料ではない。West Coast文脈で使うときは、「発振器間変調でスペクトルを作る発想の理論的背景」として限定して読む。

日本語資料は、メーカー公式日本語マニュアルがある場合は強い。Clockface Modularは販売店資料だが、Make Noise製品の日本語説明として具体的で、Optomix、MATHS、Functionの挙動確認に役立つ[8][9][10]。ただし販売ページなので、歴史的分類や理論の根拠としては公式資料より一段下げて扱う。

## 日本語ソースで確認した点

Clockface ModularのMATHS解説では、MATHSがCV生成・変調モジュールであり、CH1/CH4がスルー、ADエンベロープ、反復ADエンベロープ型LFOとして機能し、Rise/FallをCV制御できることが日本語で説明されている[8]。

Clockface ModularのOptomix解説では、Optomixがデュアル・ローパスゲートであり、マイルドなLPF感、独特のRinging、パーカッシブな音や弦を弾いたようなエンベロープに向くこと、STRIKE入力とDAMPがLPGの減衰感に関わることを確認した[9]。

Clockface ModularのFunction解説では、Functionが広い時間レンジを持つ西海岸スタイルのファンクションジェネレーター・スルーリミッターであり、HANG入力やEnd of Rise / End of Cycleを持つことを確認した[10]。

## 限界と未解決問題

West Coast / East Coastという対比は便利だが、単純化でもある。Moog系にもFM、リングモジュレーション、外部入力、フィードバックはあり、Buchla系にもフィルタやVCA的な処理はある。現代のEurorackでは、Make Noise、Buchla、Serge系、Mutable Instruments系、デジタルオシレーター、サンプラー、スペクトル処理が混ざるため、地理的ラベルだけでは説明しきれない。

また、ウェーブフォルダーの具体的な回路差、vactrol式LPGとvactrol-free LPGの応答差、Buchla 259/258/208の歴史的差分、Serge系のSlope GeneratorやWave Multiplierとの比較は、このノートでは深掘りしていない。別ノートで扱う価値がある。

## 次に学ぶべき概念

- 複合オシレーター
- ウェーブフォルダーとウェーブシェーパーの違い
- ローパスゲートとvactrol
- スルーリミッター
- 関数発生器とADSRの違い
- エンベロープフォロワー
- ランダム電圧とSample & Hold
- Buchla 208 / 259 / 292
- Serge DUSG
- FM、PM、指数FM、リニアFM

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「シンセサイザー」または「音響信号処理」候補に、このノートへのリンクを追加する。
- [[サブトラクティブシンセシスの全体像]]、[[ウェーブシェーピング合成]]、[[FM合成の基礎]] と並ぶ「合成方式」系ノートとして整理する。
- 未作成MOC候補: シンセサイザー合成方式MOC、モジュラーシンセMOC。

## 参考文献

[1] Moog Music. "Synthesis 101 | An Introduction to Subtractive Synthesis." https://moogmusic-help.freshdesk.com/en/support/solutions/articles/69000866774-synthesis-101-an-introduction-to-subtractive-synthesis

[2] Buchla. "EASEL / Stored Program Sound Source Model 208C." https://buchla.com/product/music-easel-modern/

[3] Make Noise. "DPO." https://www.makenoisemusic.com/modules/dpo/

[4] Make Noise. "Optomix." https://www.makenoisemusic.com/modules/optomix/

[5] Make Noise. "MATHS." https://www.makenoisemusic.com/modules/maths

[6] Make Noise. "FUNCTION." https://www.makenoisemusic.com/retired/retired-modules/function/

[7] Chowning, John. "The synthesis of complex audio spectra by means of frequency modulation." Journal of the Audio Engineering Society 21(7), 526-534, 1973. CiNii: https://cir.nii.ac.jp/crid/1570572700625533440

[8] Clockface Modular. "Make Noise Maths." https://clockfacemodular.com/products/make-noise-maths

[9] Clockface Modular. "Make Noise Optomix (Rev2)." https://clockfacemodular.com/products/make-noise-optomix-rev2

[10] Clockface Modular. "Make Noise Function." https://clockfacemodular.com/products/make-noise-function

## 更新ログ

- 2026-04-29: 初版作成。Buchla/Make Noise/Moog公式資料、Chowning論文情報、日本語Clockface Modular資料を確認し、既存ノートへの内部リンク候補とMOC更新候補を整理した。
