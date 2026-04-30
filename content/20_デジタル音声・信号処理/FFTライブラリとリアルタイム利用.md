---
title: "FFTライブラリとリアルタイム利用"
description: "FFTサイズ、窓、レイテンシ、FFTW/KissFFT/vDSP、リアルタイム安全性を、音声処理実装の観点から整理する。"
aliases:
  - "FFTライブラリ"
  - "リアルタイムFFT"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - topic/DSP
  - topic/real-time
research_question: "FFTサイズ、窓、レイテンシ、FFTW/KissFFT/vDSP、リアルタイム安全性は、音声プラグインやリアルタイム音声処理でどのように設計判断へつながるのか。"
source_policy: "FFT/STFTと窓は査読論文・公開教科書・日本音響学会誌を優先し、FFTW/KissFFT/vDSPは各公式資料を一次資料として扱い、リアルタイム安全性は音声API公式資料と定評ある専門家解説で補強した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# FFTライブラリとリアルタイム利用

## このノートの問い

音声プラグインやリアルタイム解析でFFTを使うとき、FFTサイズ、窓、ホップ、レイテンシ、ライブラリ選択、メモリ確保、スレッド安全性をどう整理すればよいか。特に FFTW、KissFFT、Apple vDSP を比較し、リアルタイム音声コールバックで安全に使うための境界を確認する。

## 先に要点

- FFTサイズ $N$ は周波数ビン間隔 $\Delta f=f_s/N$ を決めるが、窓長が長いほど時間応答とアルゴリズム遅延は大きくなりやすい。音声処理では「細かい周波数分解能」と「短い反応時間」を同時に最大化できない[1][2]。
- 窓はスペクトル漏れ、主ローブ幅、側ローブ、再合成条件を決める。Hann/Hamming/Blackman系は矩形窓より漏れを抑えやすいが、周波数分解能や振幅補正には注意が必要である[1][9]。
- STFT系処理の実時間レイテンシは、単なるオーディオバッファサイズだけでなく、解析窓長、ホップサイズ、look-ahead、逆FFT後のoverlap-add待ちを含めて見積もる必要がある[2][10]。
- FFTWは高性能で任意サイズに強いが、プラン作成は重く、plannerは通常の音声コールバック内で呼ぶものではない。FFTW公式マニュアルも `fftw_execute` 以外の多くのルーチン、特にplannerのスレッド安全性に注意を求めている[3][4]。
- KissFFTは小さく組み込みやすいBSD系ライセンスのC実装で、コアはstatic dataを使わずthread-safeと説明される。ただし `kiss_fft_alloc` や一部条件の一時バッファ確保は、リアルタイム前に済ませるべきである[5]。
- vDSP/AccelerateはApple環境で強い選択肢で、FFT/DFT、窓生成、ベクトル演算がCPU向けに最適化されている。Apple公式資料は、可能なら柔軟なDFT APIを使い、可能な場合は内部でFFTへ切り替えると説明している[6]。
- リアルタイム安全性の基本は、音声コールバック内でmalloc/free、ロック、ファイルI/O、プラン作成、ログ出力など、時間上限が読めない処理を避けることである[7][8]。

## 背景

FFTは、スペクトラム表示、チューナー、ピッチ検出、フェーズボコーダー、コンボリューション、スペクトルゲート、ノイズ除去などで使われる。既存ノートの [[スペクトル処理プラグインの仕組み]] や [[フェーズボコーダーの基礎]] は、FFTを使った分析・加工の側を扱っている。このノートでは、その下にある「どのFFTを、どのサイズで、どのタイミングで呼ぶか」を実装寄りに整理する。

制作ツールでは、FFTは平均的に速いだけでは不十分である。音声コールバックは決まった締切で次のバッファを返す必要があり、1回だけ遅れてもクリックやドロップアウトになる。したがって、FFTライブラリのベンチマーク性能だけでなく、初期化時のプラン作成、内部メモリ確保、スレッド安全性、ライセンス、対象プラットフォームを一緒に見る必要がある。

## 基本概念

### FFTサイズとビン間隔

サンプリング周波数を $f_s$、FFTサイズを $N$ とすると、DFTのビン間隔は次で見積もれる。

$$
\Delta f = \frac{f_s}{N}
$$

48 kHzで $N=1024$ なら約46.9 Hz、$N=4096$ なら約11.7 Hzである。低域の音程や細いハムノイズを見るには大きな $N$ が有利だが、窓が長くなるほど短いトランジェントの時刻は曖昧になる[1][9]。

### 窓とホップ

STFTでは、入力を長さ $N$ のフレームに切り、窓 $w[n]$ を掛け、ホップ $H$ サンプルごとにFFTする。

