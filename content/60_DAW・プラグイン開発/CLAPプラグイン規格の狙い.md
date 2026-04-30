---
title: "CLAPプラグイン規格の狙い"
description: "CLAPがMITライセンス、イベントキュー、ポリフォニックモジュレーション、MIDI 2.0親和性を軸に何を解決しようとしているかを、VST3との比較も含めて整理する。"
aliases:
  - "CLAP"
  - "CLever Audio Plug-in API"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - CLAP
  - プラグイン規格
  - MIDI
research_question: "CLAPは、MITライセンス、ポリフォニックモジュレーション、イベント、MIDI 2.0親和性、VST3との比較において何を狙ったプラグイン規格なのか。"
source_policy: "CLAP公式サイト、free-audio/clap GitHub、Bitwig/u-he発表を一次資料として扱い、VST3比較はSteinberg公式Developer Portal、MIDI 2.0親和性はMIDI Association公式資料で補う。日本語資料はDTMステーションのBitwig CEOインタビューと国内コミュニティ資料を、仕様根拠ではなく国内受容・説明の確認として扱う。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# CLAPプラグイン規格の狙い

## このノートの問い

CLAP（CLever Audio Plug-in API）は、単に「VST3の代替フォーマット」なのか。それとも、DAWとプラグインの関係を、ライセンス、イベント処理、ポリフォニック表現、MIDI 2.0時代の制御情報という観点から組み直す試みなのか。本ノートでは、CLAP公式GitHub、CLAP公式サイト、Bitwig/u-he発表、SteinbergのVST3資料を照合し、制作・開発の素材として後から精査できる形で整理する。

## 先に要点

CLAPの中心は、オープンなMITライセンス、C ABIによる安定したホスト/プラグイン境界、拡張ベースの設計、単一イベントキュー、ノート単位・声部単位のパラメータ制御である[1][2]。

Bitwig/u-heはCLAPを「既存規格を即座に置き換えるもの」ではなく、現代的なCPU、DAW設計、モジュレーション、MIDI/MPE/MIDI 2.0系の表現を扱いやすくする新しい共存規格として説明している[3]。

CLAPのポリフォニックモジュレーションは、パラメータに基準値と一時的なモジュレーション量を分けて送り、さらに note_id、port、channel、key で特定の声部へ届けられる点が重要である[4][5]。これは、単なる「MPE対応」よりも、ホスト側モジュレーターがプラグイン内部の各ボイスへ働きかける設計に近い。

CLAPはMIDI 1.0、MPE、MIDI 2.0を排他的に選ばせるのではなく、ノートポートが複数の dialect を宣言できる設計になっている[6]。公式説明も、MPEやMIDI 2.0に影響を受けつつ、将来のMIDI標準にも適応できることを狙いとしている[3]。

VST3との比較では注意が必要である。CLAP登場時の議論では「MITライセンスの開放性」が大きな差分だったが、SteinbergはVST 3 SDK 3.8以降をMITライセンスとしており、2026年時点ではライセンスだけでCLAP優位とは言いにくい[7]。差分はむしろ、単一イベントキュー、モジュレーションを第一級の入力として扱う設計、拡張の運用、ホスト管理のスレッドプールなどにある[4][8]。

## 背景

オーディオプラグイン規格は、DAWなどのホストと、シンセサイザー・エフェクトなどのプラグインが通信するためのABI/APIである。CLAPのGitHub READMEは、CLAPを「DAWとオーディオプラグインが連携するための安定ABI」と説明し、CLAP 1.xでビルドされたプラグインが別のCLAP 1.yホストでロードできる後方互換性を重視している[1]。

Bitwig/u-heの発表では、CLAP 1.0はu-heとBitwigが長期的に進めたプロジェクトであり、商用・オープンソースのオーディオ開発者から設計・実装上の貢献を受けたものとされる[3]。狙いは、VST、AU、AAXをすぐに消すことではなく、現代のDAWが必要とする表現力、安定性、スキャン速度、マルチコア処理、拡張可能性を、より明示的な形でホスト/プラグイン間に置くことにある。

国内向けには、DTMステーションがBitwig CEO Placidus Schelbert氏へのメールインタビューを掲載しており、CLAPはVST/AU/AAXの置き換えではなく共存する新規格として開発されたこと、既存規格の進化停滞や独占的管理への問題意識が背景にあったことを日本語で確認できる[9]。

