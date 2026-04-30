---
title: "Max/MSP・Pure Data・SuperColliderの違い"
description: "Max/MSP、Pure Data、SuperColliderを、ビジュアル/コード型環境、リアルタイム性、プラグイン化、学習用途から比較する。"
aliases:
  - "Max/MSP・Pure Data・SuperColliderの違い"
  - "Max MSPとPure DataとSuperCollider"
  - "Max Pure Data SuperCollider比較"
tags:
  - vault/音楽理論や信号処理
  - 種別/リサーチノート
  - 音楽プログラミング
  - リアルタイム音響
  - DSP
research_question: "Max/MSP、Pure Data、SuperColliderは、ビジュアル/コード型環境、リアルタイム性、プラグイン化、学習用途の観点でどう違うのか。"
source_policy: "公式ドキュメント、開発元・プロジェクト資料、一次論文、拡張API文書を主軸にし、日本語についてはCycling '74公式日本語サポート、Pure Data Japan、SuperCollider Japan、許諾翻訳資料を補助的に確認する。"
created: "2026-04-29"
updated: "2026-04-30"
status: publish
---

# Max/MSP・Pure Data・SuperColliderの違い

## このノートの問い

Max/MSP、Pure Data、SuperColliderは、どれもリアルタイム音響、アルゴリズム作曲、ライブ・エレクトロニクス、メディアアートで使われる環境だが、学び方も作り方もかなり違う。このノートでは、ビジュアル/コード型環境、リアルタイム性、プラグイン化、学習用途を軸に、どの環境をどの目的で選ぶとよいかを整理する。

## 先に要点

- Max/MSPは商用の統合ビジュアル環境で、パッチング、MSP信号処理、Jitter映像、Max for Live、Gen、RNBOまで含めると、制作・教育・プロトタイピング・製品化の接続が強い[1][2][3]。
- Pure Data（Pd）はMax系の流れをくむオープンソースのビジュアル環境で、軽量性、移植性、学習用途、組み込み・モバイル利用に強い。一方で、商用DAWプラグインとして出す導線はMax/RNBOほど一体化されていない[4][5][6]。
- SuperColliderは、ビジュアルパッチャーではなく、コード中心の音響合成・アルゴリズム作曲環境である。`sclang`が制御言語、`scsynth`がリアルタイム音響サーバーという分離構造を持つため、大規模な生成音楽、ライブコーディング、抽象化された作曲システムに向く[7][8]。
- 「プラグイン化」は意味を分ける必要がある。Max/RNBOはVST/AU等へのエクスポート導線が公式に用意される。Pdはexternalsやlibpdによる埋め込みに強い。SuperColliderはQuarksやUGenプラグインで拡張できるが、DAW用VST/AUを作る環境というより、音響サーバー/言語環境を拡張する発想に近い[3][5][6][9][10]。
- 学習用途では、音の流れを目で追いたいならMax/MSPまたはPd、無料・オープンソースで始めたいならPd、コード・抽象化・アルゴリズム作曲まで深く進みたいならSuperColliderが入り口になりやすい[2][4][7][11]。

## 背景

三者は歴史的に近い。MaxはIRCAMでMiller Pucketteにより始まった環境で、現在のMax/MSPはCycling '74が商用製品として開発している。Cycling '74自身も、MaxはMax/MSPとも呼ばれるインタラクティブなビジュアルプログラミングツールだと説明している[1]。Pure DataはMiller Pucketteによるオープンソースのビジュアルプログラミング環境で、Max系のパッチャー言語ファミリーの主要な分岐として位置づけられる[4]。

SuperColliderはJames McCartneyにより1996年に発表されたリアルタイム音響合成言語で、公式サイトは、音響合成とアルゴリズム作曲のためのプラットフォームだと説明している[7][8]。Max/Pdが「箱と線」で音や制御の流れを組む環境だとすれば、SuperColliderはコードで音響グラフ、イベント、パターン、抽象化を記述する環境である。

## 基本概念

### 比較表

