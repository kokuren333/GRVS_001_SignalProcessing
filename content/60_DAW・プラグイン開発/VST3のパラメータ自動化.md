---
title: "VST3のパラメータ自動化"
description: "VST3におけるnormalized parameter、sample-accurate automation、parameter changes、UI表示値変換の関係を整理する。"
aliases:
  - "VST3 parameter automation"
  - "VST3オートメーション"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - topic/VST3
  - topic/audio-plugin
  - topic/automation
research_question: "VST3ではnormalized parameter、sample-accurate automation、parameter changes、UI表示値変換をどのように分けて実装すべきか。"
source_policy: "Steinberg公式Developer Portal、VST3 SDK API Reference、公式サンプルを一次資料とし、日本語ではSteinberg Japan公式ページと実装検証記事で用語・挙動の確認を補助した。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# VST3のパラメータ自動化

## このノートの問い

VST3のパラメータ自動化では、`0.0..1.0` の normalized value、dB/Hz/列挙名などのUI表示値、`ProcessData::inputParameterChanges` で届くブロック内の変化点、sample-accurate automation が混同されやすい。ここでは、プラグイン実装者の視点から「どの値をどこで持ち、どこで変換し、どこまでサンプル精度で反映するか」を整理する。

## 先に要点

- VST3の公開パラメータ値は、ホストとプラグイン間では常に `ParamValue`、つまり64bit doubleの正規化値 `0.0..1.0` として送られる[1]。
- dB、Hz、ms、列挙名などの実用上の値は、normalized valueとは別の plain/display representation であり、`IEditController::normalizedParamToPlain`、`plainParamToNormalized`、`getParamStringByValue`、`getParamValueByString` が変換の責務を担う[1][2]。
- オートメーション再生時、ホストは `process(ProcessData&)` の `inputParameterChanges` に、変化したパラメータだけを `IParameterChanges` と `IParamValueQueue` の形で渡す[3][4]。
- `IParamValueQueue` の各点は `sampleOffset` と normalized value の組で、`sampleOffset` は現在のオーディオブロック先頭からのサンプル位置を表す[4][9]。
- VST3はホストがサンプル精度で再構成できる形の変化点を渡す設計だが、その点列からDSP係数を毎サンプル更新するか、小区間ごとに更新するか、平滑化するかはプラグイン実装側の判断である[1][7]。
- GUI操作をホストへ記録させる場合は、コントローラ側で `beginEdit`、`performEdit`、`endEdit` を適切に呼ぶ。再生時のGUI更新はホストがUIスレッドで `setParamNormalized` を呼ぶ形で行う[1][2]。
- VST3は日本語公式ページでも「サンプルアキュレート オートメーション」を機能として掲げ、傾斜したオートメーションや急激な変化への追従を特徴として説明している[8]。

## 背景

VST2的な感覚で「ホストから現在値が来る」「フェーダー値をそのままDSPに使う」と考えると、VST3の分離設計は見通しが悪くなる。VST3では、UI/編集を担当する edit controller と、音声処理を担当する processor が分かれ、ホストは公開パラメータを `ParamID` と normalized value で扱う。オートメーション再生時のパラメータ変更は、コントローラから直接processorへ来るのではなく、オーディオ処理コールの `ProcessData` に同梱される[1][5]。

この設計の利点は、ホストがプラグインUIの有無に依存せず、同じ仕組みでGUI操作、ホスト側オートメーション、フィジカルコントローラ、プリセット復元を扱える点にある。一方、実装者は「ホスト保存用の正規化値」「ユーザーに見せる値」「DSP内部で使う値」を明確に分けなければ、オートメーション曲線の意味が壊れたり、表示と音がずれたりする。

## 基本概念

**ParamID**

公開パラメータを識別するID。VST3 Developer Portalは、プラグインが各exported parameterへ一意な32bit IDを割り当て、この割り当てを途中で変えてはいけないと説明している[1]。ホストのオートメーションデータやプロジェクト保存はこのIDに依存するため、製品版でIDを変えると既存プロジェクトの自動化が別パラメータに刺さる危険がある。

**normalized value**

VST3のパラメータ通信形式。公式ドキュメントは、パラメータ値は常に normalized floating point、64bit double、範囲 `0.0..1.0` で送られると明記する[1]。たとえばカットオフ20 Hz..20 kHz、ゲイン -60 dB..+12 dB、波形選択5種類のいずれであっても、ホストとプラグイン間では正規化値でやり取りされる。

**plain value / display string**

