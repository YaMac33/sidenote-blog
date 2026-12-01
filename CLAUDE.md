# CLAUDE.md — SideNote（GitHub Pages版）のルール

## このリポジトリの役割
- ブログ「SideNote」の GitHub Pages 版（Jekyll）。公開リポジトリ。
- 本文は WordPress 版と同じで、デザインだけが違う。
- 検索エンジンに載せるのは WordPress 版（https://sidenote3.wordpress.com/）。このサイトは載せない。

## 原稿の正
- 本文の正は、別リポジトリ `Claude_test` の `published/` にある Markdown。
- このリポジトリの `_posts/` は、そこからコピーしたもの。本文を直すときは、先に `Claude_test` の原稿を直す。
- 下書き（`drafts/`）は、公開リポジトリなので、ここに置かない。公開した記事だけを置く。

## 記事の置き方
- ファイル名は `_posts/YYYY-MM-DD-英数字の短い名前.md`（`Claude_test` の原稿と同じ名前）。日付は作成日ではなく公開日にする。先頭の `date` も、ファイル名の日付と同じ公開日にそろえる。
- 先頭に次を書く。

```
---
title: 記事タイトル
date: YYYY-MM-DD
category: programming   # programming / running
tags: []
wp_url: https://sidenote3.wordpress.com/...   # WordPress版の記事のURL
---
```

- `wp_url` は必ず入れる。ページの正規URL（canonical）になる。

## 守ること
- 全ページに「検索に載せない」指定（`noindex, nofollow`）を入れておく。`_layouts/default.html` から外さない。
- パスワード、APIキー、認証情報、個人情報はコミットしない。
- デザイン（`assets/css/main.css` と `_layouts/`）を変えるときは、変更前に内容を利用者へ示し、確認してから実行する。

## 文体
- です・ます調。専門用語には短い説明を付ける。
- 確認していない事実や数値は書かない。出典がある情報はリンクを付ける。
