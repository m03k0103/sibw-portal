# SIBW Portal

開発ブランド「**SIBW**」のポータルサイト（[https://sibw.dev/](https://sibw.dev/)）です。

## 掲載プロダクト

| プロダクト | URL | 概要 |
|---|---|---|
| PMHub | https://pmhub.sibw.dev/ | 政策会議・有識者会議の動向を整理・可視化するツール |
| Giin | https://giin.sibw.dev/ | 国会議員の属性データ可視化ダッシュボード |
| World Blocs | https://blocs.sibw.dev/ | 国際枠組み・条約・同盟の比較プラットフォーム |
| FundMesh | https://fundmesh.sibw.dev/ | 政治資金収支データのネットワーク可視化 |

## 技術構成

- ビルド不要の純粋な静的サイト（HTML / CSS、JavaScript なし）
- Cloudflare Workers Static Assets で配信（`wrangler.jsonc` の `assets.directory: "./public"`）
- `https://www.sibw.dev/` → `https://sibw.dev/` は Cloudflare Redirect Rule で 301 リダイレクト

## ファイル構成

```text
.
├── public/
│   ├── index.html      # ポータルページ本体
│   ├── styles.css      # スタイルシート
│   ├── favicon.svg     # ファビコン
│   ├── robots.txt      # クローラー設定
│   ├── sitemap.xml     # サイトマップ
│   └── _headers        # セキュリティヘッダー（CSP 等）
├── wrangler.jsonc      # Cloudflare Workers Static Assets 設定
├── LICENSE             # ライセンス（All Rights Reserved）
└── README.md           # 本ファイル
```

## デプロイ

```bash
npx wrangler deploy
```

## ライセンス

**Copyright (c) 2026 Kozzy (sibw.dev) — All Rights Reserved.**

詳細は [LICENSE](./LICENSE) を参照してください。本リポジトリは参照目的での公開であり、著作権者の事前の書面による許可なく複製・改変・公開・再配布・商用利用等を行うことはできません。

## お問い合わせ

- Email: info@sibw.dev
- GitHub: https://github.com/m03k0103
- Zenn: https://zenn.dev/m03k0103
- X: https://x.com/m03k0103
