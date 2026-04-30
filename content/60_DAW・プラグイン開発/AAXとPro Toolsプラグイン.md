---
title: "AAXとPro Toolsプラグイン"
description: "Avid Audio eXtension、AAX Native/DSP/AudioSuite、Pro Toolsワークフロー、VST/AUとの違いを整理する。"
aliases:
  - "AAX"
  - "Avid Audio eXtension"
  - "AAX Native"
  - "AAX DSP"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - topic/audio-plugin
  - topic/pro-tools
created: "2026-04-29"
updated: "2026-04-30"
status: publish
research_question: "Avid Audio eXtension、Native/DSP、Pro Toolsワークフロー、VST/AUとの違いをどう整理すればよいか。"
source_policy: "Avid公式SDK・Knowledge Base・Reference Guideを最優先し、VST/AU比較はSteinberg/Apple公式資料、制作現場の補足は業界メディアと日本語販売・技術資料で確認する。"
---

# AAXとPro Toolsプラグイン

## このノートの問い

AAXとは何か。AAX Native、AAX DSP、AudioSuiteはPro Tools上でどう使い分けるのか。VSTやAudio Unitsと何が違い、制作・録音・ミックスのワークフローでは何を見ればよいのか。

## 先に要点

- AAXはAvid Audio eXtensionの略で、Pro Tools、VENUE | S6L、Media Composer向けにリアルタイム処理とオフライン処理のプラグインを作るためのAvidのプラグイン形式である[1]。
- Pro ToolsのAAX処理モードは、AudioSuite、Native、DSPの3系統で整理できる。NativeはホストCPUでリアルタイム処理、DSPはHDXなどのDSPハードウェアでリアルタイム処理、AudioSuiteはファイルベースの非リアルタイム処理である[2]。
- AAX DSPの価値は「音が必ず良くなる」ことではなく、録音時モニターなどで低遅延かつ予測しやすい処理を得ることにある。AvidのSDK資料も、DSPごとの専用処理能力と決定的な低レイテンシ処理を強調している[2]。
- Pro Tools 11以降は64bit AAXプラグインを標準のAvid Audio Plug-Insフォルダから読み込む。旧RTAS/TDMと同じ場所・同じ形式ではない[3]。
- VST3はSteinbergのDAW/オーディオエディタ向けプラグインSDK、AU/AUv3はAppleプラットフォームのAudio Unit機構であり、AAXはPro Tools系ワークフローに強く結びついた形式である[7][8]。
- プラグイン製品ページで単に「AAX」と書かれている場合、AAX DSP対応とは限らない。DSP録音ワークフローが必要なら、製品ごとに「AAX DSP」対応を明示確認する必要がある[2][10]。

## 背景

Pro Toolsは長くRTAS、TDM、AudioSuiteなどの形式を使ってきたが、Pro Tools 10世代でAAXが加わり、Pro Tools 11以降の64bit化でAAX中心へ移行した。AvidのKnowledge Baseでは、Pro Tools 11以降が64bit AAXプラグインを標準Avidフォルダから読み込むこと、Pro Tools 10では32bit AAXに加えてTDM/RTASフォルダも併存していたことが説明されている[3]。

この移行は、単に拡張子が変わった話ではない。AAXはNativeとDSPを同じPro Toolsセッションの設定・自動化・インサート操作の中で扱うためのホスト統合を前提にしており、開発側にはAAX SDK、デジタル署名、Avid/PACE系の配布手続きが関わる[1][2]。ユーザー側から見ると、AAXは「Pro Toolsで使うプラグイン形式」であり、VSTやAUを直接読み込む一般的なDAWとは選択肢の見方が違う。

## 基本概念

### AAX

AAXはAvid Audio eXtensionの略称で、Avid公式のAAX SDKは、エフェクト、プロセッシング、バーチャルインストゥルメントをPro Toolsなどでリアルタイムまたはオフライン処理するための形式として説明している[1]。拡張子・バンドル名としては`.aaxplugin`が使われ、Pro Toolsは起動時にAvid Audio Engineを初期化し、プラグインの署名確認、読み込み、記述情報のキャッシュを行う[2]。

### AAX Native