## 基本概念

### MITライセンス

CLAP公式サイトは、CLAPがMITオープンソースライセンスで公開され、オープンソース、クローズドソース、無償、有償のソフトウェアで使えること、第三者とのライセンス契約・団体加入・手数料を要求しないことを強調している[2]。GitHubのLICENSEもMIT Licenseであり、著作権表示とライセンス文の保持を条件に、使用、複製、改変、配布、サブライセンス、販売を認める標準的なMIT文面である[1]。

このライセンス設計の実務上の意味は、開発者が「規格の土台が将来も利用可能か」を見通しやすい点にある。特に小規模デベロッパー、研究者、オープンソースプロジェクト、教育用途では、契約・会費・配布条件の不確実性が参入障壁になりやすい。CLAPはその障壁を減らす方向を明確に取った。

ただし、VST3との比較では「VST3は閉じていてCLAPだけがMIT」と書くと古い。Steinbergの公式Developer Portalは、VST 3 SDK 3.8以降はMITライセンスで、費用・会員資格・署名書類が不要、GPLv3/Steinberg独自ライセンスは現在利用できないと説明している[7]。したがって現在の比較では、ライセンスはCLAPの重要な思想ではあるが、VST3に対する唯一の差別化点ではない。

### C ABIと拡張

CLAPはC-only ABIを採用し、C++、Rust、Zig、Delphiなど別言語からもバインディングしやすい形を狙っている[1][3]。GitHub READMEは、中心オブジェクトを `clap_host` と `clap_plugin` とし、多くの機能は `state`、`params`、`note-ports`、`audio-ports`、`voice-info`、`thread-pool` などの拡張として提供されると説明している[1]。

拡張ベースの設計は、コアABIを保ちつつ機能を増やすための仕組みである。基本的なプラグイン体験には状態保存、パラメータ管理、ノートポート、オーディオポート、レンダリング、レイテンシ報告などがあり、より深い統合にはプリセット探索、リモートコントロール、トラック情報、ノート名などが並ぶ[1]。これは「全部入りの巨大な固定仕様」よりも、ホストとプラグインが対応範囲を交渉しながら増やす設計に近い。

### 単一イベントキュー

CLAP公式サイトの「MIDI & Event Queues」は、従来型の抽象イベント設計では、MIDI、ノート、パラメータなどが別経路になり、同一サンプル時刻での順序が曖昧になる問題を指摘している[8]。CLAPはMIDI、ハイレベルなノート、パラメータ、タイミングイベントを単一キューにまとめ、イベント順序を明確にすることを狙う[8]。

GitHubの `events.h` でも、すべてのCLAPイベントは共通ヘッダを持ち、`time` は処理バッファ内のサンプルオフセットを表す[4]。イベント種別には `CLAP_EVENT_NOTE_ON`、`CLAP_EVENT_NOTE_EXPRESSION`、`CLAP_EVENT_PARAM_VALUE`、`CLAP_EVENT_PARAM_MOD`、`CLAP_EVENT_TRANSPORT`、`CLAP_EVENT_MIDI`、`CLAP_EVENT_MIDI2` などが含まれる[4]。つまりCLAPでは、音符、MIDI、MIDI 2.0、トランスポート、パラメータ値、モジュレーション量が、サンプル精度のイベント列として同じ処理ブロックへ入る。

### ポリフォニックモジュレーション

CLAPが「MPE on steroids」と表現される理由は、MPEのようなチャンネル分割だけでなく、プラグインのパラメータそのものに対してノート単位・声部単位の変化を届ける構造を持つためである[3][4][5]。

`events.h` は、ノートや声部を `(port, channel, key, note_id)` の4要素で指定する。パラメータ値イベント `clap_event_param_value` とモジュレーションイベント `clap_event_param_mod` も、この4要素を持つため、特定ノート、特定キー、特定チャンネル、特定ポート、あるいはワイルドカード指定へ制御を届けられる[4]。さらに `CLAP_EVENT_PARAM_MOD` はパラメータの基準値とは別に「モジュレーション量」を送り、聞こえる値は `param_value + param_mod` とされる[4]。

`params.h` では、各パラメータがオートメーション可能か、モジュレーション可能か、さらに per-note-id、per-key、per-channel、per-port のオートメーション/モジュレーションに対応するかをフラグで示せる[5]。このため、ホストは「このプラグインのこのパラメータはノート単位に変えられるのか」を仕様上確認できる。