plain valueは、ホストが「実用的な尺度」として扱える値である。たとえば `0.5` という正規化値が、ゲインでは `-6 dB`、周波数では `632 Hz`、波形では `Saw` を意味するかもしれない。`normalizedParamToPlain` と `plainParamToNormalized` はこの数値変換、`getParamStringByValue` と `getParamValueByString` は文字列表現との変換を担う[2]。

**stepCount**

`ParameterInfo::stepCount` は、連続パラメータか離散パラメータかをホストに知らせる。公式資料では、`0` が連続、`1` がオン/オフの2状態、`2` が3状態、という意味になる[1]。列挙パラメータで新しい選択肢を追加すると、既存の正規化オートメーション値の意味が変わり得るため、将来互換性も設計対象になる。

**IParameterChanges / IParamValueQueue**

`IParameterChanges` は、処理ブロック内で変更された全パラメータのリストである。各パラメータには `IParamValueQueue` が1本あり、その中に `sampleOffset` と normalized value の点列が入る[3][4]。重要なのは「毎サンプル値が全部来る」のではなく、「このブロック内で変化が起きたパラメータと点だけが来る」点である[3][9]。

## 主要論点

### 1. normalized valueはDSP値ではなく、公開モデルの交換形式

normalized valueをそのままDSP値として使ってよいのは、たまたまDSPの自然な範囲が `0.0..1.0` に線形対応する場合だけである。周波数、時間、ゲイン、Q、比率のようなパラメータでは、聴感上自然なカーブと線形正規化は一致しない。公式資料も、dBスケールなど非線形スケーリングでは edit controller がplain representationへの変換を提供する必要があると説明している[1]。

実装上は、少なくとも次の3層を分けると事故が減る。

- host-facing value: `ParamValue`、`0.0..1.0`、保存・オートメーション・通信に使う。
- user-facing value: dB、Hz、%、列挙名など、表示・テキスト入力・ホストの汎用エディタに使う。
- dsp-facing value: 実際の係数、振幅倍率、角周波数、時定数、補間済み状態など、音声処理に使う。

たとえばゲインを -60 dB..+12 dB で公開する場合、plain valueをdBとし、DSPでは

$$
g = 10^{dB/20}
$$

のように振幅倍率へ変換する。normalized valueを直接ゲイン倍率にすると、ホストのオートメーションカーブとユーザーが見ているdB表示の関係が分かりにくくなる。

### 2. UI表示値変換は「見た目」だけでなく、ホスト編集の意味を守る

`getParamStringByValue` は、ホストのオートメーションレーン、汎用エディタ、数値入力欄に表示する文字列を返すために使われる[2]。`getParamValueByString` は、ユーザーがホスト側で入力した文字列をnormalized valueへ戻す経路になる[2]。したがって、プラグイン独自UIだけで綺麗に表示しても、これらの変換が雑だとホスト側編集が破綻する。

`normalizedParamToPlain` / `plainParamToNormalized` は、非線形スケールのオートメーション編集で重要である。公式資料は、ホストがautomation dataをGUI representationとして動かしても元の値関係を保てるよう、plain representationへの変換を提供すると説明している[1]。つまり、これは単なる表示補助ではなく、ホストが「-6 dBを少し上げる」「1 kHzを2 kHzへ動かす」といった編集を意味ある形で扱うための契約である。

### 3. parameter changesはブロック単位のイベント列で届く

`ProcessData` は、オーディオ処理に必要な情報をまとめる構造体で、入力/出力バッファ、サンプル数、イベント、パラメータ変更などを含む[5]。その `inputParameterChanges` は、現在の処理ブロックに入ってくるパラメータ変更を指す[5]。

`IParameterChanges` は変更があったパラメータだけを持ち、各 `IParamValueQueue` は特定の `ParamID` に対応する[3][4]。公式資料は、同じパラメータIDは `IParameterChanges` のリスト内に一度だけ現れ、queue内のautomation pointはオーディオブロック内のoffset順に並ぶと説明している[1]。

処理の典型形は次のようになる。

```cpp
auto* changes = data.inputParameterChanges;
if (changes)
{
    for (int32 i = 0; i < changes->getParameterCount(); ++i)
    {
        auto* queue = changes->getParameterData(i);
        if (!queue)
            continue;

        ParamID id = queue->getParameterId();
        for (int32 p = 0; p < queue->getPointCount(); ++p)
        {
            int32 sampleOffset = 0;
            ParamValue value = 0.0;
            if (queue->getPoint(p, sampleOffset, value) == kResultTrue)
            {
                // value is normalized [0, 1] at sampleOffset in this block.
            }
        }
    }
}
```

