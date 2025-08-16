# Lefthook セットアップガイド
## 概要
このプロジェクトでは、コミットやプッシュ前に自動的にlintやtype checkを実行するためにLefthookを使用しています。
## 必要な環境
- Node.js 20.x以上
- npm
- Git

## セットアップ手順

### 1. Lefthookのインストール

#### Windows
npm経由
```bash
npm install -g @arkweid/lefthook
```
#### macOS
Homebrew
```bash
brew install lefthook
```

### 2. プロジェクトのセットアップ

1. **リポジトリをクローン**
   ```bash
   git clone <repository-url>
   cd kasikaeru-front
   ```

2. **依存関係をインストール**
   ```bash
   npm install
   ```

3. **Lefthookのフックをインストール**
   ```bash
   npm run lefthook:install
   ```
   または
   ```bash
   lefthook install
   ```

### 3. 動作確認

セットアップが正常に完了したかを確認します：

```bash
# Lefthookのバージョン確認
lefthook version

# 設定の確認
lefthook run pre-commit
```

### 4. 使用方法

セットアップ後は、通常通りGitコマンドを使用してください：

```bash
git add .
git commit -m "feat: 新機能を追加"  # 自動的にlintとtype checkが実行されます
git push  # 自動的にbuildが実行されます
```

## 実行されるチェック

### コミット前（pre-commit）
- **Type Check**: TypeScriptの型チェック
- **Prettier**: コードフォーマットのチェック
- **ESLint**: コードの静的解析

### プッシュ前（pre-push）
- **Build**: プロジェクトのビルドチェック

## アンインストール

Lefthookのフックを無効にしたい場合：

```bash
npm run lefthook:uninstall
```

## 注意事項

- チーム全員がLefthookをインストールする必要があります
- 初回セットアップ時は、必ず `npm run lefthook:install` を実行してください
- コミット時にエラーが発生した場合は、エラーメッセージに従って修正してください