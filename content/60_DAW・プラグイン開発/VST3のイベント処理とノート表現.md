---
title: "VST3のイベント処理とノート表現"
description: "VST3におけるNoteOn/Off、poly pressure、Note Expression、MIDI入力との違い、シンセ実装での扱いをSteinberg公式資料を中心に整理する。"
aliases:
  - "VST3のイベント処理とノート表現"
  - "VST3 Note Expression"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - VST3
  - MIDI
  - シンセサイザー
research_question: "VST3ではNoteOn/Off、poly pressure、note expression、MIDI入力との違いをどう扱い、シンセ実装ではどのようにボイスと表現制御へ結びつけるべきか。"
source_policy: "Steinberg Developer PortalとVST 3 SDK APIリファレンスを一次資料として優先し、日本語ではSteinberg Japan公式ページとMIDI/ポリアフタータッチ関連の公式・専門資料で用語と利用文脈を確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VST3のイベント処理とノート表現

## このノートの問い

VST3では、従来の「MIDIを受け取って鳴らす」という理解だけでは足りない。NoteOn/NoteOff、PolyPressure、Note Expression は VST3 の `Event` として処理されるが、CC、ピッチベンド、チャンネルプレッシャーは原則としてプラグインの `Parameter` 側に写像される。本ノートでは、Steinberg公式資料を基準に、VST3のイベント入力、ノートID、poly pressure、Note Expression、MIDI入力との違い、シンセ実装でのボイス管理を整理する。

## 先に要点

VST3では、VST2のように「MIDIそのもの」をプラグインAPIに含める設計ではなく、MIDI概念をVST3のイベントバス、イベント、パラメータへ翻訳して扱う。Steinberg公式資料は「VST3にMIDIは含まれないが、MIDIとの相互変換に適した概念をEventで提供する」と説明している[1]。

NoteOn/NoteOffは `Vst::NoteOnEvent` / `Vst::NoteOffEvent` として `ProcessData::inputEvents` から届く。NoteOnは `channel`、`pitch`、`tuning`、`velocity`、`length`、`noteId` を持ち、NoteOffは対応する `noteId` を持つ[3]。シンセ実装では、発音中ボイスを `noteId` で引けるようにしておくのがVST3らしい扱いになる。

PolyPressureは `Vst::PolyPressureEvent` で、`channel`、`pitch`、`pressure`、任意の `noteId` を持つ[3]。ただし、SteinbergのNote Expression解説は、MIDIのpoly pressureは「ピッチごと」に作用する例外であり、「特定の発音イベント」そのものへ割り当てる仕組みではない、と区別している[2]。

Note Expressionは、`noteId` によって各ノートイベントへ紐づくVST3独自の表現制御である。Steinbergは、MIDIのチャンネル単位コントローラー制限を越えて、ポリフォニックな配置内の個々のノートへアーティキュレーション情報を与える仕組みとして説明している[2]。

実装上は、インストゥルメント側にイベント入力バスを用意し、コントローラー側で `INoteExpressionController` を実装して対応するNote Expression種別をホストへ公開し、プロセッサー側で `kNoteExpressionValueEvent` を受けて対象ボイスへ反映する[2]。Note Expressionを名乗るだけでは足りず、ホストに「どのNote Expressionを扱えるか」を知らせる必要がある。

## 背景

MIDI 1.0の中心はチャンネル・ボイス・メッセージであり、Note On/Off、Control Change、Channel Pressure、Pitch Bendなどは基本的にチャンネル単位で流れる。これに対してVST3は、プラグイン処理の内部インターフェースとして、音声バッファ、パラメータ変更、イベントリストを分ける。`ProcessData` には `inputParameterChanges` と `inputEvents` が別々に存在し、前者はパラメータ変更、後者はノートなどのイベントを運ぶ[4]。

この分離は、シンセ実装で重要になる。たとえばNoteOn/Offは発音・消音のイベントとして扱う。一方、MIDI CC1のモジュレーションホイールやPitch Bendは、VST3では単純な生MIDIイベントではなく、ホストがプラグインのパラメータへ写像して渡すのが基本である[1]。つまりVST3インストゥルメントを書くときは、「MIDI受信ループ」をそのまま移植するのではなく、`inputEvents` と `inputParameterChanges` の両方を読む設計にする。

