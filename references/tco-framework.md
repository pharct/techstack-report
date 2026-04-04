# TCO（総所有コスト）算出フレームワーク

## 1. TCO氷山モデル — 直接コスト（25%）と間接コスト（75%）

### 直接コスト（見えやすいコスト）

| カテゴリ | 費目 | 算出方法 | 備考 |
|---------|------|---------|------|
| 初期構築 | システム開発費 | 人月 × 単価 | 要件定義〜リリースまで |
| 初期構築 | デザイン費 | 画面数 × 単価 | UI/UXデザイン |
| 初期構築 | 環境構築費 | インフラ初期設定工数 | IaC構築含む |
| 初期構築 | データ移行費 | 移行テーブル数 × 工数 | クレンジング含む |
| 月額/年額 | クラウドインフラ | サイジング結果から算出 | Web検索で最新料金取得 |
| 月額/年額 | SaaSライセンス | ユーザー数 × 単価 | 年額プランの割引も確認 |
| 月額/年額 | ドメイン/SSL | 年額固定 | 複数ドメインの場合注意 |

### 間接コスト（見えづらいコスト＝戦略的危険地帯）

| カテゴリ | 費目 | 算出方法 | 備考 |
|---------|------|---------|------|
| 人件費 | 運用・監視 | 月間工数 × 人月単価 | MSP委託の場合は委託費 |
| 人件費 | 障害対応 | 想定障害回数 × 対応工数 × 単価 | SLA基準で試算 |
| 人件費 | セキュリティ運用 | 月間工数 × 単価 | パッチ適用、監査対応 |
| 教育 | トレーニング | 対象者数 × 研修費 | 技術習得、ツール習熟 |
| 教育 | オンボーディング | 新規メンバー数 × 立上工数 × 単価 | ADR有無で大幅に変動 |
| 損失 | ダウンタイム | 年間停止時間 × 時間あたり損失額 | 稼働率目標から逆算 |
| 損失 | コミュニケーションTCO | 議論の蒸し返し回数 × 会議工数 | ADR導入で削減可能 |
| 将来 | 技術負債解消 | 負債蓄積速度 × 解消単価 | 年間開発工数の15-20% |
| 将来 | アップグレード/移行 | マイグレーション工数 | 3-5年ごとに発生 |
| 廃棄 | データ移行/システム撤去 | 移行先への切替工数 | 出口戦略の一環 |

---

## 2. 人月単価の参考値

| 役割 | 月額単価（税別） | 備考 |
|-----|---------------|------|
| PM/PL | 100-150万円 | 経験10年以上 |
| シニアエンジニア | 80-120万円 | 技術リード |
| ミドルエンジニア | 60-80万円 | 実装主力 |
| ジュニアエンジニア | 40-60万円 | 補助 |
| デザイナー(UI/UX) | 60-100万円 | |
| インフラエンジニア | 80-120万円 | |
| 運用担当（MSP） | 30-60万円 | 部分委託の場合 |

※ 上記は日本市場の参考値。案件規模・地域・契約形態で変動する。
※ ユーザーから単価情報の提供があればそちらを優先する。

---

## 3. ROI算出ロジック

### 基本計算式

```
総TCO = 初期構築費 + (月額コスト × 12 × 年数) + 間接コスト合計
ROI = (期待利益 − 総TCO) ÷ 総TCO × 100%
```

### 期待利益の算出パターン

| パターン | 算出方法 | 適用場面 |
|---------|---------|---------|
| コスト削減型 | 現行コスト − 新システムTCO | 既存システムのリプレース |
| 売上増加型 | 新規売上 × 粗利率 | 新規事業/EC |
| 生産性向上型 | 削減時間 × 人件費単価 | 業務効率化 |
| 機会損失回避型 | 想定障害損失 × 回避確率 | 可用性向上 |

### 感度分析

ROIに影響を与える主要変数（ユーザー数、成長率、月額コスト）を
±20%変動させ、ベスト/標準/ワーストの3シナリオを提示する。

| シナリオ | ユーザー数 | 成長率 | 月額コスト | ROI |
|---------|----------|-------|----------|-----|
| ベスト | +20% | +20% | -10% | X% |
| 標準 | 基準値 | 基準値 | 基準値 | X% |
| ワースト | -20% | -20% | +20% | X% |

---

## 4. クラウドサービス別 料金調査チェックリスト

Web検索時に確認すべき料金要素。プロジェクトで使用するサービスを特定し、該当項目を漏れなく調査する。

### IaaS: AWS

