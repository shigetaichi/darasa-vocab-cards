# darasa-vocab-cards

日本語話者のためのアラビア語（MSA / フスハー）**語彙学習カード**のデータセット。

**[darasa.jp/vocab](https://darasa.jp/vocab) でそのまま学習に使えます。**
このリポジトリは、そのサイトが実行時に読み込んでいるデータそのものです。

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)

| | |
|---|---:|
| カード | **4,495 枚** |
| ├ 教材に出てくる語 | 371 |
| ├ 手で前に出した語 | 11 |
| └ 頻度順で補った語 | 4,113 |
| 語根の索引 | 912 語根 |
| 語根が引けるカード | 2,736（60.9%） |
| 日本語訳が付いているカード | **1,112**（→ [訳語の整備状況](#訳語の整備状況)） |

---

## 学習に使う

インストールも登録も要りません。ブラウザで開くだけです。

### → **[darasa.jp/vocab](https://darasa.jp/vocab)**

アラビア語の単語を見て日本語の意味を答える、間隔反復（spaced repetition）の学習機能です。

- **忘れかけたタイミングで出題されます。** スケジューラは
  [FSRS-6](https://github.com/open-spaced-repetition)（`ts-fsrs`）で、
  カードごとに難易度・記憶の安定度・想起確率を推定して次回の日付を決めます
- **語根が一緒に出ます。** `مَكْتَبَة`（図書館）のカードには `ك.ت.ب` と、
  その語根を共有する既習語が添えられます
- **型も出ます。** 答えの面に `مَكْتَبَة` の型 `مَ1ْ2َ3َة`（数字が語根の何番目の子音か）が出て、
  その型を扱っている文法の課があればそこへつながります
- **新しい語は話題ごとにまとまって入ります。** 教材の語のあと、頻度順の語は
  「暮らしと街」「報道」のような十数〜30語の束ごとに入ります（→ [`units.tsv`](#unitstsv)）
- **母音記号は必要なときだけ付きます。** 無母音で他の語と区別できない語
  （`مَكْتَب` と `مُكْتِب` はどちらも `مكتب`）は、自動的に母音付きで出題されます
- **学習記録はブラウザに残ります。** サーバーにもアカウントにも送られません。
  端末を移るときは JSON で書き出して読み込みます

darasa.jp は文字の読み方から上級文法までを扱う学習サイトで、語彙機能はその一部です。

### 訳語の整備状況

**現在、日本語訳が付いているのは 4,495 枚中 1,112 枚です。**

残りのカードは `gloss_ja` が `null` で、**出題されません。**
機械翻訳による下訳は
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) にありますが、
**人が確認したものだけをカードに載せる**方針です。

間隔反復は、誤った訳語も正しい訳語と同じ効率で定着させます。学習者はその語を
初めて見るので誤りに気づけません。一度覚えた誤りを直すのは新しく覚えるより
難しい — これが確認を挟んでいる理由です。

確認が進むにつれてカードは増えます。訳語の追加・修正は
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) へどうぞ。

---

## ファイル

| ファイル | 中身 |
|---|---|
| `cards.json` | カード本体。1レンマ＝1枚 |
| `roots.json` | 語根ごとの所属カード（補助表示用） |
| `REPORT.md` | 生成レポート（枚数・表記の衝突・語根と型の充足率） |
| `vocab-source.tsv` | 教材に出てくる語の見出しと訳。生成の入力 |
| `overrides.tsv` | 同音語の割り当て。生成の入力（→ [下記](#overridestsv)） |
| `surface-overrides.tsv` | 見出しの差し替え。生成の入力（→ [下記](#surface-overridestsv)） |
| `include.tsv` | 手で拾う／前に出すレンマ。生成の入力（→ [下記](#includetsv-と-excludetsv)） |
| `exclude.tsv` | 頻度補充から外すレンマ。生成の入力（→ [下記](#includetsv-と-excludetsv)） |
| `units.tsv` | 頻度語の束。生成の入力（→ [下記](#unitstsv)） |
| `manual-cards.tsv` | calima に無い語（固有名詞など）。生成の入力 |

`overrides.tsv` `surface-overrides.tsv` `include.tsv` `exclude.tsv` `units.tsv` `manual-cards.tsv` は**人が書く**入力です。
それ以外は自動生成なので、**手で編集しないでください。**
（`manual-cards.tsv` は現在**空**です。列の意味は各ファイルの先頭に書いてあります。）
`vocab-source.tsv` は行の順序そのものが識別子の一部なので、
並べ替えたり重複行を取り除いたりすると `card_id` が変わります。

---

## `cards.json`

```jsonc
{
  "version": "f41b572b3ad0c648516f13084ead18df",  // 入力のハッシュ
  "order": "vocab-first-then-frequency",
  "sources": { "calima": "calima-msa-r13", "generator": "4" },
  "cards": [
    {
      "card_id":      "lex:مَكْتَبَة_1",   // ← 学習履歴の永続的な結合キー
      "surface_diac": "مَكْتَبَة",          // 答え面
      "surface_bare": "مكتبة",           // 問題面
      "key":          "مكتبه",           // 衝突検出用。**表示に使わない**
      "gloss_ja":     "図書館",           // null がある（→ 訳語の整備状況）
      "note":         null,              // "複数形: آذَان" など
      "pos":          "noun",
      "root_id":      "ك.ت.ب",           // null がおよそ4割。正常である
      "pattern":      "مَ1ْ2َ3َة",        // 見出しの型。数字が語根の何番目の子音か。null がある（→ 下記）
      "source":       "vocab",           // "vocab"（教材）| "include"（手で前に出した語）| "frequency"（頻度順）
      "vocab_path":   "topics/07-colors",// 教材のどのページ由来か。null がある
      "theme":        "colors",          // 同じ種類の語のまとまり。null がある（→ 下記）
      "unit":         null               // 頻度語の束の名前（"報道" など）。束の外は null
    }
  ]
}
```

品詞の内訳は名詞 2,869 / 動詞 791 / 形容詞 745 / 固有名詞 14 / 前置詞 11 ほか。
`card_id` が `vocab:` で始まる 35 枚は、calima にレンマが無かった語（複合表現など）です。

### 知っておくべきこと

- **`card_id` は再生成しても変わりません。** 学習履歴の結合キーです。
  `version` が上がるのはカードの追加・訳語の更新を意味するのであって、
  識別子の変更ではありません
- **`key` を画面に出さないでください。** `مَكْتَبَة` の `key` は `مكتبه` で、
  存在しない綴りです。同綴衝突を検出するための内部キーです
- **`root_id` が `null` なのは正常です。** およそ4割にのぼります。
  機能語や外来語だけでなく、普通名詞にも動詞にもあります
- **`freq` / `freq_rank` はありません。** 意図的です（→ [ライセンス](#ライセンス--gpl-v2)）。
  頻度の情報は**カードの並び順**が担っています
  （`order: "vocab-first-then-frequency"`）
- **`gloss_ja` が `null` のカードがあります。** 未確認の機械翻訳は載せていません
- **`theme` は「同じ種類の語」の印です。** 色・身体・国籍・数のように、まとめて覚えると
  取り違えやすい語に付いています。サイトは同じ `theme` の新しいカードを1日に数枚までしか
  出しません。場面のページ（空港・病院…）の語は話題でまとまった組なので `null` です
- **`unit` は表示と並び順のためだけにあります。** 頻度順の語は束ごとに並んでいて、
  束の中は頻度順です。`unit` を出題の間隔に使わないでください
- **`pattern` は見出しの型です。** calima の型を書き換えずに載せています。
  数字の位置に語根の子音が入り（`مَ1ْ2َ3َة` に `ك.ت.ب` で `مَكْتَبَة`）、
  弱い子音（و ي ا ى とハムザ）は数字でなく文字で書かれます（`قالَ` は `1ا3َ`）。
  `null` は約7%です。見出しと食い違う型・語根の位置を取り違えた型は載せず、
  名詞・動詞・形容詞以外と `vocab:` のカードも `null` にしています（内訳は `REPORT.md` §3.1）。
  型も表示のためだけにあり、出題の間隔に使わないでください

---

## `overrides.tsv`

同音語の割り当てを人が決める表です。**生成器の入力であり、生成物ではありません。**

```
見出し \t 採用する lemma_id \t 理由
```

母音を付けても品詞を併記しても区別できないレンマが calima には 6,123 件（15.9%）あります。
たとえば `عَيْن` は `عَيْن_2`(eye) / `_3`(water spring) / `_4`(文字名) に割れます。
生成器は最後に頻度順で決めますが、頻度は曖昧な語形を最尤レンマに全寄せしているため
当てになりません。**ここに書いて固定します。**

⚠️ 書き換えると `card_id` の対応が変わるため、**学習履歴が別のカードに移ります。**
変更するときは影響を確認してください。

---

## `surface-overrides.tsv`

カードの見出しを人が直す表です。**生成器の入力であり、生成物ではありません。**

```
lemma_id \t 差し替える見出し（母音記号つき） \t 理由
```

calima には、**別々の語がひとつの lex キーに同居している行**があります。
`راوَنْد_1` は名詞 راوَنْد（rhubarb）と動詞 رَأَى（see;think;believe）の語形を同じキーに持ち、
台帳の見出しは lex キーそのものなので、このレンマのカードは
**裏が「見る」なのに表が「ルバーブ」**になります。訳語ではなく見出しの側が壊れています。

こちらは**見出しだけ**を直します。`lemma_id` は動かさないので、
`overrides.tsv` と違って **`card_id` は変わらず、学習履歴も動きません。**
適用結果は `REPORT.md` の「6. 見出しの差し替え」に出ます。

**動詞の語末の母音はこの表に書きません。** 生成器が規則で、動詞の見出しを
完了形3人称男性単数（`ذَهَب` → `ذَهَبَ`）にします。教材と同じ姿にするためと、
同じ綴りの名詞（`ذَهَب`「金」）と表が同じにならないようにするためです
（[darasa-vocab-builder の README](https://github.com/shigetaichi/darasa-vocab-builder#動詞の見出し規則で直す)）。

---

## `include.tsv` と `exclude.tsv`

頻度順の並びを人が直す2つの表です。**どちらも生成器の入力です。**

```
lemma_id \t 理由
```

頻度台帳は、曖昧な語形の頻度を最尤のレンマへ全部寄せます。そのため、
ありふれた語の頻度が綴りの同じ珍しい語に吸われることがあります。
`ليس`（〜でない）の頻度で `لَيِس-a_1`（勇敢である）が 103 位に入り、
本来の `لَيْسَ_1` は 2,340 位にいました。

- **`exclude.tsv`** — そうして入った語と、母音を付けても見出しが同じになる組の片方を
  頻度補充から外します。外せるのは頻度補充だけで、教材の語を書くと生成器が止まります
- **`include.tsv`** — 頻度の範囲外の語を拾うほか、範囲内の語を**前に出します。**
  ここのカードは教材の直後・頻度順の前に並び、サイトは新しいカードを
  `cards.json` の順に導入するからです。`card_id` は変わりません

⚠️ `exclude.tsv` は `card_id` を減らす操作です。外したカードの学習記録は消えず、
サイトが保持して集計から外します。適用結果は `REPORT.md` の「1.1」に出ます。

---

## `units.tsv`

頻度順の語を、話題ごとの**束**にまとめる表です。**生成器の入力です。**

```
束の名前 \t lemma_id \t 同じ種類の語の印（任意）
```

頻度順のまま入れると、関係のない語が次々に出てきて覚えにくくなります。
そこで訳語の付いた頻度語を「暮らしと街」「報道」「経済とお金」のような束に分け、
束ごとに入れます。

- 束は**表に最初に出てきた順**に入ります。束の中は頻度順です
- 束に入れられるのは頻度補充の語だけです。教材の語を書くと生成器が止まります
- **訳語の付いた頻度語は、どれかの束に入っていないと検査が落ちます。**
  訳語を確認済みにしたら、ここにも行を足してください
- 3列目は、国籍・数・序数・方角・通貨のような**同じ種類の語**に付ける印です。
  束は話題でまとめますが、話題の中に同じ種類の語が固まることがあります。
  印を付けると `theme` になり、サイトはその語を1日に数枚ずつ入れます
- 束を並べ替えても `card_id` は変わりません。変わるのは入る順番だけです

束の一覧と中身は `REPORT.md` の「1.2」に出ます。現在の束は機械で下書きしたものです。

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

### 含まれていないもの

**CAMeL Arabic Frequency Lists（CC BY-SA 4.0）は派生元に含まれていません。**

頻度データは「どの語を、どの順で入れるか」を決めるためだけに生成器の内部で使われ、
`freq` / `freq_rank` / `rank` のいずれも成果物には書き出されていません。

CC BY-SA 4.0 の GPL 互換は **GPLv3 に対する一方向**であり GPLv2 は対象外です。
両方の派生物になると単一のライセンスで配布できなくなるため、これを避けています。

### 「対応するソース」

GPL v2 が求める「対応するソース」は、このデータを作る**生成器**です。

### → **[darasa-vocab-builder](https://github.com/shigetaichi/darasa-vocab-builder)**（MIT）

再現手順はそちらの README にあります。必要な入力は、このリポジトリの
`vocab-source.tsv` と人が書く5つの表（`overrides.tsv` ほか）、
[darasa-morph](https://github.com/shigetaichi/darasa-morph) が作る語彙台帳、
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) の日本語訳です。
calima-msa-r13 そのものは CAMeL Lab が配布しているものを取得します
（再配布はしていません）。

生成器が MIT でこのデータが GPL v2 なのは、**配布物の単位が違う**からです。
どちらか一方が誤っているわけではありません。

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
| [darasa-morph](https://github.com/shigetaichi/darasa-morph) | アラビア語形態素解析器と語彙台帳の生成器 | MIT |
| [darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) | レンマ・語根・型の日本語訳 | GPL v2 |

---

## For non-Japanese readers

**Arabic (MSA) vocabulary flashcards for Japanese speakers**, used by the spaced
repetition feature at [darasa.jp/vocab](https://darasa.jp/vocab).
4,495 cards keyed by lemma, with root, morphological pattern and part-of-speech, plus a root index of 912 roots.
Frequency-ordered cards are grouped into topical bundles (`unit`, defined in `units.tsv`).

**License: GPL v2.** This dataset is derived from the **calima-msa-r13**
morphological database by CAMeL Lab (NYU Abu Dhabi), which is distributed under
GPL **version 2 only** (not "or later"). See [`NOTICE`](NOTICE) for the full
attribution chain back to Aramorph 1.2.1 / LDC / QAMUS LLC / University of Pennsylvania.

Note that **CAMeL Arabic Frequency Lists (CC BY-SA 4.0) are not part of the
derivation**. Frequency data is used only inside the generator to decide which
lemmas to include and in what order; no `freq` or `rank` field is emitted.
CC BY-SA 4.0's GPL compatibility is one-way toward GPLv3 and does not extend to
GPLv2, so mixing the two would leave the result undistributable under a single license.

The "corresponding source" required by GPL v2 is the generator,
[darasa-vocab-builder](https://github.com/shigetaichi/darasa-vocab-builder) (MIT);
reproduction steps are in its README. Japanese glosses come from
[darasa-gloss-ja](https://github.com/shigetaichi/darasa-gloss-ja) and are currently
present on 1,112 of 4,495 cards — machine-translated drafts exist for the rest but are
withheld until reviewed by a human, because spaced repetition entrenches wrong
translations just as efficiently as right ones.
