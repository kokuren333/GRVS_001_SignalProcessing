---
title: "Pythonで音声分析を学ぶ道筋"
description: "NumPy、SciPy、soundfile、librosa、Matplotlibを使い、波形・スペクトル・特徴量を段階的に学ぶための順序を整理する。"
aliases:
  - "Pythonで音声分析を学ぶ道筋"
  - "Python音声分析の学習順"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - Python
  - 音声分析
  - 信号処理
research_question: "numpy、scipy、librosa、soundfile、matplotlibで波形・スペクトル・特徴量を扱う学習順をどう整理すればよいか。"
source_policy: "公式ドキュメントと主要論文を一次資料として優先し、日本語では公式日本語ページ、大学教材、専門書出版社ページを補助教材として確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# Pythonで音声分析を学ぶ道筋

## このノートの問い

Pythonで音声分析を始めると、`numpy`、`scipy`、`soundfile`、`librosa`、`matplotlib` が一度に出てくる。どれも重要だが、最初から全部を同じ深さで学ぶと、波形、FFT、スペクトログラム、メルスペクトログラム、MFCC、可視化の関係が混ざりやすい。

このノートでは、音声ファイルを読み、波形を配列として扱い、スペクトルを見て、時間変化するスペクトログラムを作り、最後に音声特徴量を取り出すまでの学習順を整理する。

## 先に要点

- 最初に学ぶべき中心概念は「音声はサンプリング周波数 `sr` と NumPy 配列 `y` の組として扱える」という見方である。NumPy の `ndarray` は多次元・同一型の固定サイズ要素を持つ配列であり、音声波形の基礎表現になる[1]。
- `soundfile` は音声ファイルの読み書きを担当し、読み込んだ音声を NumPy 配列として扱えるため、WAV/FLAC などの入出力を `librosa` から切り離して理解する入口になる[2]。
- FFTは「時間領域の信号を周波数成分へ分ける」段階で学ぶ。NumPy公式ドキュメントは、DFT、FFT、振幅スペクトル、パワースペクトル、周波数ビンの対応を明示している[3]。
- STFTとスペクトログラムは、1本のFFTではなく、短い窓をずらしながらFFTを繰り返す発想で学ぶ。SciPyでは従来の `stft`/`spectrogram` と新しい `ShortTimeFFT` の違いも確認できる[4]。
- `matplotlib` は分析そのものではなく、波形・スペクトル・スペクトログラムを検査するための可視化道具として早めに使う。`specgram` はデータを区間に分け、窓を掛け、各区間のスペクトルを画像として表示する[5]。
- `librosa` は最後に「音楽・音声分析の便利な上位API」として入れる。メルスペクトログラム、MFCC、スペクトル重心、クロマ、テンポなどの特徴量APIがまとまっている[6]。
- 日本語教材では、NumPy公式の日本語学習ページが基礎教材への入口を示し、日本音響学会編のPython演習書や大学の音響信号処理演習が、音響信号処理としての学習順を確認する補助線になる[7][8][9]。

## 背景

音声分析のPython学習は、プログラミング、数値計算、音響信号処理、可視化、音楽情報処理が重なる。したがって「便利な関数を動かす順」ではなく、「表現の階層」を下から積むほうが混乱しにくい。

実用上の階層は次のように置ける。

1. ファイル: WAV、FLAC、OGGなどを読み書きする。
2. 配列: 音声を `float32` や `float64` のサンプル列として扱う。
3. 時間領域: 波形、振幅、サンプル数、秒数、チャンネルを読む。
4. 周波数領域: FFTで周波数成分を見る。
5. 時間周波数領域: STFTやスペクトログラムで時間変化を見る。
6. 特徴量: メルスペクトログラム、MFCC、スペクトル重心、RMS、クロマなどを抽出する。
7. 検証: プロット、単位、スケール、窓長、hop length、サンプリング周波数を記録する。

この順序に沿うと、`librosa.feature.mfcc()` を呼ぶ前に、その入力が波形なのかスペクトログラムなのか、周波数軸が線形なのかメル尺度なのかを説明できるようになる。

