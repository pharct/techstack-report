# アーキテクチャ・技術選定 評価フレームワーク

## 1. 技術スタック評価マトリクス

各候補技術を以下の8軸で1-5スコアリングし、総合評価する。

### 評価軸の定義

| 評価軸 | 定義 | 5点 | 1点 |
|-------|------|-----|-----|
| 成熟度 | 本番環境での実績と安定性 | 5年以上の実績、大規模事例多数 | リリース直後、実績なし |
| コミュニティ | OSS活動、ドキュメント、エコシステムの充実度 | GitHub Stars 50k+、活発なコミュニティ | ドキュメント不足、質問先なし |
| 学習コスト | チームが習得に要する期間 | チーム内に経験者あり、1週間で稼働 | 全員未経験、3ヶ月以上必要 |
| スケーラビリティ | 負荷増加への対応力 | 水平スケール容易、実績あり | スケール困難、手動対応必要 |
| ロックインリスク | 他技術への移行の容易さ | 標準規格準拠、移行容易 | 独自仕様、移行困難 |
| 保守性 | 長期的な維持管理の容易さ | 型安全、テスト容易、構造明確 | 暗黙的動作が多く変更影響が読めない |
| セキュリティ | セキュリティ機能の充実度 | 組み込みの認証/認可、脆弱性対応迅速 | セキュリティ機能なし、対応遅い |
| コスト効率 | ライセンス料・運用費の妥当性 | OSS/無料枠あり、従量課金で小規模から | 高額ライセンス、最低契約あり |

### スコアリング基準

- **4.0以上**: 推奨（積極的に採用すべき）
- **3.0-3.9**: 適切（条件付きで採用可能）
- **2.0-2.9**: 注意（リスクを認識した上で採用）
- **2.0未満**: 非推奨（代替案を検討すべき）

### 評価テーブル形式

| 技術 | 成熟度 | コミュニティ | 学習コスト | スケーラ | ロックイン | 保守性 | セキュリティ | コスト効率 | 合計 | 判定 |
|------|-------|-----------|----------|--------|----------|-------|-----------|----------|------|------|
| [候補A] | X | X | X | X | X | X | X | X | XX/40 | 推奨/適切/注意/非推奨 |

---

## 2. アーキテクチャパターン選定ガイド

プロジェクト特性に基づき最適なアーキテクチャパターンを選定する。

### パターン比較マトリクス

| パターン | 適するプロジェクト | チーム規模 | 初期コスト | 運用コスト | スケーラビリティ |
|---------|-----------------|----------|----------|----------|--------------|
| モノリス | MVP、小〜中規模、単一チーム | 1-5人 | 低 | 低〜中 | 垂直のみ |
| モジュラーモノリス | 中規模、将来分割を見据える | 3-10人 | 低〜中 | 中 | 垂直＋部分水平 |
| マイクロサービス | 大規模、複数チーム並行開発 | 10人以上 | 高 | 高 | 水平自在 |
| サーバーレス | イベント駆動、不定期ワークロード | 1-5人 | 極低 | 従量（変動大） | 自動 |
| ハイブリッド | コア＋サーバーレス拡張 | 5-15人 | 中 | 中〜高 | 柔軟 |

### 選定フローチャート

```
チーム5人以下？
  → はい: MVP/初期プロダクト？ → サーバーレス or モノリス
  → いいえ: 複数ドメイン？
    → はい: チーム10人以上？ → マイクロサービス
    → いいえ: モジュラーモノリス
```

---

## 3. ベンダーロックイン評価チェック

### 5大回避戦略の評価

各戦略について現在の設計がどの程度対策されているかを評価する。

| # | 回避戦略 | 評価観点 | 🟢対策済 | 🔴未対策 |
|---|---------|---------|---------|---------|
| 1 | マルチベンダー戦略 | 代替クラウド/サービスへの移行パスがあるか | 標準API使用、移行実績あり | 独自API/SDK依存 |
| 2 | コンポーネント型設計 | ビジネスロジックとインフラが分離されているか | アプリ層がインフラ非依存 | インフラ固有機能にロジック依存 |
| 3 | マイクロサービス/API疎結合 | 機能単位の差し替えが可能か | REST/gRPC標準API | モノリス密結合 |
| 4 | OSS/標準技術の優先 | 独自言語・クローズド仕様を回避しているか | 業界標準の言語/プロトコル | 独自DSL/プロプライエタリ |
| 5 | 出口戦略（契約） | データ所有権、解約条件が明確か | 契約に明記済 | 未検討/不明 |

