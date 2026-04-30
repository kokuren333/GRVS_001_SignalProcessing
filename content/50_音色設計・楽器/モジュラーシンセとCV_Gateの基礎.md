---
title: "モジュラーシンセとCV/Gateの基礎"
description: "CV、Gate、1V/oct、オーディオレート変調、Eurorack、ソフトモジュラーの対応を、Doepfer A-100資料と日本語モジュラー資料を軸に整理する。"
aliases:
  - "CV/Gateの基礎"
  - "モジュラーシンセの制御電圧"
tags:
  - vault/音楽理論や信号処理
  - 種類/リサーチノート
  - シンセサイザー
  - モジュラーシンセ
research_question: "CV、Gate、1V/oct、オーディオレート変調、Eurorack、ソフトモジュラーはどのように対応しているのか。"
source_policy: "Doepfer A-100公式資料、VCV Rack公式マニュアル、Softube Modular公式マニュアルを一次資料として優先し、日本語ではDoepfer国内代理店・専門店・楽器店FAQを確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# モジュラーシンセとCV/Gateの基礎

## このノートの問い

モジュラーシンセのパッチでは、音声、ピッチ制御、エンベロープ、LFO、ゲート、クロックがすべて「電圧」としてケーブルを流れる。このノートでは、CV、Gate、Trigger、1V/oct、オーディオレート変調、Eurorack、VCV RackやSoftube Modularのようなソフトモジュラーの対応を整理する。特に、Doepfer A-100資料で示される実機側の電圧レンジと、ソフトモジュラーが採用する仮想電圧の読み替えを中心に扱う。

## 先に要点

- CVはControl Voltage、つまりパラメータを動かすための制御電圧である。ピッチ、フィルタカットオフ、VCAの音量、PWM、FM量など、多くの入力は電圧で連続的に制御できる[2][8]。
- Gateは鍵盤やシーケンサーのオン/オフ状態を表す矩形状の信号で、Doepfer A-100では約+3V以上をhigh、1V未満をlowとして扱う説明がある[2]。VCV RackではGateは有効時10Vを推奨・使用する[5][6]。
- 1V/octは「ピッチ用CVが1V上がると1オクターブ上がる」という指数的な音高規格で、半音は $1/12$ Vに相当する[2][5][6]。
- EurorackはDoepfer A-100の機械・電気仕様を事実上の基準として広がったフォーマットで、3U高、HP単位の幅、+12V/-12V電源、3.5mmモノラルパッチケーブルなどを前提にする[3][8]。
- モジュラーでは、音声信号とCVの区別は用途上の区別であり、電圧としては同じパッチ網を流れる。LFOを音声として使ったり、VCOをフィルタFMやVCAのAMに使ったりできる[2][7]。
- ソフトモジュラーは実機Eurorackの考え方を仮想電圧で再現する。VCV Rackは信号をV単位で扱い、典型的なオーディオを±5V、Gateを10V、1V/octを $f=f_0 2^V$ として説明している[5]。

## 背景

電圧制御型シンセサイザーの考え方は、VCO、VCA、VCFなどの機能ブロックを電圧で制御し、パッチケーブルで組み替える設計から発展した。Robert A. Moogの1965年JAES論文は、電圧制御発振器、増幅器、フィルタを電子音楽作曲に使うモジュールとして扱い、VCOには指数的な制御電圧/周波数関係があると説明している[1]。

Doepfer A-100は1990年代以降のEurorack普及に大きく関わった実機システムである。Doepfer公式資料では、A-100の信号をAudio Signals、Control voltages、Trigger voltagesに分けつつ、実際のモジュラーではそれらの区別がしばしば曖昧になり、「何でも何かを変調できる」柔軟性があると説明している[2]。

## 基本概念

### CV

CVは、音そのものではなく「何かを変える量」を表す電圧である。典型的にはLFO、ADSR、ランダム電圧、シーケンサー、MIDI-to-CVなどがCVを出し、VCOのピッチ、VCFのカットオフ、VCAのゲインなどがCVを受け取る[2][8]。

ただし、モジュラーでは「このケーブルはCV専用」という絶対的な壁はない。Doepferは、LFO出力を音声、フィルタ制御、トリガー源のいずれにも使える例を挙げている[2]。Softube Modularも、Eurorackではオーディオ信号とコントローラ信号の間に実質的な差がなく、オシレーター出力でフィルタカットオフを変調するFilter FMのような使い方ができると説明している[7]。

### GateとTrigger

Gateは「押している間high、離すとlow」のような持続するオン/オフ信号である。ADSRはGateがhighになった時にAttackへ進み、GateがlowになるとReleaseへ進む、という対応で理解しやすい。これは[[包絡線とADSRの実装]]と直接つながる。

