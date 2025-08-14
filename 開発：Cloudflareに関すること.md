## ドキュメント

- [[Remix Cloudflare 公式ドキュメント](https://remix.run/guides/vite#cloudflare)](https://remix.run/guides/vite#cloudflare)

## 開発・デプロイメント
### ローカル開発（Wrangler起動）

```bash
# アプリケーションをビルド
npm run build

# ローカルサーバーを起動
npm run start
```

### TypeScript型生成

`wrangler.toml` の Cloudflare バインディング用の型を生成：

```bash
npm run typegen
```

> **注意**: `wrangler.toml` を変更した際は、毎回 `typegen` を実行してください。

### 本番環境デプロイ

```bash
# 本番用ビルド
npm run build

# Cloudflare Pages にデプロイ
npm run deploy
```

## 開発フロー

1. **開発開始**: `npm run build` → `npm run start`
2. **設定変更時**: `wrangler.toml` 変更後は `npm run typegen`
3. **デプロイ時**: `npm run build` → `npm run deploy`