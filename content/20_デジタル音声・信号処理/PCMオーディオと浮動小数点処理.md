---
title: "PCMオーディオと浮動小数点処理"
description: "PCM、整数サンプル、32bit float、64bit double、ヘッドルーム、クリッピング、denormal問題をプラグイン実装目線で整理する。"
aliases:
  - "PCMオーディオと浮動小数点処理"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
research_question: "PCM、整数サンプル、32bit float、64bit double、ヘッドルーム、クリッピング、denormal問題をプラグイン実装目線でどう整理すべきか。"
source_policy: "AES/IEEEなどの標準、Microsoft/Apple/Steinberg/Avid/Intelの公式文書、DAW/SDK文書を優先し、日本語版公式資料も確認した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# PCMオーディオと浮動小数点処理

## このノートの問い

PCM、整数サンプル、32bit float、64bit double、ヘッドルーム、クリッピング、denormal問題を、DAW プラグイン実装者がバッファ型・入出力変換・内部演算・パフォーマンス対策としてどう扱うべきか整理する。

## 先に要点

- PCM は、標本化された音声振幅をサンプル値として並べる非圧縮系の表現で、整数 PCM では「コンテナのビット幅」と「有効ビット数」が一致しないことがある。WAVEFORMATEXTENSIBLE では `wBitsPerSample` がサンプルコンテナ、`wValidBitsPerSample` が精度を表すため、24bit 音声が 32bit コンテナに入る場合のような実装上の差を区別する必要がある[1]。
- DAW/プラグイン内部では、整数 PCM をそのまま演算するより、32bit float または 64bit float/double の正規化サンプルとして処理する設計が一般的である。Apple Core Audio の Mac 側 Audio Unit 処理は非インターリーブ 32bit floating point linear PCM を標準的な処理形式としている[2]。
- 32bit float は固定小数点整数より広い数値範囲を持つため、内部バスやオフライン処理では 0 dBFS 相当を超える値を一時的に保持できる。ただし、整数 PCM ファイル、D/A、固定小数点出力へ戻す段階では、範囲外値はクリッピングまたはリミット処理の対象になる[3]。
- 64bit double は主に累積誤差、係数計算、IIR フィルタ、長いフィードバック、ミキシングなどで余裕を増やす選択肢であり、VST3 では `kSample32` と `kSample64` の両方を実装し、`canProcessSampleSize()` でホストへ対応を通知する形が示されている[4]。
- Cubase の日本語ヘルプでは、プロセシング精度を 32 bit float または 64 bit float に設定でき、64bit float は CPU 負荷とメモリー消費を増やす場合があり、VST2 は常に 32bit 精度で処理されると説明されている[5]。
- denormal/subnormal は、非常に小さい浮動小数点値が通常の正規化表現から外れる領域で、CPU によっては大きな性能低下を起こす。Intel は denormal 計算が通常値よりはるかに遅くなり得るため、スケーリング、高精度型、flush-to-zero を対策として挙げている[6]。
- FTZ/DAZ は denormal を 0 として扱う実装上の性能対策だが、Intel 文書は DAZ/FTZ が IEEE 754 準拠とは互換でないため、厳密準拠が必要でない場合に限って有効化すべきだと明記している[7]。

## 背景

オーディオファイルの世界では、16bit/24bit の整数 PCM が配布・録音・入稿形式として広く使われる。一方、DAW、Audio Unit、VST3、AAX などのプラグイン処理では、サンプル列を `float` または `double` の配列として受け取り、ゲイン、フィルタ、非線形処理、メーター、リミッターなどをリアルタイムに計算する。

この差を曖昧にすると、次のような実装ミスにつながる。

- `int16`/`int24` の最大値と `float` の `1.0` を混同する。
- 内部では復元可能な 0 dBFS 超過を、ファイル書き出し時にも安全だと誤解する。
- 32bit float ファイルの「ヘッドルーム」と A/D 入力段で発生したアナログ/整数クリップを混同する。
- 64bit double 対応を「内部で double を使っている」だけで済ませ、SDK のバッファ型対応を実装しない。
- IIR、リバーブ、ディレイフィードバック、エンベロープフォロワーの尾部で denormal が発生し、無音付近だけ CPU が跳ねる。

## 基本概念

### 整数 PCM と正規化 float

整数 PCM は、音声振幅を整数値として量子化する。16bit signed PCM なら概念的には `-32768..32767`、24bit signed PCM なら `-8388608..8388607` の範囲を使う。プラグイン内部では、これをおおむね `[-1.0, 1.0]` 付近の浮動小数点値へ正規化して扱うことが多い。

