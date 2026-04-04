---
name: techstack-report
description: |
  プロジェクトのドキュメント群（設計書、要件定義書、ヒアリングシート、リポジトリ等）を読み取り、
  アーキテクチャ・技術選定、リソースサイジング、概算コスト（TCO）を分析し、
  Excel形式の報告書を生成するスキル。情報が不足する場合はユーザーと対話して補完する。
  「技術選定レポートを作って」「アーキテクチャを評価して」「サイジングして」
  「コスト見積もりして」「TCO算出して」「インフラ構成を検討して」
  「技術スタックを比較して」「クラウドの費用を見積もって」などの依頼で発火する。
  技術選定、アーキテクチャ設計、サイジング、TCO、コスト算出、インフラ構成、
  クラウド費用、見積もり、ROI分析に関する依頼があれば必ずこのスキルを使用すること。
---

# アーキテクチャ・サイジング・コスト報告書生成スキル

プロジェクトのドキュメントを分析し、技術選定の妥当性評価、リソースサイジング、
TCO（総所有コスト）算出を行い、Excel形式の報告書を出力する。
不足情報はユーザーとの対話で補完する。

## ワークフロー概要

```
Step 1: インプット収集 → Step 2: 対話による情報補完
  → Step 3: 技術トレンド調査（Web検索） → Step 4: アーキテクチャ評価
  → Step 5: サイジング算出 → Step 6: 料金調査（Web検索）
  → Step 7: TCO/ROI算出 → Step 8: ADR生成 → Step 9: Excel出力
```

---

## Step 1: インプット収集と初期分析

ユーザーが提供したドキュメントから以下を抽出する：

**プロジェクト基本情報:**
- プロジェクト名、クライアント、業界
- ビジネス要件（何を実現するか）
- 想定ユーザー規模、利用形態

**技術情報:**
- 採用予定/検討中の技術スタック
- デプロイ先（クラウド/オンプレ/ハイブリッド）
- 既存システムとの連携要件
- 非機能要件（可用性、性能、セキュリティ）

**制約情報:**
- 予算上限、スケジュール制約
- チームの技術スキル、人員数
- コンプライアンス・法規制要件

---

## Step 2: 対話による情報補完

Step 1で不足が検出された項目について、ユーザーと対話して補完する。
**一度に質問するのは最大3問まで**。優先度の高い不足情報から順に聞く。

### 対話が必要な場面と質問例

**必須情報が不足している場合（対話必須）：**

1. ユーザー規模が不明:
   「想定ユーザー数を教えてください。ピーク時の同時接続数もわかると
   サイジングの精度が上がります。（例: DAU 1,000人、ピーク同時100人）」

2. 技術スタックが未定:
   「技術スタックについて、以下のどちらに近いですか？
   A) 既に候補がある → 候補を教えてください
   B) 提案してほしい → 要件に基づき複数案を比較します」

3. 予算感が不明:
   「概算予算のレンジを教えてください。
   A) 〜100万円  B) 100〜500万円  C) 500万〜1,000万円  D) 1,000万円〜
   予算に応じてインフラ構成の推奨が変わります。」

**推奨情報が不足している場合（対話推奨）：**

4. 可用性要件:
   「サービスの稼働率目標はありますか？
   A) 99.9%（月間停止 約43分）— 一般的なWebサービス
   B) 99.95%（月間停止 約22分）— 業務系システム
   C) 99.99%（月間停止 約4分）— 基幹/金融系
   冗長構成とコストに大きく影響します。」

5. 運用体制:
   「運用フェーズの体制はどうお考えですか？
   A) 自社運用  B) MSP（マネージドサービス）委託  C) 未定」

6. システム寿命:
   「このシステムの想定利用期間は？
   A) 3年  B) 5年  C) 7年以上
   TCOの算出期間とROI計算に影響します。」