| 観点 | Max/MSP | Pure Data | SuperCollider |
|---|---|---|---|
| 基本形 | 商用ビジュアルパッチャー | オープンソースのビジュアルパッチャー | コード中心の音響言語/サーバー |
| 主な操作感 | オブジェクトを線で接続 | オブジェクトを線で接続 | テキストでSynthDef、Pattern、関数を書く |
| リアルタイム性 | 対話的にパッチを変更しながら音を確認 | 軽量なリアルタイム・パッチング | `sclang`と`scsynth`のクライアント/サーバー構造 |
| 拡張 | externals、JavaScript、Node、Gen、RNBO、Max for Live | externals、abstractions、libpd、Deken等 | Quarks、クラス拡張、UGenサーバープラグイン |
| DAWプラグイン化 | RNBOでVST/AU等へ公式導線 | 標準単体では弱い。埋め込みや外部プロジェクト経由 | 標準単体ではDAWプラグイン開発環境ではない |
| 学習用途 | 有料だが教材・UI・統合性が強い | 無料でMax系概念を学びやすい | コード、数学、生成音楽に強い |

### ビジュアル型とコード型

Max/MSPとPure Dataは、音声信号、制御値、イベントをオブジェクトとパッチコードでつなぐ。Pd公式は、アルゴリズム機能がパッチングウィンドウ上のオブジェクトとして表現され、データフローがパッチコードで実現されると説明している[4]。これは初学者にとって、信号がどこからどこへ流れるかを視覚的に追いやすい。

SuperColliderは、視覚的な配線ではなくコードで音を定義する。公式サイトによれば、SuperColliderは`scsynth`、`sclang`、`scide`の三要素を持ち、`sclang`がクライアントとしてリアルタイム音響サーバーを制御する[7]。コード型なので最初の壁は高いが、関数、クラス、パターン、データ構造を使った抽象化がしやすい。

## 主要論点

### 1. Max/MSPは統合制作環境、Pdは軽量な自由環境、SuperColliderは音響言語として見る

Max/MSPは、単なる音声DSP環境ではなく、UI、MIDI、映像、外部連携、Ableton Live連携、商用サポートまで含む統合環境として読むべきである。Cycling '74はMax、MSP、Jitter、Max for Live、Gen、RNBOを同一エコシステムの発展として説明している[1]。公式ドキュメントもMax、MSP、Jitterチュートリアル、API、Object Reference、Learnへの導線をまとめている[2]。

Pdは、Max系の操作感を持ちながら、オープンソースであり、PC、Raspberry Pi、スマートフォン、libpd経由の組み込みなどに広がる[4][6]。商用製品の統合UXやサポートはMaxに劣るが、教育、研究、軽量な実験、自由ソフトウェア文化との相性がよい。

SuperColliderは、音声処理の箱を画面上で配線する環境というより、リアルタイム合成サーバーをコードで制御する環境である。サーバーとクライアントが分かれているため、複数クライアント制御、OSC連携、ライブコーディング、アルゴリズム作曲に向く[7]。

### 2. リアルタイム性の違いは「音が出る速さ」だけではない

三者ともリアルタイム音響を扱えるが、リアルタイム性の設計思想は異なる。Max/MSPとPdは、パッチを編集しながら音や制御を変えるライブな試作に向く。Pd公式は、音、映像、2D/3Dグラフィックス、センサー、MIDI、ネットワーク機器を扱える環境として説明している[4]。

SuperColliderは、音響処理をサーバー側で走らせ、言語側から合成定義やイベントを送る。公式サイトは`scsynth`をリアルタイム音響エンジン、`sclang`をサーバーを制御するインタプリタ言語として分けている[7]。この分離により、言語側の作曲ロジックとサーバー側のDSPを設計上分けて考えやすい。

実装上は、どの環境でも[[バッファサイズ・レイテンシ・リアルタイム処理]]や[[リアルタイムオーディオプログラミングの禁忌]]の問題を避けられない。重いGUI更新、メモリアロケーション、ファイルI/O、ネットワーク遅延、外部オブジェクトの品質は、音切れや遅延の原因になる。

### 3. プラグイン化はMax/RNBOが最も製品導線を持つ

Max単体のパッチは、基本的にはMax環境内で動かすものだが、RNBOを使うと話が変わる。Cycling '74のRNBOドキュメントは、RNBOをMax内で動くビジュアルなグラフベース言語と説明し、作成したRNBOサブパッチをRaspberry Pi、VST、Audio Unit、C++、JavaScript、Web Audioなどへエクスポートできるとしている[3]。したがって、Maxで試作し、RNBOで配布可能なターゲットへ持ち出す流れは、三者の中で最も明確な公式導線である。

