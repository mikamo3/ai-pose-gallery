# Docker で配信する

このリポジトリを Docker で配信するときの前提と、動作を確認済みの構成をまとめる。
Dockerfile と compose は別のリポジトリで管理し、このリポジトリには置かない。

## 前提

- アプリは静的な SPA（React + Vite）。配信にサーバー側の処理は要らない
  - `/api/proxy`（クラウド API 向けの CORS 中継、`worker.ts`、`functions/`）と `/comfy`（ComfyUI 中継、Vite dev サーバー専用）は使わない
- 画像とデータは元作者に権利があり、再配布はできない。**素材をイメージに焼き込まず、ホストのチェックアウトを読み取り専用でマウントする**
- `scripts/build.sh` は使わない。Cloudflare 向けのスクリプトで、約 1.1GB の `img/` を `dist/` にコピーしてしまう

## ビルド

| 項目 | 値 |
|---|---|
| Node | 22 系（Vite 8 は 20.19 以上が必要） |
| pnpm | 10 系（lockfile v9、`pnpm-workspace.yaml` の `allowBuilds` を使う） |
| コマンド | `pnpm install --frozen-lockfile && pnpm build`（`tsc -b && vite build`） |
| 出力 | `dist/`（約 1.4MB。`index.html` と `assets/` だけ） |

`package.json` に `packageManager` の指定はない。corepack で pnpm 10 を有効にする。

## 配信するパス

| URL | 配信元 | 備考 |
|---|---|---|
| `/assets/*` | `dist/assets/` | ファイル名にハッシュ付き。長期キャッシュ可 |
| `/data/*` | リポジトリの `data/` | JSON。`/data/i18n/en/*.json` は日本語 UI も使う |
| `/img/*`, `/thumbs/*` | リポジトリの `img/`, `thumbs/` | 長期キャッシュ可 |
| それ以外 | `dist/index.html` | SPA のフォールバック。`/poses` `/costumes` `/portraits` `/studio` `/settings` `/guide` を直接開いても表示できるようにする |

## 検証済みの構成

2026-12-11 に、`docker build` と `docker compose up` の両方で全ページの表示を確認した。

ディレクトリ構成（Docker 管理用リポジトリ側）:

```
Dockerfile
Dockerfile.dockerignore
nginx.conf
compose.yaml
.env            # GALLERY_SRC=/path/to/ai-pose-gallery
```

`Dockerfile`（ビルドコンテキストはこのリポジトリ。`nginx.conf` は名前付きコンテキスト `docker` から取る）:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@10 --activate
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM nginx:alpine
COPY --from=docker nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /srv/app
```

`Dockerfile.dockerignore`（Dockerfile と同じディレクトリに置くと、BuildKit が外部のコンテキストにも適用する）:

```
.git
node_modules
dist
img
thumbs
backups
```

`nginx.conf`:

```nginx
server {
  listen 80;
  root /srv/app;
  location /assets/ { add_header Cache-Control "public, max-age=31536000, immutable"; try_files $uri =404; }
  location ~ ^/(img|thumbs)/ { root /srv/repo; add_header Cache-Control "public, max-age=31536000, immutable"; try_files $uri =404; }
  location /data/ { root /srv/repo; charset utf-8; charset_types application/json; add_header Cache-Control "public, max-age=86400"; try_files $uri =404; }
  location / { add_header Cache-Control "no-cache"; try_files $uri /index.html; }
}
```

`compose.yaml`:

```yaml
services:
  gallery:
    build:
      context: ${GALLERY_SRC:?set GALLERY_SRC}
      dockerfile: ${PWD}/Dockerfile
      additional_contexts:
        docker: .
    image: ai-pose-gallery:local
    ports:
      - "127.0.0.1:${GALLERY_PORT:-8090}:80"
    volumes:
      - ${GALLERY_SRC}:/srv/repo:ro
    restart: unless-stopped
```

最終イメージは約 105MB（nginx:alpine + dist）。

## 注意点

- **入れ子のマウントは失敗する**: `dist` を `/usr/share/nginx/html:ro` にマウントし、その下に `data` などを重ねてマウントしようとすると、マウントポイントを作れずにコンテナが起動しない。上の構成のように `/srv/app` と `/srv/repo` に分けること
- **リポジトリ全体をマウントしているが、外からは読めない**: `/srv/repo` 全体をマウントしても、nginx が公開するのは `/data` `/img` `/thumbs` だけ。`/.git/config` や `/src/*` は SPA のフォールバックで `index.html` が返る
- **外部の画像**: アニメ衣装（CharaDB 440 件、ギア アニメ 1,320 件）の画像は外部の pages.dev から読み込む。オフラインでは表示されない
- **ブラウザの保存データはオリジン単位**: 言語の選択、レシピ、API 設定は localStorage と IndexedDB に入る。ポートやホスト名を変えると引き継がれない
- **更新したとき**:
  - `src/` などのコードを変えた → イメージを再ビルドする（`docker compose up -d --build`）
  - `data/` `img/` `thumbs/` だけ変えた → 再ビルドは不要。ただし `/data` はブラウザに 1 日キャッシュされる
- **ブランチ**: ビルドするのはチェックアウト中の作業ツリー。日本語 UI は `ja-localization` ブランチにある（main には未マージ）
