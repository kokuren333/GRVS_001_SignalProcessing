---
title: "VSTプラグイン規格の歴史とVST3"
description: "VST2からVST3への変化を、コンポーネント/コントローラ分離、イベント、バス、パラメータの観点から整理する。"
aliases:
  - "VSTプラグイン規格の歴史とVST3"
  - "VST3"
  - "VSTプラグイン規格"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - VST
  - 音楽制作
  - 信号処理
research_question: "VST2からVST3への変化、コンポーネント/コントローラ分離、イベント、バス、パラメータをどう整理すればよいか。"
source_policy: "Steinberg公式Developer Portal、VST3 SDK/APIリファレンス、Steinberg Help Center、日本語Steinbergページを一次資料として優先し、実装者向けの論点は公式SDK READMEとAPI文書で確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VSTプラグイン規格の歴史とVST3

## このノートの問い

VSTはDAWなどのホストアプリケーションと、エフェクト/音源プラグインを接続するためのプラグイン規格である。このノートでは、VST2からVST3への変化を「単なるバージョンアップ」ではなく、ホストとプラグインの責務分担を作り直した設計変更として読む。特に、コンポーネント/コントローラ分離、イベント、バス、パラメータ、オートメーションの扱いを整理する。

## 先に要点

VSTはSteinbergが1996年に導入したVirtual Studio Technologyを出発点とし、VST3は2008年1月17日のSDK 3.0.0から始まる大きな改訂である[1][2]。

VST3はVST2系と後方互換のAPIではない。SteinbergのSDK READMEは、VST3を長く使われたVSTプラグインインターフェースの全面的な作り直しであり、古いVSTバージョンとは互換ではないと説明している[3]。

VST2からVST3への中心的な変化は、音声処理を行うProcessor側と、GUI/編集・パラメータ提示を担うEdit Controller側を分離できるようにした点である。VST3の基本構造では、Processorは `Vst::IAudioProcessor` と `Vst::IComponent`、Controllerは `Vst::IEditController` として整理される[4]。

VST3では、MIDIをそのままVST2的な「MIDIイベント列」として内包するのではなく、Note On/Off、Poly Pressure、Note Expression、Data Event、パラメータなどのVST3概念へ写像する。Steinberg公式文書も「VST2と異なり、MIDIはVST3に含まれない」と明記している[5]。

VST3のバスは「一緒に扱われるデータチャンネルの集合」であり、Audio/Event、Input/Output、Main/Auxの区別を持つ。これにより、サイドチェイン、複数出力、イベントバス、未使用バスの無効化が仕様上の中心概念になる[6]。

パラメータはホストに公開される制御対象であり、各パラメータには一意の32bit IDが割り当てられ、値は原則として0.0から1.0の64bit浮動小数点正規化値でやり取りされる[7]。

## 背景

SteinbergのVST Developer Portalは、VSTを1996年に開始されたプラグイン/仮想楽器の標準として位置づけ、DAWなどのホストが音声またはイベントストリームをプラグインへ渡し、プラグインが処理結果を返すモデルとして説明している[1]。この見方では、VSTプラグインはホストから見ると、任意数の入力、出力、関連パラメータを持つブラックボックスである[1]。

VST2は長く普及したが、SteinbergはVST2 SDKの保守・提供を段階的に終了し、2022年1月19日付のHelp Center記事でVST2の廃止をVST3への移行過程の最終段階と説明した[8]。同記事では、Steinbergホストが当時VST2互換性を提供し続ける一方で、今後はVST3互換性に集中する方針が示されている[8]。

VST3 SDKのバージョン履歴では、3.0.0が2008年1月17日、3.0.1が2008年3月19日、3.5.0が2011年2月4日、3.8.0が2025年10月20日にリリースされている[2]。つまりVST3は2008年に始まった仕様であり、2026年時点では継続的に拡張されている現行系の規格として読むべきである。

日本語のSteinberg公式ページも、VST3を「完全に書き換えられたコード」による新機能群として説明し、マルチダイナミックI/O、バスの有効/無効切り替え、サンプルアキュレートオートメーション、パラメータのツリー管理、MIDI規格を超えるイベント処理、VSTインストゥルメントへのオーディオ入力バス、マルチMIDI I/O、64bit処理を特徴として挙げている[9]。

## 基本概念

### ホスト、プラグイン、ブロック処理

