---
title: "OSCと音楽制御プロトコル"
description: "Open Sound Controlのアドレス空間、転送方式、MIDIとの差分、Max/MSPやモジュラー環境での使いどころを整理する。"
aliases:
  - "Open Sound Control"
  - "OSC"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - 音楽制御
  - プロトコル
research_question: "Open Sound Controlのアドレス空間、UDP/TCP、MIDIとの違い、Max/MSPやモジュラー環境での用途はどう整理できるか。"
source_policy: "OSC仕様・CNMAT/opensoundcontrol.org/NIME論文を主軸に、MIDI公式仕様、Max公式ドキュメント、実装資料、日本語事例で補助確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# OSCと音楽制御プロトコル

## このノートの問い

Open Sound Control（OSC）は、音楽・メディア制御でMIDIと並べて語られることが多いが、実際には「音名やCC番号の規格」ではなく、受信側のアドレス空間に向けて型付きメッセージを送るためのデータ形式である。本ノートでは、OSCのアドレス空間、UDP/TCP上での扱い、MIDIとの違い、Max/MSPやモジュラー環境での用途を整理する。

## 先に要点

- OSCは、コンピュータ、音源、マルチメディア機器の間でリアルタイムのメッセージをやり取りするために、CNMATのMatt WrightとAdrian Freedらが提案した、オープンでトランスポート非依存のメッセージ形式である[1][2]。
- OSCの中心は、`/synth/filter/cutoff` のようなスラッシュ区切りのアドレス空間、型タグ、引数、必要に応じたタイムタグ付きbundleである[2]。
- UDPはOSCパケットと相性がよいが、OSC 1.0仕様はTCPのようなストリーム上では各パケットの前に32ビット長を付ける方式も示している[2]。現場ではUDPが軽く広く使われ、TCPは順序性や到達性を優先する制御系で使われることがある[8]。
- MIDI 1.0は音符、コントロールチェンジ、プログラムチェンジ等を交換するためのハードウェア・ソフトウェア仕様で、1983年以降の楽器間相互運用を強く支えてきた[5]。OSCはそれより抽象度が高く、任意の名前空間と高解像度の数値・文字列・blobを扱える一方、メッセージ意味論はアプリケーションごとに定義する必要がある[2][6]。
- Max/MSPでは、OSC互換デバイスやアプリからMaxを制御したり、Maxから外部システムへOSCを送ったりできる。MaxのOSC機能ではパラメータに `/<patcher name>/param/<parameter name>/<attribute name>` 形式のアドレスが割り当てられる[6]。
- モジュラー環境では、CVをOSCへ、OSCをCVへ変換することで、物理・仮想モジュラー、タブレットUI、センサ、DAW、映像・照明制御をゆるく接続する用途がある。VCV RackのtrowaSoft `cvOSCcv` はこの典型例である[9]。

## 背景

OSCは1997年のICMC論文で、現代的なネットワーク技術に適したサウンドシンセサイザ通信プロトコルとして提示された[1]。当初から、URL風のシンボリックな名前付け、複数宛先を指定できるパターンマッチング、高解像度タイムタグ、同時実行を意図したメッセージ群という設計目標が置かれていた[1]。

2002年のOSC 1.0仕様は、OSCを「open, transport-independent, message-based protocol」と定義し、データ型、パケット、メッセージ、bundle、アドレス空間、タイムタグの意味論を明文化した[2]。2003年のNIME論文では、OSCが新しい音楽表現インターフェース、分散音楽システム、プロセス間通信、単一アプリ内通信にも広がったことが整理されている[3]。

## 基本概念

### OSCメッセージ

OSCメッセージは、OSC Address Pattern、OSC Type Tag String、0個以上のOSC Argumentsから成る[2]。型タグはカンマで始まり、`i` は32ビット整数、`f` は32ビット浮動小数点、`s` は文字列、`b` はblobを表す[2]。拡張型として64ビット整数、double、RGBA、MIDI 4バイトメッセージ、真偽値、配列などのタグも予約されている[2]。

例として、フィルタ周波数を送るなら概念的には次のようになる。

```text
/synth/1/filter/cutoff ,f 1200.0
```

