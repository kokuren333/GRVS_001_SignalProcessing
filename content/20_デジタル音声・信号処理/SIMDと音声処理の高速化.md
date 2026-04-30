---
title: "SIMDと音声処理の高速化"
description: "SSE/AVX/NEON、ベクトル化、メモリアラインメント、SoA/AoS、分岐削減をDSP実装目線で整理する。"
aliases:
  - "SIMDと音声処理の高速化"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/DSP
  - topic/SIMD
research_question: "SSE/AVX/NEON、ベクトル化、メモリアラインメント、SoA/AoS、分岐削減をDSP実装目線でどう整理すればよいか。"
source_policy: "Intel/Arm/Apple/LLVM/GCC/JUCEなどの公式資料を優先し、日本語ではArm公式日本語ページとC++日本語リファレンスを補助資料として確認した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# SIMDと音声処理の高速化

## このノートの問い

音声DSP実装でSIMDを使うとき、SSE/AVX/NEONの命令セット名だけを覚えても速いコードにはならない。実際には、どのループをベクトル化するか、サンプル配列をどう並べるか、アラインメントをどう保証するか、分岐や状態依存をどう減らすかが効く。このノートでは、プラグインやリアルタイム音声処理のバッファ単位実装を想定し、SIMD最適化の判断軸を整理する。

## 先に要点

- SIMDは「1命令で複数データ」を同じ演算に通す仕組みで、ゲイン、ミックス、クリップ、畳み込みの一部、FFT前後の配列演算、複数チャンネル同型処理のような、独立したサンプル列に強い[1][3]。
- x86ではSSEが128bit、AVX/AVX2が主に256bit、AVX-512が512bit幅のベクトルを扱う。ArmではNEONが128bitベクトルを中心に、整数・浮動小数点のPacked SIMDを提供する[1][3][4]。
- DSP実装では、手書きintrinsicsだけでなく、コンパイラ自動ベクトル化、vDSP/Accelerate、JUCE `dsp::SIMDRegister` のような抽象化、xsimd系のラッパーを用途ごとに選ぶ[5][6]。
- メモリがボトルネックなら命令幅を広げても速くならない。連続アクセス、キャッシュに乗る作業セット、適切なアラインメント、AoSからSoAへの変換が重要になる[2][7]。
- 分岐の多いサンプル単位処理はSIMD化しにくい。しきい値処理はマスク、`min/max`、選択命令、テーブル化、ブロック単位の事前判定などで分岐を減らす設計にする[2][8]。
- IIRフィルタの1本の時系列依存、ディレイフィードバック、逐次状態を持つ非線形処理は「時間方向のSIMD」より「チャンネル方向」「ボイス方向」「複数フィルタ並列」のSIMDを検討する。

## 背景

リアルタイム音声処理では、1コールバック内で与えられたサンプル数を期限内に処理しきる必要がある。バッファが64 samplesや128 samplesのように小さい場合、スレッド追加による並列化は同期コストやリアルタイム安全性の問題を起こしやすい。そのため、単一スレッド内で同じ演算を複数サンプルへまとめて適用できるSIMDは、音声DSPと相性がよい。

ただし、SIMDは「すべてのDSPを自動的に速くする機能」ではない。たとえば単純なゲイン処理

```text
out[i] = gain * in[i]
```

は隣接サンプル間の依存がなく、ベクトル化しやすい。一方、典型的なIIRフィルタ

```text
y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2] - a1*y[n-1] - a2*y[n-2]
```

は `y[n]` が過去の出力に依存するため、単純に時間方向へ4サンプルずつ並列化するのは難しい。この場合は、左右チャンネル、複数ボイス、複数バンド、複数独立ストリームを同時に処理するデータ配置へ設計を寄せる。

## 基本概念

### SIMD、SSE/AVX/NEON

SIMDはSingle Instruction Multiple Dataの略で、同じ命令を複数の要素へ同時に適用する実行モデルである。IntelのIntrinsics GuideはSSE、AVX、AVX2、AVX-512などのintrinsicsを検索でき、各命令の対応ISA、疑似コード、レイテンシ/スループット情報を確認する入口になる[1]。Arm NEONはCortex-A/Cortex-R系で使われるAdvanced SIMD拡張で、Arm公式資料では音声・映像処理などの信号処理を高速化できる用途として説明されている[3][4]。

`float` 音声サンプルなら、128bit幅では4要素、256bit幅では8要素、512bit幅では16要素を同時に扱える。ただし実効性能は、ロード/ストア、キャッシュ、依存関係、命令スループット、CPU周波数制御、AVX利用時のクロック低下などに左右される。

