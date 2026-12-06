# iamtatsuki05.com

[English](README.md) | [日本語](README_JA.md)

Astro、React islands（`@astrojs/react`）、Tailwind CSS（`@tailwindcss/vite`）で作った [iamtatsuki05.com](https://iamtatsuki05.com) のリポジトリです。パッケージ管理とスクリプト実行には Bun 1.4.4 を使い、`out/` に出力した静的ファイルを Cloudflare Pages で配信しています。

## セットアップ

Bun 1.4.4 で依存関係をインストールします。

```shell
bun install
```

## コマンド

リポジトリのルートで実行します。

```shell
bun dev                                   # ブログ用データを生成してから http://localhost:3000 で Astro の開発サーバーを起動
bun run build                             # ブログ用データと画像を生成し、out/ に静的ビルドしてから AI エージェント向け Markdown を出力
bun run start                             # out/ を http://localhost:3000 で配信
bun run lint                              # biome check . を実行
bun run vitest:run                        # Vitest で tests/components と tests/lib の単体テストを実行
bun run e2e:run                           # Playwright の E2E テストを Chromium で実行
bun run e2e:open                          # Playwright の UI モードを起動
bun run test                              # vitest:run と e2e:run を実行
bun run storybook:build                   # storybook-static/ に Storybook を静的ビルド
bun run translate:blogs:prompt -- --help  # AI エージェントにブログ翻訳を依頼するプロンプトを出力
```

Storybook のテレメトリを無効にするときは `STORYBOOK_DISABLE_TELEMETRY=1` を設定します。

## 環境変数

すべて任意です。定義は `src/lib/config/env.ts` を参照してください。

```shell
PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX  # NEXT_PUBLIC_GOOGLE_ANALYTICS_ID でも可
SITE_URL=https://iamtatsuki05.com        # PUBLIC_SITE_URL / NEXT_PUBLIC_SITE_URL でも可。既定値は開発時 http://localhost:3000、それ以外は https://iamtatsuki05.com
PUBLIC_BASE_PATH=                        # NEXT_PUBLIC_BASE_PATH でも可
INCLUDE_DRAFTS=true                      # draft: true のブログ記事も含める
```

## Docker

Docker Compose で開発サーバーの起動や本番ビルドのプレビューができます。

```shell
docker compose up -d --build app      # http://localhost:3000 でホットリロード付きの開発サーバーを起動
docker compose up -d --build preview  # 本番ビルドを作成して http://localhost:3001 で配信
docker compose exec app sh            # app コンテナのシェルを開く
docker compose stop                   # 実行中のコンテナを停止
docker compose start                  # 停止したコンテナを再開
```

## コンテンツ

- ブログ記事: 日本語の原文は `src/content/blogs/*.md`、翻訳は `src/content/blog-translations/{en,zh,fr}/` に置きます。
- 発表・論文: `src/content/publications/*.md` に置きます。frontmatter のスキーマは `src/lib/content/types.ts` の `PublicationFrontmatter` で、`type: paper` の記事では CV ページの見出し分類に使う `venueType`、`region`、`refereed` が必須です。
- CV: 学歴、奨学金、受賞のデータを `src/data/cv.yaml` で管理します。使えるフィールドはファイル冒頭のコメントにあります。
- リンク集: `src/data/links.yaml` で管理します。

## ディレクトリ構成

```text
.
├── .github/workflows   # CI、バンドルサイズ、Lighthouse、Cloudflare Pages へのデプロイ
├── .storybook
├── e2e                 # Playwright のテスト
├── functions           # Cloudflare Pages Functions（Accept ヘッダーに応じて Markdown を返す）
├── public
├── scripts             # ビルド時の生成スクリプトと静的サーバー
├── src
│   ├── components
│   ├── content         # blogs, blog-translations, publications
│   ├── data            # cv.yaml, links.yaml, 生成された画像メタデータ
│   ├── layouts
│   ├── lib
│   ├── locales         # ja, en, zh, fr
│   ├── pages
│   ├── stories
│   └── styles
├── tests               # Vitest のテスト
├── astro.config.mjs
├── biome.json
├── compose.yml
├── Dockerfile
├── package.json
├── playwright.config.ts
└── vitest.config.mts
```

## ルーティングとフィード

- ページは Home、Blog、Publications、CV、Hobbies、Links です。日本語はロケールなしのパス（`/` 配下）で配信し、各ページに `ja`、`en`、`zh`、`fr` のロケール付きパスもあります。
- ビルド時に `/llms.txt`、`/sitemap.xml`、`/robots.txt`、`/rss.xml` を `out/` に生成します。

## デプロイ

作業ブランチは `develop` にマージし、その後「Sync: Develop to Main」PR で `develop` を `main` にマージします。

- `.github/workflows/deploy-cloudflare.yml` は `main` と `develop` への push ごとに実行されます。PR 用のテストワークフローを実行したあと、サイト本体と `/storybook` で配信する Storybook をビルドし、push されたブランチ名を指定して `out/` を Cloudflare Pages にデプロイします。
- `main` へのデプロイ時のみ、[iamtatsuki05.com](https://iamtatsuki05.com) が Markdown の `Link` ヘッダーを返すことを確認してから、[isitagentready.com](https://isitagentready.com) のエージェント対応レベルで合否を判定します。プレビュー環境は Cloudflare Access で保護されているため、`develop` ではこの確認を省きます。
- `.github/workflows/deploy-github-redirect.yml` は `main` への push ごとに、[iamtatsuki05.github.io](https://iamtatsuki05.github.io) へリダイレクト専用サイトをデプロイします。`scripts/build-github-redirect.ts` がサイトマップの URL ごとにページを生成し、[iamtatsuki05.com](https://iamtatsuki05.com) の同じパスへ転送します。
