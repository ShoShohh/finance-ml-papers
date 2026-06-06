# finance-ml-papers

金融 × 機械学習に関する**論文紹介**用リポジトリです。
書籍の輪読ではなく、勉強会メンバーが論文を選び、紹介スライド・ノートを掲載します。

**Finance × Machine Learning: Paper Presentations**

スライド・ノート・再現コードを公開予定です。**現時点では README のみ。**

論文本文の転載は行いません。掲載するのは、著作権に触れない範囲の個人的な補足・実装のみです（下記参照）。

---

## 日本語

### 概要

金融と機械学習に関する論文の紹介用リポジトリです。輪読形式ではなく、メンバーが論文を紹介する勉強会向けです。スライド・ノート・再現コードは順次追加予定です。

### 掲載する内容について

**スライド（`materials/`）**

- 論文紹介スライドは、**著作権に触れない範囲**で公開します。
- 論文本文・図表の大量転載や、原著の代替となる資料の配布は行いません。
- 掲載するのは、**個人的な補足・整理・要点のメモ**など、紹介を助ける独自の追記に限ります。

**実装（`code/`）**

- 論文で提案された手法の**再現・検証・拡張**を中心に公開します。
- 著者配布のコード・データの無断転載は行いません。
- 自分で書いたコードや、公開されている情報のみに基づく検証用スクリプトを想定しています。

### 予定している構成

| ディレクトリ   | 内容                                   |
|----------------|----------------------------------------|
| `materials/`   | 紹介スライド（TeX / PDF）、個人的な補足・整理 |
| `code/`        | 再現・検証・拡張の実装（R / Python など） |

### GitHub への初回 push

```bash
cd finance-ml-papers
git init
git add README.md
git commit -m "Initial commit: add README"
gh repo create finance-ml-papers --public --source=. --remote=origin --push
```

`gh` がない場合は GitHub 上で public リポジトリ `finance-ml-papers` を作成し、表示される手順で push してください。

### ライセンス

資料・コードを追加する際に改めて記載します。

---

## English

### About

Repository for **paper presentations** on finance and machine learning.
Not a book reading group: members select papers and share slides and notes.

### What we publish

**Slides (`materials/`)**

- Shared **only within copyright-safe limits**.
- We do not redistribute paper text, figures, or materials that would substitute for the original publications.
- Content is limited to **personal notes, summaries, and supplementary explanations** for presentations.

**Code (`code/`)**

- Focus on **reproduction, verification, and extensions** of methods from the papers.
- We do not repost author-distributed code or data without permission.
- Expect original scripts and verification code based on publicly available information.

### Planned layout

| Directory    | Contents                                      |
|--------------|-----------------------------------------------|
| `materials/` | Presentation slides (TeX / PDF), personal notes |
| `code/`      | Reproduction, verification, and extension code |

### First push to GitHub

```bash
cd finance-ml-papers
git init
git add README.md
git commit -m "Initial commit: add README"
gh repo create finance-ml-papers --public --source=. --remote=origin --push
```

Without `gh`, create a public repo named `finance-ml-papers` on GitHub and push using the remote instructions shown there.

### License

To be specified when materials and code are added.
