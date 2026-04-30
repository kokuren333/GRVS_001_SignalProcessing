---
title: "Ambisonicsの基礎"
description: "B-format、球面調和関数、次数、デコード、VR音響制作を、古典論文・AmbiX/RFC/プラットフォーム仕様・日本語資料から整理する。"
aliases:
  - "Ambisonicsの基礎"
  - "アンビソニックスの基礎"
  - "B-format"
  - "AmbiX"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - 音響
  - 信号処理
  - VR音響
research_question: "AmbisonicsのB-format、球面調和関数、次数、デコード、VR音響制作はどのように結びついているのか。"
source_policy: "古典論文、査読論文、オープンアクセス専門書、公式仕様・標準、プラットフォーム公式ドキュメント、日本語公式資料を優先する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# Ambisonicsの基礎

## このノートの問い

Ambisonicsは「音をスピーカー別のチャンネルとして持つ」のではなく、「聴取者を中心にした音場の方向成分として持つ」方式である。このノートでは、B-format、球面調和関数、次数、デコード、VR/360度動画制作の関係を、公式仕様・研究文献・日本語資料を照合しながら整理する。

## 先に要点

- Ambisonicsは、音場を聴取者中心の方向成分として符号化し、再生時にスピーカー配置やヘッドホン用バイノーラルへデコードする「シーンベース」の空間音響方式である。Gerzonのperiphony論文は、高さを含む全周囲再生の古典的出発点である[1]。
- B-formatは、特定スピーカーへの出力ではなく、音場の成分を運ぶ中間表現である。1次では伝統的に W, X, Y, Z と呼ばれ、Wは全方向成分、X/Y/Zは前後・左右・上下方向の双指向性成分として理解できる[1][2]。
- 現代のVR/360度動画では、従来のFuMaだけでなく、AmbiX、つまりACNチャンネル順とSN3D正規化の組み合わせが重要である。YouTubeとUnityはいずれもB-format WAVや空間音声要件でACN/SN3Dを明示している[5][7][8]。
- 球面調和関数は、球面上の方向パターンを展開する基底であり、Ambisonicsの各チャンネルは次数ごとの基底成分に対応する。3Dの次数 $L$ ではチャンネル数は $(L+1)^2$ になる[3][5]。
- 次数を上げると方向分解能は上がるが、チャンネル数、ビットレート、デコード計算量、制作・モニタリング環境の要求も増える。1次AmbisonicsはVR動画で広く使われるが、精密な定位や広いリスニングエリアには高次Ambisonicsの検討が必要になる[3][6]。
- デコードは「B-formatをそのまま聴く」工程ではなく、スピーカー配列、ヘッドホン、HRTF、ヘッドトラッキング、再生プラットフォームの仕様に合わせて出力信号へ変換する工程である[3][8][9]。
- Ambisonicsは360度動画・環境音・音響スカイボックスに向く。一方、自由に動き回るインタラクティブVRでは、近接音やユーザー位置に追従する音源をオブジェクトベース音響と組み合わせる設計が必要になる[8][10]。

## 背景

ステレオや5.1/7.1の一般的なチャンネルベース制作では、音声チャンネルは最終的な再生チャンネルと強く結びつく。たとえば「左」「右」「センター」「LFE」のように、ミックス段階で再生系の形がある程度決まっている。Ambisonicsはここが違う。B-formatの各チャンネルはスピーカー信号ではなく、聴取点を中心とする音場の成分である[2][3]。

この考え方は、360度動画やVRと相性がよい。視聴者が頭を回すと、映像の向きだけでなく音場も逆方向に回転して聴こえる必要がある。B-formatで音場を保持しておけば、再生時に頭部姿勢に合わせて音場を回転し、そのあとヘッドホンやスピーカーへデコードできる[7][8]。

ただし、Ambisonicsを「立体音響の万能フォーマット」と捉えると誤解しやすい。B-formatは聴取者中心の音場表現なので、視聴者が大きく移動する体験、近接音源の距離変化、音源ごとの物理的遮蔽や反射の制御は、オブジェクトベース音響、ゲームエンジンの空間化、ルームシミュレーションと組み合わせて設計する必要がある。

## 基本概念

### B-format

B-formatはAmbisonicsの中核となる音場表現である。1次Ambisonicsでは、伝統的な表記として W, X, Y, Z が使われる。Wは無指向または音圧に近い成分、Xは前後、Yは左右、Zは上下の方向差を表す成分として説明される[1][2]。