### ロックインリスクレベル

- **低**: 5項目中4以上が🟢
- **中**: 5項目中2-3が🟢
- **高**: 5項目中1以下が🟢 → 報告書で警告を出す

---

## 4. ADR（アーキテクチャ・ディシジョン・レコード）テンプレート

### SCQA形式

```
## ADR-[番号]: [結論を文にする]
ステータス: 提案 | 採用 | 破棄
日付: YYYY-MM-DD

### コンテキスト（SCQA）

**S（状況）:** [現在の客観的状況]
**C（複雑化）:** [判断を困難にしている要因・制約]
**Q（疑問）:** [解決すべき問い]
**A（答え）:** [選択した結論]

### 検討した選択肢

| 選択肢 | メリット | デメリット |
|-------|---------|----------|
| [案A] | | |
| [案B] | | |
| [案C] | | |

### 決定と根拠

[選択した案とその理由を具体的に]

### トレードオフ

[この決定によって受け入れるリスクや制約]

### コスト影響

[この決定がTCOに与える影響の概算]
```

---

## 5. レイヤー別技術選定チェックリスト

プロジェクトで選定が必要な技術レイヤーの一覧。
各レイヤーで選定が済んでいるか確認し、未選定の場合は候補を提案する。
**Step 3のWeb検索で最新の選択肢を補完すること。**

### フロントエンド

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| メタフレームワーク | Next.js, Nuxt, SvelteKit, Remix, Astro, SolidStart, Qwik City | SSR/SSG/ISR対応の有無で選定 |
| SPA フレームワーク | React, Vue, Svelte, Solid, Angular, Preact, Lit | メタFWと組合せが多い |
| UIライブラリ | shadcn/ui, MUI, Chakra UI, Ant Design, Radix UI, Mantine, daisyUI, Headless UI, Ark UI | Tailwind系 vs CSS-in-JS系 |
| CSSフレームワーク | Tailwind CSS, UnoCSS, Panda CSS, vanilla-extract, CSS Modules, Styled Components, Emotion | ビルド時 vs ランタイム |
| 状態管理 | Zustand, Jotai, TanStack Query, Redux Toolkit, Pinia(Vue), Nanostores, Valtio, XState | サーバー状態はTanStack Query推奨 |
| フォーム | React Hook Form, Formik, VeeValidate(Vue), Superforms(Svelte) | バリデーション連携 |
| バリデーション | Zod, Valibot, Yup, ArkType, TypeBox | サーバー共用可能かが鍵 |
| テスト | Vitest, Jest, Playwright, Cypress, Testing Library, Storybook | E2E vs Unit vs Visual |
| ビルドツール | Vite, Turbopack, webpack, esbuild, Rspack, Biome(Lint/Format) | Viteがデファクト化 |

### バックエンド

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| 言語/ランタイム | Node.js(TypeScript), Python, Go, Rust, Java/Kotlin, Ruby, Elixir, Deno, Bun | チームスキルとエコシステムで選定 |
| Webフレームワーク | Express, Fastify, Hono, NestJS, FastAPI, Django, Gin, Echo, Fiber, Axum, Spring Boot, Rails, Phoenix | Honoはruntime-agnostic(Node/Bun/Deno/Workers)でエッジ最適。Fastifyはスキーマ最適化で高スループット |
| API設計 | REST, GraphQL(Apollo/Yoga/Pothos), gRPC, tRPC, OpenAPI | フロントとの結合度で選定 |
| ORM/データアクセス | Prisma, Drizzle, TypeORM, Knex, SQLAlchemy, GORM, Diesel, ActiveRecord | Drizzleはエッジネイティブで2-4倍高速。Prismaはエッジ利用に有料プロキシ(Accelerate)が必要 |
| タスクキュー | BullMQ, Celery, Temporal, Inngest, AWS SQS+Lambda, Cloud Tasks, Trigger.dev | ワークフロー複雑度で選定 |
| リアルタイム | WebSocket(ws/Socket.io), Supabase Realtime, Pusher, Ably, LiveKit, SSE | 双方向 vs 片方向 |

