---
title: 'ライト・ダークテーマのカスタマイズ方法'
description: 'CSSカスタムプロパティを編集して、サイト全体の配色を自分好みに調整する手順を紹介します。'
pubDate: 2026-12-26
tags: ['CSS', 'テーマ']
---

このサイトの配色はすべて `src/styles/global.css` の CSS カスタムプロパティで管理しています。

## 配色を変更する

ライトモードは `:root`、ダークモードは `:root[data-theme="dark"]` の変数を書き換えるだけです。

```css
:root {
  --bg: #ffffff;
  --surface: #f5f5f7;
  --text: #18181b;
  --accent: #2563eb;
}
```

## 新しい記事を追加する

`src/content/blog/` 配下に以下のようなフロントマター付きの Markdown ファイルを置くと、一覧ページと詳細ページが自動で生成されます。

```markdown
---
title: '記事タイトル'
description: '記事の概要'
pubDate: 2026-12-27
tags: ['メモ']
---

本文をここに書きます。
```