TriggerはGateより短いパルスで、イベントを一度だけ発火させる用途に向く。Doepfer A-100ではGate/Trigger/Clockは典型的に0/+5Vの矩形信号で、Trigger用途では立ち上がりエッジがイベントを起こすと説明される[2]。VCV RackではTrigger源は10V・1ms程度、Gateは有効時10Vが推奨される[5]。

### 1V/oct

1V/octは、ピッチ制御CVの代表的な規格である。電圧が1V上がると周波数が2倍、つまり1オクターブ上がる。基準電圧 $V_0$ における周波数を $f_0$ とすれば、おおまかには次の形で表せる。

$$
f = f_0 \cdot 2^{(V - V_0)}
$$

VCV Rackのプラグイン開発資料も、1V/octの周波数関係を $f=f_0\cdot2^V$ と書き、C4を基準周波数に使う例を示している[5]。半音は1オクターブの12分割なので、電圧では $1/12$ Vである[6]。この点は[[音高・周波数・平均律の対応関係]]の指数的な音高表現と同じ構造である。

重要なのは、1V/octが「絶対ピッチ」ではなく、多くの場合はVCO側のチューニング、オクターブスイッチ、他のCV入力との合計で決まる相対的な制御量だという点である。Doepferは、+1.0Vが特定の絶対音高を意味するわけではなく、VCOのTune、オクターブ、複数CV入力の和が最終ピッチを決めると明記している[2]。

### Eurorack

Eurorackはモジュラーシンセのフォーマットであり、音作りの手法そのものではない。DoepferのA-100 Construction Detailsでは、A-100は19インチラック系の規格を基礎にし、モジュール前面パネルは3U、最終高さ128.5mm、幅はHP単位で1HP=5.08mmと説明されている[3]。電源は+12Vと-12Vを基本にし、一部で+5Vも使う[2]。

A-100の16ピンバスには電源だけでなく内部CV/Gateラインもあるが、すべてのモジュールがこれを使うわけではない。Doepferは、バス上のCV/Gate送信側は各バス区間につき1つだけにする必要があり、複数送信すると出力同士の短絡でモジュールを損傷しうると注意している[4]。したがって、実機Eurorackでは「パッチの自由」と「電気的な安全」は分けて考える必要がある。

### ソフトモジュラーとの対応

VCV RackやSoftube Modularでは、パッチケーブルを流れる値は実際の電圧ではなく、電圧として解釈される数値である。VCV Rackは「Rack内のケーブル値はV単位」とし、オーディオは典型的に10Vpp、つまり±5V、CVは0-10Vまたは±5Vを推奨している[5]。MIDI-CVモジュールでは、V/OCTが1V/octピッチ信号を出し、GATEはキー保持中10Vを出す[6]。

Softube Modularは、物理EurorackのCVをエミュレートし、MIDI TO CVモジュールのNote出力を1V/oct、Gate出力をMIDIノートオン時5V、ノートオフ時0Vとして説明している[7]。つまり、ソフトごとにGate電圧の数値は異なることがあるが、「low/highのイベント信号」「1V/octのピッチ信号」「CVでパラメータを動かす」という概念対応は共通している。

## 主要論点

### 1. CVは「音程専用」ではない

日本語の入門資料では、CVを音程変化の信号として説明することが多い。たとえば島村楽器DigilandのFAQは、CVを音程の変化量を伝える電気信号として説明し、Hz/VとOct/Vの互換性の違いにも触れている[10]。これは入門として有用だが、CV全体をピッチ専用と誤解しない方がよい。

実際のモジュラーでは、CVはフィルタ、VCA、波形、エフェクト、シーケンサー、クロック分周、スイッチングなど、広い対象に使われる。IntellijelのEurorack 101も、Pitch、Gates、Envelopes、LFOsを代表的なCVの種類として整理している[8]。

### 2. Gate、Trigger、Clockは似ているが時間幅が違う

Gate、Trigger、Clockはいずれもlow/highを持つ矩形的な信号として扱える。違いは主に時間的な役割である。Gateは鍵盤を押している間の持続、Triggerは短い発火、Clockは周期的な発火である[5][8]。この区別は、ADSRを鳴らす、シーケンサーを進める、ドラムを打つ、サンプル&ホールドを更新する、といったパッチの安定性に効く。

Doepfer A-100資料は、Trigger/Gate/Clockには矩形波を使うべきで、三角波、サイン波、鋸歯状波のようにゆっくり立ち上がる信号は適さないと注意している[2]。これは、入力側がどの電圧を超えた瞬間を「立ち上がり」と見るかが曖昧になり、意図しない発火につながるためである。

