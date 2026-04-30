---
title: "VST3 SDKの基本構造"
description: "VST3 SDKにおけるIComponent、IAudioProcessor、IEditController、processor/controller分離、ファクトリ、プラグイン検出の基本構造を整理する。"
aliases:
  - "VST3 SDKの基本構造"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
research_question: "VST3 SDKでは、IComponent、IAudioProcessor、IEditController、processor/controller separation、ファクトリ、プラグイン検出をどう理解すればよいか。"
source_policy: "Steinberg公式Developer PortalとVST3 SDKリポジトリを一次資料として優先し、日本語ではSteinberg日本語公式ページでVST3の機能説明を確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VST3 SDKの基本構造

## このノートの問い

VST3 SDKでプラグインを読むとき、`IComponent`、`IAudioProcessor`、`IEditController`、processor/controller separation、ファクトリ、プラグイン検出はどのような役割分担として理解すればよいか。ここでは、Steinberg公式ドキュメントを中心に、ホストがVST3プラグインを検出し、ファクトリからクラスを生成し、処理部と編集部を接続する流れを整理する。

## 先に要点

VST3のオーディオエフェクトまたはインストゥルメントは、基本的に「処理部」と「編集コントローラ部」の2つからなり、処理部は `Vst::IAudioProcessor` + `Vst::IComponent`、編集部は `Vst::IEditController` で表される[1]。

`IComponent` は、コントローラのクラスID、バス構成、ルーティング、バス有効化、プラグインのアクティブ状態、状態保存・復元など、メディア種別に依存しにくい処理コンポーネントの共通面を担う[1]。

`IAudioProcessor` は `IComponent` に対する音声処理用の目的別インターフェースで、`setupProcessing`、`setBusArrangements`、`setProcessing`、`process` など、実際のブロック処理と処理状態の遷移を扱う[1]。

`IEditController` はGUI、パラメータ定義、パラメータ変更の通知、必要ならエディタビュー生成を担う。GUI操作による変更は `IComponentHandler` を通してホストへ渡され、ホストが処理部へ反映する[1][4]。

processor/controller separation は、処理とUIを別コンポーネントとして実装する設計である。これにより、ホストは処理部と編集部を異なる文脈、場合によっては異なるコンピュータで扱える。ただし完全分離をサポートするには処理コンポーネントのclass infoに `Vst::kDistributable` を立てる必要がある[1]。

VST3はVST Module Architecture（VST-MA）を基盤にし、モジュール内のクラスは `GetPluginFactory` から得られる `IPluginFactory` に登録される。1つのVST3ライブラリが複数プラグインを公開できるのは、このファクトリ概念による[2][7]。

プラグイン検出はOSごとの所定フォルダを再帰的にスキャンする形で行われ、VST3はDirectXのような登録を要求しない。Windowsでは通常 `C:\Program Files\Common Files\VST3`、macOSでは `/Library/Audio/Plug-ins/VST3/` などが公式の探索先になる[5]。

## 背景

VSTはDAWなどのホストアプリケーションにソフトウェアシンセサイザーやエフェクトを統合するためのオーディオプラグインインターフェースであり、VST3 SDKはVST3形式のプラグイン開発とホスト実装に必要なAPI、実装補助クラス、サンプル、テスト用ホスト/validatorなどを含む開発キットである[7]。

VST3はVST2系からの単純な拡張ではなく、インターフェースを再設計した世代である。SteinbergのSDK READMEは、VST3の特徴として、動的I/O、サンプル精度オートメーション、パラメータの論理的組織化、UIと処理の分離、1ライブラリ内の複数プラグイン、テストホストやvalidatorを挙げている[7]。日本語のSteinberg公式ページでも、CPU効率、マルチダイナミックI/O、バスの有効/無効切替、サンプルアキュレートオートメーション、パラメータのツリー管理などがVST3の特徴として説明されている[9]。

この設計を読むうえで重要なのは、「VST3プラグイン = 1つのC++クラス」ではないという点である。VST3はVST-MAというコンポーネントモデルの上にあり、ホストはファイルをロードし、モジュールのファクトリを取得し、そこからクラスIDを指定して必要なインターフェースを持つコンポーネントを生成する[2]。

## 基本概念

### VST-MA、FUnknown、IID/CID

VST-MAはSteinbergホストアプリケーションで使われるプラグイン基盤のコンポーネントモデルで、C++の純粋仮想クラスでインターフェースを表す[2]。基底インターフェースは `Steinberg::FUnknown` であり、`queryInterface` によって同じオブジェクトが別インターフェースをサポートするかを調べる[2]。

ここで混同しやすいのがIIDとCIDである。IIDは `IComponent` や `IEditController` のようなインターフェースを識別するIDで、CIDまたはclass IDはファクトリが生成する具体的な実装クラスを識別するIDである[2]。つまり、ホストは「このCIDのクラスを、`IComponent::iid` として生成してほしい」という形でファクトリへ問い合わせる。

