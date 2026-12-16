# Zenn 記事作成エージェント

Zenn 向け技術記事を作成するためのエージェントワークフロー。

## ワークフロー

```text
[入力: メモ/URL/ドキュメント]
       ↓
  📋 Planner → アウトライン作成
       ↓
  ✍️ Writer → ドラフト執筆
       ↓
  🔍 Reviewer → 品質レビュー
       ↓
  🏷️ Optimizer → メタデータ最適化
       ↓
  🚀 Publisher → Draft PR 作成
       ↓
[出力: Draft PR]
```

## エージェント一覧

| エージェント | 役割 | 成果物 |
| ------------ | ------ | -------- |
| `zenn.planner` 📋 | 構成設計 | `articles/<slug>.md` (zenn-cli), `drafts/<slug>/outline.md` |
| `zenn.writer` ✍️ | 本文執筆 | `drafts/<slug>/draft.md` |
| `zenn.reviewer` 🔍 | 品質レビュー | `drafts/<slug>/review.md` |
| `zenn.optimizer` 🏷️ | SEO/メタデータ | `articles/<slug>.md` (更新) |
| `zenn.publisher` 🚀 | Draft PR 作成 | GitHub Draft PR |

## ディレクトリ構造

```text
articles/           # 最終出力（Zenn で公開）
drafts/             # 作業用ディレクトリ
  <slug>/
    outline.md      # アウトライン
    draft.md        # ドラフト
    review.md       # レビュー結果
docs/
  zenn-style-guide.md  # スタイルガイド
images/
  <slug>/           # 記事用画像
```

## 使い方

1. Chat で `@zenn.planner` を呼び出し、書きたいテーマを入力
2. 各エージェントのハンドオフボタンでワークフローを進行
3. 最終的に `articles/<slug>.md` が生成される
4. `@zenn.publisher` で Draft PR を自動作成
5. `npx zenn preview` でプレビュー確認
6. `published: true` に変更して PR をマージで公開

## 推敲

日本語の文を書いたとき、または書き換えたときは、必ず yomiyasu スキルで推敲してからファイルや GitHub に残します。

- 対象は `drafts/<slug>/` の `outline.md`、`draft.md`、`review.md`、`articles/<slug>.md`、コミットのメッセージ、PR の本文とコメント
- 記事とドラフトは種類に `article` を指定する
- 推敲の報告の欄は付けず、書く場所の形のまま残す
- 検査のために作った一時ファイルは検査のあとで消す
- 推敲のあとで textlint と markdownlint を実行し、エラーが出ないことを確かめる

## 参考

- [docs/zenn-style-guide.md](docs/zenn-style-guide.md): 文体・フォーマット規約