$$
X_m[k] = \sum_{n=0}^{N-1} x[n+mH]w[n]e^{-j2\pi kn/N}
$$

窓はフレーム端の不連続を抑え、スペクトル漏れを制御する。Harrisの古典的レビューは、窓の主ローブ幅、側ローブ、検出能力を比較する基礎資料である[1]。音声の再合成を伴う場合は、窓とホップがoverlap-addで一定になるか、または解析窓・合成窓の組み合わせが適切かを確認する必要がある[2][10]。

### レイテンシ

リアルタイムSTFT処理では、DAWやドライバのバッファ時間に加えて、分析フレームが埋まるまでの待ち時間、中央寄せ窓なら半窓分の遅れ、処理後のoverlap-addのための待ち時間が加わる。単純な目安として、因果的に直近 $N$ サンプルを使う解析なら、少なくとも窓長に近い時間スケールの遅れを意識する。48 kHzで2048サンプルは約42.7 msであり、演奏モニター用途では無視できない。

FFTを小さくしてホップを短くすると反応は速くなるが、同じ時間あたりのFFT回数は増える。たとえば $H=N/4$ の75% overlapでは、1秒あたり $f_s/H$ 回のFFTを処理する。CPU負荷はFFTサイズだけでなく、overlap率、チャンネル数、逆FFTの有無、後段のビン処理にも依存する。

## 主要論点

### 1. FFTWは高性能だが、プラン作成をリアルタイム経路に置かない

FFTWは任意サイズ・多次元・実数/複素DFTに対応し、実行環境へ適応するplannerを持つ高性能ライブラリである。FFTW3の設計論文は、ハードウェアに適応するDFT実装が手書き最適化ライブラリと競争できることを示している[3]。

ただし、この強さはplannerに由来する。FFTW公式マニュアルでは、`FFTW_MEASURE`、`FFTW_PATIENT`、`FFTW_EXHAUSTIVE` などのプラン作成は実測を含み、時間がかかり得る。wisdomを保存・再利用すれば起動時の計画を軽くできるが、それでも音声コールバック中にプランを作る設計は避けるべきである[4]。

さらに、FFTW公式のthread safety説明では、基本的にthread-safeなのは `fftw_execute` とnew-array execute系であり、plannerは共有データを扱うため同時呼び出しに注意が必要とされる[4]。プラグイン実装では、prepare/init段階で必要なサイズのplanを作り、audio threadでは既存planを実行するだけにするのが基本である。

実務上の注意:

- `prepareToPlay` や初期化スレッドでplan、入出力バッファ、窓、作業領域を作る。
- サンプルレートやFFTサイズ変更時は、音声停止中または非リアルタイム側で再初期化する。
- wisdomを使うなら、対象CPU・FFTサイズ・フラグを変えたときの再計測を管理する。
- ライセンスはGPL系または商用ライセンスなので、クローズドソース製品では配布形態を事前に確認する。

### 2. KissFFTは単純さと組み込みやすさが強み

KissFFTは「Keep It Simple」を掲げる小さなC FFTライブラリで、READMEは、最高速を狙うのではなく、合理的に効率がよく、Cプログラムへ簡単に組み込め、float/double/fixed pointを選べる実装だと説明している[5]。コアはmixed-radixのout-of-place FFTで、optimized butterfliesは2,3,4,5に対応する[5]。

KissFFTの基本APIは、`kiss_fft_alloc` で設定とtwiddle factorを用意し、ループ内で `kiss_fft(cfg, in, out)` を呼び、最後にfreeする形である[5]。この構造はリアルタイム設計に向いている。つまり、`cfg` を初期化時に確保しておけば、audio threadでは単純な実行だけにできる。

ただし、READMEは、入力と出力バッファが同じ場合には一時バッファが作られること、`kiss_fft_alloc` がメモリを確保することも示している[5]。したがって、KissFFTでも「ライブラリが小さいからaudio threadで初期化してよい」とはならない。in-place風の使い方や可変サイズのオンデマンド生成は、実装コードで内部確保の有無を確認し、必要ならあらかじめ作業領域を持つ。

実務上の注意:

- 高性能より、移植性、コードサイズ、理解しやすさ、ライセンスを優先する場合に向く。
- FFTサイズを2,3,5の因数に寄せると有利になりやすい。
- `kiss_fft_alloc`、real FFT用cfg、作業バッファは非リアルタイム側で用意する。
- FFTWやvDSPほどのプラン最適化は期待しない。

### 3. vDSPはAppleプラットフォームなら第一候補になりやすい