## 基本概念

### 1. NumPyで波形を配列として見る

最初に `numpy` で、1次元配列、2次元配列、dtype、shape、axis、スライス、ブロードキャスト、平均、最大値、正規化を学ぶ。モノラル音声は多くの場合 `shape == (samples,)`、ステレオ音声はライブラリや設定により `(samples, channels)` または `(channels, samples)` のように扱われる。

ここでの到達目標は、次を自分で説明できること。

- `len(y) / sr` が音声の秒数になる。
- サンプル番号 `n` と時刻 `t = n / sr` が対応する。
- 振幅の最大値、RMS、正規化、クリッピングの有無を配列演算で確認できる。
- 1秒だけ切り出す、左チャンネルだけ取り出す、無音区間を探す、といった操作ができる。

音声分析では、PythonのリストではなくNumPy配列に慣れる意味が大きい。NumPy配列は同一型の要素を規則的なメモリ配置で保持するため、波形全体へのベクトル化演算に向く[1]。

### 2. soundfileで入出力を切り分ける

次に `soundfile` で音声ファイルの読み書きを学ぶ。`soundfile.read()` は音声データとサンプリング周波数を返し、音声データはNumPy配列として扱える[2]。この段階では、分析よりも「ファイル形式、サンプリング周波数、チャンネル数、dtype、書き出し時の劣化」を確認する。

`librosa.load()` から入る教材も多いが、学習順としては `soundfile` を一度通るほうがよい。理由は、`librosa.load()` が既定でリサンプリングやモノラル化を行う場合があり、初心者が「元ファイルのサンプリング周波数」と「分析用に変換されたサンプリング周波数」を混同しやすいからである。

### 3. Matplotlibで波形を描く

`matplotlib` は、最初は線グラフで十分である。横軸をサンプル番号ではなく秒に変換し、縦軸を振幅にする。ここで波形を見ながら、DCオフセット、クリッピング、無音、アタック、減衰、周期性を確認する。

プロットは装飾ではなく検査である。音声分析では「計算した配列のshapeと単位が合っているか」を見つけるために可視化する。`matplotlib.pyplot.specgram` の公式説明でも、データを区間に分け、窓関数とオーバーラップを指定して、スペクトログラムを画像として描く流れが示されている[5]。

### 4. NumPy/SciPyでFFTを学ぶ

波形が読めたら、まず純粋な正弦波を作ってFFTする。実音声に進む前に、440 Hzの正弦波を作り、FFTのピークが440 Hz付近に立つことを確認する。NumPy公式ドキュメントは、DFTを

$$
A_k = \sum_{m=0}^{n-1} a_m \exp\left(-2\pi i \frac{mk}{n}\right)
$$

として定義し、`np.abs(A)` を振幅スペクトル、`np.abs(A)**2` をパワースペクトルとして扱う説明をしている[3]。ここで重要なのは、FFTの出力配列そのものを「Hzの配列」と誤解しないこと。`np.fft.fftfreq` や `np.fft.rfftfreq` でビン番号と周波数を対応させる必要がある[3]。

この段階の到達目標は、次の4点である。

- FFTサイズ `N`、サンプリング周波数 `sr`、周波数分解能 `sr / N` の関係を説明できる。
- 実数波形では片側スペクトルを使える理由を説明できる。
- 振幅スペクトル、パワースペクトル、dB表示を区別できる。
- 窓関数を掛けないFFTと掛けたFFTの見え方の違いを確認できる。

### 5. SciPyでSTFTとスペクトログラムを学ぶ

次に `scipy.signal` でSTFTを学ぶ。STFTは、短い窓を音声に掛け、その窓を少しずつずらしながらFFTを計算する方法である。結果は、周波数ビンと時間フレームを持つ2次元配列になる。

SciPy公式チュートリアルは、従来の `stft`、`istft`、`spectrogram` と、新しい `ShortTimeFFT` の差分を説明している。特に、`ShortTimeFFT` は境界処理や再合成の扱いをより明示的にできる[4]。初心者段階では `stft` で概念を掴み、後で `ShortTimeFFT` を読む順でよい。

