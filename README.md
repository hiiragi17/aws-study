# aws-study

AWS インフラ(VPC / RDS / ECS / S3 など)を Rails アプリと組み合わせて学習するためのリポジトリ。

実務で使われている AWS 構成パターンを参考にしつつ、個人で再現できる最小構成で動かすことが目的。

## 構成

- `my-project/` ... 学習用 Rails アプリ本体(Phase 4 で作成)
- `docs/` ... 各 Phase の学習ログ

## 進捗

- [x] Phase 1: AWS アカウント作成 + 安全対策
- [x] Phase 2: VPC・ネットワーク構築 → [ログ](docs/phase2_learning_log.md)
- [x] Phase 3: RDS MySQL 作成 → [ログ](docs/phase3_learning_log.md)
- [ ] Phase 4: ECR + Docker イメージ作成 ← 今ここ
- [ ] Phase 5: ECS Fargate + ALB
- [ ] Phase 6: S3
- [ ] Phase 7: SQS + Worker
- [ ] Phase 8: SES
- [ ] Phase 9: DynamoDB
- [ ] Phase 10: Route 53 + ACM
- [ ] Phase 11: GitHub Actions

## ライセンス

MIT