### IComponent

`IComponent` は、VST処理コンポーネントの基本インターフェースで、VST3.0.0時点からプラグイン実装側の必須インターフェースとして扱われている[3]。公式APIドキュメントは、`IComponent` の役割として、対応するedit controllerのclass ID提供、バス情報、ルーティング情報、サイドチェーンなどのバス有効化、プラグインのアクティブ化、状態保存・復元を挙げている[1]。

実装者の視点では、`IComponent` は「音を計算する関数そのもの」ではなく、処理コンポーネントの外形、I/O、状態、関連コントローラをホストへ説明する窓口である。例えば、ホストは `getControllerClassId` で対応する `IEditController` のCIDを取得し、同じモジュールのファクトリからコントローラを生成する[1]。

### IAudioProcessor

`IAudioProcessor` は音声処理用インターフェースで、VST3.0.0時点からオーディオ処理プラグインで必須とされる[3]。公式APIドキュメントでは、`IAudioProcessor` は `IComponent` を拡張し、処理用の状態機械と `process` メソッドを提供するものとして説明されている[1]。

処理開始前には、ホストが `setupProcessing` でサンプルレートや最大ブロックサイズなど処理中に変えられない条件を渡し、必要に応じて `setBusArrangements` でスピーカー配置を調整し、`setActive(true)`、`setProcessing(true)` の順に処理可能状態へ進める[1]。実際のDSPは `process(ProcessData&)` に集約され、音声バッファ、イベント、パラメータ変更、処理コンテキストがまとめて渡される[1]。

リアルタイム処理上の注意として、公式FAQは `process` 内でファイルシステムアクセス、ネットワーク、UI呼び出し、メモリ確保/解放、ロックを含む処理を避けるべきだと明示している[8]。これはVST3固有というより、オーディオリアルタイムスレッド一般の制約であり、[[バッファサイズ・レイテンシ・リアルタイム処理]] と強く関係する。

### IEditController

`IEditController` は編集コントローラ部の標準インターフェースで、パラメータの定義・表示・変換・GUI側の管理を担当する[1][3]。公式APIドキュメントは、edit controllerがGUI面を担い、必要なら `createView` でエディタビューを作成し、パラメータ変更を `IComponentHandler` へ正しい順序で通知する必要があると説明している[1]。

`IEditController` が重要なのは、VST3では「GUIが直接DSPインスタンスの値を書き換える」モデルではなく、GUI操作、ホストのオートメーション、処理部への反映がホストを介して整理されるためである。ホスト側の `IComponentHandler` は、edit controllerからのパラメータ編集を処理コンポーネントへ転送し、オートメーションや構成変更を支える必須のホスト実装インターフェースである[4]。

### processor/controller separation

VST3の設計は、処理部と編集部を別コンポーネントとして実装することを推奨している[1]。分離によって、ホストはリアルタイム処理とGUI更新を別の文脈で扱える。パラメータ変更も、処理部にはサンプル精度で渡し、GUI側はより低頻度に更新できる[1]。この考え方は、SteinbergがVST3の特徴として挙げるサンプル精度オートメーションともつながる[7][9]。

ただし、すべてのプラグインが完全分離をサポートできるわけではない。公式ドキュメントは、分離可能なプラグインは処理コンポーネントのclass infoに `Vst::kDistributable` を設定し、このフラグがない場合、ホストは処理部と編集部を分離して扱ってはならないと説明している[1]。

また、推奨はされないが、処理部とコントローラ部を1つのコンポーネントクラスにまとめることも可能である。この場合、ホストは `IAudioProcessor` 作成後に同じオブジェクトへ `IEditController` を `queryInterface` し、成功すればそれをコントローラとして使う[1]。同一オブジェクトが両方を実装する場合、`IPluginBase::initialize` と `terminate` はオブジェクトインスタンスごとに1回だけ呼ぶ必要がある[1]。

### ファクトリ

VST-MAモジュールは、WindowsならDLL、macOSならMach-O bundle、Linuxならpackageとして実装され、その中に1つ以上のコンポーネントを含められる[2]。モジュールはクラスファクトリを持ち、ホストはC形式のエクスポート関数 `GetPluginFactory` から `IPluginFactory` を取得する[2]。

このファクトリが、VST3の「1つのライブラリが複数プラグインを公開できる」構造の中核である。SDK READMEも、VST3の特徴としてFactory Conceptを挙げ、1つのプラグインライブラリが複数プラグインをエクスポートできると説明している[7]。

ホスト側の典型的な流れは次のようになる[1][2]。

