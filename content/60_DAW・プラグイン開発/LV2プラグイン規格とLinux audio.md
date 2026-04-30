---
title: "LV2プラグイン規格とLinux audio"
description: "LV2のRDF/Turtleメタデータ、拡張、port、UI、ArdourやCarlaなどLinux audio環境での利用を整理する。"
aliases:
  - "LV2"
  - "LV2 plugin"
  - "Linux audio plugin"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/audio-plugin
  - topic/linux-audio
  - topic/rdf
research_question: "LV2のRDF/Turtle、拡張、ports、UI、Ardour/Carla等での利用は、Linux audioの文脈でどう整理できるか。"
source_policy: "LV2公式仕様・公式Book・W3C Turtle勧告・Ardour/Carla公式資料を一次資料として優先し、日本語では実装者・Linux audio利用者による解説で用語と導入感を補助確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# LV2プラグイン規格とLinux audio

## このノートの問い

LV2は「Linux用プラグイン形式」として紹介されることが多いが、実際にはC系ABI、RDF/Turtleのメタデータ、URIで識別される拡張、port接続モデル、UI分離モデルを組み合わせたオープンな音声プラグイン規格である。本ノートでは、LV2のRDF/Turtle、拡張、ports、UI、Ardour/Carla等での利用を、Linux audio制作・実装の素材として整理する。

## 先に要点

- LV2は、音声プラグインをホストアプリケーションに動的ロードさせるための拡張可能なオープン規格で、コア仕様は小さく保たれ、MIDI、状態保存、UI、Atomイベントなどは拡張で表現される[1][5][6]。
- LV2の大きな特徴は、処理コードと静的データを分けることにある。共有ライブラリがDSP実装を持ち、プラグイン名、port、範囲、UI、拡張要求などはTurtle形式のRDFデータとしてbundle内に置かれる[1][2]。
- LV2 bundleはトップレベルに `manifest.ttl` を持つディレクトリで、ホストはこのmanifestを読んで `<plugin-uri> a lv2:Plugin` や `rdfs:seeAlso` をたどり、必要になるまでプラグインコードを実行せずに発見できる[2][3]。
- portはホストとプラグインの接続点で、`lv2:AudioPort`、`lv2:ControlPort`、`atom:AtomPort` などの型、入力/出力、`lv2:index`、`lv2:symbol`、`lv2:name` をRDFで記述する。永続的な参照では数値indexよりsymbolが重要である[1]。
- UIはプラグイン本体と別のLV2リソースとして記述でき、同じプラグインに複数UIを関連付けられる。UIとDSP本体は同じプロセスにいるとは限らないため、通信はportや標準化されたコールバック/拡張を前提に考える[6]。
- ArdourはLV2を「LADSPAの後継で、音声/MIDIと独自GUIを扱えるフル機能のプラグインAPI」として扱い、Linuxでは `/usr/lib/lv2`、`/usr/local/lib/lv2`、`LV2_PATH` などからbundleを探す[7]。
- Carlaはモジュラーなプラグインホストで、LV2を含む複数形式、JACK/ALSA等のドライバ、Rack/Patchbay処理を扱うため、LV2単体テストやLinux audioのルーティング実験にも向く[8]。

## 背景

LADSPAはLinux audioで古くから使われた軽量プラグインAPIだが、主に音声エフェクト向けで、MIDI、複雑なUI、状態保存、イベント通信などを標準的に拡張するには限界があった。LV2は「LADSPA Version 2」という名前を持つが、単なるLADSPAの小改訂ではなく、RDF語彙とURIベースの拡張システムで機能追加できる設計にした後継規格として位置付けられる[1][9]。

Linux audioの文脈では、LV2はJACK/ALSA/PipeWireそのものではなく、DAWやホストに読み込まれるプラグイン規格である。ArdourのようなDAW、Carlaのようなプラグインホスト、jalvのような小型ホスト、MOD/Zynthian系の組み込みホストなどが、LV2 bundleを発見し、portを接続し、リアルタイム処理の `run()` を呼ぶ。したがって、LV2を理解するには「ファイル形式」「実行時ABI」「ホスト側の発見・接続・スケジューリング」を分ける必要がある[1][2][8]。

## 基本概念

### RDF/Turtleとbundle

LV2の静的メタデータはRDFで表され、通常はTurtle `.ttl` として書かれる。TurtleはRDFグラフをコンパクトなテキスト形式で表すW3C勧告で、主語・述語・目的語のtripleを `@prefix`、`;`、`,` などで読みやすく省略できる[4]。LV2でTurtleが使われる理由は、プラグイン、port、拡張、UI、ライセンス、単位、プリセットのような「意味のある記述」をURIで衝突なく表せるためである[1][2]。

