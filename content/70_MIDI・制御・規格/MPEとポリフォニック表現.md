---
title: "MPEとポリフォニック表現"
description: "MIDI Polyphonic Expressionのチャンネル割り当て、ピッチベンド、アフタータッチ、対応シンセでの音色設計を整理する。"
aliases:
  - "MIDI Polyphonic Expression"
  - "MPE"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
research_question: "MPEは従来MIDIのどの制約をどのように回避し、対応DAW/シンセではどのような音色設計につながるのか。"
source_policy: "MIDI Associationの公式仕様・告知を一次資料とし、DAW/シンセメーカー公式ドキュメントで実装上の扱いを確認。日本語ではApple/Arturia公式日本語ページと国内解説記事を補助的に確認。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# MPEとポリフォニック表現

## このノートの問い

MPE（MIDI Polyphonic Expression）は、従来のMIDIでチャンネル単位にかかっていたピッチベンド、アフタータッチ、CCを、どのようにノート単位の表現へ近づけているのか。特に、チャンネル割り当て、ピッチベンドレンジ、プレッシャー/アフタータッチ、CC74系の音色制御、対応DAW/シンセでの設計上の注意を整理する。

## 先に要点

MPEは新しい音声合成方式ではなく、MIDI 1.0メッセージを使い、各発音中ノートへ一時的に個別MIDIチャンネルを割り当てる運用規約である。これにより、通常はチャンネル全体へ作用するPitch BendやChannel Pressure、Control Changeを、ノートごとの表現として扱えるようにする[1][2]。

MPEの基本構造は、全体制御用のMaster Channelと、ノートごとのMember ChannelからなるZoneである。Lower Zoneでは通常チャンネル1がMaster、2以降がMemberになり、Upper Zoneではチャンネル16がMaster、15以下がMemberになる。発音数が利用可能なMember Channel数を超えると、複数ノートが同一チャンネルを共有し、個別制御は失われる場合がある[2]。

演奏表現としては、左右方向の動きをPitch Bend、上下方向の動きを多くの場合CC74/Slide、押し込みをChannel Pressure/Pressureとして扱うのが実装上よく見られる。Ableton LiveもMPEの主要パラメータをPitch Bend、Slide、Pressureとして説明している[4]。

ピッチベンドは14bit値だが、何半音ぶんの可動域として解釈するかは送信側と受信側で一致していなければならない。ROLIはデフォルト例として±48半音を示し、Logic ProやAbletonもコントローラと音源側のピッチベンドレンジ一致を明示的に注意している[5][6][7]。

音色設計では、「ピッチを自由に曲げる」だけでなく、Pressureで音量・明るさ・歪み量、Slide/CC74でフィルター、ウェーブテーブル位置、フォルマント、粒状合成の位置などをノートごとに変える設計が中心になる。ArturiaはPigmentsを含む複数ソフト音源でMPEを有効化でき、Zone、チャンネル数、bend/slide設定にアクセスできると説明している[8][9]。

## 背景

従来MIDIでは、1本のMIDIポートに16チャンネルがあり、Pitch Bendや多くのCCはチャンネル単位のメッセージとして送られる。そのため、1チャンネル上で和音を鳴らしているときにピッチベンドを送ると、個々の音ではなく、そのチャンネル上の全ノートがまとめて曲がる[2]。

これは鍵盤的な和音入力では自然な場合もあるが、弦楽器の一弦だけのベンド、ギターの一音だけのビブラート、管楽器的な音量変化を和音内の一音にだけ与える表現には向かない。MPEは、この制約を「各ノートを別チャンネルに分散する」ことで回避する。MIDI.orgは、MPEをMIDI 1.0メッセージを使って多次元コントローラ、シンセ、DAW間で制御データをやり取りするための推奨実践として説明している[1]。

MPE仕様は2018年にMMAで採択され、2022年のv1.1では技術設計の変更ではなく、明確化を目的とした編集上の改善が行われた[1][3]。MIDI 2.0文脈では、MIDI-CI Profile for MPEにより、対応機能を双方向に確認し、自動設定へ近づける方向も示されている[10]。