Steinberg JapanのVST3紹介も、VST3には専用イベントバスがあり、基本的にはMIDI信号によりパラメータを制御するが、MIDI規格に制限されているわけではないと説明している[8]。これは、VST3のイベント処理をMIDI互換のためだけでなく、より広い演奏表現のための抽象層として読むべきことを示している。

## 基本概念

### EventとIEventList

VST3の `Event` は、特定のイベントバスに属する単一イベントを表す構造体で、`kNoteOnEvent`、`kNoteOffEvent`、`kPolyPressureEvent`、`kNoteExpressionValueEvent`、`kNoteExpressionTextEvent`、`kDataEvent` などの種類を持つ[3]。イベントは `IEventList` 経由で列挙され、`getEventCount()`、`getEvent(index, Event&)`、`addEvent(Event&)` が定義されている[4]。

各イベントには `sampleOffset` があり、処理ブロック先頭から何サンプル目のイベントかを表す[3]。したがって、シンセはブロック単位でまとめてイベントを処理しつつ、発音開始・終了や表現値の変化をサンプル位置に合わせて適用できる。

### NoteOnEvent

`NoteOnEvent` は、イベントバス内チャンネルを示す `channel`、0-127の `pitch`、セント単位の `tuning`、0.0-1.0の `velocity`、任意のサンプル長 `length`、そして `noteId` を持つ[3]。VST3の `pitch` はMIDIノート番号に似ているが、`tuning` と `noteId` が加わることで、単なるMIDI Note Onより多い情報を運べる。

`length` は任意であり、NoteOffは別途来る必要がある[3]。この点は実装上重要で、`length` だけでボイス寿命を決めるのではなく、NoteOffイベントを受ける前提でボイス状態を管理する。

### NoteOffEvent

`NoteOffEvent` は `channel`、`pitch`、`velocity`、対応するNoteOnの `noteId`、`tuning` を持つ[3]。シンセ実装では、NoteOffの `noteId` が有効ならそのIDに対応するボイスをreleaseへ移す。`noteId` が利用できない場合は `-1` になりうるため、ホスト互換性を考える実装では、同一ピッチ・同一チャンネルの未解放ボイスをスタックで管理するフォールバックが必要になる。

### PolyPressureEvent

`PolyPressureEvent` は、`channel`、`pitch`、0.0-1.0の `pressure`、任意の `noteId` を持つ[3]。MIDI 1.0のPoly Key Pressureに対応するが、VST3 API上では `noteId` があれば特定ノートへ適用できる余地がある。ただし、SteinbergのNote Expression解説が強調するように、MIDI由来のpoly pressureは基本的に「同じピッチの鍵」に対する圧力であり、同じピッチを重ねて発音した2つのノートを必ず区別できるとは限らない[2]。

Apple Logic Proの日本語ヘルプでも、ポリアフタータッチは一部MIDIキーボードで各キー下のプレッシャーセンサーから発生し、より強く押されたノートにのみ影響すると説明され、値は0-127として扱われる[9]。これは制作現場の用語確認には有用だが、VST3内では圧力値がfloat化され、イベントとボイスの紐づけはホストが提供する `noteId` の有無に左右される。

### Note Expression

Note Expressionは、VST3.5で導入された、特定の演奏中ノートを制御・変更するための仕組みである[2]。プラグインは `INoteExpressionController` を実装し、対応するExpression数、種別情報、表示用の値変換をホストへ公開する[2]。

VST3 SDKには、Volume、Pan、Tuning、Vibrato、Expression、Brightness、Text、Phoneme、Custom範囲などのNote Expression種別IDが定義されている[5]。`NoteExpressionTypeInfo` は、種別ID、タイトル、単位、値の範囲、関連パラメータID、bipolar/one-shot/absoluteなどのフラグを持ち、プラグインがどのNote Expressionをどの範囲で扱うかをホストへ説明する構造体である[5]。

## 主要論点

### 1. VST3の「MIDI入力」は生MIDI入力ではない

VST3公式資料は、VST2と違ってMIDIはVST3に含まれないと明言する[1]。ただし、MIDI 1.0のPortはVST3のEvent Bus、ChannelはEvent Bus内チャンネル、Note-Onは `Vst::NoteOnEvent`、Note-Offは `Vst::NoteOffEvent`、Poly Key Pressureは `Vst::PolyPressureEvent`、SysExは `DataEvent` として対応づけられる[1]。

