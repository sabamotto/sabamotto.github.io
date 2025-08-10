# SabaMotto GitHub Pages Site

このリポジトリは [sabamotto.github.io](https://sabamotto.github.io) のソースコードです。

## 技術スタック

- **Jekyll** - 静的サイトジェネレーター
- **GitHub Pages** - ホスティング
- **GitHub Actions** - CI/CD
- **Markdown** - コンテンツ管理

## ローカル開発

### 必要要件

- Ruby 2.7 以上
- Bundler

### セットアップ

```bash
# 依存関係のインストール
bundle install

# ローカルサーバーの起動
bundle exec jekyll serve

# ブラウザで http://localhost:4000 にアクセス
```

### ビルド

```bash
bundle exec jekyll build
```

## ディレクトリ構造

```
.
├── _config.yml          # Jekyll設定ファイル
├── _layouts/           # レイアウトテンプレート
├── _includes/          # 再利用可能なコンポーネント
├── _posts/             # ブログ記事
├── assets/             # CSS、JS、画像など
│   └── css/
│       └── style.css   # メインスタイルシート
├── index.md            # ホームページ
├── about.md            # Aboutページ
├── blog.md             # ブログ一覧ページ
└── privacy.md          # プライバシーポリシー
```

## 新しい記事の追加

`_posts` ディレクトリに以下の命名規則でファイルを作成：

```
YYYY-MM-DD-title-of-post.md
```

ファイルの先頭に以下のフロントマターを追加：

```yaml
---
layout: post
title: "記事のタイトル"
date: YYYY-MM-DD
tags: [tag1, tag2]
---
```

## 新しいページの追加

ルートディレクトリまたは適切なフォルダに `.md` ファイルを作成し、フロントマターを追加：

```yaml
---
layout: page
title: "ページタイトル"
permalink: /page-url/
---
```

## デプロイ

`master` または `main` ブランチにプッシュすると、GitHub Actions が自動的にサイトをビルド・デプロイします。

## ライセンス

コンテンツの著作権は SabaMotto に帰属します。

## 連絡先

- GitHub: [@sabamotto](https://github.com/sabamotto)