### Intrinsics、自動ベクトル化、ライブラリ

SIMD利用には大きく3つの層がある。第1に、C/C++ループをコンパイラに自動ベクトル化させる方法。LLVM/ClangにはLoop VectorizerとSLP Vectorizerがあり、ループを複数反復まとめる方法と、直線的なスカラー演算をベクトルへ束ねる方法がある[8]。GCCも `-ftree-vectorize` や `-ftree-slp-vectorize` による自動ベクトル化を提供し、依存関係、連続アクセス、アラインメントなどが成否に関わる[9]。

第2に、`_mm_add_ps`、`_mm256_mul_ps`、`vaddq_f32` のようなintrinsicsを直接使う方法。命令選択を制御しやすいが、x86/Armごとの分岐、端数処理、アラインメント、CPU機能判定を自分で扱う必要がある[1][3]。

第3に、Accelerate/vDSPやJUCE `dsp::SIMDRegister` のようなライブラリ抽象を使う方法。Apple vDSPはFFT、畳み込み、biquad、ベクトル算術などのDSP関数を含む[5]。JUCEの `SIMDRegister` はプラットフォームのネイティブSIMDレジスタを包む型で、アラインメント不足はクラッシュまたは非常に遅いコードにつながると明記している[6]。

### アラインメント

SIMDロード/ストアでは、アドレスがベクトル幅に合っていると効率がよい。古いSSE系では16-byte aligned load/storeの制約が特に目立ち、IntelのSSE intrinsics資料も `__m128` としてロード/ストアする浮動小数点データは一般に16-byte alignedである必要があると説明する[2]。現代CPUではunaligned loadが許容される場面も多いが、キャッシュラインまたぎ、ページまたぎ、古い命令、抽象ライブラリの前提によってコストや安全性が変わる。

C++17の `std::aligned_alloc` は指定アラインメントでメモリ確保する標準APIだが、サイズがアラインメントの整数倍である必要があり、Visual C++では `_aligned_malloc` 相当を使う必要があるという実装差がある[10]。音声プラグインでは、ホストから渡されるバッファのアラインメントを勝手に仮定せず、フレームワーク資料や実測、必要なら一時作業バッファで保証する。

### SoAとAoS

AoS（Array of Structures）は、たとえば `struct Voice { float phase, freq, amp; } voices[N];` のように1個体の属性を近くに置く。SoA（Structure of Arrays）は `phase[N]`、`freq[N]`、`amp[N]` のように属性ごとに連続配列にする。SIMDでは同じ属性に同じ演算をかけることが多いため、SoAのほうが連続ロードしやすい。

Intelのベクトル化ガイドラインは、3成分構造体のAoSよりも3本の独立配列を使うSoAのほうが、依存関係を避け、SIMDユニットを使い切りやすい例を示している[7]。音声では、ステレオのinterleaved buffer `LRLRLR...` はAoSに近く、チャンネル別 `LLLL...` / `RRRR...` はSoAに近い。単純なチャンネル別処理は非インターリーブのほうがSIMD化しやすいが、ステレオ相互処理や外部APIの形式によって変換コストも評価する。

## 主要論点

### 1. 音声DSPでSIMD化しやすい処理

SIMD化しやすいのは、サンプルごとの独立性が高く、同じ演算を連続配列へかける処理である。例として、ゲイン、フェード、ドライ/ウェットミックス、DCオフセット除去の一部、波形のスケーリング、クリップ、RMS/ピーク検出の前段、FFT後の複素配列演算、FIR畳み込み、複数ボイスのオシレータ更新などがある。

典型的な式は次のようになる。

```text
out[i] = dry * in[i] + wet * fx[i]
```

この式はロード2本、乗算2本、加算1本、ストア1本であり、FMAが使える環境では `dry*in + wet*fx` を少ない命令にまとめられる可能性がある。Intel Intrinsics GuideではFMA、AVX2、AVX-512など命令セットごとのintrinsicsを確認できるため、対象CPUに応じて使える命令を切り分ける[1]。

### 2. 時間方向に無理にベクトル化しない

IIR、状態変数フィルタ、フィードバックディレイ、コンプレッサーのエンベロープフォロワーなどは、現在サンプルが前サンプルの状態に依存する。このような処理を時間方向にSIMD化しようとすると、依存をほどくための式変形やprefix演算が必要になり、単純なSIMD化より複雑になる。

実装目線では、次の順で考えるのが現実的である。

