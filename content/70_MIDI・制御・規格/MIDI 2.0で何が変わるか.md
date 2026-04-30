---
title: "MIDI 2.0で何が変わるか"
description: "MIDI 2.0の中核であるMIDI-CI、UMP、高解像度Channel Voice、Profiles、Property Exchange、MIDI 1.0互換性を整理する。"
aliases:
  - "MIDI 2.0で何が変わるか"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - MIDI
  - 規格
research_question: "MIDI 2.0はMIDI-CI、UMP、高解像度コントロール、双方向プロファイル、MIDI 1.0互換性の面で何を変えるのか。"
source_policy: "MIDI AssociationとAMEIの公式仕様・公式解説を最優先し、OS実装資料を補助、日本語資料はAMEI公式資料と国内解説で確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# MIDI 2.0で何が変わるか

## このノートの問い

MIDI 2.0は、単に「MIDI 1.0のビット数を増やした規格」ではない。MIDI-CIによる双方向の能力照会、UMPによる共通パケット化、高解像度Channel Voice、Profilesによる振る舞いの標準化、Property Exchangeによる機器情報交換を合わせて、MIDI機器・DAW・OSが互いに自動設定しやすい土台へ変える規格群である。本ノートでは、MIDI-CI、UMP、高解像度コントロール、双方向プロファイル、MIDI 1.0との互換性を中心に整理する。

## 先に要点

MIDI 2.0の第一の変化は、機器同士が「相手に何ができるか」を問い合わせるMIDI-CIが中核に入ったことだ。MIDI-CIは双方向通信を前提に、Profile Configuration、Property Exchange、Process Inquiryを扱う[2]。

第二の変化は、MIDI 1.0のバイトストリーム中心から、UMP（Universal MIDI Packet）という32bitワード単位の共通コンテナへ移ることだ。UMPはMIDI 1.0 ProtocolとMIDI 2.0 Protocolの両方を運べる[1][3]。

第三の変化は、演奏コントロールの分解能である。MIDI 2.0 Channel VoiceではVelocityが16bit、Control Change・Pressure・Pitch Bendなど多くの連続値が32bitになり、MIDI 1.0の7bit/14bit値とは別の表現力を持つ[1][8]。

第四の変化は、Profilesによって「同じメッセージを受けた機器がどう反応すべきか」を用途別に揃えられることだ。これは手作業のMIDIマッピングを減らす方向の仕組みである[4]。

第五の変化は、互換性を捨てていない点である。MIDI-CIはMIDI 1.0機器が理解しない拡張を分離し、UMP仕様にもMIDI 1.0/MIDI 2.0間の変換規則が含まれる。ただしMIDI 2.0からMIDI 1.0へ戻すと高分解能情報は量子化されうる[1][2]。

実務上は、MIDI 2.0対応とは「1本の新しいケーブルを買えば全部が変わる」という話ではない。OS、USB/UDP/BLEなどのトランスポート、DAW、機器ファームウェア、Profiles対応が揃って初めて利点が見える[6][9]。

## 背景

MIDI 1.0は1983年以来、電子楽器・コンピュータ・音源が演奏情報をやり取りする共通語として使われてきた。AMEIの日本語説明でも、MIDIは音声波形そのものではなく、音の高さ・大きさ・長さ・音色や効果を数値化した演奏情報を伝える規格として説明されている[10]。

MIDI 2.0はMIDI 1.0を置き換えるというより、既存機器との相互運用を維持しながら、拡張性・分解能・自動設定・タイミング表現を増やす規格群として設計された。AMEIの日本語発表資料でも、機器間のネゴシエーション、MIDI 1.0対応機器との運用性維持、Channel Voiceの分解能拡張、ノート制御、タイムスタンプによる表現力・再現性向上が要点として挙げられている[7]。

重要なのは、MIDI 2.0は単一文書ではなく、複数の仕様から成る体系だという点である。AMEIのMIDI 2.0詳細ドキュメントページは、M2-100（規格概要）、M2-101（MIDI-CI）、M2-102（Profiles共通規則）、M2-103（Property Exchange共通規則）、M2-104（UMP Format & MIDI 2.0 Protocol）などを中核文書として列挙している[6]。

## 基本概念

### MIDI-CI

MIDI-CI（MIDI Capability Inquiry）は、双方向通信できる機器同士が、相手の拡張機能を問い合わせ、共通に使える機能を選ぶための仕組みである。MIDI Associationの公式説明では、MIDI-CIはMIDI 1.0を理解する古い機器を保護しながら新機能を拡張する機構であり、Profile Configuration、Property Exchange、Process Inquiryの3領域を含む[2]。