AAX Nativeは、ホストコンピュータのCPUで動くリアルタイム処理である。AvidのPro Tools Guideでは、Nativeプラグインはリアルタイムで線形・非破壊処理を行い、オフラインレンダリングにも使われると説明されている[2]。実務上は、一般的なミックス、編集、作曲、ソフト音源、CPUで十分に処理できるエフェクトの中心になる。

Native処理は[[バッファサイズ・レイテンシ・リアルタイム処理]]と密接に関係する。バッファを小さくすれば録音時の体感遅延は減りやすいが、CPUの処理締切は厳しくなる。重いリニアフェイズEQ、ノイズリダクション、ピッチ処理、大規模ソフト音源を録音モニター経路に置くと、Nativeだけでは安定性と低遅延を両立しにくい。

### AAX DSP

AAX DSPは、AvidのDSP対応ハードウェア上でリアルタイム音声処理コードを走らせる形式である。AvidのSDK資料では、DSP実行時にはリアルタイム処理コードが外部DSPへロードされ、データモデルやGUIなどはホストCPU側に残ると説明されている[2]。DSPはOSや他プロセスと共有されない専用処理能力を持つため、多数のDSPプラグインを使っても低レイテンシを決定的に維持しやすい[2]。

HDX Hybrid Engineでは、通常の処理・ボイス・ミキシングをCPU側で行い、必要なときにトラックをDSP Modeへ切り替える。AvidのFAQは、録音時にDSP Modeへ入れると、そのトラックの信号経路とAAX DSP互換プラグインがHDXカード上で処理され、残りのミックスはCPU側で再生されると説明している[4]。つまりAAX DSPは、ミックス全体を常にDSPへ置くというより、録音・オーバーダブ時の低遅延信号経路を作るための選択肢として理解すると実務に合う。

### AudioSuite

AudioSuiteは、Pro ToolsのAudioSuiteメニューから選択範囲の音声へ処理を書き出す非リアルタイム処理である。AvidのSDK資料では、AudioSuiteはホストCPU上でファイルベースに動作し、事前に存在する音声ブロックに処理を適用するものとして説明されている[2]。ノイズ除去、ピッチ補正、重い解析処理、素材単位の確定処理に向く。

### VST/AUとの違い

VST3はSteinbergのSDKで、開発者がVST3形式のプラグインを作り、ホスト開発者がDAWやオーディオエディタで読み込むための開発パッケージである[7]。AU/AUv3はAppleのAudio Unit機構で、カスタムのエフェクト、インストゥルメント、音声動作をAudio Unit拡張として提供するためのAppleプラットフォームのAPIである[8]。

したがって違いは「音質フォーマット」というより「ホストが読む契約」の違いである。Cubase、Nuendo、REAPER、Studio OneなどではVST3が中心になり、Logic ProやGarageBandではAUが中心になり、Pro ToolsではAAXが中心になる。同じメーカーの同じコンプレッサーでも、VST3版、AU版、AAX Native版、AAX DSP版は、同じDSPアルゴリズムを共有している場合もあれば、対応機能や利用できるホスト、署名・配布条件が異なる場合もある。

## 主要論点

### 1. AAX NativeとAAX DSPは「同じAAX」でも運用上の意味が違う

AAX NativeはCPUの余力、バッファサイズ、セッション負荷、プラグイン遅延補正に左右される。録音時には、低バッファで動く軽いプラグインを選ぶ、重い処理をバイパスする、フリーズやコミットを使う、といったNative DAW一般の考え方が必要になる。

AAX DSPは、DSP対応ハードウェアとDSP版プラグインがある場合に、録音モニター経路のレイテンシを抑えるために使える。AvidはHDX Hybrid Engineについて、CPUとHDX DSPを協調させ、必要なときにトラックをHDXへオフロードできると説明している[4]。ただし、すべてのAAX NativeプラグインにDSP版があるわけではない。Production Expertも、DSP版は追加開発が必要で、利用できる製品がNativeより限られる点を実務上の制約として挙げている[10]。

### 2. Pro Toolsワークフローでは「インサート」「AudioSuite」「DSP Mode」を分けて考える

ミックス中のEQ、コンプレッサー、リバーブ、ソフト音源は、多くの場合AAX Nativeインサートで十分である。録音中のボーカルや楽器をPro Tools経由でモニターし、EQやコンプレッサーを掛けた状態で演奏者へ返す場合は、AAX DSPまたはインターフェース側のダイレクトモニターを検討する。

