# 詳細設計書 - ECS Fargate Hello World with Domain

## 1. 概要

AWS CDK を用いて ALB + ECS Fargate 構成の PHP ウェブサービスを構築する。
ドメイン `tokita202603.com` で HTTPS アクセスを提供する。

---

## 2. システム構成図

```
Internet
    |
Route 53 (tokita202603.com → ALB)
    |
ALB (HTTPS:443)
    |  ※ ACM 証明書アタッチ
    |
Target Group (HTTP:80)
   / \
Task1  Task2
(Fargate)  (Fargate)
[debian-slim + PHP]
```

---

## 3. AWS リソース一覧

### 3.1 Route 53
| 項目 | 値 |
|---|---|
| ドメイン | tokita202603.com |
| HostedZone | パブリックホストゾーン |
| レコード | A レコード (Alias → ALB) |

### 3.2 ACM (AWS Certificate Manager)
| 項目 | 値 |
|---|---|
| ドメイン | tokita202603.com |
| 検証方法 | DNS 検証 (Route 53 自動) |
| リージョン | ap-northeast-1 |

### 3.3 VPC
| 項目 | 値 |
|---|---|
| CIDR | 10.0.0.0/16 |
| AZ 数 | 2 |
| パブリックサブネット | 10.0.0.0/24, 10.0.1.0/24 |
| プライベートサブネット | 10.0.2.0/24, 10.0.3.0/24 |
| NAT Gateway | 1 つ (コスト最適化) |

### 3.4 ALB (Application Load Balancer)
| 項目 | 値 |
|---|---|
| タイプ | Internet-facing |
| サブネット | パブリックサブネット (2 AZ) |
| リスナー | HTTPS:443 (ACM 証明書) |
| HTTP→HTTPS リダイレクト | HTTP:80 → HTTPS:443 |
| ターゲットグループ | HTTP:80, ヘルスチェック `GET /` |

### 3.5 ECS クラスター
| 項目 | 値 |
|---|---|
| クラスター名 | hello-cluster |
| 起動タイプ | FARGATE |

### 3.6 ECS タスク定義
| 項目 | 値 |
|---|---|
| タスク名 | hello-task |
| CPU | 256 (.25 vCPU) |
| メモリ | 512 MB |
| ネットワークモード | awsvpc |
| コンテナ名 | hello-app |
| ベースイメージ | debian:bookworm-slim |
| インストール | php-cli, apache2 または php built-in server |
| 公開ポート | 80 |
| ログドライバー | awslogs |

#### コンテナ起動コマンド
```bash
php -S 0.0.0.0:80 -t /var/www/html
```

#### index.php
```php
<?php
echo "Hello, world!";
```

### 3.7 ECS サービス
| 項目 | 値 |
|---|---|
| サービス名 | hello-service |
| タスク数 (desired count) | 2 |
| サブネット | プライベートサブネット (2 AZ) |
| セキュリティグループ | ALB からの HTTP:80 のみ許可 |
| ロードバランサー | ALB ターゲットグループに登録 |
| ヘルスチェック猶予期間 | 60 秒 |

---

## 4. セキュリティグループ

### 4.1 ALB セキュリティグループ
| 方向 | プロトコル | ポート | ソース |
|---|---|---|---|
| Inbound | TCP | 80 | 0.0.0.0/0 |
| Inbound | TCP | 443 | 0.0.0.0/0 |
| Outbound | All | All | 0.0.0.0/0 |

### 4.2 ECS タスク セキュリティグループ
| 方向 | プロトコル | ポート | ソース |
|---|---|---|---|
| Inbound | TCP | 80 | ALB セキュリティグループ |
| Outbound | All | All | 0.0.0.0/0 |

---

## 5. IAM

### 5.1 ECS タスク実行ロール (TaskExecutionRole)
- `AmazonECSTaskExecutionRolePolicy` (マネージドポリシー)
- ECR プル権限
- CloudWatch Logs 書き込み権限

### 5.2 ECS タスクロール (TaskRole)
- 今回は特別な権限不要 (最小権限)

---

## 6. CloudWatch Logs
| 項目 | 値 |
|---|---|
| ロググループ | /ecs/hello-task |
| 保持期間 | 7 日 |

---

## 7. CDK プロジェクト構成

```
ecs_fargate_hello_with_domain/
├── PROMPT.txt
├── docs/
│   └── detailed-design.md      ← 本ドキュメント
├── cdk/
│   ├── package.json
│   ├── tsconfig.json
│   ├── cdk.json
│   └── lib/
│       └── ecs-fargate-stack.ts
└── app/
    └── Dockerfile
    └── index.php
```

---

## 8. Dockerfile 設計

```dockerfile
FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    php-cli \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html
COPY index.php .

EXPOSE 80
CMD ["php", "-S", "0.0.0.0:80", "-t", "/var/www/html"]
```

---

## 9. CDK スタック構成

CDK は TypeScript で実装する。単一スタック `EcsFargateStack` に全リソースを定義する。

### 主要 CDK コンストラクト

| コンストラクト | パッケージ |
|---|---|
| `Vpc` | `aws-cdk-lib/aws-ec2` |
| `Certificate` | `aws-cdk-lib/aws-certificatemanager` |
| `HostedZone` (lookup) | `aws-cdk-lib/aws-route53` |
| `ARecord` | `aws-cdk-lib/aws-route53` |
| `ApplicationLoadBalancer` | `aws-cdk-lib/aws-elasticloadbalancingv2` |
| `Cluster` | `aws-cdk-lib/aws-ecs` |
| `FargateTaskDefinition` | `aws-cdk-lib/aws-ecs` |
| `ContainerImage.fromAsset` | `aws-cdk-lib/aws-ecs` |
| `FargateService` | `aws-cdk-lib/aws-ecs` |
| `LogGroup` | `aws-cdk-lib/aws-logs` |

### Route 53 HostedZone の扱い
- CDK デプロイ前に Route 53 でドメイン `tokita202603.com` のパブリックホストゾーンを作成し、
  レジストラのネームサーバーを Route 53 NS レコードに向けておく必要がある。
- CDK 内では `HostedZone.fromLookup` でホストゾーンを参照し、
  ACM の DNS 検証レコードと A レコードを自動追加する。

---

## 10. デプロイ手順 (予定)

1. Route 53 でホストゾーン作成 & レジストラの NS を Route 53 に向ける
2. AWS CLI / CDK 認証情報設定
3. `cd cdk && npm install`
4. `cdk bootstrap`
5. `cdk deploy`
6. デプロイ完了後 `https://tokita202603.com` にアクセスして "Hello, world!" を確認

---

## 11. コスト概算 (月額・東京リージョン)

| リソース | 概算 |
|---|---|
| Fargate (0.25vCPU × 2 タスク × 730h) | ~$10 |
| ALB | ~$20 |
| NAT Gateway | ~$35 |
| Route 53 HostedZone | $0.50 |
| ACM | 無料 |
| CloudWatch Logs | ~$1 |
| **合計** | **~$67/月** |

> ※ NAT Gateway が最大コスト要因。コスト削減が必要な場合はプライベートサブネットを廃止し
> Fargate をパブリックサブネットに配置する構成も検討できる。

---

## 12. 制約・前提条件

- ドメイン `tokita202603.com` はあらかじめ取得済みであること
- Route 53 のホストゾーンの NS レコードがレジストラに設定済みであること
- CDK デプロイ実行環境に適切な AWS IAM 権限があること
- リージョン: `ap-northeast-1` (東京)