この段階では、次のパラメータを必ず記録する。

- `n_fft` または `nperseg`: 1回のFFTに使うサンプル数。
- `hop_length` または `noverlap`: フレーム間隔。
- `window`: Hannなどの窓関数。
- `center` や境界処理: フレーム時刻の解釈に関わる。
- `scaling`: magnitude、power、PSDなどのスケール。

STFTを理解せずにメルスペクトログラムへ進むと、特徴量のshapeだけを見て意味を見失いやすい。

### 6. librosaで特徴量抽出に進む

最後に `librosa` を使う。`librosa` は音楽・音声分析向けに、STFT、メルスペクトログラム、MFCC、スペクトル重心、RMS、クロマ、テンポなどのAPIをまとめている[6]。公式の特徴量一覧では、`melspectrogram`、`mfcc`、`rms`、`spectral_centroid`、`zero_crossing_rate`、`chroma_stft` などが整理されている[6]。

学習順としては、次の並びが扱いやすい。

1. `librosa.load`: 読み込み。ただし既定のリサンプリングとモノラル化に注意する。
2. `librosa.stft`: SciPyで学んだSTFTとの対応を見る。
3. `librosa.amplitude_to_db`: 線形振幅とdB表示を区別する。
4. `librosa.feature.melspectrogram`: 線形周波数からメル尺度への変換を学ぶ。
5. `librosa.feature.mfcc`: メルスペクトログラムから低次元特徴量へ圧縮する流れを学ぶ。
6. `librosa.feature.spectral_centroid` や `rms`: 音色・明るさ・音量感に近い記述子を試す。
7. `librosa.display`: 結果を時間軸・周波数軸つきで確認する。

librosaの便利さは、分析の前提を隠すことと表裏一体である。したがって「最初からlibrosaだけ」ではなく、NumPy、soundfile、SciPy、Matplotlibを先に一巡してから使うほうが、パラメータの意味を説明しやすい。

## 主要論点

### 学習順は「低水準から高水準」だけでなく「観察可能な結果」で区切る

学習順をライブラリ名だけで並べると、`numpy -> scipy -> librosa` のように見える。しかし実際には、各段階で観察できる結果を決めるほうがよい。

| 段階 | 主なライブラリ | 観察する対象 | 到達目標 |
|---|---|---|---|
| 1 | NumPy | 配列、shape、dtype | 音声をサンプル列として扱える |
| 2 | soundfile | ファイル、sr、channels | 元データの形式を確認できる |
| 3 | Matplotlib | 波形 | 時間軸つきで異常や構造を見られる |
| 4 | NumPy/SciPy | FFT、周波数ビン | 単一区間のスペクトルを読める |
| 5 | SciPy/Matplotlib | STFT、スペクトログラム | 時間変化する周波数成分を読める |
| 6 | librosa | メル、MFCC、記述子 | タスク向け特徴量を抽出できる |

この順番なら、特徴量が「音から直接出てくる魔法の値」ではなく、波形から時間窓、スペクトル、スケール変換、集約を通って作られる値だと理解しやすい。

### 音声分析の最初の罠は「サンプリング周波数の暗黙変換」

音声ファイルを読むとき、`sr` は単なるメタデータではない。`sr` が変わると、同じ配列長でも秒数が変わり、同じFFTビンでも対応する周波数が変わる。`librosa.load()` は便利だが、既定引数のままだと分析用にサンプリング周波数を揃える設計になっているため、元ファイル確認には `soundfile.read()` や `librosa.load(..., sr=None)` を使う意識が必要である[2][6]。

### FFTとSTFTは「何を捨てて何を見るか」が違う

1本のFFTは、選んだ区間全体の周波数成分を見る。時間変化は失われる。一方、STFTは短い区間ごとにFFTを行うため、時間変化を見られるが、窓長によって時間分解能と周波数分解能のトレードオフが生じる[4]。この違いを理解してからスペクトログラムを見ると、縦筋、横筋、にじみ、低域の太さ、高域ノイズの意味を読みやすくなる。