## 基本概念

### Zone、Master Channel、Member Channel

MPEでは、MIDIチャンネル群をZoneとして扱う。Master Channelはペダル、Program Change、全体のPitch Bendなど、Zone全体に作用する情報を運ぶ。Member Channelは、Note OnからNote Offまでの各ノートに一時的に割り当てられ、そのノートのPitch Bend、Pressure、CCなどを運ぶ[2]。

Lower ZoneではMaster Channelを1、Member Channelを2から上方向に使うのが典型である。Upper ZoneではMaster Channelを16、Member Channelを15から下方向に使う。左右スプリットや2系統の音源制御では、Lower/Upperの2 Zone構成が有用になる[2]。

### Pitch Bend

MIDI Pitch Bendは14bit値で、値域は0から16383、中央が8192である。MPEで重要なのは、値そのものではなく「この値域を何半音ぶんとして受信音源が解釈するか」である[6]。送信側が±48半音、受信側が±12半音として解釈していると、同じ演奏ジェスチャーでも音程変化量がずれ、録音済みMPEデータの再生も意図したピッチにならない[6]。

音色設計上は、広いレンジは大きなグライドや弦的ポルタメントに向く一方、1半音あたりの分解能は狭いレンジの方が細かくなる。ROLIも、レンジを大きくすると最大ベンド幅は広がるが、1半音あたりに割り当てられるPitch Bend値の幅は小さくなると説明している[6]。

### Pressure / Aftertouch

MPEでの押し込み表現は、多くの実装でChannel Pressureとして送られ、各ノートが別チャンネルに分かれているため、実質的にノートごとのPressureとして扱える。Ableton LiveはMPEでリアルタイムに変化できる値としてPressureを挙げ、ポリフォニック・アフタータッチとは異なり、MPEはPitch Bend、Slide、Pressureの複数種類のメッセージをノートごとに扱うと説明している[4]。

音色設計では、Pressureを単純な音量だけに割り当てると演奏が不安定になりやすい。実用上は、フィルターカットオフ、倍音量、ノイズ量、歪み、リバーブ/ディレイ送り、物理モデリングの励振量などへ浅く複合的に割り当てると、強く押したときに「音が前に出る」挙動を作りやすい。

### Slide / CC74

MPEの上下方向の動きは、実装上SlideまたはTimbreとして扱われ、CC74に割り当てられることが多い。ROLI DashboardもSlide dimension of touchの送信CCとしてCC74をデフォルトにしている[7]。Ableton LiveもMPEの編集対象としてSlideを挙げ、Live 11以降ではMPEデータをノート表現として記録・編集できる[4]。

Slideは、ピッチと違って音階的な正確さを要求されないため、音色変化の主役にしやすい。フィルター、ウェーブテーブル位置、粒状合成のスキャン位置、サンプルレイヤー、ボウイング位置、フォルマントなど、連続変化しても破綻しにくいパラメータに向く。

## 主要論点

### MPEは「ポリフォニック表現」であって無制限ポリフォニーではない

MPEは各ノートを別チャンネルに割り当てるため、MIDI 1.0の16チャンネルという制約から逃れられない。Master Channelを1つ使うZoneでは、ノートごとに完全な個別制御を維持できる同時発音数は最大15程度である。発音数がMember Channel数を超えると、ノートは鳴り続けても、複数ノートが同じ表現データを共有する可能性がある[2]。

このため、ピアノ的な大規模和音やサステインペダル多用の演奏では、MPEの個別表現が常に完全に保たれるとは限らない。MPEは「すべてのノートを無制限に独立制御する規格」ではなく、「MIDI 1.0の範囲で個別表現を実用化する規約」と見る方が正確である。

### DAW側は録音・編集・プラグイン受け渡しの3点を見る

Ableton Liveでは、Live 11以降でMPEが利用でき、Live 12では全LiveインストゥルメントがMPE対応とされる。MPEデータは録音後にNote Expressionとして編集でき、MPE ControlやExpression Controlでレンジやカーブ調整、非MPE音源へのマッピングも可能である[4]。