Apple AccelerateのvDSPは、FFT/DFT、窓、畳み込み、ベクトル演算などを提供するDSP向けライブラリである[6]。Apple公式のFast Fourier transforms資料は、可能ならDFT APIを使うこと、vDSPのDFTルーチンは可能な場合にFFTへ切り替えること、FFT/DFTのデータ packing に注意することを示している[6]。

Apple専用アプリやAudio Unitでは、vDSPは依存関係を増やさず、CPUごとの最適化もApple側に任せやすい。窓生成も `vDSP.window` / `formWindow` 系で扱えるため、FFT前後のベクトル処理まで同じ枠組みに置ける[6]。

注意点は、Apple専用であること、Swift overlayの配列返却APIは便利だがリアルタイム経路では新規配列生成を避けるべきこと、setup作成やバッファ変換を事前に済ませるべきことだ。C APIでもSwift APIでも、audio thread内では既存setupと既存メモリへ書き込む形を選ぶ。

実務上の注意:

- macOS/iOS専用なら性能・保守・配布面で有利。
- Swiftの高水準APIは割り当てを隠す場合があるので、リアルタイム経路ではin-place/result buffer型APIを選ぶ。
- DFT/FFT setup、split-complexバッファ、窓配列を初期化時に確保する。
- クロスプラットフォーム製品では、vDSPをApple backend、KissFFT/FFTW等を他OS backendとして抽象化する設計が現実的である。

### 4. リアルタイム安全性は「FFTが速いか」以前の条件である

PortAudio公式ドキュメントは、コールバック内でメモリ割り当て、ファイルI/O、コンテキストスイッチ、長時間かかる可能性のある処理を避けるべきだと説明している[7]。Ross Bencinaのリアルタイム音声プログラミング解説も、malloc/free、printf、mutex lock、sleep、waitなどをaudio callbackで避けるべき代表例として整理している[8]。

FFT利用に引き寄せると、危険なのは次の処理である。

- FFT plan/setup/cfgをaudio threadで作る。
- FFTサイズ変更のたびに作業バッファをnew/mallocする。
- GUIスレッドと共有するスペクトラム配列をmutexで直接守る。
- FFT結果を毎callbackでログ出力する。
- ファイルからIRや窓係数をcallback中に読む。
- FFTW plannerを複数プラグインインスタンスから無調整に同時実行する。

安全寄りの構成は、初期化時にすべての候補サイズを準備し、audio threadではロックフリーまたはsingle-writer/single-readerのリングバッファで解析結果をGUIへ渡し、UI変更は次の安全な境界で反映する形である。FFTサイズをユーザーが変えるUIでは、即座にaudio threadで再構築せず、非リアルタイム側で新しい処理状態を作ってからアトミックに差し替える。

### 5. ライブラリ選択は用途で分ける

単純な結論はない。大まかな判断は次のようになる。

| 用途 | 有力候補 | 理由 | 注意点 |
|---|---|---|---|
| Apple専用のAudio Unit / iOSアプリ | vDSP | OS同梱、最適化、窓・ベクトル処理も揃う | Apple以外では使えない。高水準APIの割り当てに注意 |
| クロスプラットフォーム商用プラグイン | KissFFT / 独自backend / 商用FFT | ライセンスと組み込みやすさ | 最高速ではない。大規模FFTや多数チャンネルは検証が必要 |
| 研究・オフライン解析・GPL互換ツール | FFTW | 高性能、任意サイズ、wisdom | planner、thread safety、ライセンス、配布条件 |
| 教材・小規模組み込み | KissFFT | コードが小さく理解しやすい | 実行性能と内部確保条件を実測する |
| 大規模コンボリューション/高負荷処理 | FFTW / vDSP / ベンダーFFT | 最適化が効く | 初期化・再構築を非リアルタイム化する |

どのライブラリでも、最終判断は「対象FFTサイズ、サンプルレート、チャンネル数、overlap率、同時インスタンス数、CPU、最悪時負荷」を測る必要がある。ベンチマークは平均時間だけでなく、最悪時間、初回実行時間、サイズ変更時の時間、メモリ確保の有無を見る。

## 信頼できるソースの読み方

FFT/STFTの理論は、Harrisの窓関数レビュー、Julius O. Smithの公開教科書、日本音響学会誌のSTFT解説を軸にする[1][2][9][10]。ライブラリ仕様は、FFTW公式マニュアル、KissFFT公式README、Apple Developer Documentationを一次資料として読む[4][5][6]。リアルタイム安全性は、音声API公式資料を優先し、Bencinaのような実装者向け解説で実務上の落とし穴を補う[7][8]。