ただし、整数 PCM の「bit depth」は単純な配列型だけで決まらない。Microsoft の WAVEFORMATEXTENSIBLE では、`Format.wBitsPerSample` がコンテナサイズ、`Samples.wValidBitsPerSample` が有効な精度であり、20bit A/D 由来のデータを 24bit または 32bit コンテナに入れる例が示されている[1]。したがって WAV 読み書きでは、単に `bytesPerSample` だけを見るのではなく、有効ビット、エンディアン、符号、チャンネルマスクを含めて解釈する。

Microsoft Learn 日本語版も、`WAVE_FORMAT_PCM` を整数形式の PCM、`WAVE_FORMAT_IEEE_FLOAT` を IEEE 浮動小数点形式の PCM データとして区別している[8]。これは「PCM」という語が整数だけを指すとは限らず、WAV/API 文脈では IEEE float PCM も線形 PCM 系の一種として扱われることを示す。

### 32bit float

IEEE 754 の binary32、C/C++ の典型的な `float` は、符号、指数、仮数を持つ浮動小数点形式である。整数 PCM と違い、`1.0` を超える値や非常に小さい値も表現できる。IEEE 754-2019 は、浮動小数点の交換形式、算術形式、例外条件、丸めなどを規定する現行標準である[9]。

オーディオプラグイン実装での 32bit float の実務的な意味は、主に次の3点である。

- 乗算、加算、ミックス、オートメーション補間を整数の飽和なしに行いやすい。
- `1.0` を 0 dBFS 相当として扱いながら、内部では `1.0` 超の値も一時的に保持できる。
- mantissa の実効精度は有限なので、非常に多数の累積加算、鋭い IIR、長時間フィードバックでは double のほうが扱いやすい場合がある。

Avid の Pro Tools First ヘルプは、32bit floating point が AudioSuite レンダリングでのクリッピングや不要なディザを避け、信号処理や bit depth 変換での丸め誤差回避にも役立つと説明している[3]。ただし、これは「入力段で潰れた波形を復元できる」という意味ではなく、浮動小数点領域で範囲外値を保持できるという意味に限定して読むべきである。

### 64bit double / 64bit float

64bit double は、C/C++ の典型的な `double`、IEEE 754 の binary64 に対応する。32bit float より仮数精度と指数範囲が広く、係数計算や累積誤差に強い。DAW の「64bit float processing」は、サンプルバッファ自体を double precision でホスト・プラグイン間に渡す場合と、プラグイン内部だけ double で計算する場合を分けて考える必要がある。

VST3 Developer Portal は、32bit 処理だけのサンプルを 64bit 対応にする手順として、`SymbolicSampleSizes::kSample32` と `SymbolicSampleSizes::kSample64` に応じて `channelBuffers32` / `channelBuffers64` を選び、`canProcessSampleSize()` で 64bit 処理対応をホストへ知らせる実装を示している[4]。つまり「内部変数を double にした」だけでは、ホストが 64bit サンプルバッファを渡す VST3 プラグインとしての対応とは別問題である。

Cubase 日本語ヘルプは、32 bit float または 64 bit float のプロセシング精度に応じて全チャンネルが処理・ミックスされ、64bit float 処理をサポートするプラグインを VST プラグインマネージャーで確認できると説明する[5]。VST2 は常に 32bit 精度という注記もあり、フォーマット世代による制約を明示している[5]。

### dBFS、ヘッドルーム、クリッピング

dBFS はデジタルフルスケールを基準にしたレベル表記である。AES17-2020 はデジタルオーディオ機器測定の標準で、FS と dBFS の定義を明確化した版として公開されている[10]。プラグイン実装では、内部の `float` 値 `1.0` を 0 dBFS 相当として扱うことが多いが、実際の規格・ファイル形式・メーター仕様ではピーク、RMS、真のピーク、サイン波基準などの定義差がある。

整数 PCM では、最大表現可能値を超えるとそれ以上の振幅を表せない。出力変換時に `float` を整数へ落とすなら、通常は範囲制限、丸め、必要に応じてディザを行う。たとえば `float x` を signed 16bit にする単純化した式は次のように書ける。

```text
y = clamp(x, -1.0, 1.0)
pcm16 = round(y * 32767)
```

実務では `-1.0` 側の非対称性、TPDF ディザ、ノイズシェーピング、true peak、インターサンプルピークも考慮する。特にリミッターやサチュレーターのような非線形プラグインでは、内部ヘッドルームがあっても、最終出力でクリップさせない設計が必要である。

## 主要論点

### 1. プラグイン処理の基準値は「ファイルの bit depth」ではなく「ホストが渡すサンプル型」