現代の交換・制作では、同じ1次でもチャンネル順と正規化が複数ある。従来のFuMaでは W, X, Y, Z の順序が多い。一方、AmbiXではACN順を使うため、1次の4チャンネルは W, Y, Z, X の順になる。YouTubeの日本語ヘルプも、空間音声にAmbiX、ACNチャンネル配列、SN3D正規化、4チャンネル W, Y, Z, X を要求している[7]。

### A-formatとB-format

Ambisonicマイクの生信号は、しばしばA-formatと呼ばれる。A-formatはマイクカプセル配置や機種固有の未変換信号であり、そのまま一般的なB-formatとして交換できるとは限らない。制作では、マイクメーカーやツールが提供する変換行列・補正を使ってA-formatをB-formatへ変換する。

### 球面調和関数

球面調和関数は、球面上の方向パターンを表す基底関数である。Ambisonicsでは、ある方向から来る音、または全天球の音場を、次数 $l$ と位数 $m$ を持つ球面調和関数の係数として表す。ACNでは、次数 $l$、位数 $m$ に対して

$$
ACN = l(l+1)+m
$$

という番号付けを使う[5][6]。3Dの最大次数を $L$ とすると、必要なチャンネル数は

$$
N=(L+1)^2
$$

である。0次は1チャンネル、1次は4チャンネル、2次は9チャンネル、3次は16チャンネルになる[3][5]。

### 次数

次数は、音場をどれだけ細かい方向パターンまで表すかを決める。1次は全方向成分と3軸方向成分だけを持つので扱いやすいが、方向分解能は粗い。高次Ambisonicsは、より細かい球面調和成分を追加するため、理論上は定位、音像幅、空間解像度を改善できる[3]。

一方で、次数を上げるほどチャンネル数が増える。たとえば3次は16チャンネル、7次は64チャンネルになる。制作現場では、DAWのトラック幅、プラグイン互換性、ファイル形式、エンコード形式、モニタリング環境、配信先仕様が制約になる。

### 正規化とチャンネル順

Ambisonicsで混乱しやすいのは、「B-format」と言ってもチャンネル順と正規化が一つではない点である。AmbiXはACN/SN3Dを標準的な組み合わせとして扱う。libambixの資料では、ambixファイルの標準レイアウトを3D、SN3D、ACNとして説明している[5]。RFC 8486も、Ogg OpusでAmbisonicsを扱う際にACN順とSN3D正規化を定義している[6]。

実務上は、素材・DAW・プラグイン・エンコーダ・配信先のすべてで「ACNかFuMaか」「SN3DかN3DかFuMa系か」を確認する必要がある。順序や正規化が違うまま処理すると、定位が回転したり、高さが反転したり、レベルが不自然になったりする。

### デコード

デコードは、B-formatを最終再生形式へ変換する工程である。スピーカー再生なら、スピーカーの数と位置に応じて各スピーカー信号を作る。ヘッドホン再生なら、HRTFやHRIRを使って左右耳信号を作る。VRでは、頭部姿勢に応じて音場を回転してからデコードするのが基本になる[3][8][9]。

Unityの日本語マニュアルは、Ambisonicsを特定スピーカーへ直接マップする形式ではなく、音場を一般的に表し、リスナーの向きに基づいて回転でき、スピーカー設定に一致する形式へデコードできるものとして説明している[8]。またUnityは、Ambisonic Decoder Pluginを選択する設計で、標準ではビルトインデコーダーを同梱しないと説明している[8][9]。

## 主要論点

### 1. Ambisonicsは「音源の座標リスト」ではなく「聴取点中心の音場」である

Ambisonicsは、個々の音源オブジェクトの座標やメタデータを保持する方式ではなく、聴取点を中心にした音場を球面調和成分として保持する方式である[3]。そのため、360度動画のように視聴位置が固定され、視線方向だけが変わるメディアと相性がよい。

逆に、ユーザーが空間内を歩き回るVRでは、全体環境音をAmbisonicsで持ち、近距離の足音、UI音、キャラクター音声、衝突音などはオブジェクトベースまたはゲームエンジンのリアルタイム空間化で扱う方が設計しやすい。Sonyの360 Reality Audioは、全天球に音を配置する点では近い制作語彙を持つが、公式説明ではオブジェクトとして配置し、MPEG-H 3D Audioベースの配信用フォーマットを使うと説明されているため、Ambisonicsそのものと同一視しない方がよい[10]。

### 2. B-formatの互換性は「チャンネル数」だけでは判断できない

