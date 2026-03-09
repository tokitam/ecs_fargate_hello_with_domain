# ECS Fargate Hello World with Domain

ALB + ECS Fargate + Route 53 で構築する PHP Hello World サービス。

## 構成

```
Internet → Route 53 (tokita202603.com) → ALB (HTTPS) → ECS Fargate × 2
```

- **ドメイン**: tokita202603.com
- **コンテナ**: debian:bookworm-slim + php-cli
- **アプリ**: `Hello, world!` を返すだけの PHP ビルトインサーバー
- **CDK**: TypeScript

## ディレクトリ構成

```
.
├── app/
│   ├── Dockerfile
│   └── index.php
├── cdk/
│   ├── bin/app.ts
│   ├── lib/ecs-fargate-stack.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── cdk.json
└── docs/
    └── detailed-design.md
```

## デプロイ前の準備

1. `tokita202603.com` ドメインを取得する
2. AWS Route 53 でパブリックホストゾーンを作成する
3. レジストラの NS レコードを Route 53 の NS に向ける

## デプロイ手順

```bash
cd cdk
npm install

# 初回のみ
npx cdk bootstrap

# デプロイ
npx cdk deploy
```

## 確認

```bash
curl https://tokita202603.com
# Hello, world!
```

## 削除

```bash
npx cdk destroy
```
