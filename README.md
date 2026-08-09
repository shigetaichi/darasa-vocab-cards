# darasa-vocab-cards

[darasa.jp](https://darasa.jp) の語彙学習カード。**GPL v2**（`LICENSE` / `NOTICE`）。

`cards.json` は形態素データベース **calima-msa-r13**（GPL v2 only）の派生物である。
darasa.jp 本体（MIT）とは配布物として分けてあり、サイトは**実行時に fetch する**。

| ファイル | 中身 |
|---|---|
| `cards.json` | カード本体。1レンマ＝1枚 |
| `roots.json` | 語根ごとの所属カード（補助表示用） |
| `overrides.tsv` | 同音語の割り当て。**人が書く生成の入力** |
| `REPORT.md` | 生成レポート（自動生成） |

---

## 「対応するソース」の入手方法

GPL v2 が求める「対応するソース」は、**生成器と入力の両方**である。
どちらも公開されており、以下の手順で `cards.json` を再現できる。

### 1. 入力を作る（calima。GPL v2）

```sh
git clone https://github.com/shigetaichi/darasa-morph.git
cd darasa-morph
make fetch-db      # calima-msa-r13 を取得する
make fetch-freq    # CAMeL Arabic Frequency Lists を取得する
make handoff       # lexicon.tsv / lemma-freq.tsv などの台帳を作る（約1分）
make serve         # 解析 API を :8080 に立てる
```

`darasa-morph` 本体は MIT。生成される台帳は配布していないので、各自が作る。

### 2. 訳語を用意する（GPL v2）

```sh
git clone https://github.com/shigetaichi/darasa-gloss-ja.git ../darasa-gloss-ja
```

### 3. 生成器を回す（MIT）

```sh
git clone https://github.com/shigetaichi/arabic.git ../arabic
cd ../arabic
make vocab         # 生成 → 検証 → このリポジトリへコミット
```

`~/projects/` の下に `arabic` / `darasa-morph` / `darasa-gloss-ja` /
`darasa-vocab-cards` が並んでいることを前提にしている。

生成器の実体は `arabic/scripts/build-vocab/` にある。

---

## `cards.json`

```jsonc
{
  "version": "…",                 // 入力のハッシュ。版が上がっても card_id は変わらない
  "order": "vocab-first-then-frequency",
  "sources": { "calima": "calima-msa-r13", "kb_version": "…", "generator": "1" },
  "cards": [
    {
      "card_id":      "lex:مَكْتَبَة_1",   // ← レビューログの永続的な結合キー
      "surface_diac": "مَكْتَبَة",          // 答え面
      "surface_bare": "مكتبة",           // 問題面
      "key":          "مكتبه",           // 衝突検出用。**表示に使わない**
      "gloss_ja":     "図書館",
      "note":         null,              // "複数形: آذَانٌ" など
      "pos":          "noun",
      "root_id":      "ك.ت.ب",           // null がおよそ4割ある。正常である
      "source":       "vocab",           // "vocab"（教材）| "frequency"（頻度補充）
      "vocab_path":   "topics/07-colors",
      "theme":        "colors"
    }
  ]
}
```

### 知っておくべきこと

- **`card_id` は再生成しても変わらない。** 学習履歴の結合キーである。
  `version` が上がるのはカードの追加・訳語の更新を意味するのであって、
  識別子の変更ではない
- **`key` を画面に出さない。** `مَكْتَبَة` の `key` は `مكتبه` で、存在しない綴りである
- **`root_id` が `null` なのは正常。** およそ4割にのぼる
- **`freq` / `freq_rank` は無い。** 意図的である（`NOTICE` 参照）。
  頻度の情報は**カードの並び順**が担っている
- **`gloss_ja` が `null` のカードがある。** 未確認の機械翻訳は載せていない。
  間隔反復は誤った訳語も定着させるので、人が確認したものだけを載せる

---

## `overrides.tsv`

同音語の割り当てを人が決める表。**生成器の入力であり、生成物ではない。**

```
教材の見出し \t 採用する lemma_id \t 理由
```

`عَيْنٌ` は calima で `عَيْن_2`(eye) / `_3`(water spring) / `_4`(文字名) に割れ、
母音を付けても品詞を併記しても区別できない。頻度順で決めると誤る
（頻度は曖昧な語形を最尤レンマに全寄せしているため）。**ここに書いて固定する。**

書き換えると `version` は変わるが、`card_id` の対応が変わるので
**学習履歴が別のカードに移る。** 公開後に触るときは影響を確認すること。