Logic Proでは、MIDI Mono Mode対応のソフト音源をMPEコントローラ向けに設定できる。Appleは、Alchemy、EFM1、ES2、Quick Sampler、Retro Synth、Sampler、Sculpture、Vintage Clavなどを対応例として挙げ、各チャンネルがモノフォニックになり、最大15音程度に制限されることを説明している[5]。

Steinberg Nuendo/Cubase系の公式ヘルプも、MPE入力機器では各ノートが独自のMIDIチャンネルに割り当てられ、個々のノートに表現メッセージを適用できると説明している[11]。DAW選定では「MPE入力を受ける」だけでなく、録音後にノート単位で編集できるか、プラグインへマルチチャンネル情報を正しく渡せるかを見る必要がある。

### 対応シンセの音色設計はモジュレーション・マトリクスが要になる

MPE対応シンセでは、MPEを有効化するだけでは表現豊かな音にはならない。各ジェスチャーをどの音響パラメータに、どの深さ・カーブで割り当てるかが音色設計の中心になる。ArturiaはMPE対応ソフト音源でMPEを有効にするとZone、チャンネル数、bend/slideなどの設定にアクセスできるとしており、Pigmentsのマニュアルも、別々のMIDIチャンネルでノートごとの表現データを運ぶことでMPEを解析できると説明している[8][9]。

設計の出発点としては、Pitch Bendは音程、Pressureは音量感・明るさ・励振量、Slideは音色位置に割り当てると理解しやすい。ただし、すべてを大きく動かすと演奏が過剰に揺れる。Pressureは微量のフィルター開閉とアンプ、Slideはウェーブテーブル/フォルマント/サンプル位置、Pitch Bendは広めでも音階的着地点を作る、というように役割を分けると扱いやすい。

## 信頼できるソースの読み方

この分野では、最上位の根拠はMIDI Association/MMA/AMEIの仕様・推奨実践である。MPEの定義、Zone、Master/Member Channel、RPNによるチャンネル範囲設定、Pitch BendやAftertouch/CCの扱いは、MIDI.orgの公式仕様ページと採択告知を基準に読む[1][2]。

DAWやシンセの具体的な挙動は、仕様だけでは判断できない。Ableton Live、Logic Pro、Steinberg、Arturia、ROLIなどの公式サポート/マニュアルを確認し、どのバージョンで、どの音源が、どの設定項目を持つかを確認する必要がある[4][5][8][11]。

メーカー横断のMPE対応リストやブログ記事は実用上便利だが、対応状況は更新で変わる。導入判断では、最終的に使用するDAW/プラグイン/ハードウェアの公式マニュアルまたはリリースノートに戻るのが安全である。

## 日本語ソースで確認した点

Appleの日本語版Logic Proヘルプでは、MPEを「MIDI規格の拡張」とし、音色、ピッチ、プレッシャー、ボリュームなど個々のノートの複数パラメータを同時に変化できると説明している。また、従来MIDIではピッチベンドやモジュレーションが全ノートへ適用されるが、MPEでは各ノートとメッセージが別々のMIDIチャンネルで送信される点を確認できる[5]。

Arturiaの日本語FAQでは、MPEでは各ノートに独自のMIDIチャンネルが割り当てられ、ピッチベンドなどのチャンネル全体メッセージを各ノートへ個別適用できること、Pigmentsを含む複数ソフト音源がMPEモードに対応することを確認できる[8]。

国内代理店・販売系のMedia Integration記事では、従来MIDIでは複数ノートへ同じピッチベンドが適用されるのに対し、MPEでは指ごとにピッチベンド情報を独立して扱える、という制作現場向けの説明を確認した[12]。ただし、規格の根拠としてはMIDI.org、実装確認としては各メーカー公式資料を優先する。

## 限界と未解決問題

MPEはMIDI 1.0との互換性を保ちながら表現力を拡張する方法なので、チャンネル数の上限、Zone設計、ピッチベンドレンジ一致、プラグイン側のマルチチャンネル受信など、設定依存の問題が残る。特に「対応」と書かれていても、Pressureだけ、Pitch Bendだけ、Slideまで含む、録音編集まで可能、など対応範囲は製品ごとに異なる。

