---
title: "オープンソース音声DSPライブラリ地図"
description: "JUCE、Faust、STK、libsamplerate、Rubber Band、aubio、librosaなどを、役割・実装領域・公式リポジトリ・ライセンスの観点から整理する。"
aliases:
  - "オープンソース音声DSPライブラリ地図"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/DSP
  - topic/audio-library
  - topic/open-source-license
research_question: "JUCE、Faust、STK、libsamplerate、Rubber Band、aubio、librosa等は音声DSP制作のどの層を担当し、公式リポジトリ上のライセンスはどう整理できるか。"
source_policy: "ライブラリの役割とライセンスは、各公式リポジトリ、公式ドキュメント、公式ライセンス文書を一次資料として確認した。日本語資料は、利用場面や用語の確認補助として扱い、ライセンス判断の根拠にはしない。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# オープンソース音声DSPライブラリ地図

## このノートの問い

JUCE、Faust、STK、libsamplerate、Rubber Band、aubio、librosaなどの音声DSP関連ライブラリは、名前だけ並べると同じ「音声処理ライブラリ」に見える。しかし実際には、プラグイン開発フレームワーク、DSP記述言語、物理モデリング教材、サンプルレート変換、タイムストレッチ、音楽情報検索、Python分析環境というように担当する層がかなり違う。このノートでは、各ライブラリの役割、典型用途、公式リポジトリ、ライセンス上の注意点を整理する。

## 先に要点

- JUCEはDSPアルゴリズムそのものというより、VST3/AU/AUv3/AAX/LV2/standaloneなどのアプリケーション・プラグイン化、GUI、ビルド、ホスト連携をまとめるC++フレームワークである。現在の公式LICENSEでは、JUCE Framework modulesはAGPLv3と商用JUCE licenceのデュアルライセンスと説明されている[1]。
- Faustは信号処理を関数型DSLで書き、C/C++、LLVM IR、WebAssembly、各種プラグイン/アプリ形式へコンパイルする道具である。公式READMEは、Faustをリアルタイム信号処理・合成向けの完全コンパイル型言語と説明し、公式COPYINGはLGPL 2.1以降を掲げている[2]。
- STKはC++の教育・研究・プロトタイピング向け合成/DSPクラス群で、物理モデリング合成や古典的な合成器部品を学ぶ入口として強い。公式ライセンス文はMIT License相当の許諾文を載せている[3]。
- libsamplerateはSecret Rabbit Codeとして知られるサンプルレート変換専用ライブラリである。公式ライセンス文書は、2016年にGPL/商用のデュアルライセンスから2-clause BSDへ再ライセンスされたと説明している[4]。
- Rubber Band LibraryはタイムストレッチとピッチシフトのC++ライブラリ/コマンドラインツールで、GPL v2以降または商用ライセンスの扱いになる。商用・App Store配布では特に注意が必要である[5]。
- aubioはオンセット、ピッチ、テンポ、ビート、MFCCなどを扱うC/Python系の音楽音響分析ライブラリで、公式READMEはGPL v3以降を明記している[6]。
- librosaはPythonで音楽・音声分析を行う研究・プロトタイピング向けパッケージで、公式ドキュメントはMIRシステム構築用の部品を提供すると説明し、公式LICENSEはISC Licenseを掲げている[7]。
- 実用品を作るときは、「DSP処理本体」「I/O」「プラグイン規格」「分析」「研究用ノートブック」「ライセンス互換性」を分けて選ぶ必要がある。特にGPL/AGPL系を商用クローズド製品に組み込む場合は、商用ライセンスや代替ライブラリを検討する。

## 背景

音声DSP開発には複数の層がある。たとえば、オシレーター、フィルタ、FFT、サンプルレート変換、ピッチシフトのような信号処理部品があり、その上にリアルタイムI/O、DAWプラグイン規格、GUI、プリセット保存、ビルド、配布、検証が乗る。さらに研究や制作分析では、Pythonで音声を読み込み、スペクトログラム、テンポ、ビート、音色特徴量を取り出す層もある。