この点列は「そのブロックの最初から何サンプル目に、どの正規化値になったか」を示す。日本語の実装検証記事でも、AGainにログを入れて `ProcessData::inputParameterChanges`、`IParamValueQueue`、`sampleOffset` の対応を観察し、フェーダー操作やオートメーションが `sampleOffset` と normalized value の組として届くことを確認している[9]。

### 4. sample-accurate automationは「ホストが点を渡す精度」と「DSPが反映する精度」に分ける

Steinberg公式資料は、ホストがsample-accurate reconstructionを可能にする形で値変化を送る一方、プラグインがどれだけの処理時間を自動化精度に費やすかは実装選択だと説明している[1]。ここが重要である。VST3がsample-accurate automationをサポートしていても、プラグインがブロック先頭で最後の値だけを読んで係数を更新すれば、音はブロック精度になる。

実装方針は大きく3つある。

- block-level update: ブロックごとに代表値だけを反映する。軽いが、速いオートメーションで段差が聞こえやすい。
- event-sliced update: `sampleOffset` の点でブロックを分割し、区間ごとに係数を更新する。多くのゲイン、ミックス、スイッチ系で実用的。
- per-sample reconstruction: 各サンプルで補間・平滑化した値を使う。フィルタカットオフ、ピッチ、FM量など、音色が強く変わる対象で重要になる。

VST3 SDKにはsample-accurateなパラメータ処理を助ける `Steinberg::Vst::SampleAccurate::Parameter` もあり、`inputParameterChanges` に変化がある場合に `beginChanges` し、処理中に必要なサンプル数だけ進め、最後に `endChanges` する流れが説明されている[7]。これは、公式APIが「点列を読むだけ」でなく、実装側でサンプル単位処理へ落とす補助も用意していることを示す。

### 5. GUI操作、オートメーション記録、オートメーション再生は経路が違う

ユーザーがプラグインUIのノブを動かした場合、controllerはホストへ編集開始・値変更・編集終了を通知する。公式APIでは `beginEdit`、`performEdit`、`endEdit` がこの用途に用意され、`performEdit` は normalized value の変更をホストへ知らせる[2]。テキスト入力のような一回の確定操作でも、公式資料は `beginEdit`、`performEdit`、`endEdit` を続けて呼ぶ形を示している[1]。

一方、オートメーション再生では、processorがcontrollerへ問い合わせるのではない。ホストが `process` 呼び出し時に `inputParameterChanges` を渡す[1][5]。GUI側の表示更新は、ホストがUIスレッドで `IEditController::setParamNormalized` を頻繁に呼ぶことで行われる[1][2]。したがって、processor内でUIを直接更新しようとする設計はVST3の責務分離に合わない。

### 6. outputParameterChangesはメーター等の出力方向に使うが、ホスト対応を前提にしすぎない

`ProcessData` には `outputParameterChanges` もあり、これはprocessorから外へ出るパラメータ変更用のoptionalな経路である[5]。たとえばメーター、解析値、内部生成された値の表示に関係し得る。ただしoptionalであるため、ホストやテスト環境によっては利用できない可能性がある。公開自動化パラメータの主経路は、UI/hostからprocessorへ届く `inputParameterChanges` と考え、出力方向はホスト対応を確認しながら限定的に使うのが安全である。

## 信頼できるソースの読み方

このテーマでは、ブログ記事よりもSteinberg公式のDeveloper PortalとAPI Referenceを優先する。理由は、VST3の責務分離、normalized value、`IEditController`、`IParameterChanges`、`IParamValueQueue`、`ProcessData` はSDKのインターフェース契約そのものだからである[1][2][3][4][5]。

実装例は、公式サンプルおよびSDK Reference上のヘルパークラスを読む。AGainのようなサンプルは概念確認に強く、`SampleAccurate::Parameter` はsample-accurate処理をどう補助するかを見るのに役立つ[6][7]。ただし、サンプル実装は最小説明のために省略があるため、製品コードへそのまま移植せず、スレッド、平滑化、互換性、ホスト差を別途確認する。

日本語資料は、用語の確認や実装者がつまずくポイントの把握に使う。Steinberg Japanの公式VST3概要は、日本語で「サンプルアキュレート オートメーション」「パラメーターのツリー管理」などを確認できる[8]。一方、個別の実装検証記事は一次仕様ではないので、観察結果を公式APIと照合して補助的に使う[9]。

## 日本語ソースで確認した点

Steinberg JapanのVST3概要では、VST3の新機能として「サンプルアキュレート オートメーション」が挙げられ、パラメーターオートメーションの処理精度がサンプル単位に向上し、傾斜したオートメーションデータや急激な変化への追従が説明されている[8]。これは、英語Developer Portalが述べる「ホストはsample-accurate reconstructionを可能にする形で値変化を送る」という説明と整合する[1]。