一方、MIDIのControl Change、Channel Pressure、Pitch Bendは、VST3では `Parameter` と `IMidiMapping` / `IMidiMapping2` に対応づけられる[1]。このため、シンセの音色パラメータやピッチベンド処理は、イベントリストだけを見ていると取りこぼす。VST3実装では、ノートイベント処理とパラメータ変更処理を別レイヤーで設計する必要がある。

### 2. noteIdは「同じピッチの別発音」を区別する鍵になる

MIDI 1.0のNote On/Offは、通常 `channel + pitch` でノートを識別する。しかし、同じ鍵を重ねて発音した場合、同じ `channel + pitch` の複数ボイスが存在しうる。VST3の `noteId` は、この発音イベント単位の識別子として働く。NoteOnは `note identifier` を持ち、NoteOffは対応するNoteOn識別子を持つ[3]。

実装では、発音開始時に `noteId` が有効なら `unordered_map<int32, Voice*>` のような対応表へ登録する。NoteOff、PolyPressure、Note Expressionは、まず `noteId` で対象ボイスを探す。`noteId == -1` の場合に備えて、`channel + pitch` から未解放ボイスを探すフォールバックも持つ。ここを曖昧にすると、サステイン、同音連打、リリース中の再発音、同じピッチのユニゾンでボイスを誤って解放しやすい。

### 3. PolyPressureとNote Expressionは似ているが同じではない

PolyPressureは圧力値を送るイベントで、MIDIのPoly Key Pressureに対応する[1][3]。これは「各キーごとのアフタータッチ」として理解しやすい。日本語のDTM用語資料でも、ポリフォニックキープレッシャーは各鍵盤ごとに独立したプレッシャー情報を表すが、鍵ごとのセンサーが必要でデータ量も増えるため一般には多用されにくいと説明される[10]。

Note Expressionはより広い。圧力だけでなく、チューニング、音量、パン、明るさ、テキスト表現などを、特定の `noteId` に紐づけて扱える[2][5]。Steinberg JapanのVST Expression解説も、Note ExpressionではコントローラーデータをMIDIノートイベントに直接付随した形で表示・編集でき、ノートの移動、コピー、削除にコントローラーが追従すると説明している[7]。制作上は「ノートにくっついた表現データ」、実装上は「`noteId` で対象ボイスを特定する表現イベント」と捉えると理解しやすい。

### 4. MPEとNote Expressionの関係

Steinberg公式資料では、MPEはVST3のNote ExpressionおよびPhysical UIに対応づけられる[1]。また、VST3 wrapperのMPEサポートは、MPEをNote Expressionへ変換するための仕組みとして説明されている[6]。つまり、VST3内部ではMPEをそのまま「MIDIチャンネル分割」として処理するより、ホストまたはラッパーがNote Expressionへ翻訳し、プラグインが発音イベント単位の表現として受ける設計が自然である。

ただし、MPEはMIDI 1.0由来のチャンネル割り当て規約であり、Note ExpressionはVST3 APIのイベント表現である。この2つは目的が近いが、同じ階層の仕様ではない。MPE対応コントローラー、DAW、VST3ホスト、プラグイン、ラッパーのどこで変換されるかを確認しないと、期待したピッチ、圧力、明るさの表現がプラグインへ届かないことがある。

### 5. シンセ実装では「ボイス状態」と「表現状態」を分ける

VST3シンセでは、NoteOnを受けたらボイスを確保し、`pitch`、`tuning`、`velocity`、`noteId` を初期状態へ入れる。NoteOffを受けたら、対応ボイスをreleaseへ移す。PolyPressureやNote Expressionは、発音中またはリリース中のボイスの状態を更新する。

SteinbergのNote Expression実装例では、NoteOnで `noteId` を保持し、NoteOffでそのIDに対応するボイスをreleaseし、`kNoteExpressionValueEvent` では `noteExpressionValue.noteId` からボイスを探して値を適用する。さらに、Note Expressionイベントはノートがrelease状態に入った後にも来る可能性があるため、まだボイスが存在すれば適用し、既に終了していれば無視する、という扱いが示されている[2]。

実装上の典型的な状態は次のようになる。