### MIDI 2.0親和性

CLAPのノートポート拡張は、`CLAP_NOTE_DIALECT_CLAP`、`CLAP_NOTE_DIALECT_MIDI`、`CLAP_NOTE_DIALECT_MIDI_MPE`、`CLAP_NOTE_DIALECT_MIDI2` を定義し、ポートごとに対応dialectと推奨dialectを示せる[6]。これは、CLAPがMIDI 1.0、MPE、MIDI 2.0、CLAP独自ノートイベントを同じ枠組みで扱おうとしていることを示す。

MIDI Associationは、MIDI 2.0の中核としてMIDI-CI、Profiles、Property Exchange、Universal MIDI Packet（UMP）を挙げ、UMPがMIDI 1.0 ProtocolとMIDI 2.0 Protocolの両方を運べる現代的なパケット形式だと説明している[10]。CLAPは `CLAP_EVENT_MIDI2` とノートポートdialectでMIDI 2.0入力を扱えるようにしつつ、同時にCLAPイベントとしてノート表現やパラメータモジュレーションを抽象化する。つまり「MIDI 2.0そのものをプラグイン規格に埋め込む」というより、「MIDI 2.0の発想と互換しやすいイベント/制御の受け皿を用意する」設計である。

## 主要論点

### 1. CLAPのMITライセンスは、規格の所有リスクを下げるための設計である

CLAPがMITを採用した意味は、単に「無料」ではない。公式サイトは、標準の基盤ソフトウェアが一社の条件変更に依存せず、開発者が自分のソフトウェアを自分の条件で配布しやすいことを重視している[2]。DTMステーションのインタビューでも、Bitwig側は、誰かが将来「CLAPを使うな」と言えないこと、CLAP 2.0が出てもCLAP 1.0を使い続けられることを利点として説明している[9]。

ただし2026年時点では、VST3 SDKもMITライセンスである[7]。したがって、現在の判断では「ライセンスがMITかどうか」だけでCLAP/VST3を選ぶのではなく、実装したいイベントモデル、モジュレーション、ホスト統合、対応DAWの広さを比較すべきである。

### 2. CLAPのイベント設計は、MIDIを捨てずに曖昧さを減らす

CLAP公式サイトは、MIDIは消えるどころか、MPEやMIDI 2.0へ進化しているという立場を取る[8]。そのうえで、MIDI、ノート、パラメータ、タイミングを別々の抽象列に分けると、同一サンプル時刻での順序が曖昧になりうると説明する[8]。

CLAPの単一イベントキューは、この問題への直接的な回答である。制作上は、ペダル、ノートオフ、パラメータ変化、テンポ変化、MIDI 2.0イベントが同じ処理ブロックに入ったとき、順序を仕様として扱えることが価値になる[4][8]。

### 3. ポリフォニックモジュレーションは「ノート表現」ではなく「ホストから声部へ入る制御信号」である

MPEでは、MIDIチャンネルを一時的にノートへ割り当てることで、ピッチベンド、プレッシャー、CC74などをノート別に扱う。CLAPはそれを包含しつつ、パラメータ側に「このパラメータはper-note-id/per-key/per-channel/per-portでモジュレーション可能か」を宣言させる[5]。

この差は、Bitwigのようなモジュレーション重視DAWで大きい。たとえばポリフォニックシンセの各ボイスに対して、フィルターカットオフ、ウェーブテーブル位置、FM量、エンベロープ時間などをホスト側のノート表現やモジュレーターから個別に変えたい場合、CLAPの設計はMPEの「チャンネルを分ける」発想より直接的である[4][5]。既存ノートの [[MPEとポリフォニック表現]] と合わせて読むと、MPEがMIDI 1.0上の工夫であるのに対し、CLAPはプラグイン規格側でポリフォニック制御の通路を用意していると見える。

### 4. MIDI 2.0親和性は「MIDI 2.0専用」ではなく、複数dialectを受ける余地にある

MIDI Associationの説明では、MIDI 2.0はMIDI 1.0を置き換えるというより、双方向の能力問い合わせ、高解像度Channel Voice、Profiles、Property Exchange、UMPによる共通パケット形式を追加する拡張である[10]。CLAPも同様に、MIDI 1.0、MPE、MIDI 2.0、CLAPノートイベントを同じノートポートのdialectとして扱う[6]。