4チャンネルのAmbisonics素材でも、FuMa WXYZなのか、AmbiX ACN/SN3Dの WYZX なのかで意味が変わる。YouTubeはAmbiX、ACNチャンネル配列、SN3D正規化を要件としており、4チャンネルの場合は W, Y, Z, X の順序を示している[7]。Unityも、読み込むB-format WAVについてACNコンポーネントオーダリングとSN3D正規化を要求している[8]。

したがって、VR音響制作では「B-formatで書き出した」だけでは不十分である。納品先がYouTube、ゲームエンジン、独自プレイヤー、研究用ツールのどれかによって、チャンネル順、正規化、コンテナ、コーデック、メタデータ要件を確認する必要がある。

### 3. 高次Ambisonicsは解像度を増やすが、配信・制作コストも増やす

高次Ambisonicsは球面調和関数の高次成分を追加するため、方向分解能を改善できる[3]。しかし、チャンネル数は $(L+1)^2$ で増える。1次は4ch、3次は16ch、5次は36chである。高次素材を扱うには、DAW、プラグイン、ファイル形式、リアルタイム処理、コーデックが対応していなければならない。

RFC 8486は、Ogg OpusにAmbisonics用のチャンネルマッピングファミリーを追加し、ACN順とSN3D正規化を定義している[6]。これは配信・実装側の互換性を高めるが、すべてのプラットフォームが任意次数のAmbisonicsを同じように受け付けるという意味ではない。YouTubeのヘルプは、少なくとも一般クリエイター向けの要件として1次Ambisonicsを中心に説明している[7]。

### 4. デコード品質は再生体験を大きく左右する

B-formatは最終音ではない。聴取体験は、デコーダーの設計、スピーカー配置、HRTF、ヘッドトラッキング、補正、リスナー位置のずれに左右される[3][9]。同じB-format素材でも、デコーダーが違えば定位、音像幅、音色、頭外定位の印象が変わりうる。

制作時は、書き出し形式だけでなく、ターゲット再生環境で試聴する必要がある。YouTube向けならYouTubeの仕様とメタデータ、Unity向けなら実際のAmbisonic Decoder Plugin、ヘッドセット向けなら対象SDKのデコーダーで確認する。

### 5. VR音響制作では「ヘッドロック」と「ワールドロック」を分ける

Ambisonicsの環境音は、視聴者が頭を回すと世界に固定されたまま聴こえるべき音、つまりワールドロック音に向く。一方、ナレーション、BGM、UI音の一部は頭部回転に追従してよい場合がある。YouTubeは、1次AmbisonicsにHead-Locked Stereoを組み合わせる形式も説明しており、視聴者が頭を動かしても変化しない音声を別扱いできる[7]。

この区別は制作上重要である。すべてをAmbisonicsに入れると、ナレーションや音楽が視線移動で不自然に回り込むことがある。逆に、環境音をヘッドロックにすると、映像の方向と音場の方向が一致しなくなる。

## 信頼できるソースの読み方

Ambisonicsでは、ソースの種類ごとに読むべき用途が違う。

- 古典理論: Gerzonの論文は、全周囲・高さ方向を含む音響再生の歴史的根拠として読む[1]。
- 制作・音楽応用: Malham and Myattは、3Dサウンド空間化にAmbisonicsを使う制作・作曲寄りの古典的文献として読む[2]。
- 現代理論と実装: Zotter and Frankのオープンアクセス書籍は、1次から高次、デコード、制作フローまでをまとめた現代的な基準資料として読む[3]。
- 標準・仕様: AES69はHRTF/SRIRなど空間音響データ交換の標準として、Ambisonics周辺のファイル交換標準化の文脈を確認する資料である[4]。AmbiX/libambixとRFC 8486は、ACN/SN3DやOpusコンテナでのAmbisonics解釈を確認する資料である[5][6]。
- プラットフォーム要件: YouTubeやUnityのドキュメントは、理論の一次資料ではなく、実際に納品・実装する際の仕様として読む[7][8][9]。
- 日本語資料: 日本語公式ドキュメントは、用語の対応、制作現場での説明、国内クリエイター向け導線を確認する用途に向く。ただし、理論の厳密さは原論文・仕様・専門書で補う。

## 日本語ソースで確認した点

YouTubeヘルプ日本語版では、360度動画やVR動画で空間音声を使う場合、Ambisonics（AmbiX）形式、ACNチャンネル配列、SN3D正規化が明記されている。また、1次Ambisonicsでは W, Y, Z, X の4チャンネル、サンプルレート48 kHzなどの要件が説明されている[7]。