素材を確定的に加工する処理はAudioSuiteが向く。AudioSuiteはリアルタイム再生の締切から離れられるため、解析を伴う処理や素材単位の修正で便利である[2]。ただし、AudioSuiteはインサートのように後から常時パラメータを動かす処理ではなく、レンダー結果を編集素材として扱う考え方になる。

### 3. AAXのインストールと認識はPro Tools固有の規則に従う

Pro Tools 11以降では、macOSなら`/Library/Application Support/Avid/Audio/Plug-Ins`、Windowsなら`C:\Program Files\Common Files\Avid\Audio\Plug-Ins`が64bit AAXプラグインの標準場所である[3]。AAX SDKのPro Tools Guideも、AAXプラグインはAAX Plug-Insディレクトリに置かれ、`.aaxplugin`サフィックスを持ち、有効なデジタル署名を必要とすると説明している[2]。

このため、VST3を`Common Files/VST3`へ入れたのにPro Toolsで見えない、AU版を入れたのにPro Toolsで見えない、という状態は正常である。Pro Toolsに必要なのはAAX版であり、DSPワークフローが必要ならAAX DSP版である。

### 4. Apple Silicon時代は「AAX Native」の中でもCPUアーキテクチャ確認が必要

Avid日本語Knowledge Baseは、Pro Tools 2022.12のAppleシリコンPublic Beta以降、M1/M2上でPro ToolsをNative起動できるようになり、Appleシリコン上のNative動作をサポートするプラグイン一覧を更新していると説明している[5]。ここでの「Native」は、AAX Native処理モードと、Apple Silicon上でRosettaではなくネイティブ実行するという意味が重なりやすい。

したがって、互換性確認では少なくとも次の3点を分ける必要がある。第一に、Pro Tools用AAXか。第二に、AAX NativeかAAX DSPか。第三に、現在のOS/CPU、特にApple Siliconネイティブ実行に対応しているか。

### 5. 「AAXは64bitだから音が良い」と単純化しない

64bit化は、メモリアドレス空間、ホスト安定性、大規模セッション、SDK/エンジン設計に大きな意味を持つ。一方で、同じ音になるかどうかは、プラグイン内部のアルゴリズム、サンプルレート、オーバーサンプリング、内部演算精度、パラメータ補間、非線形処理の実装に依存する。AAX NativeとAAX DSPの違いも、原理的には処理場所の違いであって、常にDSP版が音質的に上という意味ではない。

日本語の販売・技術記事には、AAXの64bit化やNative/DSP間の整合性を強調する説明がある[6]。これは移行期の理解として有用だが、音質差については公式SDK資料だけでは一般化できない。音の違いを主張する場合は、同一製品のメーカー資料、バージョン、測定条件、ヌルテストなどを別途確認する必要がある。

## 信頼できるソースの読み方

- AAXの定義、処理モード、署名、ロード手順、Pro Toolsとの統合はAvid公式AAX SDKとAAX SDK Pro Tools Guideを一次資料として読む[1][2]。
- インストール場所、Apple Silicon互換、HDX Hybrid Engineなど、ユーザー運用に関わる最新性が重要な項目はAvid Knowledge Baseを優先する[3][4][5]。
- VST/AUとの比較は、一般ブログの「どれを入れるべきか」記事より、Steinberg VST3 SDKとApple Developer Documentationで「ホストとプラグインの契約」を確認する[7][8]。
- 業界メディアや販売店記事は、実務上の言い換えやユーザーが迷う点の把握に使う。ただし、音質優劣や市場全体の断定は、公式資料やメーカー別資料で補強できる範囲に限定する[6][10]。

## 日本語ソースで確認した点

Avid日本語Knowledge Baseで、Appleシリコン上のAAX Nativeプラグイン互換性リストが確認できた。Pro Tools 2022.12以降のAppleシリコンNative起動に伴うプラグイン対応確認という文脈が明示されており、現在のMac環境では「AAX対応」だけでなく「Apple Siliconネイティブ対応」も別軸で確認すべきことが分かる[5]。