個人ブログやベンチマーク記事は有用だが、CPU、コンパイラ、SIMD、FFTサイズ、メモリアラインメント、スレッド数で結果が変わる。一般化する前に、自分のターゲット構成で測定する必要がある。

## 日本語ソースで確認した点

日本語では、小野順貴「短時間フーリエ変換の基礎と応用」が、音響信号では周波数構造が時間変化するためSTFTが広く使われること、Hamming/Hann/Blackmanなどの分析窓が使われることを整理している[9]。また矢田部浩平のSTFT入門連載は、離散STFT、再構成、窓関数を日本語で確認できる学会誌資料として有用である[10]。

一方、FFTW/KissFFT/vDSPのリアルタイム利用については、日本語の信頼できる一次資料が限られる。したがって、ライブラリ仕様とthread safetyは英語公式資料で確認し、日本語資料はSTFT・窓・音響信号処理の基礎確認として使った。

## 限界と未解決問題

- FFTライブラリの性能は環境依存が大きい。ここでは設計判断を整理したが、実装時はターゲットCPUとビルド設定で実測が必要である。
- 商用プラグインでは、ライブラリのライセンス、静的リンク、動的リンク、GPL互換性、App Store配布条件を別途確認する必要がある。
- GPU FFTやMetal Performance Shaders、Intel oneMKL、IPP、PFFFT、PocketFFTなどは扱っていない。低レイテンシ音声では転送待ちやスケジューリングも問題になるため、単純なFFT速度比較だけでは判断できない。
- 「リアルタイム安全」はライブラリ単体ではなく、呼び出し側のメモリ管理、スレッド間通信、UI連携、サイズ変更設計まで含む性質である。

## 次に学ぶべき概念

- STFTと逆STFT
- 窓関数の主ローブ・側ローブ
- COLA/NOLA条件
- overlap-add / overlap-save
- FFT畳み込み
- real FFTとcomplex FFT
- FFTW wisdomとplanner flags
- split-complex表現
- ロックフリーリングバッファ
- リアルタイム安全なメモリ管理
- SIMDとメモリアラインメント

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「分析・実装」へ、本ノート「FFTライブラリとリアルタイム利用」を追加候補とする。
- [[バッファサイズ・レイテンシ・リアルタイム処理]]、[[スペクトル処理プラグインの仕組み]]、[[フェーズボコーダーの基礎]] の中間に置くと、理論、実装、リアルタイム制約をつなげやすい。
- 将来「DSP実装」系MOCを分ける場合、本ノートをFFT/STFT実装の入口ノートにする候補。

## 参考文献

[1] Harris, F. J. (1978). "On the Use of Windows for Harmonic Analysis with the Discrete Fourier Transform." Proceedings of the IEEE, 66(1), 51-83. https://doi.org/10.1109/PROC.1978.10837

[2] Smith, Julius O. *Spectral Audio Signal Processing*. CCRMA, Stanford University / W3K Publishing. https://ccrma.stanford.edu/~jos/sasp/

[3] Frigo, M., & Johnson, S. G. (2005). "The Design and Implementation of FFTW3." Proceedings of the IEEE, 93(2), 216-231. https://doi.org/10.1109/JPROC.2004.840301

[4] FFTW. "FFTW 3.3.10 Manual: Planner Flags, Words of Wisdom, Thread safety." https://www.fftw.org/fftw3_doc/

[5] Borgerding, M. "KISS FFT." GitHub README. https://github.com/mborgerding/kissfft

[6] Apple. "Accelerate / vDSP / Fast Fourier transforms / Discrete Fourier transforms." Apple Developer Documentation. https://developer.apple.com/documentation/accelerate/fast-fourier-transforms

[7] PortAudio. "portaudio.h File Reference." PortAudio V19 Documentation. https://portaudio.com/docs/v19-doxydocs/portaudio_8h.html

[8] Bencina, R. (2011). "Real-time audio programming 101: time waits for nothing." https://www.rossbencina.com/code/real-time-audio-programming-101-time-waits-for-nothing

[9] 小野順貴 (2016). 「短時間フーリエ変換の基礎と応用」日本音響学会誌, 72(12), 764-769. https://doi.org/10.20697/jasj.72.12_764

[10] 矢田部浩平 (2021). 「短時間フーリエ変換入門：離散信号の時間周波数解析の理論と実装 第四回：信号の再構成と窓関数」日本音響学会誌, 77(7), 463-470. https://doi.org/10.20697/jasj.77.7_463

## 更新ログ

- 2026-04-29: 初版作成。FFTサイズ、窓、レイテンシ、FFTW/KissFFT/vDSP、リアルタイム安全性を整理し、既存ノートへの確認済みリンクとMOC更新候補を追加。