WAV が 24bit でも、ホストはプラグインへ 32bit float バッファを渡すことがある。Mac の Core Audio/Audio Unit 文脈では、Mac の Audio Unit と処理系で非インターリーブ 32bit floating point linear PCM が標準形式として説明されている[2]。VST3 では、ホストが `kSample32` または `kSample64` のどちらで処理するかを `processSetup.symbolicSampleSize` で判断する[4]。

実装上は、入出力ファイル形式、ホスト内部形式、プラグイン SDK の process callback 形式、アルゴリズム内部形式を分けて設計する。

### 2. 32bit float のヘッドルームは「内部演算の余裕」であって「物理入力クリップの復元」ではない

32bit float バッファでは `+6 dB` 相当、`+20 dB` 相当の値を数値として保持できる。しかし A/D コンバーター、マイクプリ、アナログ段、固定小数点入力で既に波形が潰れていれば、後から 32bit float ファイルへ変換しても失われた形は戻らない。Avid の説明する 32bit floating point の利点は、AudioSuite レンダリングやリアルタイムプラグイン処理に伴う内部クリップ/丸めの回避であり、入力段クリップの救済ではない[3]。

プラグイン側では、内部信号は過大入力を受けても NaN/Inf を出さないよう保護し、出力段ではメーター、リミッター、ソフトクリップ、または明示的な範囲制限を設計する。

### 3. 64bit double は万能な音質向上スイッチではなく、誤差・安定性・互換性の選択

64bit double は高精度だが、メモリー帯域とキャッシュ使用量は増える。Cubase 日本語ヘルプも 64bit float のプロセシング精度が CPU 負荷とメモリー消費を増やす場合があると述べている[5]。したがって、全サンプルを常に double にするか、係数・状態・累積だけ double にするか、SDK の 64bit sample path まで対応するかを分けて判断する。

目安としては、次のように考える。

- 単純なゲイン、パン、1段の軽い処理: 32bit float で十分なことが多い。
- IIR フィルタ、長いフィードバック、解析、オーバーサンプリング係数、積算メーター: double の恩恵が出やすい。
- VST3/AU/AAX の 64bit buffer 対応: ホスト互換性、テスト工数、CPU/メモリー負荷も含めて判断する。

### 4. denormal は「音」より「リアルタイム性能」の問題として扱う

Intel は、単精度の最小正規化正数より小さい値は denormal/subnormal として表現され、精度を失い、計算にハードウェア/OS 資源を使うため数百サイクルかかる場合があると説明している[6]。オーディオでは、リバーブの減衰尾部、IIR フィルタの状態変数、ディレイフィードバック、エンベロープの指数減衰などで、可聴上は無音に近いがゼロではない値が残りやすい。

対策は複数ある。

- ブロック終端や状態更新時に `abs(state) < threshold` なら 0 にする。
- 入力無音時にフィルタ状態・ディレイフィードバックを適切に減衰/クリアする。
- 対象 CPU/コンパイラで FTZ/DAZ を使う。ただしホストプロセス全体への影響、スレッドごとの状態、IEEE 754 厳密準拠の必要性を確認する。
- 極小 DC/noise を加える手法は古い実装で見られるが、ノイズフロア、無音検出、テスト再現性への影響を評価する。

Intel の FTZ/DAZ 文書では、FTZ は denormal 結果を 0 にし、DAZ は denormal 入力を 0 として扱うと説明される一方、DAZ/FTZ は IEEE 754 標準と互換ではないと明記されている[7]。プラグインがホストの浮動小数点モードを勝手に変えると、同一プロセス内の他プラグインやホスト処理へ影響する可能性があるため、SDK/フレームワークの推奨手段や RAII スコープを使い、変更範囲を狭くするのが安全である。

## 信頼できるソースの読み方

このテーマでは、音の主観レビューよりも、標準・API 仕様・ホスト/SDK 公式文書・CPU ベンダー資料を優先する。

- ファイル形式と PCM の構造: Microsoft WAVEFORMATEX/WAVEFORMATEXTENSIBLE、Apple Core Audio/CAF 仕様を一次資料として読む。
- 浮動小数点の意味: IEEE 754 標準と CPU ベンダー文書を読む。ブログ記事は実装経験の補助として扱う。
- DAW/プラグイン互換性: Steinberg VST3 Developer Portal、Cubase/Nuendo/WaveLab ヘルプ、Avid/Apple 公式文書など、ホストや SDK の一次資料を優先する。
- レベル表記: AES17 の FS/dBFS 定義、放送系なら EBU R 128/ITU-R BS.1770 系を参照する。プラグイン内の `1.0 == 0 dBFS` は実装上の慣用として扱い、測定規格の定義と混同しない。

