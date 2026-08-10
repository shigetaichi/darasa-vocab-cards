# darasa-vocab-cards

日本語話者のためのアラビア語（MSA / フスハー）**語彙学習カード**のデータセット。

**[darasa.jp/vocab](https://darasa.jp/vocab) でそのまま学習に使えます。**
このリポジトリは、そのサイトが実行時に読み込んでいるデータそのものです。

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)

| | |
|---|---:|
| カード | **4,520 枚** |
| ├ 教材語彙 | 370 |
| └ 頻度補充（上位5,000レンマから） | 4,150 |
| 語根の索引 | 913 語根 |
| 語根が引けるカード | 2,746（60.8%） |
| 日本語訳が付いているカード | **370**（§ [訳語の整備状況](#訳語の整備状況)） |

---

## darasa.jp で使う

インストールも登録も要りません。ブラウザで開くだけです。

### → **[darasa.jp/vocab](https://darasa.jp/vocab)**

アラビア語の単語を見て日本語の意味を答える、間隔反復（spaced repetition）の学習機能です。

- **忘れかけたタイミングで出題されます。** スケジューラは
  [FSRS-6](https://github.com/open-spaced-repetition)（`ts-fsrs`）で、
  カードごとに難易度・記憶の安定度・想起確率を推定して次回の日付を決めます。
  復習の実績が貯まると、パラメータがあなた個人に合わせて再調整されます
- **語根が一緒に出ます。** `مَكْتَبَة`（図書館）のカードには `ك.ت.ب` と、
  その語根を共有する既習語が添えられます。綴りと音を覚える負担が軽くなります
- **母音記号は必要なときだけ付きます。** 無母音で他の語と区別できない語
  （`مَكْتَب` と `مُكْتِب` はどちらも `مكتب`）は、自動的に母音付きで出題されます
- **データはあなたのブラウザに残ります。** サーバーにもアカウントにも送られません。
  端末を移るときは JSON で書き出して読み込みます

進捗は「習得したレンマ数」と、アラビア語母語話者の語彙サイズとの対比で表示されます
（10,000語で13歳ごろが目安 — [Masrai & Milton 2019](https://www.tandfonline.com/doi/abs/10.1080/09571736.2016.1258720)）。

darasa.jp は文字の読み方から上級文法まで68課のカリキュラムを持つ学習サイトです。
語彙機能はその一部で、教材に出てくる語がそのままカードになります。

### 訳語の整備状況

**現在、日本語訳が付いているのは 4,520 枚中 370 枚です。**

残りのカードは `gloss_ja` が `null` で、**出題されません**。
機械翻訳による下訳（4,150件）は
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) に用意してありますが、
**人が確認したものだけをカードに載せる**方針を採っています。

間隔反復は、誤った訳語も同じ効率で定着させます。そして学習者はその語を初めて見るので、
誤りに気づけません。一度覚えた誤りを直すのは、新しく覚えるより難しい —
これが確認を挟んでいる理由です。

確認が進むにつれてカードは増えます。訳語の追加・修正は
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) へどうぞ。

---

## ライセンス — GPL v2

**このリポジトリの内容は GNU General Public License version 2 で配布されます。**
全文は [`LICENSE`](LICENSE)、著作権の系譜は [`NOTICE`](NOTICE) にあります。

`cards.json` は形態素データベース **calima-msa-r13** から機械的に導出したものです。
calima-msa-r13 は GPL v2 —「version 2 or later」ではなく **version 2 のみ** —
で配布されているため、その派生物である本リポジトリも GPL v2 で配布します。

```
calima-msa-r13 — GPL v2
    CAMeL Lab (New York University Abu Dhabi)
      ← Aramorph 1.2.1 / Linguistic Data Consortium
      ← Portions (c) 2002 QAMUS LLC (www.qamus.org)
      ← Portions (c) 2002 Trustees of the University of Pennsylvania
      ← Portions (c) 2006 Jon Dehdari
```

darasa.jp のサイト本体（MIT）とは**配布物として分けてあります**。
サイトはこのリポジトリを実行時に fetch していて、ビルド成果物には含めていません。

### 含まれていないもの

**CAMeL Arabic Frequency Lists（CC BY-SA 4.0）は派生元に含まれていません。**

頻度データは「どの語を、どの順で入れるか」を決めるためだけに生成器の内部で使われ、
`freq` / `freq_rank` / `rank` のいずれも成果物には書き出されていません。

CC BY-SA 4.0 の GPL 互換は **GPLv3 に対する一方向**であり GPLv2 は対象外です。
両方の派生物になると単一のライセンスで配布できなくなるため、これを避けています。

---

## 「対応するソース」の入手方法

GPL v2 が求める「対応するソース」は、**生成器と入力の両方**です。
どちらも公開されており、以下で `cards.json` を再現できます。

### 1. 入力を作る（calima。GPL v2）

```sh
git clone https://github.com/shigetaichi/darasa-morph.git
cd darasa-morph
make fetch-db      # calima-msa-r13 を取得
make fetch-freq    # CAMeL Arabic Frequency Lists を取得
make handoff       # lexicon.tsv / lemma-freq.tsv などの台帳を作る（約1分）
make serve         # 解析 API を :8080 に立てる
```

`darasa-morph` 本体は MIT。生成される台帳は配布していないので、各自が作ります。

### 2. 訳語を用意する（GPL v2）

```sh
git clone https://github.com/shigetaichi/darasa-gloss-ja.git ../darasa-gloss-ja
```

### 3. 生成器を回す（MIT）

```sh
git clone https://github.com/shigetaichi/darasa-vocab-builder.git ../darasa-vocab-builder
cd ../darasa-vocab-builder
npm ci
make build        # 生成 → 検証 → このリポジトリへコミット
```

`~/projects/` のような同じ親ディレクトリの下に `darasa-vocab-builder` /
`darasa-morph` / `darasa-gloss-ja` / `darasa-vocab-cards` が
並んでいることを前提にしています（生成器の `config.mjs` がそう解決します）。

生成器が読む入力は4つで、**すべてこの手順で揃うもの**です。

| 入力 | どこから |
|---|---|
| `vocab-source.tsv` | このリポジトリ（教材語彙。下記「ファイル」） |
| `overrides.tsv` | このリポジトリ（同音語の割り当て） |
| `lexicon.tsv` / `lemma-freq.tsv` | `darasa-morph` の `make handoff` |
| `ja/lemma.tsv` | `darasa-gloss-ja` |

教材（darasa.jp の語彙ページ本体）は公開していませんが、**そこから書き出した
`vocab-source.tsv` がこのリポジトリにあるので、再現には要りません。**

---

## ファイル

| ファイル | 中身 | 生成物か |
|---|---|---|
| `cards.json` | カード本体。1レンマ＝1枚 | 自動生成 |
| `roots.json` | 語根ごとの所属カード（補助表示用） | 自動生成 |
| `REPORT.md` | 生成レポート（枚数・衝突・語根充足率） | 自動生成 |
| `vocab-source.tsv` | 教材語彙の見出しと訳。**生成の入力**（下記） | 自動生成 |
| `overrides.tsv` | 同音語の割り当て。**人が書く生成の入力** | 手書き |

`vocab-source.tsv` は教材（darasa.jp の語彙ページ）から書き出した見出しの一覧です。
生成器はこのファイルを読みます。**教材そのものは公開していませんが、
これがあるので `cards.json` はこのリポジトリだけで再現できます。**

- 列は `surface` / `gloss_ja` / `vocab_path` / `theme` / `note`
- `#mdx` 行は教材ファイルの sha256 で、`cards.json` の `version` の材料です。
  **消すと `version` が変わります**（生成器が読み込みを失敗させます）
- **手で編集しないでください。** 生成物です
- **行を並べ替えない・重複行を潰さないでください。** カードの `card_id`
  （学習履歴の結合キー）が「課ごとの初出順」で決まるので、順序と重複が識別子になります

`REPORT.md` に生成時刻は書いていません。書くと入力が何も変わっていなくても
毎回差分が出て、意味のないコミットが積み上がります。生成日時は git の履歴が持っています。

---

## `cards.json`

```jsonc
{
  "version": "f41b572b3ad0c648516f13084ead18df",  // 入力のハッシュ
  "order": "vocab-first-then-frequency",
  "sources": { "calima": "calima-msa-r13", "generator": "1" },
  "cards": [
    {
      "card_id":      "lex:مَكْتَبَة_1",   // ← 学習履歴の永続的な結合キー
      "surface_diac": "مَكْتَبَة",          // 答え面
      "surface_bare": "مكتبة",           // 問題面
      "key":          "مكتبه",           // 衝突検出用。**表示に使わない**
      "gloss_ja":     "図書館",           // null がある（訳語の整備状況を参照）
      "note":         null,              // "複数形: آذَان" など
      "pos":          "noun",
      "root_id":      "ك.ت.ب",           // null がおよそ4割。正常である
      "source":       "vocab",           // "vocab"（教材）| "frequency"（頻度補充）
      "vocab_path":   "topics/07-colors",// 教材のどのページ由来か。null がある
      "theme":        "colors"           // 同上
    }
  ]
}
```

品詞の内訳は名詞 2,883 / 動詞 797 / 形容詞 750 / 固有名詞 18 / 前置詞 10 ほか。
`card_id` が `vocab:` で始まる 35 枚は、calima にレンマが無かった語（複合表現など）です。

### 知っておくべきこと

- **`card_id` は再生成しても変わりません。** 学習履歴の結合キーです。
  `version` が上がるのはカードの追加・訳語の更新を意味するのであって、
  識別子の変更ではありません
- **`key` を画面に出さないでください。** `مَكْتَبَة` の `key` は `مكتبه` で、
  存在しない綴りです。同綴衝突を検出するための内部キーです
- **`root_id` が `null` なのは正常です。** およそ4割にのぼります。
  機能語や外来語だけでなく、普通名詞にも動詞にもあります
- **`freq` / `freq_rank` はありません。** 意図的です（ライセンスの節を参照）。
  頻度の情報は**カードの並び順**が担っています
  （`order: "vocab-first-then-frequency"`）
- **`gloss_ja` が `null` のカードがあります。** 未確認の機械翻訳は載せていません

---

## `overrides.tsv`

同音語の割り当てを人が決める表です。**生成器の入力であり、生成物ではありません。**

```
教材の見出し \t 採用する lemma_id \t 理由
```

母音を付けても品詞を併記しても区別できないレンマが calima には 6,123 件（15.9%）あります。
たとえば `عَيْن` は `عَيْن_2`(eye) / `_3`(water spring) / `_4`(文字名) に割れます。
生成器は最後に頻度順で決めますが、頻度は曖昧な語形を最尤レンマに全寄せしているため
当てになりません。**ここに書いて固定します。**

⚠️ 書き換えると `version` は変わり、`card_id` の対応も変わるので
**学習履歴が別のカードに移ります。** 公開後に触るときは影響を確認してください。

---

## 自分のアプリで使う

自由に使えます。ただし2点だけ。

**GPL v2 が及びます。** このデータを組み込んで配布する場合、
配布物も GPL v2 で配布し、`NOTICE` の著作権表示と「対応するソース」の
入手手段を保つ必要があります。上流が GPL v2 **only** なので、
GPLv3 や CC BY-SA との混在はできません。

**`card_id` を安定した識別子として扱ってください。** アラビア文字の
レンマ識別子（同音語番号込み）そのものです。URL に載せるときは
パーセントエンコードが要ります。表示用の見出しは `surface_diac` です。

---

## 関連リポジトリ

| | 中身 | ライセンス |
|---|---|---|
| [darasa-vocab-builder](https://github.com/shigetaichi/darasa-vocab-builder) | **このデータの生成器**（＝「対応するソース」） | MIT |
| [darasa-morph](https://github.com/shigetaichi/darasa-morph) | アラビア語形態素解析器と台帳の生成器（Go・依存ゼロ） | MIT |
| [darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) | レンマ・語根・型の日本語訳 | GPL v2 |

darasa.jp のサイト本体（教材）は非公開です。カードの再現には要りません。

---

## For non-Japanese readers

**Arabic (MSA) vocabulary flashcards for Japanese speakers**, used by the spaced
repetition feature at [darasa.jp/vocab](https://darasa.jp/vocab).
4,520 cards keyed by lemma, with root and part-of-speech, plus a root index of 913 roots.

**License: GPL v2.** This dataset is derived from the **calima-msa-r13**
morphological database by CAMeL Lab (NYU Abu Dhabi), which is distributed under
GPL **version 2 only** (not "or later"). See [`NOTICE`](NOTICE) for the full
attribution chain back to Aramorph 1.2.1 / LDC / QAMUS LLC / University of Pennsylvania.

Note that **CAMeL Arabic Frequency Lists (CC BY-SA 4.0) are not part of the
derivation**. Frequency data is used only inside the generator to decide which
lemmas to include and in what order; no `freq` or `rank` field is emitted.
CC BY-SA 4.0's GPL compatibility is one-way toward GPLv3 and does not extend to
GPLv2, so mixing the two would leave the result undistributable under a single license.

The "corresponding source" required by GPL v2 is the generator plus its inputs;
reproduction steps are in the Japanese section above. Japanese glosses come from
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) and are currently
present on 370 of 4,520 cards — machine-translated drafts exist for the rest but are
withheld until reviewed by a human, because spaced repetition entrenches wrong
translations just as efficiently as right ones.