したがって「JUCEとlibrosaのどちらを使うか」という問いは、しばしばカテゴリ違いである。JUCEは製品化・プラグイン化の土台、librosaは分析・実験の土台であり、FaustはDSP仕様をコード生成する言語、Rubber Bandは特定処理に強い実装、libsamplerateはサンプルレート変換に特化した部品である[1][2][4][5][7]。

## 基本概念

### 音声DSPライブラリを層で見る

| 層 | 主な関心 | 代表例 | 典型用途 |
|---|---|---|---|
| アプリ/プラグインフレームワーク | VST3/AU/AAX/LV2、GUI、状態保存、ビルド | JUCE | 商用・OSSプラグイン、ホスト、スタンドアロンアプリ |
| DSP記述/コード生成 | 数式的なDSP仕様、複数ターゲットへの生成 | Faust | フィルタ、シンセ、エフェクトを複数環境へ展開 |
| 合成/DSPクラス群 | 発振器、フィルタ、物理モデル、教育サンプル | STK | 物理モデリング、教材、研究プロトタイプ |
| 変換専用部品 | サンプルレート変換など | libsamplerate | オーディオ読み込み後のレート統一、オフライン変換 |
| 時間/音高処理 | タイムストレッチ、ピッチシフト | Rubber Band | DAW的な伸縮、キー変更、オフライン/リアルタイム処理 |
| 音楽音響分析 | オンセット、ピッチ、テンポ、ビート、MFCC | aubio | リアルタイム寄りの分析、ツール、Pythonバインディング |
| Python分析/MIR | 特徴量抽出、可視化、研究用パイプライン | librosa | ノートブック、データ分析、MIR研究、機械学習前処理 |

### ライセンスを先に見る理由

音声ソフトでは、ライブラリを静的リンクしてプラグインとして配布する、アプリストアで配布する、商用クローズド製品に組み込む、研究コードとして公開する、という配布形態の差が大きい。GPL/AGPL系、LGPL系、BSD/MIT/ISC系、商用デュアルライセンスでは、配布時の義務や互換性が変わる。特にJUCE、Rubber Band、aubioのようにGPL/AGPL系が関わるものは、単に「GitHubにあるから自由に商用利用できる」と読まない方がよい[1][5][6]。

## 主要論点

### 1. JUCEは「製品化の外骨格」であって、単体DSP部品集ではない

JUCEの公式GitHubは、JUCEをデスクトップ/モバイルアプリ、VST/VST3/AU/AUv3/AAX/LV2プラグイン、プラグインホストを作るためのクロスプラットフォームC++フレームワークと説明している[1]。つまり、JUCEの価値は、`AudioProcessor`、GUI、パラメータ、プリセット保存、プラグイン形式、CMake/Projucerなどをまとめ、DSPコードを実際のアプリやDAWプラグインとして配布できる形にする点にある。

一方で、フィルタ係数の安定性、オーバーサンプリング設計、タイムストレッチ音質、FFT窓設計などは、JUCEを使えば自動的に正しくなるわけではない。既存ノートの [[JUCEでプラグインを作ると何が抽象化されるか]]、[[リアルタイムオーディオプログラミングの禁忌]]、[[VST3 SDKの基本構造]]、[[AU Audio Unitの基本]] と接続して読むと、JUCEの守備範囲が見えやすい。

ライセンス面では、公式LICENSEが「AGPLv3または商用JUCE licence」という構図を示しているため、クローズドソース製品や商用配布では商用ライセンスの要否を最初に確認するべきである[1]。

### 2. FaustはDSPの「仕様から実装を生成する」道具

Faustは、DSPアルゴリズムを関数型の式として記述し、それをC++、C、Java、LLVM IR、WebAssemblyなどへ生成する言語/コンパイラである。公式READMEは、同じFaust仕様からstandaloneアプリ、iOS/Androidアプリ、Csound、LADSPA、Max/MSP、Pure Data、SuperCollider、VST、AUなどへ展開できると説明している[2]。