### librosaの特徴量は「目的別の要約」である

メルスペクトログラムは、人間の周波数知覚に寄せた周波数軸の集約であり、MFCCはさらにスペクトル包絡を低次元で表す特徴量として使われる。スペクトル重心は明るさに関係しやすいが、音色そのものを完全に説明する値ではない。既存ノート [[スペクトル重心と音色記述子]] と合わせて読むと、単一特徴量に過剰な意味を持たせない態度を取りやすい。

### 可視化は検算である

`matplotlib` は最後の飾りではない。波形、FFT、STFT、メルスペクトログラム、MFCCを描くことで、shapeの向き、時刻軸、周波数軸、dB変換、カラースケールの誤りに気づける。特にスペクトログラムでは、`origin='lower'`、`aspect='auto'`、周波数軸の単位、カラーバーの意味を確認する。

## 信頼できるソースの読み方

このテーマでは、一次資料の優先順位を次のように置く。

1. ライブラリ公式ドキュメント: 引数、戻り値、shape、既定値、バージョン差分を確認するための一次資料。NumPy、SciPy、soundfile、librosa、Matplotlibはここを最優先にする[1][2][3][4][5][6]。
2. ライブラリ論文: そのライブラリが何を目的に設計されたか、研究・教育でどう位置づけられたかを見る。NumPy、SciPy、librosa、Matplotlibには引用可能な代表論文がある[1][4][5][6]。
3. 標準的な信号処理論文・教科書: FFTやSTFTの理論背景を確認する。FFTについてはCooley and Tukeyの古典論文が代表的な一次文献である[10]。
4. 日本語教材: 初学者向けの説明順、用語の訳語、演習環境を確認する。根拠の最終確認には公式ドキュメントへ戻る。

避けるべき読み方は、個別ブログのコードだけを写して、`sr`、`n_fft`、`hop_length`、窓関数、dB変換、モノラル化の既定値を確認しないことである。日本語記事は導入に便利だが、APIの正確な仕様は公式ドキュメントで確認する。

## 日本語ソースで確認した点

NumPy公式の日本語「NumPyの学び方」は、公式ドキュメントへの導線と、NumPyプロジェクトによる学習資料・コミュニティ教材を整理している[7]。日本語で始める場合でも、最終的には公式英語ドキュメントのAPI説明に戻るのがよい。

コロナ社の『ディジタル音響信号処理入門 - Pythonによる自主演習 -』は、日本音響学会編の音響入門シリーズで、Google Colaboratoryを用いて音響信号処理を一通り行うことを掲げている[8]。音響信号処理としてPythonを学ぶ流れの日本語教材として信頼度が高い。

京都大学の「計算機科学実験及演習4 音響信号処理」は、Pythonで音声信号や音楽音響信号に対する信号処理を学ぶ演習として公開されている[9]。大学演習資料として、波形処理から音声認識・音楽アプリケーションへつなぐ学習文脈を確認できる。

日本語Web記事にもlibrosaやメルスペクトログラムの導入は多い。ただし、個別記事は更新日、著者の専門性、公式ドキュメントへの参照、コードの再現性に差があるため、このノートでは参考程度にとどめ、主要根拠には置かない。

## 限界と未解決問題

- このノートは学習順の整理であり、各ライブラリの完全なAPI一覧ではない。
- `librosa`、`SciPy`、`NumPy` はバージョンにより既定値や推奨APIが変わる。実行時にはローカル環境のバージョンと公式ドキュメントの対象バージョンを合わせる必要がある。
- MP3などの圧縮音源、動画音声、ストリーミング入力、リアルタイム処理は扱っていない。
- 機械学習向けの特徴量標準化、データ拡張、訓練・検証分割、評価指標は別ノートが必要である。
- 音楽分析と音声認識では、同じ特徴量でも前処理や評価方法が異なる。たとえばテンポ推定、ピッチ推定、話者認識、環境音分類は同じ「音声分析」でも別タスクとして設計する必要がある。