### 3. 1V/octは指数制御であり、Hz/Vとは互換ではない

1V/octでは、電圧の等差変化が周波数の等比変化になる。これは平均律の半音階と相性がよく、1半音が $1/12$ Vになる。一方、Hz/Vは電圧と周波数が比例する方式で、同じ電圧差が同じHz差を意味する。日本語資料でも、Clockface ModularやDigilandは1V/octとHz/Vの違い、互換性のなさを入門者向けに説明している[9][10]。

したがって、MIDI-to-CV、シーケンサー、VCO、チューナーを組み合わせる時は、「ピッチ入力が1V/octか」「別のFM入力やリニアFM入力ではないか」を確認する必要がある。Doepferも、VCOには1V/oct入力のほかに、1V/octに従わないCV入力やリニアFM入力がありうると説明している[2]。

### 4. オーディオレート変調は「CVを速くしたもの」として理解できる

LFOは低周波のCVだが、同じような周期信号を可聴域まで上げるとオーディオ信号になる。Doepferは、A-100のAudio/CV/Triggerの区別は原理上の区別であり、LFOを音声にもCVにもTriggerにも使えると説明している[2]。Intellijelも、オシレーターは可聴域なら音声、低周波ならLFOとして機能しうると説明している[8]。

このため、VCOを別のVCOのピッチに入れるとFM、VCAのCVに入れるとAM、フィルタカットオフに入れるとFilter FMになる。これは[[FM合成の基礎]]、[[位相変調とFMの違い]]、[[LFOと周期的モジュレーション]]をつなぐ重要な発想である。ただし、音声帯域で矩形波や鋸歯状波を急峻に使うと、ソフト環境ではエイリアシングやサンプル精度、実機では帯域・ヘッドルーム・入力保護の問題が出る。VCV Rackの電圧標準資料も、デジタル環境ではトリガー検出や1サンプル遅延など、アナログと異なる制約があると説明している[5]。

### 5. 実機とソフトは概念対応するが、電圧値は完全一致しない

Doepfer A-100では、オーディオは典型的に10Vpp、LFOは典型的に5Vpp、ADSRは0Vから+8V、Gate/Trigger/Clockは典型的に0/+5Vとされる[2]。VCV Rackでは、オーディオとCVジェネレータは典型的に10Vpp、Gateは10V、Triggerは10V・1msが推奨される[5]。Softube ModularではMIDI TO CVのGateが5Vとして説明される[7]。

つまり「Gateは何Vか」という問いは、環境とモジュール仕様に依存する。実用上は、low/high閾値、入力保護、期待レンジ、アッテネータ/オフセットの有無を読む方が重要である。

| 項目 | Doepfer A-100の説明 | VCV Rackの説明 | Softube Modularの説明 |
|---|---|---|---|
| ピッチCV | 1V上昇で1オクターブ上昇。ただし絶対音高ではない[2] | 1V/oct、$f=f_0 2^V$ [5] | MIDI TO CVのNoteは1V/oct[7] |
| Gate | 約+3V以上high、1V未満low。典型0/+5V[2] | MIDI-CV Gateはキー保持中10V[6] | MIDI TO CV Gateは5V/0V[7] |
| Audio | 典型10Vpp、-5Vから+5V[2] | 典型10Vpp、±5V[5] | 仮想Eurorack内でパッチ可能[7] |
| CV/LFO | LFO典型5Vpp、ADSR 0-+8V[2] | 0-10Vまたは±5Vが典型[5] | CVで各パラメータを制御[7] |
| 信号の混用 | 区別は曖昧になりうる[2] | ケーブルは信号種別を問わず接続可能[6] | オーディオとCVを相互作用させられる[7] |

## 信頼できるソースの読み方

この分野では、査読論文だけでなく、メーカー公式マニュアル、フォーマットを定義したメーカー資料、ソフトウェア公式マニュアル、国内代理店・専門店の用語解説が重要な一次・準一次資料になる。電気的な安全や電圧レンジはDoepfer A-100公式資料と各モジュールの個別マニュアルを最優先に読むべきである[2][3][4]。

VCV RackやSoftube Modularの情報は、実機Eurorackそのものの規格ではなく、それぞれのソフト内での仮想電圧仕様として読む。Gateが10Vか5Vかの違いは、どちらかが間違いというより、環境ごとの実装差である[5][6][7]。

日本語の入門記事は、用語の足場作りには有用だが、電圧閾値、耐圧、バス接続、電源容量の判断には単独で使わない。国内代理店の商品説明は、特定モジュールの入出力用途を確認する資料として強い。たとえば福産起業のDoepfer A-190-5ページは、MIDI/USBからCV/Gateへ変換し、各ボイスに1V/OctピッチCVとGateを出すことを日本語で確認できる[9]。