| 入力 | 主なキー | 更新対象 | 実装上の扱い |
|---|---|---|---|
| NoteOn | `noteId`、`channel`、`pitch` | 新規ボイス | ボイス確保、初期pitch/tuning/velocity設定 |
| NoteOff | `noteId`、`channel`、`pitch` | 既存ボイス | release開始、サステイン処理との整合確認 |
| PolyPressure | `noteId` または `channel + pitch` | 既存ボイスまたは同ピッチ群 | 圧力モジュレーション更新 |
| NoteExpressionValue | `noteId`、`typeId` | 既存ボイス | pitch/volume/pan/brightness等を個別更新 |
| ParameterChange | `ParamID` | グローバル/パート/全ボイス | CC、Pitch Bend、音色パラメータなどの更新 |

### 6. 値の解像度をMIDI 0-127に閉じ込めない

VST3公式資料は、MIDI 1.0、MIDI 2.0、VST3の値解像度を比較し、VST3ではVelocityやPoly Pressureが32bit float、パラメータやNote Expressionがより高い解像度で扱えると説明している[1]。したがって、VST3内部のモジュレーション設計では、0-127の整数を前提にせず、正規化floatやdouble精度のパラメータとして扱うほうがよい。

たとえばNote ExpressionのTuningは、VST3の定義では正規化値から半音単位のplain値へ変換される。Steinbergの実装例では、`plain = 240 * (norm - 0.5)` の形でチューニング値を扱い、プラグイン側が対応範囲を1オクターブなどに制限してホストへ説明する[2]。これは、MIDI Pitch Bendの14bit値とピッチベンドレンジの組み合わせとは別の発想である。

## 信頼できるソースの読み方

このテーマでは、最も信頼できる一次資料はSteinbergのVST 3 Developer PortalとVST 3 SDK APIリファレンスである。イベント構造、`ProcessData`、`IEventList`、NoteOn/Off、PolyPressure、Note Expression種別はAPI仕様そのものを確認する必要がある[1][3][4][5]。

Steinberg JapanのVST Expression/VST3ページは、制作・編集上の意味を日本語で確認する補助資料として使える。特に、Note Expressionが「ノートに付随したコントローラーデータ」として編集されること、VST3がMIDI規格の制限に閉じないイベントバスを持つことを日本語で確認できる[7][8]。

MIDIやMPEとの比較では、MIDI Association/AMEIの仕様資料が本来の一次資料になる。ただし本ノートではVST3側の扱いを中心にしたため、MIDIそのものの詳細は既存ノート [[MIDI 1.0の基本構造]]、[[MIDI 2.0で何が変わるか]]、[[MPEとポリフォニック表現]] へ接続するに留める。

## 日本語ソースで確認した点

Steinberg JapanのVST Expression 2ページで、Note ExpressionはCubase 6で搭載され、MIDIノートイベントへ直接付随する形でコントローラーデータを表示・編集できることを確認した[7]。また、従来のMIDIコントローラーはチャンネル単位で、同じトラック/チャンネルで同時に鳴る他のノートにも影響するが、VST3の新しいコントローラーイベントにより個別ノートへアーティキュレーション信号を送れる、という説明も確認した[7]。

Steinberg JapanのVST3ページでは、VST3に専用イベントバスがあり、MIDI信号による制御を扱いつつもMIDI規格に制限されないことを確認した[8]。これはDeveloper Portalの「VST3にMIDIは含まれないが、MIDIとの相互変換に適した概念を持つ」という説明と整合する[1]。

ポリアフタータッチについては、Apple Logic Proの日本語ヘルプで、ポリアフタータッチイベントが各キー下のプレッシャーセンサーで発生し、値が0-127として表示されることを確認した[9]。また、g200kgのDTM用語辞典で、ポリフォニックキープレッシャーがMIDI規格上のキー単位圧力であり、チャンネルプレッシャーと異なることを日本語で確認した[10]。ただし、仕様根拠としてはSteinberg/VST3公式資料とMIDI公式資料を優先する。

## 限界と未解決問題

本ノートはVST3 SDKのイベント構造とSteinberg公式資料を中心に整理しているため、JUCE、iPlug2、VSTGUI、CLAP、AUv3など各フレームワークでの抽象化差までは扱っていない。特にJUCEなどのラッパーを使う場合、VST3 Note Expressionがどこまで素通しされるかはバージョンと実装に依存する。