### データベース

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| RDBMS | PostgreSQL, MySQL/MariaDB, SQL Server, Oracle | PostgreSQLがOSS標準 |
| マネージドRDB | AWS RDS/Aurora, GCP Cloud SQL/AlloyDB, Azure SQL, Supabase(Postgres), Neon, PlanetScale, Turso(libSQL), CockroachDB, Xata | サーバーレス対応の有無 |
| NoSQL(ドキュメント) | MongoDB Atlas, Firestore, DynamoDB, Azure Cosmos DB, Couchbase, FaunaDB | スキーマレス要件向け |
| KVS/キャッシュ | Redis(Upstash/ElastiCache/Memorystore), Memcached, Valkey, Cloudflare KV, DynamoDB | レイテンシ要件で選定 |
| ベクトルDB | Pinecone, Weaviate, Qdrant, Milvus, pgvector(Supabase), ChromaDB | RAG/AI検索用途 |
| グラフDB | Neo4j, Amazon Neptune, ArangoDB | ナレッジグラフ用途 |
| 時系列DB | InfluxDB, TimescaleDB, Prometheus, QuestDB | IoT/メトリクス用途 |

### インフラ/ホスティング

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| IaaS | AWS, GCP, Azure, OCI(Oracle), さくらクラウド, IDCFクラウド | 国内DC要件の有無 |
| PaaS/コンテナ | AWS ECS/Fargate/App Runner, GCP Cloud Run, Azure Container Apps, Railway, Render, Fly.io, Heroku | コンテナ vs サーバーレス |
| エッジ/サーバーレス | Cloudflare Workers/Pages, Vercel, Netlify, Deno Deploy, AWS Lambda@Edge, Fastly Compute | エッジロケーション |
| コンテナオーケストレーション | Kubernetes(EKS/GKE/AKS), Docker Compose, Nomad, AWS ECS | 規模に応じて選定 |
| IaC | Terraform/OpenTofu, Pulumi, AWS CDK, SST, Ansible, CloudFormation | マルチクラウド対応 |

### セキュリティ/認証

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| 認証基盤 | Supabase Auth, Auth0/Okta, Clerk, Better Auth, SuperTokens, Firebase Auth, AWS Cognito, Stytch, WorkOS, Authjs(NextAuth), Lucia | Clerkは組織機能101org〜$1/org/月がB2B SaaSのコスト爆弾。Better Authはフレームワーク非依存の型安全認証。SuperTokensはセルフホスト可で大規模時のROI予測性が最高 |
| WAF/DDoS防御 | Cloudflare WAF, AWS WAF/Shield, Azure Front Door, Fastly | CDNとのセット |
| シークレット管理 | AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Doppler, Infisical | CI/CD連携 |
| SAST/DAST/SCA | Snyk, SonarQube, Semgrep, Dependabot, Trivy, OWASP ZAP | CI/CDに組込み |

### 監視/運用

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| APM/トレーシング | Datadog, New Relic, Sentry, Grafana Tempo, AWS X-Ray, Honeycomb, OpenTelemetry | コスト差が大きい |
| ログ管理 | Datadog Logs, Grafana Loki, AWS CloudWatch Logs, Betterstack(Logtail), Axiom | 保存期間に注意 |
| メトリクス/ダッシュボード | Grafana, Datadog, CloudWatch, GCP Cloud Monitoring | アラート設定連携 |
| インシデント管理 | PagerDuty, Opsgenie, Betterstack, Rootly, FireHydrant | オンコール体制 |
| ステータスページ | Betterstack, Atlassian Statuspage, Instatus, Cachet(OSS) | SLA対外公開用 |