VSTの基本は、ホストが音声ブロックとイベント/パラメータ情報をプラグインへ渡し、プラグインが処理して返すことである。VST3 SDK READMEは、音声ストリームが一連のブロックに分割され、ホストがそのブロックを順に供給し、ブロックサイズはホストと実行環境が管理すると説明している[3]。これは[[バッファサイズ・レイテンシ・リアルタイム処理]]の話と直結する。

VST3 APIリファレンスの `ProcessData` は、1回の処理呼び出しに必要な情報をまとめる構造体で、`numSamples`、入力/出力AudioBusBuffers、`inputParameterChanges`、`inputEvents`、`processContext` などを含む[10]。したがってVST3の処理は、音声バッファだけではなく、パラメータ変更キューとイベントリストを同じ処理ブロックの文脈で読む設計になっている。

### コンポーネント/コントローラ分離

VST3の基本構造では、音声処理・入出力・状態管理側がProcessor、GUI・パラメータ表示・編集側がEdit Controllerである。公式API文書は、VST3のエフェクト/音源が基本的にProcessing partとEdit controller partからなり、Processorは `Vst::IAudioProcessor` + `Vst::IComponent`、Controllerは `Vst::IEditController` だと説明する[4]。

この分離は、GUIとDSPを単に別クラスにするためだけの設計ではない。公式文書は、分離によりホストが両者を異なるコンテキスト、場合によっては異なるコンピュータ上で動かせること、処理用パラメータ変更をサンプル精度で送りつつGUI更新は低頻度でよいことを利点として挙げている[4]。処理部はコントローラが生成されていなくても処理できるようにすべき、という注意も公式文書にある[4]。

### バス

VST3のバスは、プラグインが扱うデータチャンネル群である。API文書は、バスを「一緒に属するデータチャンネルの集合」と説明し、Audio/Event、Input/Output、Main/Auxという種別を持たせている[6]。Auxはサイドチェインなどに使われる。

VST3では、プラグインは固定数の入出力だけに閉じず、バスをAudio/Event、Input/Output、Main/Auxとして定義し、ホスト側で有効/無効を扱える[6]。日本語公式ページも同じ論点を「マルチ ダイナミック I/O」「バスの有効 / 無効切り替え」として説明し、未使用バスを無効化してミキサーを整理しCPU負荷を下げられると述べている[9]。

### イベント

VST3の `Event` 構造体は、特定のイベントバスに属する単一イベントを表す。イベント種別にはNote On、Note Off、Data Event、Poly Pressure、Note Expression Value/Text/Int Value、Chord、Scale、Legacy MIDI CC Outなどがある[10]。

Note Onイベントは、イベントバス内チャンネル、0-127のピッチ、セント単位のチューニング、0.0-1.0のVelocity、サンプルフレーム単位の長さ、`noteId` を持つ[10]。ここで重要なのは、VST3が単に[[MIDI 1.0の基本構造]]のバイト列を流すのではなく、音符イベントとノート単位の表現をVST3の型で扱うことである。

### パラメータとオートメーション

VST3のパラメータは、DSPアルゴリズムを制御するためのホスト公開値である。公式文書は、プラグインがFrequencyなどのパラメータを公開することで、ホストが表示、変更、オートメーション、リモート制御できると説明する[7]。

各公開パラメータには一意の32bit IDが必要であり、この割り当ては任意に変更してはならない[7]。値は常に0.0から1.0の正規化された64bit `double` として伝送される[7]。連続値、2状態スイッチ、多段階リストなどの違いは `stepCount` やフラグでホストへ伝えられる[7]。

オートメーションでは、GUI操作からの変更も、ホスト上のオートメーション再生も、最終的には処理呼び出し内の `IParameterChanges` としてProcessorへ届く。公式文書は、ホストがサンプル精度でオートメーション曲線を再構成できる形で値変更を送信し、プラグインがそれをどう実現するかを担うと説明している[7]。

## 主要論点

### 1. VST3はVST2の上位互換ではなく、責務分担の再設計である

VST3は「VST2に機能を足したもの」と理解すると誤りやすい。SteinbergのSDK READMEは、VST3を古いVSTバージョンと互換ではない全面的な作り直しと説明している[3]。そのため、VST2プラグインをVST3化する作業は、ファイル拡張子やビルドターゲットを変えるだけではなく、入出力、イベント、パラメータ、状態保存、GUI連携をVST3の設計へ写像し直す作業になる。

### 2. ProcessorとControllerの分離は、リアルタイム処理とUI処理の境界を明確にする

VST3のProcessor/Controller分離は、リアルタイム音声スレッドとUIスレッドの混同を避けるための設計として読める。Processorはサンプル単位・ブロック単位の処理、Controllerはパラメータ表示、文字列変換、ユーザー操作、ホストとの編集通知を担う[4][7]。