| サービス | 確認項目 |
|---------|---------|
| EC2/ECS/Fargate | インスタンスタイプ別料金、Graviton(ARM)割引、Savings Plans/RI、スポット価格 |
| Lambda | 呼び出し数+実行時間+メモリ、無料枠(月100万リクエスト)、Provisioned Concurrency追加費 |
| RDS/Aurora | インスタンス+ストレージ(gp3/io2)+IOPS、Aurora Serverless v2のACU単価、リードレプリカ費 |
| S3 | ストレージクラス別(Standard/IA/Glacier)+PUT/GET+転送、Intelligent-Tiering費用 |
| CloudFront | リクエスト数+転送量+関数実行、リージョン別単価差、Security Bundle |
| SES | 送信数(EC2内無料枠あり)+受信+添付ファイル容量 |
| Cognito | MAU別(無料枠50,000)、高度なセキュリティ機能追加費 |
| SQS/SNS | リクエスト数、FIFO追加費、データ転送 |
| Secrets Manager | シークレット数+API呼び出し数 |
| CloudWatch | メトリクス数+ログ取込量+保存量+アラーム数 |

### IaaS: GCP

| サービス | 確認項目 |
|---------|---------|
| Compute Engine | マシンタイプ別、確約利用割引(CUD)、Spot VM |
| Cloud Run | vCPU秒+メモリGiB秒+リクエスト数、最小インスタンス費、無料枠 |
| Cloud Functions | 呼び出し数+コンピュート時間+ネットワーク |
| Cloud SQL/AlloyDB | vCPU+メモリ+ストレージ、AlloyDB料金体系、HA構成の追加費 |
| Cloud Storage | ストレージクラス別+オペレーション+転送、Autoclass |
| Firestore | ドキュメント読み書き+ストレージ+転送、無料枠(日次) |
| Cloud Monitoring | メトリクス取込量(無料枠150MB/月) |
| Firebase Auth | 無料(MAU無制限/電話SMS除く)、電話認証SMS費 |
| Vertex AI | モデル別推論料金(トークン単価)、トレーニング費 |

### IaaS: Azure

| サービス | 確認項目 |
|---------|---------|
| Virtual Machines | VMサイズ別、Spot/Reserved、Hybrid Benefit(Windows) |
| Container Apps | vCPU秒+メモリ+リクエスト、無料枠 |
| Functions | 実行数+実行時間、Premium Plan固定費 |
| Azure SQL | DTU vs vCoreモデル、Serverless(自動一時停止)、Hyperscale |
| Cosmos DB | RU(Request Unit)+ストレージ、Serverlessモード |
| Blob Storage | アクセス層別+オペレーション+転送 |
| Azure OpenAI | モデル別トークン単価、PTU(Provisioned Throughput) |
| Azure AD B2C | MAU別(無料枠50,000)、MFA追加費 |

### IaaS: OCI (Oracle Cloud)

| サービス | 確認項目 |
|---------|---------|
| Compute | Always Free枠(Arm 4OCPU/24GBメモリ)、Flex Shape |
| Autonomous DB | OCPU+ストレージ、Always Free(1 OCPU/20GB) |
| Object Storage | ストレージ+リクエスト+転送(10TB/月無料) |
| 特筆事項 | 永久無料枠が充実。小規模案件で有力候補 |

### BaaS/PaaS

| サービス | 確認項目 |
|---------|---------|
| Supabase | Free/Pro($25)/Team($599)/Enterprise: DB容量、Auth MAU、Storage、Edge Functions、Realtime接続数、帯域 |
| Firebase | Spark(無料)/Blaze(従量): Firestore読み書き、Auth(電話SMS)、Storage、Hosting帯域、Cloud Functions |
| Appwrite | Free/Pro($15)/Scale($599): DB容量、関数実行、Storage、帯域 |
| Neon | Free/Scale($19)/Business($69): Compute Units、ストレージ、ブランチ数、履歴保持 |
| Convex | Free/Pro($25)/Team: ドキュメント読み書き、関数コール、Storage |

### ホスティング/CDN

| サービス | 確認項目 |
|---------|---------|
| Vercel | Hobby(無料)/Pro($20/人)/Enterprise: 帯域(1TB Pro)、Serverless実行時間、ビルド時間、チーム人数 |
| Netlify | Free/Pro($19/人)/Business: 帯域(1TB Pro)、関数呼び出し、ビルド分数 |
| Cloudflare Pages/Workers | Free/Pro($5)/Business($20): Workers呼び出し(無料10万/日)、R2(無料10GB)、帯域(無制限) |
| Railway | Free($5クレジット)/Pro($5+従量): vCPU+メモリ+ネットワーク従量、スリープなし |
| Render | Free/Individual($7-)/Team: インスタンスタイプ別、帯域(100GB Free) |
| Fly.io | Free(3 shared-1x)/Pay-as-you-go: VM別、帯域(100GB無料)、Volumes |

### 認証

| サービス | 確認項目 |
|---------|---------|
| Auth0/Okta | Free(25,000MAU)/Essential($35)/Professional($240): MAU、ソーシャルログイン数、MFA、カスタムドメイン |
| Clerk | Free(10,000MAU)/Pro($25+従量)/Business: MAU超過従量、組織機能、SAML SSO |
| Stytch | Free(10,000MAU)/Pro(従量): SMS/Email OTP単価、セッション管理 |
| WorkOS | Free(1M MAU)/Enterprise: SSO接続数、Directory Sync |
| AWS Cognito | 無料(50,000MAU)+従量: 高度なセキュリティ機能($0.050/MAU) |
| Firebase Auth | 無料(MAU無制限)、電話認証のSMS費のみ課金 |

