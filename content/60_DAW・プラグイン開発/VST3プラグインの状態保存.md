---
title: "VST3プラグインの状態保存"
description: "VST3プラグインにおけるpreset、program list、state serialization、host互換性、バージョニングをSteinberg SDKとJUCE資料から整理する。"
aliases:
  - "VST3プラグインの状態保存"
  - "VST3 state serialization"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/audio-plugin
  - topic/vst3
research_question: "VST3プラグインでpreset、program list、state serialization、hostとの互換性、バージョニングをどう設計すべきか。"
source_policy: "Steinberg VST 3 Developer PortalとVST 3 SDK API referenceを一次資料、JUCE公式API/tutorialを実装資料、日本語Steinbergヘルプを補助資料として扱う。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VST3プラグインの状態保存

## このノートの問い

VST3プラグインで「プリセットを保存する」と言うとき、実際にはホストのプロジェクト保存、`.vstpreset`、factory preset、program list、パラメータオートメーション、旧バージョン互換が混ざりやすい。このノートでは、Steinberg VST 3 SDKとJUCEの公式資料をもとに、preset、program list、state serialization、host互換性、バージョニングを整理する。

## 先に要点

- VST3の単純なプラグインでは、presetデータは基本的に「そのプラグインのstate」であり、presetの管理UIやファイル探索はホスト側の責務とされる[2]。
- ホストはprocessor側の `IComponent::getState/setState` とcontroller側の `IEditController::getState/setState` を使って状態を保存・復元する。復元時はprocessor stateを先にprocessorへ渡し、その後controllerへ `setComponentState` で渡して同期させる[1]。
- `.vstpreset` は拡張子、ヘッダ、class id、chunk listを持つVST3専用ファイル形式で、Steinberg SDKには `PresetFile` helperが用意されている[3]。
- program listは「大量のプログラムを高速切替・キャッシュする必要がある場合」の仕組みで、通常のユーザーpreset保存の代替ではない[2]。
- VST3のParamIDはホストのオートメーションやリモート制御と結び付くため、公開後に安易に変えない。Steinberg資料はID割当を変えないことを求め、パラメータ削除でオートメーションを失う可能性があると説明している[5]。
- バージョンアップやVST2/VST3移行でIDが変わる場合は、VST 3.7.11の `IRemapParamID` やJUCEの `VST3ClientExtensions::getCompatibleParameterIds()` のような互換マッピングを検討する。ただし、すべてのホストが対応するとは限らない[6][9]。
- JUCEでは `AudioProcessor::getStateInformation()` / `setStateInformation()` がホストとの状態保存口であり、`AudioProcessorValueTreeState` を使う場合は `copyState()` でスレッド安全にコピーし、XMLなどへシリアライズして `MemoryBlock` に入れる実装が公式tutorialで示されている[7][8]。

## 背景

VST3は、音声処理を担うprocessorと、パラメータ・GUIを担うedit controllerを分ける設計を持つ[1]。この分離はサンプル精度のオートメーションやホスト側のパラメータ管理には都合がよいが、状態保存では「DSPモデルの状態」と「GUIだけの状態」を混同しない設計が必要になる。

ホストのプロジェクト保存では、プラグインインスタンスの現在状態がホストプロジェクト内に保存される。VST3 presetでは、同じような状態が `.vstpreset` としてファイル化される。Steinberg資料では、単純なプラグインにおけるpresetはstateそのものであり、プラグイン自身がpresetロードUIやprogram listを必ず持つ必要はないと説明されている[2]。

一方、シンセサイザーやサンプラーでは、長いfactory bank、音色名、カテゴリ、ドラムkitのpitch nameなどを扱いたくなる。この場合、VST3のprogram listやunitの仕組みが関係する。ただし、program listは「VST2のprogram/bankと同じもの」と雑に見なすと互換性設計を誤りやすい。

## 基本概念

### State

VST3で最も重要なのは、プラグインの現在状態をバイナリストリームとして保存・復元するstateである。processor側の `IComponent::getState` / `setState` はDSPモデルを保存・復元し、controller側の `IEditController::getState` / `setState` はprocessorに属さないGUI設定、たとえばスクロール位置などを保存・復元する[1]。