Faustが得意なのは、信号の流れを抽象的・数式的に書き、複数プラットフォームへ移植しやすくすることである。反対に、DAW製品としての細かいGUI、ライセンス契約、ホスト互換性、プリセット移行、独自UXまではFaustだけでは完結しない。製品化ではJUCEや各種ホスト環境と組み合わせることが多い。

公式COPYINGはLGPL 2.1以降を掲げている[2]。ただし、Faustコンパイラ本体、生成コード、付属ライブラリ、アーキテクチャファイル、組み合わせるホスト/プラグインSDKで扱いが分かれる可能性があるため、実際の配布時は使ったファイル単位で確認する。

### 3. STKは物理モデリングと教育に強いC++合成/DSPクラス群

STKは、Perry R. CookとGary P. ScavoneによるSynthesis ToolKit in C++で、公式READMEは、リアルタイム制御、クロスプラットフォーム性、教育用サンプルコード、ユーザー拡張性を重視したオープンソース音声信号処理/アルゴリズム合成クラス群と説明している[3]。発振器、フィルタ、遅延線、物理モデリング楽器など、音響合成を学ぶための見通しがよい。

ライセンス文はMIT License相当で、利用・コピー・変更・配布・サブライセンス・販売を許す緩い許諾を含む[3]。ただしSTKの歴史的文脈では物理モデリングアルゴリズムやサンプル素材、派生コード、特許・倫理的注記に注意が必要な場合がある。実装コードのライセンスが緩いことと、特定の音源モデルやサンプル利用が常に無制限であることは同じではない。

関連する基礎は [[物理モデリング合成の入口]]、[[Karplus-Strong合成]]、[[サブトラクティブシンセシスの全体像]] と接続できる。

### 4. libsamplerateは狭いが重要な「サンプルレート変換」専用部品

libsamplerateは、別名Secret Rabbit Codeとして知られるオーディオのサンプルレート変換ライブラリである。公式READMEは、音声データのサンプルレート変換を行うライブラリと説明している[4]。用途は広いが、機能範囲は比較的狭く、音声ファイル読み込み、プラグイン化、GUI、音楽特徴量抽出を主目的にするものではない。

ライセンス面では重要な変化がある。公式ライセンス文書は、2002年の初期リリースからGPLまたは商用ライセンスのデュアルライセンスだったが、2016年に2-clause BSDへ再ライセンスされたと説明している[4]。古いパッケージ情報だけを見るとGPLと表示されることがあるため、公式リポジトリの現行ライセンス文書で確認するのが安全である。

関連する基礎は [[サンプリング定理とエイリアシング]]、[[オーバーサンプリングの設計]]、[[PCMオーディオと浮動小数点処理]] と接続できる。

### 5. Rubber Bandはタイムストレッチ/ピッチシフトの実用品だが、ライセンスに注意する

Rubber Band Libraryは、音声録音のテンポとピッチを独立に変えるためのC++ライブラリおよびユーティリティである。公式READMEは、ライブラリ、コマンドラインツール、LADSPA/LV2プラグイン、Vamp分析プラグインを含む構成を説明している[5]。APIドキュメントでは、`RubberBandStretcher`がタイムストレッチとピッチシフトを担い、offline/real-time、R2/R3エンジンを選ぶ構成が示されている[5]。

ライセンスはGPL v2以降または商用ライセンスである。公式READMEは、GPL以外の条件でRubber Bandを使うコードを配布したい場合は商用ライセンスが必要であり、Apple App Store配布にも商用ライセンスが必要だと明記している[5]。音声処理の品質だけでなく、配布経路の要件がライブラリ選定に直結する例である。

技術的には既存ノート [[ピッチシフトとタイムストレッチ]]、[[フェーズボコーダーの基礎]]、[[FFTライブラリとリアルタイム利用]] と強く関係する。

### 6. aubioは軽量な音楽音響分析寄り、librosaはPython研究分析寄り