## 日本語ソースで確認した点

- Microsoft Learn 日本語版で、`WAVE_FORMAT_PCM` が整数形式の PCM、`WAVE_FORMAT_IEEE_FLOAT` が IEEE 浮動小数点形式の PCM データとして説明されていることを確認した[8]。
- Steinberg Cubase AI 15.0 日本語ヘルプで、プロセシング精度を 32 bit float / 64 bit float に設定でき、64bit float は CPU/メモリー負荷を増やす場合があり、VST2 は常に 32bit 精度で処理されることを確認した[5]。
- 日本語の個人ブログや掲示板にも 32bit float、ヘッドルーム、denormal の解説はあるが、本ノートでは仕様・実装判断の根拠としては公式文書を優先した。

## 限界と未解決問題

- DAW ごとの内部処理精度、メーター表示、インサート前後のクリップ表示、フリーズ/バウンス時のファイル形式は実装差が大きい。Cubase、Pro Tools、REAPER、Logic、Studio One などを横断比較するには別ノートが必要である。
- VST3 以外の Audio Unit v3、AAX、CLAP での 64bit sample path と denormal 対策は、本ノートでは詳細比較していない。
- 32bit float ファイルの「0 dBFS 超過保存」と、配信用マスタリングの true peak/ラウドネス規格は別問題である。最終納品では配信・放送・ゲームエンジン側の仕様に従う必要がある。
- FTZ/DAZ は性能上有効なことが多いが、ホストプロセスの浮動小数点状態に触れるため、プラグイン単体で無条件にグローバル変更する設計は避けるべきである。

## 次に学ぶべき概念

- dBFS と true peak
- ディザとノイズシェーピング
- fixed point DSP と floating point DSP
- IEEE 754 の丸め、NaN、Inf、subnormal
- VST3 の `ProcessData` と `SymbolicSampleSizes`
- Audio Unit の `AudioStreamBasicDescription`
- IIR フィルタの数値安定性
- オーバーサンプリングと非線形処理のエイリアシング
- リアルタイムオーディオスレッドとロック回避
- ラウドネス規格 EBU R 128 / ITU-R BS.1770

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「実装」系の項目に、本ノート「PCMオーディオと浮動小数点処理」を追加候補とする。
- 将来 `信号処理/デジタルオーディオ基礎` のような整理先を作る場合、本ノートは PCM、dBFS、ディザ、プラグインSDK実装の入口ノートとして配置候補になる。

## 参考文献

[1] Microsoft. "WAVEFORMATEXTENSIBLE structure (ksmedia.h)." Microsoft Learn. https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ksmedia/ns-ksmedia-waveformatextensible

[2] Apple. "Core Audio Essentials: Canonical Audio Data Formats." Apple Developer Documentation Archive. https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/CoreAudioOverview/CoreAudioEssentials/CoreAudioEssentials.html

[3] Avid. "Bit Depths." Pro Tools First Help. https://apps.avid.com/proToolsFirstHelp/version12.3/ENU/Pro%20Tools%20First%20Help/Sys2.Config.09.08.html

[4] Steinberg Media Technologies. "Advanced VST 3 techniques." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Tutorials/Advanced%2BVST%2B3%2Btechniques.html

[5] Steinberg. "「オーディオシステム (Audio System)」ページ - Cubase AI 15.0." Steinberg Help. https://www.steinberg.help/r/cubase-ai/15.0/ja/cubase_nuendo/topics/setting_up/setting_up_audio_vst_audio_system_r.html

[6] Intel. "Denormal Numbers." Intel oneAPI DPC++/C++ Compiler Developer Guide and Reference. https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2025-1/denormal-numbers.html

[7] Intel. "Set the FTZ and DAZ Flags." Intel oneAPI DPC++/C++ Compiler Developer Guide and Reference. https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2023-2/set-the-ftz-and-daz-flags.html

[8] Microsoft. "WAVEFORMATEX (mmreg.h)." Microsoft Learn 日本語版. https://learn.microsoft.com/ja-jp/windows/win32/api/mmreg/ns-mmreg-waveformatex

[9] IEEE Standards Association. "IEEE 754-2019 - IEEE Standard for Floating-Point Arithmetic." https://standards.ieee.org/standard/754-2019/

[10] Audio Engineering Society. "AES17-2020: AES standard method for digital audio engineering - Measurement of digital audio equipment." https://www.aes.org/publications/standards/search.cfm?docID=21

## 更新ログ

- 2026-04-29: 初版作成。PCM、整数/浮動小数点サンプル、32bit float、64bit double、ヘッドルーム、クリッピング、denormal/FTZ/DAZをプラグイン実装目線で整理。