## 次に学ぶべき概念

- サンプリング定理
- 量子化とビット深度
- PCMと浮動小数点音声
- FFTサイズと周波数分解能
- 窓関数とスペクトル漏れ
- STFTとhop length
- 振幅スペクトル、パワースペクトル、PSD
- dB変換とラウドネス
- メル尺度とメルフィルタバンク
- MFCC
- スペクトル重心、RMS、ゼロ交差率
- クロマ特徴量
- ピッチ推定と基本周波数
- オンセット検出
- 特徴量の正規化と再現性管理

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「分析・実装」または「信号処理」系の入口に、本ノート `Pythonで音声分析を学ぶ道筋` を追加する候補。
- 既存ノート [[時間領域と周波数領域の考え方]]、[[FFTライブラリとリアルタイム利用]]、[[スペクトル重心と音色記述子]] への橋渡しノートとして置く候補。
- 将来「Python実装」カテゴリを作る場合、本ノートを親ノートにし、`soundfile`、`SciPy STFT`、`librosa特徴量`、`Matplotlib可視化` の子ノートを追加する候補。

## 参考文献

[1] NumPy Developers. `numpy.ndarray` official documentation. 公式URL: https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html ; Harris, C. R. et al. "Array programming with NumPy." *Nature* 585, 357-362, 2020. DOI: https://doi.org/10.1038/s41586-020-2649-2

[2] python-soundfile documentation. "python-soundfile 0.13.1 documentation." 公式URL: https://python-soundfile.readthedocs.io/

[3] NumPy Developers. "Discrete Fourier Transform (`numpy.fft`)." NumPy official documentation. 公式URL: https://numpy.org/doc/stable/reference/routines.fft.html

[4] SciPy Developers. "Signal Processing (`scipy.signal`)." SciPy official tutorial and `ShortTimeFFT` documentation. 公式URL: https://docs.scipy.org/doc/scipy/tutorial/signal.html ; Virtanen, P. et al. "SciPy 1.0: fundamental algorithms for scientific computing in Python." *Nature Methods* 17, 261-272, 2020. DOI: https://doi.org/10.1038/s41592-019-0686-2

[5] Matplotlib Developers. `matplotlib.pyplot.specgram` official documentation. 公式URL: https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.specgram.html ; Hunter, J. D. "Matplotlib: A 2D Graphics Environment." *Computing in Science & Engineering* 9(3), 90-95, 2007. DOI: https://doi.org/10.1109/MCSE.2007.55

[6] librosa Developers. "Feature extraction" and "Core IO and DSP." librosa 0.11.0 official documentation. 公式URL: https://librosa.org/doc/latest/feature.html ; https://librosa.org/doc/latest/core.html ; McFee, B. et al. "librosa: Audio and Music Signal Analysis in Python." Proceedings of the 14th Python in Science Conference, 2015. DOI: https://doi.org/10.25080/Majora-7b98e3ed-003

[7] NumPy. "NumPyの学び方." 公式URL: https://numpy.org/ja/learn/

[8] 日本音響学会 編, 小澤賢司 著. 『ディジタル音響信号処理入門 - Pythonによる自主演習 -』コロナ社, 2022. 公式URL: https://www.coronasha.co.jp/np/isbn/9784339013108/

[9] 京都大学 計算機科学実験及演習4. "音響信号処理." 公式URL: https://www.sap.ist.i.kyoto-u.ac.jp/members/inoue/le4-audio/

[10] Cooley, J. W. and Tukey, J. W. "An Algorithm for the Machine Calculation of Complex Fourier Series." *Mathematics of Computation* 19(90), 297-301, 1965. DOI: https://doi.org/10.1090/S0025-5718-1965-0178586-1

## 更新ログ

- 2026-04-29: 初版作成。NumPy、SciPy、soundfile、librosa、Matplotlibの公式資料と日本語教材を確認し、音声分析の学習順として整理。