aubioは、オンセット、ピッチ、テンポ、ビート、MFCC、FFT/phase vocoder、デジタルフィルタなどを扱うCライブラリで、Pythonモジュールやコマンドラインツールも提供する[6]。公式READMEは、ドラムが鳴った時刻、音の周波数、リズムのテンポなどを検出するライブラリとして説明している[6]。リアルタイム寄り・ツール寄りの分析部品として使いやすい一方、GPL v3以降である点は配布時の制約になる[6]。

librosaはPythonの音楽・音声分析パッケージで、公式ドキュメントは音楽情報検索システムを構築するための部品を提供すると説明している[7]。SciPy 2015のlibrosa論文は、Python環境で音楽・音声信号分析を行う設計思想と機能を示す引用元として使える[7]。ライセンスはISC Licenseで、研究コード、ノートブック、機械学習前処理、特徴量抽出の試作に向く[7]。

日本語資料では、金子邦彦氏のページがlibrosaの主な機能として音源分離、スペクトログラム、音声ファイル読み込み、テンポ推定などを整理し、公式ドキュメントと公式GitHubへのリンクを示している[8]。ただし、librosaのライセンス判断は公式LICENSEを一次資料にする。

## 信頼できるソースの読み方

このテーマでは、論文よりも「公式リポジトリのLICENSE/README」と「公式ドキュメント」を優先する。ライブラリの役割やAPIは公式README/APIドキュメント、ライセンスは公式LICENSE/COPYINGを読む。第三者ブログ、パッケージ配布ページ、古い記事は、バージョンや再ライセンスを反映していないことがある。

特に注意すべき読み方は次の通り。

- ライセンスはGitHubの右側に出る短いラベルだけでなく、`LICENSE`、`COPYING`、`README`のライセンス節を読む。
- 「GPL」「LGPL」「AGPL」「商用デュアルライセンス」は、静的リンク、配布、SaaS、App Store配布、プラグイン配布で意味が変わる。
- Faustのようなコード生成系は、コンパイラ本体、標準ライブラリ、生成コード、アーキテクチャファイルを分けて確認する。
- Rubber BandのようにGPL版と商用版が並ぶものは、技術的に使えることと合法的に配布できることを分けて確認する。
- libsamplerateのように過去と現在でライセンスが変わったものは、古いディストリビューション情報ではなく公式リポジトリの現行文書を確認する。

## 日本語ソースで確認した点

日本語で確認できる信頼度の高い一次資料は、この範囲では限定的だった。JUCE、Faust、STK、libsamplerate、Rubber Band、aubioの公式ライセンス確認は英語の公式リポジトリを一次資料にした。

日本語資料としては、librosaについて金子邦彦氏の解説ページを確認した。ここではlibrosaが音声・音楽機能を持つPythonパッケージであり、主な機能として音源分離、スペクトログラム、音声ファイル読み込み、テンポ推定が挙げられている[8]。また、JUCEについては日本語チュートリアル翻訳が存在し、学習補助には使えるが、ライセンス・APIの最終確認は公式JUCEドキュメントと公式リポジトリで行うべきである[9]。

結論として、日本語ソースは「用語の確認」「導入手順の補助」「日本語読者への説明語彙の確認」には有用だが、ライセンスと最新仕様の根拠は公式英語資料に置くのが安全である。

## 限界と未解決問題

- ライセンスはバージョンや配布形態で変わる。ここでは2026-04-29時点で確認した公式リポジトリ/公式文書を基準にした。
- 各ライブラリの依存ライブラリまでは網羅していない。Rubber Bandのように、ビルド構成によってFFT、resampler、sndfile、Vamp/LV2などの依存ライセンスが関わる場合がある[5]。
- 「商用利用可能か」は、ライブラリ単体のライセンスだけで決まらない。静的/動的リンク、アプリストア配布、プラグインSDK、商標、サンプル素材、特許、第三者コードを含めて確認する必要がある。
- 音質評価は扱っていない。Rubber Band、libsamplerate、aubio、librosaのアルゴリズム品質は、用途別のテスト信号、楽曲素材、主観評価、CPU負荷測定で別途検証する必要がある。
- 「オープンソース音声DSPライブラリ」は範囲が広い。PortAudio、RtAudio、FFTW、KissFFT、SoundTouch、SoX、libsndfile、Essentia、Eigen、SpeexDSP、Web Audio API関連などは、別ノートで地図を拡張できる。