したがってCLAPの親和性は、「MIDI 2.0メッセージだけを通す」ことではなく、MIDI 2.0から来る高解像度・per-note・プロファイル指向の情報を、プラグイン内部のパラメータ/声部制御へ結びつけやすい点にある。[[MIDI 2.0で何が変わるか]] で扱ったUMPやMIDI-CIの方向性と、CLAPのイベント・拡張設計はかなり相性がよい。

### 5. VST3との比較は、現在のライセンス状況と設計差を分けて見る

CLAP登場時の広報では、オープンソースで自由なライセンスがVST/AU/AAXとの大きな対比として語られた[3]。しかしSteinbergはVST 3 SDK 3.8以降をMITライセンス化しており、費用、会員資格、署名文書なしに使えると公式に説明している[7]。このため、現在のVST3比較では「CLAPはMIT、VST3はプロプライエタリ」という単純化は避ける必要がある。

| 観点 | CLAP | VST3 |
|---|---|---|
| ライセンス | MIT。CLAP公式・GitHubで明示[1][2] | SDK 3.8以降はMIT。商標利用は別途ガイドラインあり[7] |
| 設計思想 | C ABI、拡張ベース、単一イベントキュー、モジュレーションを第一級に扱う[1][4][8] | 広い普及と既存ホスト互換が強み。SDK/商標/ツール体系はSteinberg中心[7] |
| ポリフォニック制御 | パラメータ値・モジュレーションがnote_id/port/channel/keyを持てる[4][5] | VST3にもNote Expression等の表現はあるが、CLAPはホストモジュレーションと声部ターゲットを前面に置く |
| MIDI 2.0/MPE | ノートポートdialectとしてMIDI、MPE、MIDI2、CLAPイベントを宣言できる[6] | 実装・SDK・ホスト対応に依存。MIDI 2.0時代の扱いは製品ごとの差が出る |
| 普及 | 伸びているが、対応DAW/製品はVST3より少ない | 現在も主要DAW/プラグインで広く使われる |

制作現場の実用判断では、CLAPは「BitwigやREAPERなど対応ホストで、u-heやSurge XTなど対応プラグインの新しい表現を使うための選択肢」であり、VST3は「幅広いDAW互換性を確保する標準的な配布形式」である。両者は排他的ではない。

## 信頼できるソースの読み方

この分野では、査読論文よりも、仕様リポジトリ、公式SDK、公式開発者ポータル、規格団体資料、開発元インタビューの優先度が高い。

最も強い根拠は、CLAPのGitHubリポジトリと公式サイトである。`events.h`、`params.h`、`note-ports.h` は、ポリフォニックモジュレーション、MIDI2イベント、dialect、イベント時刻を確認する一次資料として扱える[4][5][6]。Bitwig/u-heの発表は、技術仕様というより「なぜその設計を選んだか」を読む資料である[3]。

VST3比較は、古い記事だけを読むと誤りやすい。2026年時点ではSteinberg公式Developer PortalのVST3ライセンスページを優先し、現在のVST3 SDKがMIT化されていることを前提にする必要がある[7]。

MIDI 2.0については、MIDI Association/AMEIの公式資料を基準にし、一般記事は補助に留める。MIDI 2.0は複数仕様の集合であり、UMP、MIDI-CI、Profiles、Property Exchangeを分けて読む必要がある[10]。

## 日本語ソースで確認した点

日本語で仕様そのものを確認できる一次資料は少ない。DTMステーションの記事は、Bitwig CEOへのメールインタビューを含み、CLAPがVST/AU/AAXの置き換えではなく共存規格として説明されていること、オープンソース・無償・現代CPU対応・モジュレーションが国内読者向けにどう説明されたかを確認する資料として有用である[9]。

Bitwig StudioまとめwikiのCLAPページは、国内ユーザー視点でCLAPの概要、Bitwigでの優先設定、対応状況、MPE/MIDI 2.0との関係を整理している。ただしコミュニティwikiであり、仕様の根拠としてはCLAP公式・GitHub・Bitwig/u-he・MIDI Associationへ戻るべきである。

日本のプラグインメーカー/販売サポートでは、A.O.M. Factoryの日本語サポートページがCLAP対応形式を案内しており、国内製品サポートにCLAPが入っている例として確認できる。ただし、これもCLAP仕様の根拠ではなく、採用状況の補助情報である。

## 限界と未解決問題