- まず独立サンプル処理、配列変換、ミックス、メータリングなどをSIMD化する。
- IIRやフィードバック系は、チャンネル、ボイス、バンド、フィルタインスタンスを横に並べてSIMD化できないか検討する。
- 1本のモノラル時系列を無理にSIMD化するより、スカラーでも分岐・メモリ・denormal対策を詰める。

### 3. アラインメントは「速さ」だけでなく「前提条件」

JUCE `SIMDRegister` は、ポインタとして使う場合にメモリがSIMD演算に十分アラインされている必要があり、不足するとクラッシュや非常に遅いコードにつながると説明している[6]。IntelのSSE資料も、`__m128` ロード/ストアでは16-byte alignmentを重要な注意点として挙げる[2]。

音声プラグイン実装では、次を分ける。

- ホストから渡された入力/出力バッファ: アラインメントを確認する。仮定しない。
- 自前の作業バッファ: `std::aligned_alloc`、フレームワークのaligned allocator、`HeapBlock`系APIなどで保証する。
- 端数処理: ベクトル幅で割り切れない末尾はスカラー処理、マスク処理、またはゼロパディングした作業バッファで処理する。

### 4. SoA/AoSはAPI境界と内部表現を分けて考える

DAWや音声APIは、非インターリーブのチャンネルバッファを渡すことも、インターリーブ形式を使うこともある。内部DSPでは、SIMDしやすいSoAに寄せ、API境界で変換するほうが速い場合がある。ただし、バッファ長が短い、処理が軽い、変換が毎回必要、キャッシュに乗らない、といった条件では変換コストが勝つ。

たとえばポリフォニックシンセでは、ボイスごとに `phase/frequency/gain/envelope` を構造体にまとめるとコードは読みやすい。しかし、全ボイスの位相をまとめて進める、全ボイスのエンベロープをまとめて更新する、という処理ではSoAのほうがSIMD化しやすい。Intelのガイドラインが示すように、同じ成分を連続配列として持つことはSIMD幅を使い切る助けになる[7]。

### 5. 分岐削減は音質仕様とセットで考える

サンプル単位の `if` はSIMD化の障害になりやすい。クリッパーなら

```text
if (x > 1) x = 1;
else if (x < -1) x = -1;
```

よりも、ベクトル化しやすい `min(max(x, -1), 1)` の形にする。ゲート、コンプレッサー、ウェーブシェイパーも、分岐をマスク選択、連続関数、近似式、テーブル参照へ置き換えられる場合がある。LLVMのLoop Vectorizerはif-conversionやscatter/gatherなども扱うが、コストモデルが常に意図通りの判断をするとは限らない[8]。

ただし、分岐削減は音の仕様を変えうる。ハードクリップからソフトクリップへ変える、しきい値で状態を切り替えるゲートを連続関数にする、近似三角関数を使う、といった変更は、速さだけでなく歪み、ノイズ、位相、再現性の評価が必要である。

### 6. 自動ベクトル化を妨げる典型要因

GCCの自動ベクトル化資料では、依存関係、非連続アクセス、アラインメント、複数データ型、reductionなどがベクトル化可否の論点として整理されている[9]。DSPコードでは特に次が問題になる。

- 入出力ポインタが別領域か不明で、aliasingの可能性がある。
- strideが1でない、またはinterleavedでロード後のshuffleが多い。
- ループ内で関数呼び出し、仮想関数、例外、ロック、メモリ確保がある。
- `float` と `double`、整数と浮動小数点の変換が混ざる。
- サンプルごとに分岐し、分岐方向がランダムに近い。

自動ベクトル化を狙うなら、まず単純なループへ分け、`restrict`相当の情報、アラインメントヒント、固定長ブロック、連続配列、コンパイラの最適化レポートを使う。手書きSIMDに進む前に、コンパイラが生成したアセンブリやベクトル化診断を見る価値がある。

## 信頼できるソースの読み方

この分野では、一次資料の種類が複数ある。命令そのものはIntel Intrinsics Guide、Intel最適化資料、Arm ACLE/NEON Intrinsics Referenceを優先する[1][2][3]。ただし命令表は「何が使えるか」を示す資料であり、「どのDSP設計が速いか」を直接保証しない。

DSP実装のAPI選定では、Apple vDSPやJUCEのように実際の音声・DSP関数を提供する公式資料を読む[5][6]。自動ベクトル化についてはLLVM/GCCの公式資料を読み、コンパイラが何を得意・不得意にするかを確認する[8][9]。SoA/AoS、アラインメント、分岐削減の助言は、CPUベンダー資料とコンパイラ資料の両方にまたがるため、単一ブログのベンチマークだけで一般化しない。

## 日本語ソースで確認した点