## 日本語ソースで確認した点

福産起業のDoepfer A-190-5日本語ページでは、MIDI/USBからCV/Gateへ変換する4ボイス・コンバーターで、各ボイスにVCOピッチ制御用の1V/Oct出力と、エンベロープ制御用のGate出力があることを確認した[9]。これは、MIDIノートをモジュラーの「ピッチCV + Gate」に分解する基本対応の日本語確認として使える。

Clockface Modularの用語集では、1V/Octを「電圧が1V上がるとピッチが1オクターブ上がる」単位として説明し、Eurorackのオシレーターではおおむね1V/Octが使われること、Hz/Vなど別方式があることを確認した[9]。島村楽器DigilandのFAQでも、CV/Gate、Hz/VとOct/Vの非互換性、Gateのオン/オフ的な役割を確認した[10]。

ただし、日本語ソースは入門的な説明が中心で、Doepfer A-100の具体的なGate閾値、バス上の送信制限、電源ピン配置、VCV Rackの仮想電圧標準のような細部は英語公式資料で補った。

## 限界と未解決問題

Eurorackには「すべてのメーカーが完全に同じ電圧レンジ・閾値に従う」という意味での厳密な統一規格は少ない。VCV Rack公式資料も、Eurorackには実際には例外が多いと注意している[5]。そのため、このノートの電圧値は一般的な目安であり、実機では必ず各モジュールのマニュアルを読む必要がある。

また、1V/octの追従精度、温度ドリフト、キャリブレーション、バッファードマルチ、長いケーブルでの電圧降下、オーディオインターフェース経由のDC結合CV出力などは、ここでは深く扱っていない。実機とソフトモジュラーを接続する場合は、電圧レンジ、DC結合の有無、保護回路、グラウンド、オーディオインターフェースの入出力仕様を別途確認する必要がある。

## 次に学ぶべき概念

- VCOの指数変換と温度補償
- バッファードマルチとパッシブマルチ
- アッテネータ、アッテヌバータ、オフセット
- Slew limiterとポルタメント
- Sample & Hold
- Quantizerとスケール量子化
- Clock divider / clock multiplier
- DC結合オーディオインターフェース
- キャリブレーションと1V/octトラッキング
- リニアFMと指数FM

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` の「シンセサイザー」または「信号処理」系の入口に、本ノート「モジュラーシンセとCV/Gateの基礎」を追加する候補。
- 既存ノート「LFOと周期的モジュレーション」「包絡線とADSRの実装」「音高・周波数・平均律の対応関係」から、本ノートへの相互リンクを追加する候補。
- 今後、Eurorack電源・バス、Quantizer、Clock同期のノートが増えたら「モジュラーシンセ基礎」系MOCを分ける候補。

## 参考文献

[1] Robert A. Moog. "Voltage Controlled Electronic Music Modules." Journal of the Audio Engineering Society, Vol. 13, Issue 3, pp. 200-206, 1965. Audio Engineering Society. https://secure.aes.org/forum/pubs/journal/?elib=1204

[2] Doepfer Musikelektronik. "Technical Details A-100." https://doepfer.de/a100_man/a100t_e.htm

[3] Doepfer Musikelektronik. "Construction Details A-100." https://doepfer.de/a100_man/a100m_e.htm

[4] Doepfer Musikelektronik. "FAQ A-100 / Which modules access CV and Gate of the A-100 bus?" https://doepfer.de/faq/a100_faq.htm

[5] VCV Rack Manual. "Voltage Standards." https://vcvrack.com/manual/VoltageStandards

[6] VCV Rack Manual. "Getting Started" and "Core Modules." https://vcvrack.com/manual/GettingStarted / https://vcvrack.com/manual/Core

[7] Softube. "Modular User Manual." https://www.softube.com/us/user-manuals/modular

[8] Intellijel. "Eurorack 101." https://intellijel.com/support/eurorack-101/

[9] 有限会社 福産起業. "A-190-5 Polyphonic USB/Midi-to-CV/Gate Interface." https://fukusan.com/products/doepfer/a100_modular/a190_5/ ; Clockface Modular. "モジュラーシンセ用語集." https://clockfacemodular.com/zh/blogs/waveguide/modular-words

[10] 島村楽器 Digiland. "FAQ CV / Gate（シーブイ/ゲート）とは？" https://info.shimamura.co.jp/digital/support/2020/02/136051

## 更新ログ

- 2026-04-29: 初版作成。Doepfer A-100、VCV Rack、Softube Modular、日本語モジュラー資料を確認し、CV/Gateと1V/octの基礎を整理。