典型的なbundleは次のような構成を取る。

```text
myplugin.lv2/
  manifest.ttl
  myplugin.ttl
  myplugin.so
  myui.so
  presets.ttl
```

`manifest.ttl` はホストが大量のbundleを高速にスキャンする入口なので、一般に小さく保つ。プラグインの詳細は `rdfs:seeAlso <myplugin.ttl>` の先に分けるのが公式Bookでも示される基本形である[2][3]。

### URIと名前空間

LV2では、プラグイン自体、port、UI、拡張、機能、単位などがURIで識別される。URIは必ずしもWeb上で取得可能なURLである必要はなく、グローバルに一意な識別子として使われる[2]。Turtle上では `lv2:`、`atom:`、`ui:`、`doap:`、`rdfs:` のようなprefixを定義して、長いURIを読みやすくする。

この設計は、VSTのようにSDKの構造体やホスト実装の慣習に強く依存する形式とは発想が違う。LV2では、未知の語彙や拡張があってもRDFとしては保持・探索でき、対応していない機能を `requiredFeature` として検出してロードを避ける、といった判断ができる[1][2]。

### ports

LV2 portは、ホストがバッファや値をプラグインへ接続する接点である。コア仕様では、port記述は `lv2:Port`、`lv2:InputPort`、`lv2:OutputPort` のいずれかを型として持ち、さらに `lv2:AudioPort` など具体的なport種別を持つ必要がある[1]。

よく使うport種別は次の通り。

| port種別 | 典型用途 | 実装上の見方 |
|---|---|---|
| `lv2:AudioPort` | 音声サンプル列の入出力 | `float*` バッファをブロック単位で読む/書く |
| `lv2:ControlPort` | gain、cutoff、mixなどの連続/離散パラメータ | 単一 `float` 値として扱うことが多い |
| `atom:AtomPort` | MIDI、時間情報、patchメッセージ、UI通信 | `atom:Sequence` などを通じたイベント列 |
| CV系port | 制御電圧的なサンプル列 | モジュラー/シンセ系で音声rate制御に使う |

重要なのは、`lv2:index` は実行時の接続順として便利だが、プリセットやセッション保存のような永続参照では `lv2:symbol` が安定識別子として重視される点である[1]。そのため、プラグイン更新でport順を変える可能性がある場合でもsymbolを壊さない設計が必要になる。

### 拡張

LV2のコアは意図的に小さい。実用的なプラグインが必要とする多くの機能は拡張で定義される。たとえば、MIDIやUI通信のようなイベント列にはAtom拡張、長いURIをリアルタイム処理で扱いやすい整数IDに写像するにはURID、UIにはUI拡張、状態保存にはState、非リアルタイム処理にはWorker、パラメータ操作にはPatch/Parametersが使われる[5][6]。

Atom拡張は、整数、浮動小数点、文字列、Object、Sequenceなどを持つ汎用データコンテナで、PODとしてコピーできるよう設計されている。`atom:AtomPort` と `atom:Sequence` を使うと、MIDIイベントやテンポ位置イベントのようなタイムスタンプ付きデータをサンプル精度で渡せる[5]。

拡張を読むときは、次の区別が重要である。

- `lv2:requiredFeature`: ホストが対応していなければロードしてはいけない機能。
- `lv2:optionalFeature`: 対応していれば使うが、なくてもロードできる機能。
- `lv2:extensionData`: プラグインが追加インターフェースを提供することを示す記述。
- `atom:bufferType` / `atom:supports`: AtomPortのバッファ型と、その中で扱うイベント型。

### UI

LV2 UI拡張では、UIもプラグインと同じようにbundle内の共有ライブラリとRDFデータとして記述される。プラグイン本体に `ui:ui <plugin-ui-uri>` を関連付け、UI側には `a ui:X11UI`、`ui:GtkUI`、`ui:Qt5UI` などのクラスと `lv2:binary` を記述する[6]。

UIはプラグインDSPと完全に別物として扱うのが安全である。公式UI仕様は、UIコードとプラグイン本体が同じプロセスや同じマシンにロードされるとは限らないため、グローバル変数やsingletonで共有状態を仮定してはいけない、と説明している[6]。実装上は、UIがhostの `write_port()` 相当の経路でcontrol portやAtomPortへ値を書き、プラグインからUIへの通知もportイベントやAtomメッセージで行うと考える。

## 主要論点

### 1. 「RDFは面倒」だが、ホストの発見・検証・自動UIに効く