また、MPEとポリフォニック・アフタータッチは混同されやすい。ポリフォニック・アフタータッチはキーごとの圧力メッセージであり、MPEは複数種類のチャンネルメッセージをノート別チャンネルへ分配する設計である[4]。MIDI 2.0のPer-Note ControllersやMIDI-CI Profileが普及すると、この領域の自動設定や表現解像度は変わる可能性がある[10]。

## 次に学ぶべき概念

- MIDI 1.0のChannel Voice Message
- Pitch Bendの14bit表現とRPN 0
- Channel PressureとPolyphonic Key Pressureの違い
- CC74 Brightness/Timbreの歴史的扱い
- MIDI-CI Profile
- MIDI 2.0 Per-Note Controllers
- CLAP Note Expression
- MPE対応シンセのモジュレーション・マトリクス
- 物理モデリング音源と演奏ジェスチャー
- マイクロチューニングとピッチベンドレンジ

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` に「MIDI・電子楽器インターフェース」または「演奏表現と制御信号」セクションを作る候補。
- 本ノートを「MPE」「MIDI」「ポリフォニック・アフタータッチ」「MIDI 2.0」「シンセサイザー音色設計」周辺の入口ノートとして追加する候補。
- ただし、このジョブは並列実行される可能性があるため、MOCファイル自体は編集していない。

## 参考文献

[1] The MIDI Association. "MPE: MIDI Polyphonic Expression." MIDI.org. https://midi.org/mpe-midi-polyphonic-expression

[2] The MIDI Association. "MIDI Polyphonic Expression (MPE) Specification Adopted!" MIDI.org. 2018. https://midi.org/midi-polyphonic-expression-mpe-specification-adopted

[3] The MIDI Association. "The MIDI Association Announces the v1.1 Update to the MIDI Polyphonic Expression (MPE) Specification." MIDI.org. 2022. https://midi.org/the-midi-association-announces-the-v1-1-update-to-the-midi-polyphonic-expression-mpe-specification

[4] Ableton. "MPE in Live FAQ." Ableton Help. https://help.ableton.com/hc/en-us/articles/360019144999-MPE-in-Live-FAQ

[5] Apple. "Mac用Logic ProでMPEをソフトウェア音源と使用する." Appleサポート. https://support.apple.com/ja-jp/guide/logicpro/lgcp8f599497/mac

[6] ROLI Support. "Setting the ideal pitch bend range." https://support.roli.com/support/solutions/articles/36000028378-setting-the-ideal-pitch-bend-range

[7] ROLI Support. "Using ROLI Dashboard." https://support.roli.com/support/solutions/articles/36000024589-using-roli-dashboard

[8] Arturia Support. "MPEの互換性." Arturia FAQ. https://support.arturia.com/hc/ja/articles/4793918378908-MPE%E3%81%AE%E4%BA%92%E6%8F%9B%E6%80%A7

[9] Arturia. "User Manual Pigments." https://downloads.arturia.net/products/pigments/manual/pigments_Manual_2_1_EN.pdf

[10] The MIDI Association. "The new MPE Profile Specification." MIDI.org. 2024. https://midi.org/event-calendar/the-new-mpe-profile-specification-1-25-2024-100pm

[11] Steinberg. "MIDI Input Devices that Support MPE - Nuendo 15.0." Steinberg Help. https://www.steinberg.help/r/nuendo/15.0/en/cubase_nuendo/topics/note_expression/note_expression_mpe_c.html

[12] Media Integration, Inc. "WHAT'S MPE？MIDI POLYPHONIC EXPRESSIONについて." 2019. https://www.minet.jp/contents/article/mpe-midi-polyphonic-expression/

## 更新ログ

- 2026-04-29: 初版作成。MIDI公式資料、主要DAW/シンセ公式資料、日本語公式/国内解説を確認し、内部リンク候補とMOC更新候補を本文内に整理。