**対話不要で推定可能な場合：**
- 業界標準の非機能要件（Webアプリ→99.9%等）は推定値を使い、報告書内で「推定」と明記
- 推定した項目はExcelの「前提条件」シートにまとめる

---

## Step 3: 技術トレンド調査（Web検索による候補拡充）

技術選定の前に、Web検索でプロジェクト要件に適合しうる技術の最新動向を調査する。
ユーザーが候補を持っている場合でも、より適した代替案がないか確認する。

**調査の観点:**
- 要件（業界、規模、技術制約）に適したフレームワーク/サービスの最新比較記事
- 候補技術の最新バージョン、破壊的変更、非推奨化の有無
- 類似プロジェクトの事例・アーキテクチャ構成
- 新興サービスや料金改定（特にBaaS/PaaS/IaaS）

**検索クエリ例:**
- 「Next.js vs Nuxt vs SvelteKit comparison 2026」
- 「best BaaS for startup 2026」
- 「Supabase vs Firebase vs Appwrite comparison」
- 「serverless database comparison 2026」
- 「[業界名] system architecture best practices」

調査結果は `references/architecture-framework.md` のレイヤー別チェックリストと突合し、
候補技術リストを拡充した上でStep 4の評価に進む。

---

## Step 4: アーキテクチャ・技術選定評価

`references/architecture-framework.md` を読み込み、以下を実施する：

1. **技術スタック評価マトリクス**: 候補技術を多軸（成熟度/コミュニティ/学習コスト/スケーラビリティ/ロックインリスク/保守性/セキュリティ/コスト効率）で比較
2. **アーキテクチャパターン選定**: モノリス/モジュラーモノリス/マイクロサービス/サーバーレス/ハイブリッド等の比較と推奨
3. **ベンダーロックイン評価**: 5大回避戦略の観点でリスク判定
4. **ADR（アーキテクチャ・ディシジョン・レコード）**: 主要な技術選定をSCQA形式で記録

---

## Step 5: リソースサイジング

`references/sizing-framework.md` を読み込み、以下を算出する：

1. **コンピュートリソース**: CPU/メモリ/ストレージの必要量
2. **ネットワーク**: 帯域幅、データ転送量
3. **データベース**: ストレージ容量、IOPS、接続数
4. **その他**: CDN、キャッシュ、キュー、AI/ML推論リソース等

サイジングはユーザー規模とトラフィックパターンから算出し、
初年度/3年後/5年後の成長予測を含める。

---

## Step 6: 料金調査（Web検索）

サイジング結果に基づき、各サービスの料金をWeb検索で調査する。
`references/tco-framework.md` の料金調査チェックリストに従い、漏れなく調査すること。

**調査カテゴリ（網羅的に確認）：**

| カテゴリ | 調査対象 |
|---------|---------|
| IaaS/コンピュート | AWS EC2/ECS/Fargate/Lambda, GCP Compute/Cloud Run/Cloud Functions, Azure VM/Functions/Container Apps, OCI Compute |
| BaaS/PaaS | Supabase, Firebase, Appwrite, Neon, PlanetScale, Convex, Railway, Render, Fly.io |
| ホスティング/CDN | Vercel, Netlify, Cloudflare Pages/Workers/R2, AWS CloudFront/S3, Fastly, Akamai |
| データベース(マネージド) | AWS RDS/Aurora/DynamoDB, GCP Cloud SQL/AlloyDB/Firestore, Azure Cosmos DB, MongoDB Atlas, Upstash(Redis), Turso |
| 認証 | Supabase Auth, Auth0/Okta, Clerk, Firebase Auth, AWS Cognito, Stytch, WorkOS |
| メール/通知 | AWS SES, SendGrid, Resend, Postmark, Mailgun, Firebase Cloud Messaging, OneSignal |
| 監視/APM | Datadog, Sentry, New Relic, Grafana Cloud, AWS CloudWatch, GCP Cloud Monitoring, Betterstack |
| 検索 | Algolia, Meilisearch(Cloud), Typesense(Cloud), AWS OpenSearch, Elasticsearch Cloud |
| ストレージ | AWS S3, GCP Cloud Storage, Azure Blob, Cloudflare R2, Backblaze B2, Wasabi |
| CMS | microCMS, Contentful, Sanity, Strapi Cloud, Newt, Hygraph |
| AI/LLM | Anthropic Claude API, OpenAI API, Google Gemini API, AWS Bedrock, Azure OpenAI, Groq, Together AI |
| CI/CD | GitHub Actions, GitLab CI, CircleCI, AWS CodePipeline, Buildkite |
| ドメイン/DNS/SSL | Cloudflare(DNS), Route53, Google Domains, お名前.com, Let's Encrypt |
| 決済 | Stripe, PayPay(API), GMOペイメント, Square |
| コミュニケーション | Twilio, SendBird, Stream |