復元時の順序も重要である。ホストはprocessor stateをまずprocessorへ渡し、次にcontrollerへ `IEditController::setComponentState` で渡す。controllerはこのstateに合わせてパラメータを同期するが、その過程で `IComponentHandler` callbackを呼んではならない。その後ホストはパラメータを再スキャンして内部表現を更新する[1]。

### Preset

単純なVST3プラグインでは、presetはstateのファイル化と見なせる。Steinberg資料では、preset handlingはホストの仕事であり、factory presetは規定の場所にファイルとしてインストールされ、ホストがそれを探して一覧表示・保存する設計になっている[2][4]。

`.vstpreset` ファイルは、`VST3` header、version、ASCII encoded class id、chunk list offset、data area、chunk listを持つ形式で、拡張子は `.vstpreset` と定義されている。SDKの `PresetFile` helperは、component/controller stateからpresetを保存・ロードするための補助関数を持つ[3]。

### Program List

program listは、巨大なプログラム集合をキャッシュ・プリロードしたい場合の仕組みで、edit controllerが `IUnitInfo` を実装してホストに構造を公開する[2]。program listを使う場合、選択中program indexは `ParameterInfo::kIsProgramChange` を持つprogram selection parameterとしてexportされる必要がある[2][5]。

factory preset poolとしてprogram listを使う場合、ユーザーのパラメータ編集によってfactory itemそのものを書き換えない設計が推奨される。該当programのデータを作業メモリへロードし、編集後の変更はcomponent stateや別のpreset fileに保存する、という分離が必要になる[2]。

### Parameter ID

VST3では、ホストに公開する各パラメータに一意な32bit IDを割り当てる。Steinberg資料は、このID割当を任意のタイミングで変更してはならず、将来バージョンで許容される変化はパラメータの追加・削除に限られるが、削除ではオートメーションデータを失う可能性があると述べている[5]。

このため、state内の保存名、JUCE parameter ID、VST3 ParamID、旧VST2 parameter indexの対応は、リリース後の互換性を左右する。音が再現できるだけでなく、ホスト上のオートメーション、リモートコントロール、preset browser、旧プロジェクト復元が成立するかまで含めて設計対象になる。

## 主要論点

### 1. 「現在状態」と「プリセットファイル」は同じデータを使えても、責務が違う

VST3では、ホストプロジェクト保存とpreset保存のどちらでもstate serializationが中心になる。ただし、ホストプロジェクト保存はセッション再現のため、preset fileはユーザーが音色・設定を選び直すため、factory presetはインストール時に配布される初期候補として使われる。ファイル形式や保存場所はVST3が定めるが、一覧表示や保存UIはホスト側の責務である[2][3][4]。

実装上は、stateに「音を再現するための全パラメータ」と「必要な非パラメータ状態」を含める。たとえば波形ファイルのパス、サンプルmap、oversampling mode、UI上は非公開だがDSPに必要なモード値などは、公開パラメータとは別にstateへ含める候補になる。逆に、ウィンドウ位置やタブ表示のようなGUIだけの情報はcontroller stateへ分けるほうがVST3の分離思想に合う[1]。

### 2. JUCEでは `getStateInformation` / `setStateInformation` を単なる保存関数として過小評価しない

JUCEの `AudioProcessor::getStateInformation()` は、ホストがprocessorの内部状態を保存したいときに呼び、`setStateInformation()` は以前に保存されたblockから状態を復元するために呼ばれる[7]。公式tutorialでは、`AudioProcessorValueTreeState` の `copyState()` からXMLを作り、`copyXmlToBinary()` で `MemoryBlock` に入れ、復元時に `getXmlFromBinary()` と `replaceState()` を使う例が示されている[8]。

`AudioProcessorValueTreeState::copyState()` と `replaceState()` は、`getStateInformation` / `setStateInformation` のように別スレッドからstateへ触れる可能性がある場面を想定してスレッド安全に扱うためのAPIである。ただしロックを使うのでリアルタイム安全ではなく、audio processing内で呼ぶべきではない[8]。

実装では、XMLやValueTreeを使うか、独自バイナリ形式を使うかよりも、次の点が重要になる。

- state blobの先頭に自前のformat versionを入れる。
- 未知のversionや壊れたdataを拒否・fallbackできる。
- parameter IDと保存キーを安定させる。
- 旧versionのstateを読み、現行モデルへ移行するmigration pathを持つ。
- 音声スレッドでstate全体のシリアライズやロックを行わない。