LV2のTurtleは、プラグイン開発者には最初とっつきにくい。日本語の実装記事でも、LV2プラグインが `.so` と `manifest.ttl` から成り、port定義までTurtleで書く点が特徴として紹介されている[10]。ただし、この面倒さはホスト側の利益と表裏である。ホストはコードをロードせずに、プラグイン名、カテゴリ、port数、control範囲、単位、UI有無、必要拡張を読める[1][2]。

これは制作環境でも意味がある。たとえばArdourやCarlaはプラグインをスキャンし、一覧表示、検索、カテゴリ分け、自動生成UI、セッション復元を行う。LV2のメタデータが壊れていると、DSPコード自体が正しくてもホストから見えない、portが期待通り接続されない、UIが出ない、といった問題につながる。

### 2. LV2の「拡張可能性」は互換性の両刃である

LV2は拡張でほぼ何でも表現できるが、ホストとプラグインの対応範囲が一致しなければ使えない。`requiredFeature` にした機能へホストが対応していなければ、ホストはロードを避けるべきである[1]。一方、`optionalFeature` は使えれば便利だが、なくても成立する設計にしておく必要がある。

制作側から見ると、「LV2対応ホストなら全LV2プラグインが同じように動く」とは限らない。特にUI toolkit、外部UI、Worker、State、Patch、Atomイベントの細部はホスト差が出やすい。Ardourで使えるが別ホストでUIが出ない、Carlaでは読めるがDAW内では自動UIになる、という状況はこの拡張モデルを背景に理解できる。

### 3. port設計は音作りだけでなくセッション互換性を左右する

LV2 portは、単に「入力1、出力1、パラメータ3」という配線表ではない。`lv2:symbol`、単位、最小/最大/default、scale point、port property、designationなどをどこまで書くかで、ホストの自動UI、オートメーション、プリセット、セッション復元の質が変わる[1][2]。

特にcontrol portは、ユーザーから見るとノブやスライダーだが、ホストから見ると保存・自動化されるAPIである。あとからsymbolを変えると、過去のセッションやプリセットが値を復元できなくなる可能性がある。プラグイン開発時は、DSP内部の変数名よりも、公開APIとしてのport symbolを安定させる意識が必要になる。

### 4. UIは「同梱GUI」と「ホスト生成UI」を分けて考える

LV2プラグインは独自UIを持てるが、必須ではない。Ardourの説明でも、LV2はプラグイン独自GUIを提供できるが、ホストが提供するUIを使う場合もあるとされる[7]。これは、RDFでcontrol portの名前や範囲が記述されているため、ホストが汎用ノブ/スライダーUIを生成できるからである。

独自UIがある場合でも、UIはDSP本体とは分離されたLV2リソースである[6]。この分離は、ヘッドレス環境、ネットワーク透過、別プロセスUI、クラッシュ隔離には有利だが、UI toolkit依存の互換問題も生む。Linuxディストリビューション更新で古いGTK系UIが動かない場合でも、DSP本体と汎用UIは動くことがあり得る。

### 5. Linux audioではArdourとCarlaで役割が違う

ArdourはDAWとして、録音、編集、ミックス、オートメーション、セッション保存の中でLV2を使う。公式マニュアルは、Linux上のLV2 bundle検索先として `/usr/lib/lv2/`、`/usr/local/lib/lv2/`、`LV2_PATH` を挙げ、LV2をLADSPAより新しいフル機能APIとして説明している[7]。

Carlaはモジュラーなプラグインホストとして、LV2だけでなくLADSPA、DSSI、VST、AU、SF2/SFZなどを扱い、Rack/Patchbay、JACK/ALSA等のドライバ、MIDI CC automation、OSC remote controlを備える[8]。そのため、制作では「単体ホスト・ルーティング・プラグイン検証」、開発では「DAWに入れる前のLV2動作確認」に使いやすい。

## 信頼できるソースの読み方

LV2の仕様判断では、まず `lv2plug.in` のコア仕様、各拡張仕様、公式Book、bundle定義を読むのがよい[1][2][3][5][6]。特に「MUST」「SHOULD」「requiredFeature」「port symbol」などの規範的な表現は、ブログ記事より公式仕様を優先する。

RDF/Turtleの一般的な構文は、LV2記事ではなくW3C RDF 1.1 Turtle勧告で確認する[4]。LV2のTurtle例は実装に直結するが、Turtleそのものの文法やRDF graphとしての意味はW3C資料が一次資料である。

ArdourやCarlaでの使い方は、それぞれの公式マニュアルや公式READMEを優先する[7][8]。Linux Audio Wikiはコミュニティ資料として、Linux audio ecosystemの俯瞰には役立つが、細かな仕様の根拠には使いすぎない[9]。

## 日本語ソースで確認した点