MIDI-CIのポイントは、「対応していれば自動設定、非対応ならMIDI 1.0的に動く」という段階的な導入を可能にすることだ。MIDI 2.0の拡張を、すべての機器に同時に強制するのではなく、問い合わせと合意によって使う。

### UMP

UMP（Universal MIDI Packet）は、MIDIメッセージを32bitワード単位のパケットで表す形式である。AMEI公開のM2-104仕様は、UMPをMIDI 1.0 ProtocolとMIDI 2.0 Protocolの両方に対する標準化された現代的パケット形式と説明している[1]。MIDI Associationの解説も、UMPがMIDI 1.0とMIDI 2.0の両方を運ぶ共通コンテナであり、将来のトランスポートで基礎になると説明している[8]。

UMPは単なる包み紙ではない。16のGroupを持ち、各Groupに16チャンネルを置けるため、最大256 MIDIチャンネル相当のアドレス空間を扱える。また、Endpoint Discovery、Function Blocks、JR Timestampなど、機器構造やタイミングを扱うためのメッセージも含む[1][6]。

### 高解像度Channel Voice

MIDI 1.0では多くのChannel Voiceデータが7bit、Pitch Bendなどが14bitで表される。MIDI 2.0では、Velocityが16bit、Control Change・Channel Pressure・Poly Pressure・Pitch Bendなどが32bit表現になる[1][8]。この差は、たとえばフィルタカットオフ、弦楽器的なビブラート、MPE的なノート単位表現、物理モデリング音源の連続パラメータ制御で効く。

ただし「32bitだから必ず音が良くなる」とは言えない。受信側音源の内部解像度、センサーの実効分解能、DAWやプラグインの対応、変換処理の設計が揃って初めて意味を持つ。

### Profiles

Profileは、ある用途や機器種別に対して、受信側MIDI機器が特定のMIDIメッセージへどう反応するべきかを定める規則群である。MIDI AssociationのProfiles説明では、Profileは楽器種別やタスクに適したMIDIメッセージ集合の具体的実装を定め、MIDI-CIのProfile Configurationメッセージで制御される[4]。

たとえば、ドラムノートマップ、オルガン、ピアノ、DAWコントロールのような用途で、機器ごとの独自割り当てを減らし、「このProfileならこの操作はこう解釈する」という共通化が期待される。

### Property Exchange

Property Exchangeは、MIDI-CIの一部として、機器のさまざまなResourceを取得・設定する方法である。MIDI Associationは、DeviceInfo、ChannelList、JSONSchemaなどの基礎Resourceや、ProgramList、Controller ResourcesなどをProperty Exchangeの対象として説明している[3]。これにより、パッチ名、コントローラ一覧、機器名、モデル、バージョン、設定状態などを、DAWやホスト側が機械可読に取得できる。

## 主要論点

### 1. MIDI 2.0は「双方向の自動設定」を規格の中心に置く

MIDI 1.0では、多くの現場で「送信側が送る、受信側が解釈する」という片方向的な運用が前提になりやすかった。MIDI 2.0では、MIDI-CIが相手機器の能力を問い合わせ、共通機能を見つけ、ProfilesやProperty Exchangeを使って設定を合わせる[2]。これは、DAWと音源、コントローラとシンセ、OSとUSB MIDI機器の関係を「手動マッピング中心」から「能力照会と合意中心」へ寄せる。

ただし、MIDI-CIは双方向通信を要求するため、すべての古い接続形態で同じ体験になるわけではない。5ピンDINなど既存環境では、物理的・実装的にどこまで双方向性やUMPを扱えるかを分けて考える必要がある。

### 2. UMPはMIDI 2.0の土台だが、MIDI 1.0も運ぶ

UMPは「MIDI 2.0専用パケット」ではなく、MIDI 1.0 ProtocolのメッセージもMIDI 2.0 Protocolのメッセージも運べる共通形式である[1][8]。この点が互換性の鍵になる。MIDI 2.0対応のUSBやネットワーク実装では、MIDI 1.0的なデータもUMP内で扱えるため、OSやアプリは同じパケット基盤の上で新旧データを処理しやすい。

LinuxカーネルのMIDI 2.0設計文書も、UMP対応、MIDI 2.0 protocol messages、UMPとlegacy MIDI 1.0 byte streamの透過変換、MIDI-CIをMIDI 2.0対応の主要変更点として整理している[9]。これは仕様だけでなく、OS実装上も「UMPを中心に新旧を橋渡しする」方向で進んでいることを示す。