OSC自体はバイナリ形式なので、上の表記は人間向けの近似である。Max公式ドキュメントも、OSCはバイナリ形式であり、JSON風表示は基礎データの近似だと説明している[6]。

### アドレス空間

OSCサーバはOSC Methodの集合を持ち、それらはOSC Address Spaceという木構造に配置される[2]。アドレスはルートから始まるスラッシュ区切りのパスで、URL風の構文を持つ[2]。たとえば `/voices/3/frequency` は、`voices` コンテナの3番目の声部にある `frequency` メソッドを指すように設計できる。

重要なのは、OSC仕様が「標準の音楽パラメータ名」を決めていない点である。`/note/on`、`/track/1/volume`、`/modular/ch/7` のような名前は、送受信するシステムの設計者が決める。これはMIDIのような標準化されたメッセージ集合より柔軟だが、異なる実装間ではドキュメントやOSCQuery等による発見・説明がないと互換性が弱くなる[4][6]。

### パターンマッチング

OSC Address Patternは、`?`、`*`、角括弧、波括弧などを使って複数のOSC Addressにマッチできる[2]。したがって、単一メッセージを複数の対象へ同時にディスパッチする設計が可能である。ただし、複数メソッドに一致した場合の呼び出し順は仕様上未定義である[2]。順序が音楽的に重要な処理では、bundle内の順序や受信側スケジューラの仕様を確認する必要がある。

### Bundleとタイムタグ

OSC Bundleは `#bundle`、64ビットOSC Time Tag、0個以上のbundle elementから構成される[2]。タイムタグはNTPタイムスタンプと同系統の64ビット固定小数点表現で、即時実行を表す特殊値もある[2]。同一bundle内のメッセージは、他の処理を挟まず連続して実行されるべきものとして扱われる[2]。この仕組みは、複数パラメータ変更を同時の音楽イベントとして扱う場面で重要になる。

## 主要論点

### UDPとTCP

OSC 1.0仕様はトランスポート非依存であり、UDPのようなデータグラム上ではOSC packetを自然に表せる。一方、TCPのようなストリーム上では、各OSC packetの前に32ビット整数のサイズを付ける方式を示している[2]。

実務上の整理は次の通り。

| 観点 | UDP | TCP |
|---|---|---|
| 性質 | 軽量なデータグラム。欠落・順序入れ替わりの可能性がある。 | 接続型ストリーム。順序と再送を提供する。 |
| OSCとの関係 | パケット単位のOSCと相性がよく、音楽・メディア制御で一般的。 | 1.0の長さヘッダ方式や1.1系のSLIPフレーミングなど、フレーミングが必要。 |
| 向く用途 | 連続センサ、ノブ、フェーダ、CV値、映像・音響パラメータの高速更新。 | 重要なコマンド、ショー制御、接続管理、順序性が必要な制御。 |
| 注意 | 欠落しても破綻しにくい設計、定期再送、現在値の再同期が必要。 | 遅延や詰まりが音楽的応答に影響することがある。 |

ETC EosのOSCマニュアルは、OSCをTCPまたはUDPで送受信できるが、UDPではメッセージが落ちたり順序が入れ替わったりする可能性があるため、同社製品ではTCPを優先方式として説明している[8]。これは音楽ライブ用途の一般則ではなく、ショー制御機器の設計判断として読むべきである。

### MIDIとの違い

MIDI 1.0は、楽器・シーケンサ・コンピュータ等がノート、プログラムチェンジ、表情制御などを交換するための仕様であり、データ形式、チャンネルボイスメッセージ、システムメッセージ、5ピンDINシリアル転送等を含む[5]。MIDIは「音楽イベントの共通語」として非常に強い互換性を持つ。

OSCは、MIDIの置き換えというより、ネットワーク上で任意の制御点に名前付き・型付きデータを送るための汎用的なメッセージ形式である。MIDIが「Note On, CC #74」のような共通語彙を持つのに対し、OSCは `/synth/filter/cutoff` のような語彙をプロジェクトごとに設計できる[2][5]。

違いを短くまとめると次のようになる。