日本語では、LV2仕様そのものの公的翻訳や網羅的な標準解説は見つけにくい。今回は、atsushieno氏の「LV2の概要」と、JURABIによるLV2プラグイン制作記事を補助資料として確認した[10]。

日本語資料で確認できた主な点は、LV2ホストとしてArdour、Audacity、Carla、Qtractorなどが挙げられること、LV2ホスティングにはlilvのようなライブラリが使えること、そして実装者目線では `.so`、`manifest.ttl`、詳細 `.ttl`、port定義というファイル構成が重要になることである[10]。ただし、仕様上の断定はLV2公式仕様・公式Bookで裏取りした。

## 限界と未解決問題

- LV2は拡張が多く、この記事ではAtom、UI、port、bundleを中心にした。State、Worker、Patch、Presets、Units、MIDI、Timeなどは個別ノート化が必要である。
- Linux audioの実環境では、JACK、ALSA、PipeWire、ディストリビューションのパッケージング、Flatpak sandbox、UI toolkitの有無が絡む。LV2仕様だけでは「なぜ見えない/鳴らない/GUIが出ない」問題を完全には説明できない。
- 商用DAWの主流プラグイン形式はVST3/AU/AAXが中心で、LV2はLinux・オープンソース・組み込み/研究用途で強い。制作ワークフローでは、使用ホストと配布先を先に決めて形式を選ぶ必要がある。
- Ardour/Carlaの対応状況はバージョンで変わる。実際に使う場合は、対象バージョンの公式マニュアル、パッケージ、ログ、プラグインスキャン結果を確認する。

## 次に学ぶべき概念

- RDF tripleとTurtle構文
- LV2 bundleと `manifest.ttl`
- `lv2:AudioPort` / `lv2:ControlPort` / `atom:AtomPort`
- URID map
- Atom SequenceとMIDIイベント
- LV2 State拡張
- LV2 Worker拡張とリアルタイム安全性
- LV2 UI拡張と外部UI
- lilv / serd / sord / sratom
- JACK、ALSA、PipeWireの役割分担
- Ardourのプラグインスキャン
- CarlaのRack/Patchbayモード

## 関連ノート

- [[AU Audio Unitの基本]]

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の整理候補に本ノートを追加。
- 既存の `OSCと音楽制御プロトコル`、`MIDI 1.0の基本構造`、`バッファサイズ・レイテンシ・リアルタイム処理` と合わせて「音楽制御プロトコル・プラグイン規格」クラスターを作る候補。
- 未作成候補として「JACK・ALSA・PipeWireのLinux audio信号経路」「VST3・CLAP・LV2の比較」をMOC下に置く候補。

## 参考文献

[1] LV2 Project. "LV2: An extensible open standard for audio plugins." LV2 Core Specification. https://lv2plug.in/ns/lv2core

[2] David Robillard. "Programming LV2 Plugins." LV2 Project. https://lv2plug.in/book/

[3] LV2 Project. "Bundle Definition." https://lv2plug.in/pages/bundle-definition.html

[4] W3C RDF Working Group. "RDF 1.1 Turtle: Terse RDF Triple Language." W3C Recommendation. https://www.w3.org/TR/turtle/

[5] LV2 Project. "LV2 Atom." https://lv2plug.in/ns/ext/atom

[6] LV2 Project. "LV2 UI." https://lv2plug.in/ns/extensions/ui

[7] Ardour Project. "The Ardour Manual: Working With Plugins / Getting More Plugins / Files and Directories Ardour Knows About." https://manual.ardour.org/working-with-plugins/ ; https://manual.ardour.org/working-with-plugins/getting-plugins/ ; https://manual.ardour.org/appendix/files-and-directories/

[8] KXStudio / falkTX. "Carla Plugin Host Documentation and README." https://kx.studio/Documentation:Manual:Carla ; https://github.com/falkTX/Carla

[9] LinuxAudio.org Wiki. "Plugins for Effects, Filters and Instruments / LV2." https://wiki.linuxaudio.org/wiki/linux_plugins ; https://wiki.linuxaudio.org/apps/all/lv2

[10] Atsushi Eno. "LV2の概要." ものがたり, 2019-12-11. https://atsushieno.hatenablog.com/entry/2019/12/11/121851 ; JURABI. "LV2プラグインの作り方 (1) 簡単なオーバードライブ." 2018-03-25. https://blog.jurabi.jp/making-lv2-plug-in-1-simple-overdrive/

## 更新ログ

- 2026-04-29: 初版作成。LV2公式仕様、W3C Turtle、Ardour/Carla公式資料、日本語実装解説を確認し、RDF/Turtle、拡張、ports、UI、Linux audioでの利用を整理。