### 3. 高解像度コントロールは「なめらかさ」と「ノート単位表現」を広げる

MIDI 2.0 Channel Voiceでは、Velocityが16bit、Control ChangeやPressure、Pitch Bendが32bitになる[1][8]。MIDI 1.0の7bit CCは128段階なので、連続的なフィルタ操作や細かい表情では段差が目立つことがある。MIDI 2.0では値域が大きくなり、音源側が対応していれば、より細かいセンサー値や編集値をそのまま届けやすくなる。

加えて、MIDI 2.0にはPer-Note Controller、Per-Note Pitch Bend、Note On属性など、ノート単位の制御を扱う仕組みがある[1]。これは、MPE的な表現、微分音、弦ごとのピッチ変化、鍵盤のタッチ情報、物理モデリング音源の演奏表現と相性が良い。

### 4. 互換性は保たれるが、情報損失は残る

MIDI 2.0はMIDI 1.0互換性を重視する。MIDI AssociationのUMP仕様ページは、MIDI 2.0 ProtocolをMIDI 1.0 Protocolの拡張と位置づけ、MIDI 1.0との変換互換性を高い優先度で設計したと説明している[5]。M2-104仕様のAppendix Dも、MIDI 1.0とMIDI 2.0間のデータ値変換を扱い、MIDI 1.0からMIDI 2.0へ上げて戻す変換では元値を保つよう設計する一方、MIDI 2.0からMIDI 1.0へ下げて戻す場合は低解像度化による量子化が起きうると説明している[1]。

つまり互換性とは「古い機器でも接続が破綻しない」ことであり、「MIDI 2.0の全情報がMIDI 1.0機器でも保存される」ことではない。高解像度CC、Per-Note情報、Property Exchangeのメタデータなどは、相手が非対応なら失われるか、近似される。

### 5. USB MIDI 2.0は重要な実装経路だが、規格全体はトランスポート非依存に近い

MIDI AssociationのUSB MIDI 2.0更新記事は、USB MIDI 2.0がUMPを用いてMIDI 2.0機能を支えつつMIDI 1.0互換性を保持すること、16 Groupで最大256チャンネルを支えること、より正確なタイミングやBandwidth descriptorを含むことを説明している[5]。一方、UMP自体は特定の物理層だけの形式ではなく、USBやUDP Networkなど複数トランスポートで使われる基盤として説明されている[8]。

したがって、制作者が見るべき実務上の問いは「MIDI 2.0かどうか」だけでなく、「自分のOS、DAW、インターフェイス、音源、プラグイン、接続方式がUMP、MIDI-CI、Profiles、Property Exchangeのどこまで対応しているか」である。

## 信頼できるソースの読み方

この分野では、最も強いソースはMIDI AssociationとAMEIが発行する仕様書・公式仕様ページである。特にM2-104（UMP Format & MIDI 2.0 Protocol）、M2-101（MIDI-CI）、M2-102（Profiles共通規則）、M2-103（Property Exchange共通規則）、M2-115（Bit Scaling and Resolution）は一次資料として扱うべきである[1][2][3][4][6]。

MIDI.orgの記事には、仕様そのものと、仕様をユーザー・開発者向けに噛み砕いた解説が混在する。本文では、値域や規格構造は仕様書・仕様ページを優先し、2026年時点の普及状況やProfilesの動向はMIDI Associationの更新記事を補助的に使った[8]。

Linuxカーネル文書は標準仕様ではないが、OS側がMIDI 2.0をどうモデル化しているかを確認する実装資料として有用である[9]。販売店FAQや一般向け記事は、わかりやすい入口にはなるが、仕様の根拠としては公式仕様に戻るのが安全である。

## 日本語ソースで確認した点

日本語では、AMEIのMIDI 2.0発表PDFとMIDI 2.0詳細ドキュメントページを確認した。AMEI資料は、MIDI 2.0を「既存MIDI 1.0対応機器との運用性を維持しながら、分解能拡張、ノート制御、タイムスタンプなどで表現力と再現性を高める規格」と説明しており、本ノートの整理と整合する[6][7]。

AMEIの「MIDIとは」ページはMIDI 1.0以前からの基本概念、つまりMIDIが音声そのものではなく演奏情報を数値化して伝える規格である点を確認するために使った[10]。MIDI 2.0の詳細仕様は英語仕様書が中心で、日本語では概要説明が多い。そのため、具体的なビット幅、UMP構造、MIDI-CIの機能分類、変換規則は英語の公式仕様で補った。

国内のFAQ記事も見つかるが、仕様根拠としてはAMEI/MIDI Associationの一次資料を優先し、国内解説は読者向けの導入確認に留めるのがよい。