| 観点 | MIDI 1.0 | OSC |
|---|---|---|
| 主目的 | 楽器間の音楽イベント交換。 | 音楽・メディア機器やアプリ間の任意パラメータ制御。 |
| 名前空間 | チャンネル、ノート番号、CC番号等の既定構造。 | ユーザー定義の階層的アドレス空間。 |
| データ型 | 主に小さな整数値を中心とする音楽メッセージ。 | int32、float32、string、blob、拡張型、bundle等。 |
| 相互運用性 | 標準語彙が強く、機器間接続が容易。 | アドレス設計が自由な分、実装ごとの文書化が必要。 |
| 時間指定 | MIDI Clock、MTC等の仕組みが別途ある。 | bundleとOSC Time Tagを仕様内に持つ。 |

OSC 1.1に関しては、opensoundcontrol.org自身が「1.0仕様のような形の1.1仕様書は公開されておらず、NIME 2009論文が意図を最も正確に反映する」と説明している[4]。そのため、1.1対応をうたう実装では、対応型、SLIP、発見方式、ドキュメントの扱いを個別に確認する必要がある。

### Max/MSPでの用途

MaxはOSC互換デバイス・アプリから制御される側にも、外部のOSC対応システムを制御する側にもなれる[6]。Max公式ドキュメントでは、OSCを有効にする方法として、アプリ全体またはパッチャ単位の組み込みUDPサーバ、`param.osc` オブジェクトが挙げられている[6]。パラメータには `/<patcher name>/param/<parameter name>/<attribute name>` 形式のOSCアドレスが自動付与され、raw値やnormalized値を取得・設定できる[6]。

CNMAT系では、現在のMax/Pd/Node-RED向け実践として `odot` が重要である。CNMAT-odotは、OSCに着想を得たbundle集約データ型、式言語、タイミング・スケジューリング機構をデータフロー言語に加えるもので、低レベルOSC呼び出しには `libo` を使う[7]。つまり、Max/MSPでのOSCは単なるネットワーク送受信だけでなく、時間付き・構造化された制御データをパッチコード上で扱う設計へ発展している。

### モジュラー環境での用途

モジュラー環境でOSCが効くのは、CVやゲートの連続値を、ネットワーク上の名前付きパラメータへ対応付けられるからである。VCV Rack用trowaSoft `cvOSCcv` は、RackのCVをOSCへ出力し、OSCメッセージをRack内のCVへ読み込む汎用モジュールとして説明されている[9]。同実装では、8チャンネルのCV入力・出力、IPアドレス、送信ポート、受信ポート、名前空間、チャンネルごとのアドレスなどを設定できる[9]。

この用途では、OSCは「音符を送る規格」ではなく「パッチの外へ制御電圧の意味を持ち出すラベル付き経路」と見ると分かりやすい。たとえば `/rack/ch/1` にLFO電圧、`/visuals/brightness` にエンベロープ、`/fx/reverb/mix` にフェーダ値を割り当てれば、同じ演奏ジェスチャを音響、映像、照明へ分配できる。

## 信頼できるソースの読み方

この分野では、査読論文だけでなく、仕様、実装ドキュメント、ソフトウェア公式資料を組み合わせて読む必要がある。OSCの構文・意味論はOSC 1.0仕様を最優先する[2]。歴史的意図は1997年ICMC論文、普及状況は2003年NIME論文、1.1の位置づけは2009年NIME論文とopensoundcontrol.orgの注記を参照する[1][3][4]。

MIDIとの比較では、MIDI Associationの公式仕様ページを基準にする[5]。Max/MSPでの実用はCycling '74公式ドキュメントとCNMAT-odotのリポジトリを確認する[6][7]。モジュラー環境は公式標準があるというより実装ごとの作法が強いため、VCV Rackモジュール等の実装資料を「事例」として扱い、OSC一般の仕様根拠とは分けて読む[9]。

## 日本語ソースで確認した点

日本語では、マイルランテックのOSC解説が、OSCをCNMAT発のリアルタイムメッセージ通信プロトコルとして紹介し、IPネットワーク、主にUDP、OSC Address Pattern、Type Tag、Arguments、OSCサーバのアドレス空間を説明している[10]。同記事はショー制御・照明制御文脈が強いため、音楽制作そのものの標準資料ではないが、日本語でOSCの基本構造と現場用途を確認する補助資料として有用である。