### 3. Program Listは「プリセット一覧を出したいだけ」なら過剰な場合がある

Steinberg資料は、単純なプラグインではprogram listを定義する必要はなく、factory presetは規定場所のpreset fileとしてインストールすればよいとしている[2]。program listを使うべき典型は、大量のprogramを高速切替するためにキャッシュやプリロードが必要なサンプルベース音源のようなケースである[2]。

program listを導入すると、hostにprogram list、program selection parameter、program attributes、必要に応じて `IProgramListData` を提供する責務が増える[2]。また、program changeが通常パラメータを一斉に変えると、オートメーションとの衝突が起きる。Steinberg資料は、preset changeのオートメーションが他の通常パラメータのオートメーションと競合するため、preset changeの自動化はデフォルトで許されないと説明している[5]。

### 4. 互換性の中心は「同じ音が出る」だけではなく「ホストが古い参照を解ける」こと

VST3の互換性では、保存済みstateを読めるだけでは不十分である。ホストはオートメーションやリモートコントロールでParamIDを保持しているため、ParamIDが変わると、stateから音は復元できてもオートメーションが外れることがある[5][6]。

VST 3.7.11の `IRemapParamID` は、旧プラグインや旧バージョンを置き換えるとき、旧ParamIDから新ParamIDへの対応をホストへ知らせるための仕組みである。旧stateを読んだときにremapが必要なら、controllerが `restartComponent(kParamIDMappingChanged)` を呼び、その後ホストが `IRemapParamID` を使って参照を再同期できる[6]。

JUCEでは、VST3固有拡張として `VST3ClientExtensions::getCompatibleParameterIds()` が用意され、互換プラグインのVST3 ParamIDまたはVST2 parameter indexから現在のJUCE parameter IDへのmapを返せる[9]。ただしJUCE資料も、すべてのホストがこの情報を考慮するとは限らないため、プラグイン間・バージョン間でparameter IDを維持するのが望ましいと説明している[9]。

### 5. バージョニングはstate、parameter、preset配布場所を分けて考える

状態保存のバージョニングは、少なくとも三層に分けると整理しやすい。

| 層 | 変えてよいもの | 変えると危険なもの | 対策 |
|---|---|---|---|
| state serialization | 内部format version、追加フィールド、default値 | 既存フィールドの意味、単位、範囲 | version付きreaderとmigration |
| host-visible parameter | 新規parameter追加 | 既存ParamID、正規化値の意味、step count、削除 | ID固定、互換map、削除よりhidden/read-only化を検討 |
| preset distribution | factory preset追加、カテゴリ追加 | class id、company/plugin path、旧presetの意味破壊 | preset migration、旧factory維持、変更ログ |

`.vstpreset` はclass idを含むため、プラグインのcomponent class idを変えると、ホストやpreset loaderが「同じプラグインのpreset」と判断できなくなる可能性がある[3]。旧製品を置き換える必要がある場合は、VST3側の互換インターフェースやJUCEのcompatible class設定を調べたうえで、ホスト別に検証する必要がある[6][9]。

## 信頼できるソースの読み方

この分野では、論文よりも公式仕様・SDK API reference・フレームワーク公式資料が一次資料になる。VST3の責務分担、preset format、program list、parameter ID、remapはSteinberg Developer PortalとSDK referenceを最優先する[1][2][3][4][5][6]。

JUCEで実装する場合は、JUCE公式API referenceと公式tutorialを確認する。特に `AudioProcessor`、`AudioProcessorValueTreeState`、`VST3ClientExtensions` は、VST3 wrapper越しにどの情報がアプリケーション側へ渡るかを理解するための実装資料として重要である[7][8][9]。

フォーラム投稿は、ホスト差や実装上の落とし穴を知る補助資料として有用だが、このノートでは中心根拠にしない。VST3状態保存はホスト実装差の影響を受けるため、最終判断にはCubase/Nuendo、REAPER、Live、Studio One、FL Studioなど、想定ホストでの実機検証が必要になる。

## 日本語ソースで確認した点