### メール/通知

| サービス | 確認項目 |
|---------|---------|
| AWS SES | $0.10/1,000通(EC2内)、受信$0.10/1,000通、添付容量 |
| SendGrid | Free(100通/日)/Essentials($19.95/50K)/Pro($89.95/100K): API/SMTP、専用IP |
| Resend | Free(3,000通/月)/Pro($20/50K通): ドメイン数、チームメンバー |
| Postmark | Free(100通/月)/$15/10K通: トランザクションメール特化、高到達率 |
| OneSignal(Push) | Free(無制限デバイス)/Growth($9): プッシュ通知、メール、SMS、In-App |

### 監視/APM

| サービス | 確認項目 |
|---------|---------|
| Datadog | Free(5ホスト)/Pro($15/ホスト)/Enterprise($23/ホスト): APM別売($31/ホスト)、ログ($0.10/GB) |
| Sentry | Free(5K errors)/Team($26/月)/Business($80/月): エラー数、Performance |
| New Relic | Free(100GB/月)/Standard($0.30/GB): データ取込量ベース、ユーザー数 |
| Grafana Cloud | Free(10Kメトリクス/50GBログ)/Pro($29/月): メトリクス+ログ+トレース |
| Betterstack | Free/Pro($25/月): Uptime監視、ログ管理、インシデント管理、ステータスページ |

### CMS

| サービス | 確認項目 |
|---------|---------|
| microCMS | Hobby(無料)/Team($49)/Business($249): API数、コンテンツ数、メンバー数、帯域 |
| Contentful | Free(5ユーザー)/Basic($300): スペース、コンテンツタイプ、API呼び出し |
| Sanity | Free(200K API CDN)/Growth($15/ユーザー): データセット、API呼び出し、帯域 |
| Newt | Free/Pro(¥4,950)/Business(¥19,800): コンテンツ数、API呼び出し、メンバー |

### AI/LLM API

| サービス | 確認項目 |
|---------|---------|
| Anthropic Claude | モデル別トークン単価(Haiku/Sonnet/Opus)、バッチAPI割引、Prompt Caching |
| OpenAI | モデル別(GPT-4o/GPT-4o mini/o3)、Fine-tuning費、Batch API割引 |
| Google Gemini | モデル別(Flash/Pro/Ultra)、Context Caching、Grounding |
| AWS Bedrock | モデル別(on-demand/provisioned)、ナレッジベース、エージェント |
| Groq | モデル別(Llama/Mixtral)、超低レイテンシ |
| Together AI | モデル別、Fine-tuning費、サーバーレス/専用 |

### 検索

| サービス | 確認項目 |
|---------|---------|
| Algolia | Free(10K検索/月)/Build($29)/Grow($49): レコード数、検索リクエスト数 |
| Meilisearch Cloud | Free(10K docs)/Pro($30): ドキュメント数、検索数、インデックスサイズ |
| Typesense Cloud | Free(2Mレコード×時間)/Pro: メモリ、vCPU |

### 決済

| サービス | 確認項目 |
|---------|---------|
| Stripe | 決済手数料3.6%(日本)、Billing追加0.5-0.8%、Connect追加、Invoice |
| PayPay API | 決済手数料(要個別見積)、初期/月額費用 |
| GMOペイメント | 決済手数料3.2-3.5%(要見積)、月額固定費、トランザクション費 |
| Square | 決済手数料3.25-3.75%(対面/オンライン)、月額無料 |

---

## 5. コスト最適化の提案パターン

報告書には該当する最適化提案を含めること。

| パターン | 削減効果 | 適用条件 |
|---------|---------|---------|
| リザーブドインスタンス | 30-60%削減 | 1-3年の安定利用が見込める場合 |
| スポットインスタンス | 60-90%削減 | バッチ処理、中断許容のワークロード |
| オートスケーリング | 変動分削減 | トラフィックに日次/週次パターンがある場合 |
| サーバーレス移行 | 低トラフィック時大幅削減 | 不定期ワークロード |
| ストレージ階層化 | 40-80%削減 | アクセス頻度の低いデータが多い場合 |
| 年額プラン | 10-20%削減 | SaaS利用が1年以上確定している場合 |
| OSS代替 | ライセンス費全額削減 | 運用工数増加とのトレードオフ |

---

## 6. 為替レート・税率の扱い

- USD建てサービスの円換算レートを明記する（調査時点のレート）
- 税抜/税込を統一する（原則：税抜で算出し、最終行で消費税を加算）
- 月額/年額の換算を明記する（月額 × 12 ≠ 年額の場合あり）