日本語の音楽寄り事例としては、App Store上のPhyOSC説明が、Apple WatchのCoreMotionデータをiPhoneで受け、機械学習で認識した腕の動きをOSCメッセージへ変換し、DAW接続先のIPアドレスとPort番号へ送信するアプリとして説明している[11]。これはOSCがジェスチャ、センサ、DAW制御をつなぐ用途に使われる一例である。ただし、アプリ紹介文であり、仕様根拠ではない。

## 限界と未解決問題

OSCの最大の強みである自由なアドレス空間は、そのまま相互運用性の弱点にもなる。`/cutoff` と `/filter/frequency` と `/synth/1/filter/cutoff` はすべて妥当なOSCアドレスになり得るが、受信側が何を期待するかは別問題である。OSCQueryのような能力記述や、プロジェクト内のアドレス表、型表、単位表がないと、長期運用では破綻しやすい[6]。

UDPで連続値を送る場合、値の欠落や順序入れ替わりを前提に設計する必要がある[8]。音楽制御では「最新値だけが重要」なパラメータと、「順序が意味を持つ」イベントを分け、必要ならシーケンス番号、周期的な状態送信、bundle、TCP、または別プロトコルを検討する。

また、OSCのタイムタグは強力だが、OSC自体は時計同期の仕組みを提供しない[2]。複数マシンで正確な同期が必要な演奏やインスタレーションでは、NTP、PTP、DAW側同期、音声クロック等との関係を別途設計する必要がある。

## 次に学ぶべき概念

- OSC Query
- OSC BundleとTime Tag
- UDP、TCP、SLIPフレーミング
- MIDI 1.0とMIDI 2.0 / UMP
- MPE（MIDI Polyphonic Expression）
- Max `param` / `param.osc`
- CNMAT odot / libo
- CV-to-OSC / OSC-to-CV
- TUIOとジェスチャ記述
- NTP / PTPによる時刻同期

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制御プロトコル」系の項目に、本ノート「OSCと音楽制御プロトコル」を追加候補として残す。
- 今後「音楽制御プロトコル」「MIDI/OSC」「Max/MSP」などのMOC小見出しを作る場合、本ノートを入口ノートにできる。

## 参考文献

[1] Matthew Wright, Adrian Freed. "Open SoundControl: A New Protocol for Communicating with Sound Synthesizers." International Computer Music Conference, 1997. http://hdl.handle.net/2027/spo.bbp2372.1997.033

[2] Matthew Wright. "OpenSoundControl Specification 1.0." OpenSoundControl.org, 2002. https://opensoundcontrol.stanford.edu/spec-1_0.html

[3] Matthew Wright, Adrian Freed, Ali Momeni. "OpenSound Control: State of the Art 2003." NIME 2003. DOI: https://doi.org/10.5281/zenodo.1176575

[4] Adrian Freed, Andrew Schmeder. "Features and Future of Open Sound Control version 1.1 for NIME." NIME 2009. DOI: https://doi.org/10.5281/zenodo.1177517 ; OpenSoundControl.org note: https://opensoundcontrol.stanford.edu/spec-1_1.html

[5] MIDI Association. "MIDI 1.0 Detailed Specification." https://midi.org/midi-1-0-detailed-specification

[6] Cycling '74. "OpenSoundControl (OSC) | Cycling '74 Documentation." https://docs.cycling74.com/userguide/OSC/

[7] CNMAT. "CNMAT-odot." GitHub repository. https://github.com/CNMAT/CNMAT-odot

[8] Electronic Theatre Controls. "Eos OSC Setup." https://www.etcconnect.com/WebDocs/Controls/EosFamilyOnlineHelp/en/Content/23_Show_Control/08_OSC/Using_OSC_with_Eos/Eos_OSC_Setup.htm

[9] j4s0n-c. "trowaSoft-VCV." GitHub repository. https://github.com/j4s0n-c/trowaSoft-VCV

[10] 株式会社マイルランテック. "OSC." https://mileruntech.co.jp/osc/

[11] Masaru Suzuki. "PhyOSC - Physical Open Sound Control." App Store. https://apps.apple.com/jp/app/phyosc/id1597684430

## 更新ログ

- 2026-04-29: 初版作成。OSC仕様、CNMAT/opensoundcontrol.org資料、MIDI公式資料、Max/CNMAT odot、VCV実装、日本語事例を確認。