Pdのプラグイン化は、DAWプラグインに直接書き出すというより、externalsやlibpdで拡張・埋め込みを行う発想が強い。Pd公式は、C/C++でコンパイルされたexternalsと、パッチをオブジェクトとして読み込むabstractionsを説明している[4]。externals-howtoは、PdがC/C++、Python、Luaなどで書かれた自作プリミティブで拡張できると説明する[5]。libpdはPdを埋め込み可能な音響合成ライブラリとして提供し、C++、C#、Java、Objective-C、Pythonなどの接続層を持つ[6]。

SuperColliderの拡張は、QuarksとUGenプラグインに分けて考える。QuarksはSuperColliderコードのパッケージを導入する仕組みであり、UGenプラグインはC++でサーバー側の単位生成器を追加する仕組みである[9][10]。これは強力だが、[[VSTプラグイン規格の歴史とVST3]]や[[AU Audio Unitの基本]]のようなDAWプラグイン規格へそのまま出力する導線とは別物である。

### 4. 学習用途では「何を理解したいか」で選ぶ

音声信号の流れ、MIDI、フィルタ、エフェクト、インタラクティブな制御を体感したいなら、Max/MSPまたはPdが入りやすい。Cycling '74の日本語サポートは、Max学習の入り口としてアプリ内ドキュメント、オンラインMaxドキュメント、Max/MSP/Jitterチュートリアル、Learn Max、書籍、オンラインクラス、認定トレーナーを挙げている[11]。費用を抑えて類似のパッチング思考を学びたい場合はPdが強い。

一方で、アルゴリズム作曲、確率的生成、パターン、抽象化、関数型・オブジェクト指向的な音響設計を学ぶならSuperColliderが向く。1996年のMcCartney論文は、SuperColliderをリアルタイム音響合成環境として紹介し、合成と作曲アルゴリズムを同じ高水準言語で書ける点を強調している[8]。初学者には記法が難しいが、コードで音楽構造を組む訓練になる。

### 5. 日本語コミュニティ資料の厚みは三者で違う

Maxは公式日本語サポート記事があり、Saito Music Lab.のMax/MSP/Jitter日本語化プロジェクトのような許諾翻訳資料もある[11]。ただし古いMax 4/5/6系の資料も多いため、最新版の仕様やUIは英語公式ドキュメントで確認する必要がある。

PdはPure Data Japanがあり、日本語でニュース、チュートリアル、ヘルプパッチ、フォーラム、リンクを提供している。同サイトは、日本のPureDataユーザー向けに情報発信とコミュニティ活性化を支援する目的で運営されている[11]。Pdは無料で始めやすいため、日本語の入門記事や教育資料も比較的見つけやすい。

SuperColliderはSuperCollider JapanのDiscourseがあり、質問、コミュニティ、リソースなどのカテゴリがある[11]。ただし、仕様・実装・最新機能については英語公式ドキュメント、GitHub、scsynth.org、書籍・論文に戻る場面が多い。

## 信頼できるソースの読み方

このテーマでは、論文だけでなく公式ドキュメントとプロジェクト資料が重要である。Max/MSPとRNBOは商用製品なので、Cycling '74公式ドキュメント、サポート記事、RNBOドキュメントを一次資料として読む[1][2][3]。Pdは公式サイト、Miller Puckette関連資料、pure-data GitHub周辺資料、libpdを一次資料に近いものとして読む[4][5][6]。SuperColliderは公式サイト、公式ヘルプ、James McCartneyのICMC論文、公式GitHub/ドキュメントを優先する[7][8][9][10]。

比較記事や個人ブログは、操作感や学習経験を知るには有益だが、プラグイン化、ライセンス、現行バージョンの機能、APIの詳細を判断する根拠にはしにくい。特に「MaxでVST化できる」「PdはMaxと互換」「SuperColliderはプラグインを作れる」といった主張は、どの意味のプラグインか、公式導線か、外部プロジェクトか、サーバー拡張かを分けて確認する必要がある。

## 日本語ソースで確認した点

日本語では、Cycling '74公式サポートの「Maxを学ぶ」で、アプリ内ドキュメント、オンラインドキュメント、チュートリアル、Learn Max、書籍、オンラインクラス、認定トレーナーが学習導線として示されていることを確認した[11]。また、Saito Music Lab.のMax/MSP/Jitter日本語化プロジェクトは、Cycling '74の許諾を得た日本語訳として有用だが、古いバージョンの資料を含むため現行仕様の確認には英語公式を併用する。