サンフォニックスの日本語記事では、AAXがPro Tools 11世代の新しい形式として紹介され、AAX NativeはコンピュータCPU、AAX DSPはPro Tools HDX側で処理するという説明が確認できた[6]。ただし、AAXは64bitだから音質が優れるという趣旨の説明は、移行期の販売・啓蒙文脈を含むため、本文では「一般原理」ではなく「当時の日本語解説でそう説明されていた点」として扱う。

## 限界と未解決問題

- AAX SDKの詳細仕様や商用署名手続きは、Avidアカウント、ライセンス、開発者契約の内側にある部分があり、公開ページだけでは全仕様を検証できない。
- AAX DSP対応可否はプラグイン製品ごとに異なる。特定プラグインの録音ワークフローを決めるには、各メーカーの互換表とPro Toolsバージョンを確認する必要がある。
- AAX Native版とAAX DSP版の音が同一かどうかは、フォーマット名だけでは判断できない。メーカーが同一アルゴリズムを保証しているか、内部精度や非線形処理が一致するか、測定条件が揃っているかを別途見る必要がある。
- VST/AU/AAXの差は、ユーザーからは「入れるファイルの違い」に見えやすいが、開発者にとってはSDK、署名、ホストAPI、パラメータ管理、自動化、プリセット、配布条件の違いでもある。

## 次に学ぶべき概念

- Avid Audio Engine
- HDX Hybrid Engine
- AAX Native
- AAX DSP
- AudioSuite
- プラグイン遅延補正
- ホストCPU処理とDSPオフロード
- VST3 SDK
- Audio Unit / AUv3
- iLok / PACE署名
- Apple Siliconネイティブ対応
- リアルタイム音声処理のバッファ設計

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「制作・実装」または「信号処理」系の候補に本ノート `[[AAXとPro Toolsプラグイン]]` を追加する。
- 既存ノート `[[バッファサイズ・レイテンシ・リアルタイム処理]]` の関連候補として、本ノートを「Pro Tools/AAX DSPによる低遅延録音ワークフロー」の接続先にする。
- 将来「DAW・プラグイン形式」系MOCを作る場合、AAX、VST3、Audio Unit、LV2、ARAを並べる入口ノートとして使う。

## 参考文献

[1] Avid Technology. "AAX SDK." Avid Developer. https://developer.avid.com/aax/

[2] Avid Technology. "AAX SDK: Pro Tools Guide." AAX SDK 2.1.1 Documentation. https://learn-cdn.avid.com/AAX_SDK_2p1p1/Documentation/Doxygen/output/html/a00274.html

[3] Avid Technology. "Where is the 'Plug-Ins' folder for Pro Tools located?" Avid Knowledge Base, Last Updated May 8, 2024. https://kb.avid.com/pkb/articles/en_US/FAQ/pro-tools-plugins-folder-location

[4] Avid Technology. "HDX Hybrid Engine." Avid Knowledge Base, Last Updated June 24, 2021. https://kb.avid.com/pkb/articles/en_US/FAQ/HDX-Hybrid-Engine

[5] Avid Technology. "AAX シリコン Native プラグイン互換性." Avid Knowledge Base, Last Updated June 4, 2025. https://kb.avid.com/pkb/articles/ja/compatibility/AAX-Silicon-Native-Plugin-Compatibility

[6] 株式会社サンフォニックス. "PROTOOLS AAX プラグイン." https://sunphonix.jp/pro-tools/software/aax-plugin.html

[7] Steinberg Media Technologies GmbH. "VST 3 SDK: Introduction." https://steinbergmedia.github.io/vst3_doc/vstsdk/

[8] Apple Inc. "Audio Unit v3 Plug-Ins." Apple Developer Documentation. https://developer.apple.com/documentation/audiotoolbox/audio-unit-v3-plug-ins

[9] JUCE. "JUCE Modules: juce_audio_plugin_client / juce_audio_processors." JUCE Documentation. https://docs.juce.com/master/topics.html

[10] Paul Maunder. "Pro Tools AAX Plugins Explained: Native, DSP, AudioSuite." Production Expert, 2025-10-14. https://www.production-expert.com/production-expert-1/pro-tools-aax-plugins-explained

## 更新ログ

- 2026-04-29: 初版作成。Avid公式資料、VST/AU公式資料、日本語Avid KBと国内業界資料を確認し、既存ノートへの内部リンクとMOC更新候補を整理した。