Arm公式日本語ページでは、NEONがArm Cortex-A/Cortex-R向けのSIMD拡張で、音声・映像処理などの信号処理アルゴリズムを高速化できること、NEON対応ライブラリ、自動ベクトル化、intrinsics、アセンブリという複数の使い方があることを確認した[4]。

C++日本語リファレンスでは、`std::aligned_alloc` が指定アラインメントでメモリ確保するC++17 APIである一方、サイズがアラインメントの整数倍であること、Visual C++では標準関数としては利用できず `_aligned_malloc` 相当を使う必要があることを確認した[10]。これは、Windows向け音声プラグインで「標準C++だけでアラインメント確保を統一できる」と仮定しないための補助根拠になる。

日本語の個人ブログやQiita記事にもSIMD実装例はあるが、このノートでは中心根拠には置かなかった。命令仕様、アラインメント、コンパイラ挙動はCPU・コンパイラ・OS・ビルドフラグで変わるため、公式資料と実測を優先する。

## 限界と未解決問題

- SIMDの実効速度はCPU世代、OS、コンパイラ、ビルドフラグ、入力バッファ長、キャッシュ状態で変わる。この記事の判断軸はベンチマークの代替ではない。
- AVX2とNEONを同一ソースで保守する方法、runtime dispatch、fat binary、プラグイン配布時のCPU機能判定は別ノートで扱う必要がある。
- AVX-512は幅が広い一方、利用可能CPU、クロック、電力、DAWユーザー環境のばらつきがあるため、音声プラグインで常に最適とは限らない。
- 近似数学関数、fast-math、FTZ/DAZ、denormal対策は性能に効くが、数値再現性や音質仕様への影響を別途検証する必要がある。
- フィードバックを持つDSPの高度なSIMD化、たとえばIIRの複数サンプル並列化やpolynomial recurrencesは、このノートでは入口に留めた。

## 次に学ぶべき概念

- コンパイラの自動ベクトル化レポート
- `restrict`、alias analysis、strict aliasing
- メモリアラインメントとキャッシュライン
- SoA/AoS/AoSoA
- SIMD mask、blend、compare、select
- FMAと丸め誤差
- FIRと畳み込みのSIMD化
- IIRフィルタの並列化戦略
- runtime CPU dispatch
- denormal/subnormal、FTZ/DAZ

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「実装」系の項目に、本ノート「SIMDと音声処理の高速化」を追加候補とする。
- 既存ノートの `PCMオーディオと浮動小数点処理`、`バッファサイズ・レイテンシ・リアルタイム処理`、`Biquad EQの係数設計` から本ノートへの逆リンク候補を検討する。
- 将来「音声DSP実装」系MOCを作る場合、サンプル形式、リアルタイム処理、SIMD、denormal、プラグインSDKを入口ノートとして束ねる。

## 参考文献

[1] Intel. "Intel Intrinsics Guide." https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html

[2] Intel. "Writing Programs with Intel Streaming SIMD Extensions Intrinsics." Intel C++ Compiler Classic Developer Guide and Reference. https://www.intel.com/content/www/us/en/docs/cpp-compiler/developer-guide-reference/2021-8/writing-programs-with-sse-intrinsics.html

[3] Arm. "Arm Neon Intrinsics Reference." https://arm-software.github.io/acle/neon_intrinsics/advsimd.html

[4] Arm. "Arm Neon." Arm公式日本語ページ. https://www.arm.com/ja/technologies/neon

[5] Apple. "vDSP." Apple Developer Documentation. https://developer.apple.com/documentation/accelerate/vdsp-library

[6] JUCE. "juce::dsp::SIMDRegister<Type> Struct Template Reference." https://docs.juce.com/master/structjuce_1_1dsp_1_1SIMDRegister.html

[7] Intel. "Vectorization Programming Guidelines." Intel Fortran Compiler Developer Guide and Reference. https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2024-2/vectorization-programming-guidelines.html

[8] LLVM Project. "Auto-Vectorization in LLVM." LLVM 16.0.0 documentation. https://releases.llvm.org/16.0.0/docs/Vectorizers.html

[9] GNU Project. "Auto-vectorization in GCC." https://gcc.gnu.org/projects/tree-ssa/vectorization.html

[10] cpprefjp. "std::aligned_alloc(C++17)." https://cpprefjp.github.io/reference/cstdlib/aligned_alloc.html

## 更新ログ

- 2026-04-29: 初版作成。Intel/Arm/Apple/LLVM/GCC/JUCE資料と日本語ソースを確認し、SIMDをDSP実装目線で整理した。