また、DevelopersIOの日本語記事では、VST3 SDKのAGainにログを仕込み、DAWのフェーダー操作やオートメーションが `ProcessData::inputParameterChanges` 内の `IParamValueQueue` として届くこと、`sampleOffset` が現在ブロック先頭からのサンプル数を示すことを具体的に確認している[9]。これは公式API Referenceの `IParameterChanges` と `IParamValueQueue` の定義と一致する[3][4]。

日本語資料だけでは、`normalizedParamToPlain`、`plainParamToNormalized`、stepCountの互換性、processor/controller分離の細部までは不足する。そのため、実装判断の根拠はSteinberg公式英語資料に置き、日本語資料は用語確認と実装観察の補助として扱う。

## 限界と未解決問題

- ホストごとに、オートメーション点の密度、補間、UI更新頻度、offline render時の挙動は異なり得る。VST3仕様を満たしていても、DAW横断テストは別途必要である。
- どのパラメータをper-sampleで処理すべきかは、音響結果とCPU負荷のトレードオフで決まる。ゲイン、フィルタ、ピッチ、波形切替、oversampling設定を同じ粒度で扱うべきではない。
- 離散パラメータの選択肢追加、単位変更、スケール変更は、既存プロジェクトのオートメーション互換性に影響する。公開後は `ParamID` だけでなく、normalized mappingも安易に変えない方がよい。
- `outputParameterChanges` やメーター用read-only parameterはホスト対応差が出やすい。必ず対象ホストで検証する。
- UIスレッドとaudio threadを跨ぐ値共有では、ロック、メモリ確保、重い文字列処理をaudio threadに入れない設計が必要である。

## 次に学ぶべき概念

- VST3のcomponent/controller分離
- `IComponentHandler::beginEdit` / `performEdit` / `endEdit`
- `ProcessData` とリアルタイムaudio thread設計
- パラメータスムージング
- dB、Hz、Q、時間定数の非線形マッピング
- 離散パラメータとstepCount
- ホストオートメーションカーブの補間
- VST3 Unitsとパラメータ階層
- read-only parameterとメーター表示
- プリセット互換性とParamID設計

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「制御・オートメーション」または「プラグイン実装」系の項目候補として、本ノート `VST3のパラメータ自動化` を追加する。
- 既存の `LFOと周期的モジュレーション`、`モジュレーションマトリクスの設計思想` と相互に「制御信号を音声処理へ反映する実装」枠で接続する。
- `バッファサイズ・レイテンシ・リアルタイム処理` とは、ブロック処理と `sampleOffset` の理解を補完するリンクとして接続する。

## 参考文献

[1] Steinberg Media Technologies. "Parameters and Automation - VST 3 Developer Portal." https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Parameters%2BAutomation/Index.html

[2] Steinberg Media Technologies. "VST 3 Interfaces: IEditController Class Reference." https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IEditController.html

[3] Steinberg Media Technologies. "VST 3 Interfaces: IParameterChanges Class Reference." https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IParameterChanges.html

[4] Steinberg Media Technologies. "VST 3 Interfaces: IParamValueQueue Class Reference." https://steinbergmedia.github.io/vst3_doc/vstinterfaces/classSteinberg_1_1Vst_1_1IParamValueQueue.html

[5] Steinberg Media Technologies. "VST 3 Interfaces: ProcessData Struct Reference." https://steinbergmedia.github.io/vst3_doc/vstinterfaces/structSteinberg_1_1Vst_1_1ProcessData.html

[6] Steinberg Media Technologies. "VST 3 Examples: AGainController Class Reference." https://steinbergmedia.github.io/vst3_doc/vstexamples/classSteinberg_1_1Vst_1_1AGainController.html

[7] Steinberg Media Technologies. "VST 3 SDK: Steinberg::Vst::SampleAccurate::Parameter Struct Reference." https://steinbergmedia.github.io/vst3_doc/vstsdk/structSteinberg_1_1Vst_1_1SampleAccurate_1_1Parameter.html

[8] Steinberg Japan. "VST3：更に進化した VST の最新版." https://japan.steinberg.net/de/company/technology/vst3.html

[9] 越井琢巳. "VST3プラグインのパラメータ更新をログで理解する - AGainで見るProcessData::inputParameterChangesとsampleOffset." DevelopersIO, 2025-12-07. https://dev.classmethod.jp/articles/vst3-plugin-parameter-flow-again-processdata-inputparameterchanges/

## 更新ログ

- 2026-04-29: Steinberg公式API資料、公式サンプル、日本語公式ページ、日本語実装検証記事を確認して初版作成。