Pure Data Japanについては、日本のPureDataユーザー向けに情報発信とコミュニティ活性化を支援するサイトであり、チュートリアル、ヘルプパッチ、ニュース、フォーラム等を扱うことを確認した[11]。SuperCollider Japanについては、質問、コミュニティ、リソース等のカテゴリを持つ日本語フォーラムとして確認した[11]。

## 限界と未解決問題

このノートは「どれを選ぶか」の比較であり、各環境の詳細なDSP実装、レイテンシ測定、外部ライブラリ品質、ライセンス互換性、商用配布時の法務チェックまでは扱っていない。RNBOのエクスポート対象、Pd外部プロジェクト、SuperColliderのQuarksやUGenプラグインは更新されるため、実際の制作時には公式ドキュメントと対象バージョンを確認する必要がある。

また、プラグイン化については「DAW用VST/AUとして配布する」「アプリに音響エンジンを埋め込む」「環境内部に外部オブジェクトを追加する」「パッケージ管理でコードを共有する」が混同されやすい。この区別を曖昧にすると、学習コストや配布方法の見積もりを誤る。

## 次に学ぶべき概念

- データフロー・プログラミング
- サンプルレート、ブロックサイズ、ベクターサイズ
- [[バッファサイズ・レイテンシ・リアルタイム処理]]
- [[リアルタイムオーディオプログラミングの禁忌]]
- [[OSCと音楽制御プロトコル]]
- [[MIDI 1.0の基本構造]]
- [[VSTプラグイン規格の歴史とVST3]]
- [[AU Audio Unitの基本]]
- [[JUCEでプラグインを作ると何が抽象化されるか]]
- UGen、external、abstraction、Quark、packageの違い

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜音楽理論や信号処理.md` に「音楽プログラミング環境」または「リアルタイム音響制作環境」の小見出しを作り、本ノートを追加する候補。
- 既存の「プラグイン規格」系ノート群の近くに、Max/RNBO、Pd/libpd、SuperCollider/UGenの比較ノートとして配置する候補。
- 将来、Max/MSP、Pure Data、SuperColliderの個別入門ノートができた場合、本ノートを比較の入口ノートとしてMOCに置く候補。

## 参考文献

[1] Cycling '74. "About Cycling '74." https://cycling74.com/company

[2] Cycling '74. "Max Documentation." https://docs.cycling74.com/

[3] Cycling '74. "RNBO." Max Documentation. https://docs.cycling74.com/userguide/rnbo/ ; "Welcome to RNBO." https://rnbo.cycling74.com/learn/welcome-to-rnbo

[4] Pure Data. "Pure Data." IEM-hosted official site. https://pd.iem.at/

[5] pure-data. "HOWTO write an External for Pure Data." GitHub. https://github.com/pure-data/externals-howto

[6] libpd. "Pure Data as an embeddable audio synthesis library." GitHub. https://github.com/libpd/libpd

[7] SuperCollider. "SuperCollider." Official site. https://supercollider.github.io/

[8] James McCartney. "SuperCollider: a new real time synthesis language." Proceedings of the International Computer Music Conference, 1996. http://hdl.handle.net/2027/spo.bbp2372.1996.078

[9] SuperCollider. "Writing Unit Generators." SuperCollider 3.14 Help. https://doc.sccode.org/Guides/WritingUGens.html

[10] SuperCollider. "Using Quarks." SuperCollider 3.14 Help. https://docs.supercollider.online/Guides/UsingQuarks.html

[11] Cycling '74 Support. "Maxを学ぶ." https://support.cycling74.com/hc/ja/articles/360050780473-Max%E3%82%92%E5%AD%A6%E3%81%B6 ; Pure Data Japan. https://puredatajapan.info/ ; Pure Data Japan. "コンタクト." https://puredatajapan.info/?page_id=1027 ; SuperCollider Japan. https://supercollider.jp/ ; Saito Music Lab. "Max/MSP/Jitterドキュメント日本語版." https://www.s-musiclab.jp/max_docs/mmj_docs/index.html

## 更新ログ

- 2026-04-29: 初版作成。Max/MSP、Pure Data、SuperColliderを、ビジュアル/コード型環境、リアルタイム性、プラグイン化、学習用途、日本語コミュニティ資料の観点で比較した。