Unity日本語マニュアルでは、Ambisonicsがリスナーを取り囲む音表現であり、360度ビデオやアプリケーションに有効であること、各チャンネルが特定スピーカーに直接対応するのではなく音場を表すこと、リスナーの向きに基づいて音場を回転できることが確認できる[8]。また、UnityでAmbisonic Decoder Pluginを選択する必要があり、ビルトインデコーダーは標準同梱されない点も確認できる[8][9]。

Sonyのクリエイター向け360 Reality Audio資料では、全天球に各トラックの音を配置して没入感ある立体音響を制作し、MPEG-H 3D Audio準拠のフォーマットで配信する説明がある[10]。これは「VR/立体音響制作ではAmbisonicsだけでなく、オブジェクトベースや標準化された配信フォーマットも併存する」ことを確認するための日本語資料として有用である。

## 限界と未解決問題

このノートは基礎整理であり、具体的なデコーダー行列、HRTF畳み込み、近接場補正、スピーカーアレイ最適化、個人化HRTF、ルームアコースティクスまでは深く扱っていない。

また、プラットフォーム仕様は変わりうる。YouTube、Unity、各VR SDK、配信コーデックの要件は、制作時点の公式ドキュメントを再確認する必要がある。特に対応次数、ヘッドロックステレオの扱い、コンテナ、ビットレート、メタデータツールは、納品先ごとに確認する。

## 次に学ぶべき概念

- 球面調和関数とルジャンドル陪関数
- ACN、SN3D、N3D、FuMaの変換
- Ambisonic panning / encoding
- Ambisonic decoding matrix
- binaural rendering と HRTF / HRIR
- head tracking と音場回転
- near-field compensation
- 高次Ambisonics（HOA）
- MPEG-H 3D Audioとオブジェクトベース音響
- VRゲームエンジンのリアルタイム空間化

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

`00_MOC/MOC｜音楽理論や信号処理.md` は直接編集しない。更新候補:

- 「音響・聴覚」または「信号処理」セクションに「Ambisonicsの基礎」を追加
- 「VR音響」「空間音響」「立体音響制作」系の小見出しを作る場合の起点ノートとして追加
- 今後の関連候補として「HRTFとバイノーラルレンダリング」「球面調和関数の基礎」「MPEG-H 3D Audioの基礎」を並べる

## 参考文献

[1] Michael A. Gerzon. "Periphony: With-Height Sound Reproduction." Journal of the Audio Engineering Society, 21(1), 2-10, 1973. AES E-Library: https://aes.org/publications/elibrary-page/?id=2012

[2] D. G. Malham and A. Myatt. "3-D Sound Spatialization using Ambisonic Techniques." Computer Music Journal, 19(4), 58-70, 1995. DOI: https://doi.org/10.2307/3680991

[3] Franz Zotter and Matthias Frank. Ambisonics: A Practical 3D Audio Theory for Recording, Studio Production, Sound Reinforcement, and Virtual Reality. Springer, 2019. DOI: https://doi.org/10.1007/978-3-030-17207-7

[4] Audio Engineering Society. "AES69-2022: AES standard for file exchange - Spatial acoustic data file format." Official standard page. https://www.aes.org/publications/standards/search.cfm?docID=99

[5] Institute of Electronic Music and Acoustics. "libambix: The ambix format." Official libambix documentation. https://iem-projects.github.io/ambix/apiref/format.html

[6] J.-M. Valin, T. Terriberry, R. Skoglund, and M. Graczyk. "Ambisonics in an Ogg Opus Container." RFC 8486, IETF, 2018. https://www.rfc-editor.org/rfc/rfc8486.html

[7] YouTube Help. 「360° 動画や VR 動画で空間音声を使用する」Google/YouTube公式ヘルプ. https://support.google.com/youtube/answer/6395969?hl=ja

[8] Unity Technologies. 「アンビソニックオーディオ」Unity マニュアル 2022.3. https://docs.unity3d.com/ja/2022.3/Manual/AmbisonicAudio.html

[9] Unity Technologies. "Develop an ambisonic audio decoder." Unity マニュアル 2023.2. https://docs.unity3d.com/ja/2023.2/Manual/AudioDevelopAmbisonicDecoder.html

[10] ソニー株式会社. 「クリエイター向け360 Reality Audio - Create Immersive Music Without Limits」公式サイト. https://www.sony.co.jp/Products/create360RA/

## 更新ログ

- 2026-04-29: 初版作成。Gerzon、Malham and Myatt、Zotter and Frank、AES69、AmbiX/libambix、RFC 8486、YouTube日本語ヘルプ、Unity日本語マニュアル、Sony 360 Reality Audio資料を確認し、B-format、球面調和関数、次数、デコード、VR音響制作の基礎を整理した。