日本語で確認できるSteinberg資料は、開発者向けSDK解説よりもホストユーザー向けヘルプが中心だった。WaveLab Castの日本語ヘルプでは、VST3プラグインのエフェクトパラメータ設定をデフォルトpresetとして保存でき、新規インスタンス作成時にそのdefault presetが読み込まれることが説明されている[10]。

この日本語資料は、VST3 SDKの `getState/setState` やprogram listの実装根拠には使えない。しかし、ユーザーから見える「preset保存」はDAW/ホストのpreset UIとして提供される、というSteinberg Developer Portalの説明と整合する補助資料として読める[2][10]。

日本語の信頼できる開発者向け一次資料は限定的だったため、実装判断は英語のSteinberg公式資料とJUCE公式資料を主根拠にする。

## 限界と未解決問題

- ホストごとの挙動差は仕様資料だけでは確定できない。VST3準拠でも、preset browser、program list表示、default preset、state保存タイミング、互換ID remap対応はホストごとに差が出る可能性がある。
- JUCEのVST3 wrapperは便利だが、JUCEのprogram methodsが各ホストでどう見えるか、VST3 nativeのprogram listと完全に同じ体験になるかは、対象JUCE versionとホストで検証が必要である。
- XML stateは可読性が高い一方、巨大sample mapや大量のテーブルには不向きなことがある。大きな外部リソースは、state内に全部埋めるのではなく、resource ID、ファイル参照、checksum、fallback方針を分けて設計する必要がある。
- 旧version migrationは、古いstate fixtureを保存して自動テストするのが望ましい。ただし、各DAWのproject file内に保存されたstateまで含めると、テスト行列は大きくなる。

## 次に学ぶべき概念

- VST3 `IComponent` / `IEditController` のライフサイクル
- `IBStream` とバイナリserialization
- `.vstpreset` のchunk構造
- VST3 Unitsと`IUnitInfo`
- `IProgramListData`
- VST3 ParamIDとJUCE parameter ID
- `IRemapParamID` と `kParamIDMappingChanged`
- JUCE `AudioProcessorValueTreeState`
- preset migration test / golden file test
- host compatibility matrix

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「信号処理」または「制作・実装」系の入口候補として、本ノート `VST3プラグインの状態保存` を追加する。
- 将来「音楽ソフトウェア実装」「プラグイン開発」「DAW連携」などの小MOCを作る場合、本ノートをVST3/JUCE関連の基礎ノートとして置く。

## 参考文献

[1] Steinberg Media Technologies GmbH. "VST 3 API Documentation - Persistence." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/API%2BDocumentation/Index.html

[2] Steinberg Media Technologies GmbH. "Presets & Program Lists." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Presets%2BProgram%2BLists/Index.html

[3] Steinberg Media Technologies GmbH. "Preset Format." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Preset%2BFormat.html ; "VST 3 SDK: PresetFile Class Reference." https://steinbergmedia.github.io/vst3_doc/vstsdk/classSteinberg_1_1Vst_1_1PresetFile.html

[4] Steinberg Media Technologies GmbH. "Preset Locations." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Preset%2BLocations.html

[5] Steinberg Media Technologies GmbH. "Parameters and Automation." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Parameters%2BAutomation/Index.html

[6] Steinberg Media Technologies GmbH. "[3.7.11] Remap Parameter ID." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.7.11/IRemapParamID.html

[7] JUCE. "juce::AudioProcessor Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessor.html

[8] JUCE. "Saving and loading your plug-in state." https://juce.com/tutorials/tutorial_audio_processor_value_tree_state/ ; "juce::AudioProcessorValueTreeState Class Reference." https://docs.juce.com/master/classjuce_1_1AudioProcessorValueTreeState.html

[9] JUCE. "juce::VST3ClientExtensions Struct Reference." https://docs.juce.com/master/structVST3ClientExtensions.html

[10] Steinberg Media Technologies GmbH. "VST プラグインのデフォルトのプリセットの保存." WaveLab Cast 2.0.0 Help. https://download.steinberg.net/downloads_software/WaveLab_Cast_2/help/ja/wavelab/topics/file_handling/presets_vst_plug_ins_default_saving_t.html

## 更新ログ

- 2026-04-29: 初版作成。Steinberg VST 3 Developer Portal、VST 3 SDK API reference、JUCE公式API/tutorial、日本語Steinbergヘルプを確認し、preset、program list、state serialization、host互換性、バージョニングを整理した。