1. OSの動的ロード機構でVST3モジュールをロードする。
2. 必要なプラットフォーム別entry関数を呼ぶ。
3. `GetPluginFactory` から `IPluginFactory` を得る。
4. ファクトリのクラス情報からプラグイン候補を列挙する。
5. 対象CIDについて `createInstance(classID, IComponent::iid, ...)` を呼び、処理コンポーネントを作る。
6. `IComponent::getControllerClassId` でコントローラCIDを得るか、同一オブジェクトに `IEditController` を問い合わせる。
7. 必要に応じてファクトリから `IEditController` を生成し、両者を初期化・接続・同期する。

### プラグイン検出

VST3の検出は、OSごとの規定フォルダをスキャンする方式であり、DirectXのような登録は不要である[5]。公式のVST3 Locationsページは、User、Global、Applicationの3段階の場所を定義し、ホストは優先順位の高い場所からスキャンし、同じProcessor UIDについて最初に見つかったプラグインを使うべきだとしている[5]。

代表的な場所は次の通りである[5]。

| OS | 代表的なVST3探索先 |
|---|---|
| macOS | `/Users/$USERNAME/Library/Audio/Plug-ins/VST3/`、`/Library/Audio/Plug-ins/VST3/` |
| Windows | `%LOCALAPPDATA%/Programs/Common/VST3`、`C:\Program Files\Common Files\VST3`、32bit用の `C:\Program Files (x86)\Common Files\VST3` |
| Linux | `$HOME/.vst3/`、`/usr/lib/vst3/`、`/usr/local/lib/vst3/` |

VST3プラグインのファイル構造はOSごとに異なる。macOSでは `.vst3` 拡張子の標準bundle、Windowsでは `.vst3` 拡張子を持つbundle風フォルダ、Linuxでもbundle風packageとして整理される[6]。Windowsについては、旧SDKでは単一DLLに `.vst3` 拡張子を付ける形式があったが、VST3.6.10以降はフォルダbundle形式が推奨され、旧形式は非推奨とされている[6]。

## 主要論点

### 確立している点

VST3を読む基本単位は、ファイル、モジュール、ファクトリ、クラス、インターフェースである。ファイルを見つけるだけではプラグインの機能は分からず、ホストはモジュールをロードしてファクトリを取得し、登録されたクラス情報とカテゴリを読んでから、CIDとIIDを指定して実体を作る[2]。

処理部とGUI/パラメータ管理部の分離はVST3の中心設計である。`IComponent` と `IAudioProcessor` は処理側、`IEditController` は編集側であり、パラメータ変更はホストを介して処理部に届く[1][4]。

`process` はリアルタイム性の強い経路であり、パラメータ変更も `IParameterChanges` や `IParamValueQueue` として処理ブロック単位で渡される[1][4]。したがって、GUIの値をその場でDSPへ直接書き込む設計よりも、ホストがオートメーション、レイテンシ補正、ブロック処理の時刻を管理しやすい。

### 実務上の注意

ホスト実装では、同一オブジェクトが `IComponent` と `IEditController` を兼ねる場合があるため、`initialize` と `terminate` を二重に呼ばないようにする必要がある[1]。

プラグイン実装では、controllerが存在しない状態でもprocessorが処理できるようにしておく必要がある。公式ドキュメントは、ホストは処理のためにcontroller部をインスタンス化する必要がないと明記している[1]。

`IConnectionPoint` によるprivate communicationは、ホストがprocessorとcontrollerの間を接続する形で使えるが、processorからcontrollerへのメッセージを `process` 中に送ってはいけない。公式ドキュメントは、これは十分に高速ではなくリアルタイム処理を壊すため、UIスレッドやData Exchangeを使うべきだとしている[1]。

### 用語のつまずき

`IComponent` は「コンポーネントなら何でも入っている万能クラス」ではない。音声処理プラグインでは、処理コンポーネントの基本面を表し、音声固有の処理面は `IAudioProcessor` が担う[1][3]。

`IEditController` は「エディタウィンドウだけ」ではない。GUIを作らないプラグインでも、パラメータ定義、正規化値と表示値の変換、ホストとのパラメータ編集契約を扱うため、VST3の理解では重要である[1][3]。

ファクトリは「C++のnewを隠す便利関数」以上の役割を持つ。ホストにとっては、未知のバイナリから「どのクラスがあり、どのカテゴリで、どのIDで生成できるか」を知る入口である[2]。

## 信頼できるソースの読み方

この領域では、SteinbergのDeveloper Portal、VST3 SDKリポジトリ、VST3 APIリファレンスを一次資料として読むのが最も強い。特にインターフェースの呼び出し順、必須/任意、ホスト実装かプラグイン実装か、スレッド制約は公式資料を優先するべきである。

技術ブログやサンプルコードは、実装の感覚を掴むには有用だが、ホストとプラグイン間の契約を断定する根拠としては公式ドキュメントより弱い。とくにVST3はSDKバージョンによりbundle構造、platform architecture、CMake、validator周辺が更新されるため、古い記事だけで判断しない方がよい。