ホスト互換性にも注意が残る。VST3仕様上は `noteId` が用意されているが、常に有効とは限らず、`-1` の場合がある[3]。堅牢なシンセでは、`noteId` がある場合の精密なボイス管理と、ない場合のMIDI的な `channel + pitch` 管理の両方を持つ必要がある。

Note Expressionの出力イベント、録音、他プラグインへの中継については、ホストごとの対応差が大きい可能性がある。本ノートでは入力側のシンセ実装を主対象とし、出力Note Expressionの実運用検証は扱っていない。

## 次に学ぶべき概念

- VST3 `ProcessData` とリアルタイム安全な処理設計
- `IParameterChanges` とサンプルアキュレート・オートメーション
- `INoteExpressionController` の実装手順
- VST3のイベントバスとユニット/チャンネル設計
- `noteId == -1` 時のボイス管理戦略
- MPEからVST3 Note Expressionへの変換
- MIDI 2.0 Per-Note ControllerとVST3 Note Expressionの違い
- CLAP Note Expressionとの比較
- サステインペダルとNoteOff/noteIdの整合
- ポリフォニックシンセのボイスアロケーション

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` に「MIDI / プラグイン規格 / シンセ実装」系の項目を作る場合、本ノートを [[MIDI 1.0の基本構造]]、[[MIDI 2.0で何が変わるか]]、[[MPEとポリフォニック表現]] の近くに追加する。
- 「シンセサイザー実装」系のまとまりを作る場合、[[サブトラクティブシンセシスの全体像]]、[[モジュレーションマトリクスの設計思想]]、[[包絡線とADSRの実装]] と並べて、本ノートを「外部演奏イベントをボイスへ割り当てる入口」として追加する。
- 保存先候補は現状どおり `90_未分類・インボックス/`。将来整理するなら `20_MIDI・電子楽器規格/` または `40_シンセサイザー実装/` のようなディレクトリが候補になる。

## 参考文献

[1] Steinberg Media Technologies GmbH. "About MIDI in VST 3." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/About%2BMIDI/Index.html

[2] Steinberg Media Technologies GmbH. "[3.5.0] Note Expression." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.5.0/INoteExpressionController.html

[3] Steinberg Media Technologies GmbH. "VST 3 Interfaces: Event, NoteOnEvent, NoteOffEvent, PolyPressureEvent Struct References." VST 3.8 SDK API Reference. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1Event.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1NoteOnEvent.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1NoteOffEvent.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1PolyPressureEvent.html

[4] Steinberg Media Technologies GmbH. "VST 3 Interfaces: ProcessData Struct Reference and IEventList Class Reference." VST 3.8 SDK API Reference. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1ProcessData.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IEventList.html

[5] Steinberg Media Technologies GmbH. "VST 3 Interfaces: Steinberg::Vst Namespace Reference / NoteExpressionTypeIDs and NoteExpressionTypeInfo." VST 3.8 SDK API Reference. https://steinbergmedia.github.io/vst3_doc/vstinterfaces/namespaceSteinberg_1_1Vst.html / https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1NoteExpressionTypeInfo.html

[6] Steinberg Media Technologies GmbH. "[3.6.12] MPE support for Wrappers." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.6.12/IVst3WrapperMPESupport.html

[7] Steinberg Japan. "VST Expression 2." https://japan.steinberg.net/de/company/technology/vst_expression.html

[8] Steinberg Japan. "VST3：更に進化したVSTの最新版." https://japan.steinberg.net/de/company/technology/vst3.html

[9] Apple. "Mac用Logic Proのポリアフタータッチイベント." Appleサポート. https://support.apple.com/ja-jp/guide/logicpro/lgcp2158229a/mac

[10] g200kg. "Polyphonic Key Pressure ポリフォニックキープレッシャー." 偏ったDTM用語辞典. https://www.g200kg.com/jp/docs/dic/polyphonickeypressure.html

## 更新ログ

- 2026-04-29: 初稿作成。Steinberg公式Developer Portal/API Referenceを中心に、VST3のEvent、NoteOn/Off、PolyPressure、Note Expression、MIDI入力との違い、シンセ実装でのボイス管理を整理した。