**検索クエリの組み立て:**
- 料金ページ直接: 「[サービス名] pricing 2026」
- 比較記事: 「[サービスA] vs [サービスB] pricing comparison」
- 計算ツール: 「[サービス名] pricing calculator」

**注意:** 料金は変動するため、調査日時を明記し「参考値」として扱う。

---

## Step 7: TCO算出・ROI分析

`references/tco-framework.md` を読み込み、以下を算出する：

### TCO算出（氷山モデル）

**直接コスト（約25%）:**
- インフラ費用（月額/年額）
- ライセンス・サブスクリプション
- 開発委託費・初期構築費

**間接コスト（約75%）:**
- 運用・保守人件費
- 教育・トレーニング費
- ダウンタイム損失（想定）
- セキュリティ対策費
- 将来のアップグレード・移行費

### ROI分析

```
ROI = (期待利益 − 総TCO) ÷ 総TCO × 100%
```

期待利益が定量化困難な場合は、コスト削減効果や生産性向上の推定値を用いる。

---

## Step 8: ADR（アーキテクチャ・ディシジョン・レコード）生成

主要な技術選定（3〜5件）についてSCQA形式でADRを生成する。

```
タイトル: [結論を文にする]（例:「認証基盤はSupabase Authとする」）
ステータス: 提案

S（状況）: [現在の状況]
C（複雑化）: [判断を難しくしている要因]
Q（疑問）: [解決すべき問い]
A（答え）: [選択とその根拠・トレードオフ]
```

---

## Step 9: Excel報告書生成

xlsxスキルを活用して報告書を生成する。
出力構造の詳細は `templates/excel-structure.md` を参照すること。

**シート構成（7シート）：**
1. サマリー — 全体概要とエグゼクティブサマリー
2. 前提条件 — 対話で確認した情報と推定値の一覧
3. 技術選定マトリクス — 候補技術の多軸比較
4. サイジング — リソース算出結果と成長予測
5. コスト明細（TCO） — 直接/間接コストの内訳
6. ROI分析 — 投資対効果の算出
7. ADR — 主要な意思決定記録

---

## 重要な原則

- **調査ファースト**: 技術選定の前にWeb検索で最新動向を調査し、候補を拡充してから評価する
- **対話ファースト**: 不足情報は推測で埋めず、まず質問する。ただし質問は最大3問ずつ、具体的な選択肢を提示して回答しやすくする
- **定量化の徹底**: 「十分な」「速い」等の定性表現は排除し、数値で表現する
- **TCO氷山モデル**: 直接コスト（25%）だけでなく間接コスト（75%）まで漏れなく算出する
- **料金の鮮度**: Web検索で最新料金を取得し、調査日を明記。円換算レートも記載
- **クラウド横断比較**: 特定ベンダーに偏らず、AWS/GCP/Azure/OCI/独立系を公平に比較する
- **ロックイン警告**: ベンダー固有技術への依存がある場合は明示的に警告する
- **Excel動的設計**: 値はハードコードせずExcel数式を使い、ユーザーが前提値を変更して再計算できるようにする