日本語資料は、概要や用語の入口としてはSteinberg公式日本語ページが使える。ただし、`IComponent`、`IAudioProcessor`、`IEditController` の呼び出し契約やプラグイン検出の詳細は英語Developer Portalの方が明確である。

## 日本語ソースで確認した点

Steinberg日本語公式ページでは、VST3の特徴として、オーディオ入力があるプラグインだけを処理してCPU負荷を抑えること、マルチダイナミックI/O、バスの有効/無効切替、サンプル単位のオートメーション、パラメータのツリー管理、Unicode対応などが説明されている[9]。これは、英語SDK READMEが挙げるImproved Performance、Multiple Dynamic I/Os、Sample-accurate Automation、Logical Parameter Organizationなどと整合する[7]。

一方で、日本語公式ページはVST3の利用者向け・機能紹介としての性格が強く、SDK内部の `IComponent`、`IAudioProcessor`、`IEditController`、ファクトリ、CID/IID、検出順序までは詳述していない。そのため、本ノートの中心的な根拠は英語のSteinberg Developer Portalに置き、日本語資料はVST3の機能名称と利用者向け説明の確認に使った。

## 限界と未解決問題

このノートはVST3 SDKの基本構造に絞っており、実際にCMakeでサンプルをビルドする手順、`Processor` / `Controller` クラスの具体的な実装、パラメータID設計、validatorの使い方、VSTGUI、AU/AAX wrapper、ライセンスや商標ガイドラインは扱っていない。

ホスト実装の現実には、DAWごとのスキャンキャッシュ、ブラックリスト、クラッシュ隔離、サンドボックス、プラグイン検証、互換性回避策がある。公式仕様上の検出場所とファクトリ生成の流れだけでは、各DAWが実際にどのタイミングでどこまで検査するかは分からない。

VST3のSDKとドキュメントは更新される。この記事は2026-04-29時点で確認した公式Developer PortalとSDK READMEに基づくため、実装前には利用するSDKバージョンのドキュメントとヘッダを再確認する必要がある。

## 次に学ぶべき概念

- VST3のパラメータ正規化値、表示値、`ParamID`
- `IParameterChanges` とサンプルアキュレートオートメーション
- `ProcessData`、`AudioBusBuffers`、イベントバス
- VST3のバス構成とサイドチェーン
- `IConnectionPoint` とprocessor/controller間通信
- VST3 validatorとテストホスト
- VSTGUIと `IPlugView`
- VST3プラグインのCMake構成
- VST3 SDKライセンスとVST商標ガイドライン

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `MOC｜音楽理論や信号処理` の「分析・実装」または新設する「音楽ソフトウェア実装」カテゴリに本ノートを追加する候補。
- 近接ノートとして `MIDI 1.0の基本構造`、`OSCと音楽制御プロトコル`、`バッファサイズ・レイテンシ・リアルタイム処理` を同じ実装系クラスタに並べる候補。
- 未作成候補として「VST3のパラメータとオートメーション」「VST3プラグインの最小実装」「VST3ホスト実装の基本」をMOCに追加する候補。ただし作成前はwikilink化しない。

## 参考文献

[1] Steinberg Media Technologies GmbH. "VST 3 API Documentation." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/API%2BDocumentation/Index.html

[2] Steinberg Media Technologies GmbH. "VST Module Architecture." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/VST%2BModule%2BArchitecture/Index.html

[3] Steinberg Media Technologies GmbH. "[3.0.0] Interfaces supported by the plug-in." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.0.0/Plug%2Bin%2BInterfaces.html

[4] Steinberg Media Technologies GmbH. "[3.0.0] Interfaces supported by the host." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Change%2BHistory/3.0.0/Host%2BInterfaces.html

[5] Steinberg Media Technologies GmbH. "Plug-in Locations." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Plugin%2BLocations.html

[6] Steinberg Media Technologies GmbH. "Plug-in Format Structure." VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Plugin%2BFormat.html

[7] Steinberg Media Technologies GmbH. "steinbergmedia/vst3sdk: VST 3 Plug-In SDK." GitHub. https://github.com/steinbergmedia/vst3sdk

[8] Steinberg Media Technologies GmbH. "Processing." VST 3 Developer Portal FAQ. https://steinbergmedia.github.io/vst3_dev_portal/pages/FAQ/Processing.html

[9] Steinberg Media Technologies GmbH. "VST3：更に進化した VST の最新版." Steinberg 日本語公式ページ. https://japan.steinberg.net/de/company/technology/vst3.html

## 更新ログ

- 2026-04-29: Steinberg公式Developer Portal、VST3 SDKリポジトリ、Steinberg日本語公式ページを確認し、初版を作成。