この分離により、GUIのノブ位置とDSP内部値は同じものではなくなる。ホストに公開されるパラメータはGUI表現に近い正規化値であり、DSPで使うHz、dB、係数、時定数などへの変換はProcessor側で行う[7]。たとえばフィルタのCutoffを0.0-1.0で受け取り、指数スケールでHzへ変換し、さらに[[Biquad EQの係数設計]]のような係数へ落とす、という層分けになる。

### 3. MIDIはVST3内部ではイベント/パラメータ概念へ分解される

VST3では、MIDI 1.0のPortはEvent Bus、ChannelはBus内チャンネル、Note On/OffはNoteOnEvent/NoteOffEvent、Control ChangeやPitch BendはパラメータやMIDI Mapping、MPEはNote Expressionへ対応づけられる[5]。これは[[MIDI 2.0で何が変わるか]]や[[MPEとポリフォニック表現]]とつながる重要な論点である。

利点は、ノート単位の表現や高解像度パラメータをVST3の型として扱えることである。日本語公式ページも、VST3ではピッチのようなコントローラーイベントを特定のノートイベントにのみ作用させる例を挙げている[9]。一方で、VST2的に「MIDI CC列をプラグインがそのまま自由に読む」前提の設計は、VST3ではそのまま移植できない。MIDI処理系プラグインや特殊なルーティングを設計する場合、この抽象化が制約にもなる。

### 4. バスは音声入出力だけでなく、イベントとルーティングの設計単位である

VST3のバスはAudioだけではない。`kEvent` バスが存在し、イベント入出力もバスとして扱われる[6]。日本語公式ページも、VST3ではオーディオバスの自由度に加えて専用イベントバスを備えると説明している[9]。

この設計は、マルチティンバー音源、ドラム音源の複数出力、サイドチェインコンプレッサー、ボコーダー、モジュレーション入力などに関わる。日本語公式ページも、VST3ではVSTインストゥルメントにオーディオ入力バスを搭載でき、外部オーディオをVSTiへルーティングできると説明している[9]。

### 5. パラメータは「ホストが理解できる契約」である

VST3のパラメータは、単なるGUIノブの内部変数ではない。ホストがオートメーション、リモートコントロール、プリセット、汎用エディタ、検索、ツリー表示に使う契約である。したがって、公開パラメータIDの安定性、`kCanAutomate`、`kIsBypass`、`kIsReadOnly`、`kIsList` などのフラグ、`stepCount`、文字列変換は実装上の本質になる[7]。

特にオートメーションでは、ホストがProcessorへ送る `IParameterChanges` の各キューにサンプルオフセット付きの変更点が並ぶ[7]。これは、音声バッファ1ブロックの中で「どのサンプル位置から値が変わるか」を再現するための仕組みであり、[[PCMオーディオと浮動小数点処理]]や[[バッファサイズ・レイテンシ・リアルタイム処理]]の理解があると読みやすい。

### 6. VST2廃止は歴史資料としても実務上の制約としても重要である

SteinbergはVST2を廃止し、VST3への移行を明確にした[8]。2026年時点で新規開発を考えるなら、歴史的な互換性や既存ユーザー環境を別にすれば、公式に開かれた開発経路はVST3中心である。

## 信頼できるソースの読み方

この分野では、査読論文よりも仕様書、SDK、APIリファレンス、公式Help Centerが一次資料になる。VSTは標準化団体の公的標準というより、Steinbergが管理してきた実装規格・SDK・商標を中心に成立しているため、Steinberg Developer Portal、VST3 SDK、VST3 API Documentationを最優先した[1][4][7][10]。

実装上の詳細、たとえば `IComponent`、`IAudioProcessor`、`IEditController`、`ProcessData`、`IParameterChanges`、`Event`、`BusInfo` などは、紹介記事ではなくAPIリファレンスで確認する必要がある[4][6][10]。一方、VST2廃止や移行方針のような制度的情報は、Help Centerを読むのが安全である[8]。

注意点として、VST3には古い資料、ホスト依存の実装差、開発者フォーラム上の議論が多い。MIDI CCの扱いなどは実務上の論争点だが、このノートでは公式仕様として確定している点と、移植時に注意すべき設計上の含意を分けた。

## 日本語ソースで確認した点