## 限界と未解決問題

MIDI 2.0は仕様として整備されつつあるが、制作現場での体験は対応機器・OS・DAW・プラグイン・ドライバの組み合わせに強く依存する。2026年時点のMIDI Association記事では、USB MIDI 2.0とUDP Network Transportが採用済みで、BLE MIDI 2.0やWeb MIDI 2.0方面への作業にも言及されているが、すべての現場で同じ成熟度に達しているわけではない[8]。

また、Profileがどれだけ普及するかは、仕様の存在だけでなく、メーカーが実装し、DAWやOSが使いやすく露出し、ユーザーが恩恵を感じるワークフローになるかに左右される。MIDI 2.0の価値は「規格がある」だけではなく、「ProfileとProperty Exchangeで実際に手作業が減る」段階で大きく見える。

最後に、MIDI 1.0との互換変換では、高解像度データを低解像度側へ送ると情報損失が避けられない。互換性と表現力は両立を目指しているが、完全な可逆性ではない[1]。

## 次に学ぶべき概念

- MIDI Capability Inquiry（MIDI-CI）
- Universal MIDI Packet（UMP）
- Function Blocks
- MIDI 2.0 Channel Voice Messages
- MIDI 2.0 Bit Scaling and Resolution
- MIDI-CI Profiles
- MIDI-CI Property Exchange
- Per-Note Controller / Per-Note Pitch Bend
- USB MIDI 2.0 Class Definition
- SMF2 / MIDI Clip File

## 関連ノート

- [[MIDI 1.0の基本構造]]

## MOC更新候補

- [[MOC｜音楽理論や信号処理|00_MOC/MOC｜音楽理論や信号処理]] の「分析・実装」または新規カテゴリ「MIDI・音楽制作規格」に本ノートを追加する。
- 将来、MIDI関連ノートが増えたら「MOC｜MIDI・音楽制作プロトコル」を作り、本ノート、MIDI 1.0、MIDI-CI、UMP、MPE、USB MIDIを束ねる。
- 保存先候補: `20_音楽制作規格/` または `40_信号処理・実装/`。現時点ではユーザー指定どおり未分類インボックスに保存。

## 参考文献

[1] The MIDI Association / Association of Musical Electronics Industry (AMEI). (2023). *M2-104-UM Universal MIDI Packet (UMP) Format and MIDI 2.0 Protocol, Version 1.1.1*. https://amei.or.jp/midistandardcommittee/MIDI2.0/MIDI2.0-DOCS/M2-104-UM_v1-1-1_UMP_and_MIDI_2-0_Protocol_Specification.pdf

[2] The MIDI Association. (n.d.). *MIDI-CI Specification*. https://midi.org/midi-ci-specification

[3] The MIDI Association. (n.d.). *Property Exchange*. https://midi.org/midi-2-0-property-exchange

[4] The MIDI Association. (n.d.). *Profiles*. https://midi.org/profiles

[5] The MIDI Association. (n.d.). *Universal MIDI Packet (UMP) and MIDI 2.0 Protocol Specification*. https://midi.org/universal-midi-packet-ump-and-midi-2-0-protocol-specification

[6] 一般社団法人音楽電子事業協会（AMEI）. (2023). *MIDI 2.0詳細ドキュメント（英語版）ダウンロード*. https://www.amei.or.jp/midistandardcommittee/MIDI2.0/MIDI2dndw.html

[7] 一般社団法人音楽電子事業協会（AMEI）. (2019). *AMEIとThe MIDI Manufacturers Association（MMA）が「MIDI 2.0」の開発・規格化および実装作業を進めていくことを発表*. https://www.amei.or.jp/committee/MIDI2.0.pdf

[8] The MIDI Association. (2026). *The State of MIDI 2.0: High-Resolution Performance and the Rise of Profiles - Update Feb, 2026*. https://midi.org/the-state-of-midi-2-0-high-resolution-performance-and-the-rise-of-profiles-update-feb-2026

[9] The Linux Kernel Documentation. (n.d.). *MIDI 2.0 on Linux*. https://www.kernel.org/doc/html/latest/sound/designs/midi-2.0.html

[10] 一般社団法人音楽電子事業協会（AMEI）. (n.d.). *MIDIとは*. https://www.amei.or.jp/midi2020.html

## 更新ログ

- 2026-04-29: 初版作成。MIDI Association/AMEI公式資料、日本語資料、Linux実装資料を確認し、MIDI-CI、UMP、高解像度コントロール、Profiles、Property Exchange、MIDI 1.0互換性を整理。