## 次に学ぶべき概念

- GPL、LGPL、AGPL、MIT、BSD、ISCの違い
- 静的リンクと動的リンク
- デュアルライセンスと商用ライセンス
- プラグインSDKとライブラリライセンスの分離
- サンプルレート変換とエイリアシング
- タイムストレッチとピッチシフト
- オンセット検出、ピッチ検出、テンポ推定
- 音楽情報検索（MIR）
- DSP DSLとコード生成
- リアルタイムオーディオ処理のメモリ/スレッド制約

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の項目に、本ノート `[[オープンソース音声DSPライブラリ地図]]` を追加候補とする。
- 既存ノート `[[JUCEでプラグインを作ると何が抽象化されるか]]`、`[[FFTライブラリとリアルタイム利用]]`、`[[ピッチシフトとタイムストレッチ]]` と並べて、「DSP実装ライブラリ/フレームワーク」小見出しを作る候補がある。
- ライセンス系ノートを後で作る場合は、本ノートを入口にして「GPLとLGPLとAGPLの音声プラグイン開発への影響」へ展開する。

## 参考文献

[1] JUCE Framework. "JUCE GitHub Repository" and "LICENSE.md." Official repository. https://github.com/juce-framework/JUCE / https://github.com/juce-framework/JUCE/blob/master/LICENSE.md

[2] GRAME-CNCM. "Faust - Programming Language for Audio Applications and Plugins" and "COPYING.txt." Official repository. https://github.com/grame-cncm/faust / https://raw.githubusercontent.com/grame-cncm/faust/master/COPYING.txt

[3] Perry R. Cook and Gary P. Scavone. "The Synthesis ToolKit in C++ (STK)." Official repository and license. https://github.com/thestk/stk / https://github.com/thestk/stk/blob/master/LICENSE

[4] libsndfile project. "libsamplerate / Secret Rabbit Code." Official repository and license. https://github.com/libsndfile/libsamplerate / https://github.com/libsndfile/libsamplerate/blob/master/docs/license.md

[5] Breakfast Quay / Particular Programs Ltd. "Rubber Band Library." Official repository and API documentation. https://github.com/breakfastquay/rubberband / https://www.breakfastquay.com/rubberband/code-doc/

[6] Paul Brossier and aubio contributors. "aubio: a library for audio and music analysis." Official repository and license. https://github.com/aubio/aubio / https://raw.githubusercontent.com/aubio/aubio/master/COPYING

[7] Brian McFee et al. "librosa: Audio and music signal analysis in python." Proceedings of the 14th Python in Science Conference, 2015. https://doi.org/10.25080/Majora-7b98e3ed-003 ; Official documentation and license: https://librosa.org/doc/latest/index.html / https://github.com/librosa/librosa/blob/main/LICENSE.md

[8] 金子邦彦. "人工知能，データサイエンス，データベース，3次元のまとめ: librosa." https://www.kkaneko.jp/tools/man/man.html

[9] JUCE日本語チュートリアル. "基本的なAudio/MIDIプラグインを作る パート1: セットアップ." https://m1m0zzz.github.io/juce-tutorial-ja/getting-started/tutorial_create_projucer_basic_plugin/

## 更新ログ

- 2026-04-29: 初稿作成。JUCE、Faust、STK、libsamplerate、Rubber Band、aubio、librosaの公式リポジトリ/ライセンスを確認し、役割別の地図、ライセンス注意点、日本語ソース確認、関連ノート/MOC更新候補を整理した。