日本語ではSteinberg公式のVST3ページを確認した。このページは、マルチダイナミックI/O、バスの有効/無効切り替え、サンプルアキュレートオートメーション、パラメータのツリー管理、MIDI規格の制限を超えるパラメータ変更、VSTiへのオーディオ入力バス、マルチMIDI I/O、64bit処理を日本語で説明している[9]。

日本語公式ページは概念説明として有用だが、Processor/Controller分離、`IParameterChanges`、`ProcessData`、`Event`、`BusInfo` のような実装インターフェース名までは詳細に扱わない。そのため、実装用語と引用の主軸は英語のSteinberg Developer Portal/API Documentationで補った[4][6][7][10]。

## 限界と未解決問題

このノートはVST3仕様の入口を整理したものであり、プラグイン実装チュートリアルではない。実際にVST3プラグインを書く場合は、SDKのサンプル、Validator、CMake構成、VSTGUI、ホストごとの差異、スレッド安全性、メモリアロケーション、SIMD、ロックフリー通信などを別途確認する必要がある。

VST3とMIDIの関係は、公式仕様としては「MIDIをVST3概念へ写像する」方向で整理されている[5]。しかし制作現場では、MIDI CC列、SysEx、プラグイン間MIDIルーティング、キースイッチ、既存VST2音源資産に依存する運用が残る。したがって「VST3の抽象化が常に制作上便利」とは限らない。

また、VST3はDAW側の対応品質に強く依存する。仕様上はサンプルアキュレートオートメーションや動的I/Oが定義されていても、すべてのホストが同じUI、同じルーティング、同じイベント変換で動くとは限らない。実務上は対象ホストでの検証が必要である。

## 次に学ぶべき概念

- VST3 SDKのサンプルプラグイン構成
- `IComponent` / `IAudioProcessor` / `IEditController`
- `ProcessData` とリアルタイム音声スレッド
- `IParameterChanges` とサンプルアキュレートオートメーション
- `IEventList` と `Event`
- Note Expression
- サイドチェインとAux Audio Bus
- VST3の状態保存: `getState` / `setState`
- VSTGUIとホスト提供UI
- JUCEなどのラッパーがVST3概念をどう抽象化するか

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- [[MOC｜音楽理論や信号処理|00_MOC/MOC｜音楽理論や信号処理]] に「音楽制作規格・プラグイン規格」または「DAW/プラグイン実装」カテゴリを追加し、本ノート「VSTプラグイン規格の歴史とVST3」を配置する候補。
- 既存のMIDI系ノート群の近くに、VST3、MPE、MIDI 2.0、OSCを束ねる「音楽制御プロトコル」小見出しを作る候補。
- 保存先候補は現時点ではユーザー指定どおり `90_未分類・インボックス/` のまま。将来整理するなら `20_音楽制作規格/`、`40_信号処理・実装/`、または `30_DAW・プラグイン/` が候補。

## 参考文献

[1] Steinberg Media Technologies GmbH. "What is VST?" VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/What%2Bis%2BVST/Index.html

[2] Steinberg Media Technologies GmbH. "Change History." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Versions/Index.html

[3] Steinberg Media Technologies GmbH. "steinbergmedia/vst3sdk: VST 3 Plug-In SDK." GitHub. https://github.com/steinbergmedia/vst3sdk

[4] Steinberg Media Technologies GmbH. "VST 3 API Documentation." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/API%2BDocumentation/Index.html

[5] Steinberg Media Technologies GmbH. "About MIDI in VST 3." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/About%2BMIDI/Index.html

[6] Steinberg Media Technologies GmbH. "VST busses." VST 3 Interfaces, VST 3.8 SDK. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/group__vstBus.html

[7] Steinberg Media Technologies GmbH. "Parameters and Automation." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Parameters%2BAutomation/Index.html

[8] Steinberg Media Technologies GmbH. "VST 2 Discontinued." Steinberg Help Center, updated March 8, 2022. https://helpcenter.steinberg.de/hc/en-us/articles/4409561018258-VST-2-Discontinued

[9] Steinberg Media Technologies GmbH. "VST3：更に進化した VST の最新版." Steinberg Japan. https://japan.steinberg.net/de/company/technology/vst3.html

[10] Steinberg Media Technologies GmbH. "ProcessData Struct Reference" and "Event Struct Reference." VST 3 Interfaces, VST 3.8 SDK. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1ProcessData.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1Event.html

## 更新ログ

- 2026-04-29: 初版作成。Steinberg公式Developer Portal、VST3 SDK/APIリファレンス、Steinberg Help Center、日本語Steinbergページを確認し、VST2からVST3への変化、Processor/Controller分離、イベント、バス、パラメータを整理した。