CLAPは設計上魅力的だが、実用価値はホストとプラグイン双方の対応に依存する。対応ホストがCLAPをロードできても、単一イベントキュー、ポリフォニックモジュレーション、MIDI 2.0、スレッドプールなどの全機能をどこまで使うかは実装次第である。

VST3は現在も普及面で強い。CLAP版とVST3版が同時配布される場合、プロジェクト共有、共同制作者のDAW、将来の再現性、バグ回避の観点で、どちらを使うかを案件ごとに決める必要がある。

MIDI 2.0対応も過渡期である。MIDI AssociationはUMPやMIDI-CIを中心に仕様を整理しているが、OS、DAW、インターフェイス、コントローラー、プラグインが一貫して対応して初めて制作上の利益が見えやすくなる[10]。CLAPはその受け皿を用意するが、MIDI 2.0エコシステム全体の成熟を単独では保証しない。

また、ポリフォニックモジュレーションは音色設計の自由度を上げる一方で、プリセット互換、オートメーション再現、レンダリング負荷、GUI表示、プロジェクト移植の複雑さを増やす。[[モジュレーションマトリクスの設計思想]] や [[バッファサイズ・レイテンシ・リアルタイム処理]] と合わせ、実装と制作ワークフローの両面から評価する必要がある。

## 次に学ぶべき概念

- VST3 Note Expression
- CLAP `voice-info` 拡張
- CLAP `thread-pool` 拡張
- MIDI-CI
- Universal MIDI Packet（UMP）
- MIDI 2.0 Profiles
- MIDI 2.0 Property Exchange
- MPEのZone、Master Channel、Member Channel
- サンプル精度オートメーション
- プラグインABIとAPIの違い

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` に「MIDI・制御プロトコル」または「音楽制作ソフトウェア規格」の小見出しを作る候補。
- 既存リンク候補: [[MIDI 2.0で何が変わるか]]、[[MPEとポリフォニック表現]]、[[OSCと音楽制御プロトコル]]、[[モジュレーションマトリクスの設計思想]]。
- 未作成候補として「VST3 Note Expressionの仕組み」「DAWプラグイン規格の歴史」「CLAPのthread-pool拡張」を追加検討。
- 本ジョブでは共有MOCファイルは直接編集しない。

## 参考文献

[1] free-audio. “clap: Audio Plugin API.” GitHub. https://github.com/free-audio/clap

[2] CLever Audio Plug-In. “An Open License.” https://cleveraudio.org/1-feature-overview/_open_licnese/

[3] Bitwig. “CLAP: The New Audio Plug-in Standard.” 2022-06-15. https://www.bitwig.com/de/stories/clap-the-new-audio-plug-in-standard-201/ / u-he. “CLAP: The New Audio Plug-in Standard.” https://u-he.com/community/clap/index.html

[4] free-audio. “events.h.” GitHub raw source. https://raw.githubusercontent.com/free-audio/clap/main/include/clap/events.h

[5] free-audio. “params.h.” GitHub raw source. https://raw.githubusercontent.com/free-audio/clap/main/include/clap/ext/params.h

[6] free-audio. “note-ports.h.” GitHub raw source. https://raw.githubusercontent.com/free-audio/clap/main/include/clap/ext/note-ports.h

[7] Steinberg Media Technologies. “VST 3 License.” VST 3 Developer Portal. https://steinbergmedia.github.io/vst3_dev_portal/pages/VST%2B3%2BLicensing/VST3%2BLicense.html

[8] CLever Audio Plug-In. “MIDI & Event Queues.” https://cleveraudio.org/1-feature-overview/_midi/

[9] 藤本健. “VST、AU、AAXを置き換えるものになるのか？ 独BITWIGとu-heが共同で開発した次世代のプラグイン規格、CLAPとは.” DTMステーション. 2022-07-10, updated 2023-08-09. https://www.dtmstation.com/archives/57092.html

[10] The MIDI Association. “Details about MIDI 2.0, MIDI-CI, Profiles and Property Exchange (Updated June, 2023).” https://midi.org/details-about-midi-2-0-midi-ci-profiles-and-property-exchange-updated-june-2023

## 更新ログ

- 2026-04-29: 初版作成。CLAP公式GitHub、CLAP公式サイト、Bitwig/u-he資料、Steinberg VST3ライセンス、MIDI Association資料、日本語記事を確認。