### コミュニケーション/通知

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| メール送信 | AWS SES, SendGrid, Resend, Postmark, Mailgun, Brevo, turboSMTP | SESは安価だが本番サポートに月$29-100+が別途必要。Postmarkはログ保持45日と短い。turboSMTPはメール検証内蔵+24/7有人サポート |
| SMS/電話 | Twilio, Vonage, Amazon SNS, Plivo | 国際対応の有無 |
| プッシュ通知 | Firebase Cloud Messaging, OneSignal, Amazon Pinpoint, Expo Push | モバイル/Web |
| チャット埋込 | SendBird, Stream Chat, TalkJS, Intercom | リアルタイム性 |
| LINE連携 | LINE Messaging API, エルメ(L Message), Liny | 日本市場特有 |

### CMS/コンテンツ

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| ヘッドレスCMS | microCMS, Contentful, Sanity, Strapi, Newt, Hygraph, Prismic, Payload CMS, Directus | Prismicはコードファースト(Slice Machine)+Migration API。HygraphはGraphQLネイティブ+AI翻訳。SanityはContent LakeでAI一括更新に強い。Strapiはセルフホスト可 |
| ブログ/ドキュメント | WordPress(headless), Ghost, Docusaurus, Nextra, MDX | 既存資産の有無 |
| ファイルストレージ | AWS S3, GCP Cloud Storage, Azure Blob, Cloudflare R2, Backblaze B2, Wasabi, Supabase Storage | エグレス課金に注意 |
| 画像最適化 | Cloudinary, imgix, Cloudflare Images, Vercel Image Optimization, AWS CloudFront+Lambda@Edge | 変換/リサイズ |

### AI/LLM

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| 推論API | Anthropic Claude API, OpenAI API, Google Gemini API, Mistral API, Cohere, Groq, Together AI, Fireworks AI | モデル性能 vs コスト |
| オーケストレーション | LangChain, LangGraph, LlamaIndex, Haystack, Vercel AI SDK, Mastra, CrewAI, AutoGen | LangGraphは循環型ワークフロー(思考ループ)に対応。Mastraは軽量代替 |
| エージェントUI/統合 | CopilotKit, Vercel AI SDK(useChat), v0 | CopilotKitは既存ReactアプリへAIチャット/アクションを即時組込 |
| サンドボックス | E2B, Modal, Replicate | E2BはAI生成コードの安全な隔離実行。不安定なコード実行に不可欠 |
| AI検索 | Tavily, Exa, Perplexity API, SerpAPI | TavilyはLLM向けに最適化されたWeb情報取得 |
| ゲートウェイ | AWS Bedrock, Azure OpenAI, LiteLLM, OpenRouter, Portkey | マルチモデル切替 |
| ベクトル検索 | pgvector, Pinecone, Weaviate, Qdrant, ChromaDB, Milvus | RAG用途 |
| ファインチューニング | OpenAI Fine-tuning, AWS SageMaker, GCP Vertex AI, Modal, Replicate | カスタムモデル用 |

### 決済/課金

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| グローバル決済 | Stripe, Paddle, Adyen, Braintree(PayPal), Lemon Squeezy | Stripeは初期40-80k+年間維持25-40%。PaddleはMoR(法的売主代行)で納税完結、運用負荷最小 |
| 国内決済 | GMOペイメント, PAY.JP, Square, PayPay(API), LINE Pay | 日本市場 |
| サブスク管理 | Stripe Billing, Recurly, Paddle, Lemon Squeezy | SaaS課金 |

### CI/CD/DevOps

| 選定項目 | 代表的な選択肢 | 備考 |
|---------|-------------|------|
| CI/CD | GitHub Actions, GitLab CI, CircleCI, Buildkite, AWS CodePipeline, Dagger | リポジトリとの親和性 |
| アーティファクト | GitHub Packages, Docker Hub, AWS ECR, GCP Artifact Registry, Harbor | コンテナイメージ管理 |
| フィーチャーフラグ | LaunchDarkly, PostHog, Unleash(OSS), Flagsmith, ConfigCat | リリース制御 |
| ドメイン/DNS | Cloudflare, AWS Route53, Google Cloud DNS, お名前.com, ムームードメイン | DNSSEC/CDN連携 |