# 張豊 (janjan) — Web制作 × 業務自動化 × AI基盤

東京拠点のフリーランスエンジニア。**「人手でやっている業務を、毎日自動で回る仕組みに変える」** のが専門です。
AIエージェント / MCP を“使う”だけでなく **自作する側**で、ローカルLLM運用から基幹システムまで一人で回します。

🌐 **ポートフォリオ / お問い合わせ → [jeandepain.com](https://jeandepain.com)**（Jean de Pain Studio）

## できること
- **AI・自動化基盤** — Claude API / Claude Code / **MCPサーバ自作** / マルチエージェント（調査 → 敵対的検証で品質を担保）/ n8n / GAS / Playwright
- **ローカルLLM運用** — Ollama・オンデバイスRAG・PII伏字で **機密データをクラウドに出さず端末内で処理**（RTX 5070 Ti、QLoRAファインチューニング環境あり）
- **フルスタック開発** — TypeScript / React・Next.js / Astro / FastAPI(Python) / C#(.NET) / PostgreSQL（トリガ・RLS）/ Directus / Supabase / Cloudflare
- **業務ドメイン** — 請求・会計の自動化（簿記2級・電帳法・適格請求書）、医療事務 × システム、越境EC（中国OEM調達 〜 Amazon / Shopify）

## 実績（守秘のため概要）
- 🧾 **医療機器商社の月次請求を自動化** — 納品書Excel → 代理店別請求書を自動生成し、本物データと「1円一致」を実機検証。電帳法・適格請求書に対応。Python ↔ C# のクロス実装で会計精度を担保。
- 🏢 **6人規模ディーラーの基幹システム** — PostgreSQL + Directus + FastAPI + React。仕入PDF → 請求 → 照合を一気通貫、DBトリガで金額・採番を保証。
- 🏥 **クリニック向け 診療報酬算定DB** — 制度改定に追従する算定ロジックを DB 設計・実装、マルチエージェントで独立検証。
- 🤖 **Claude Code 用ツール / MCPサーバを自作** — Premiere Pro 操作の MCP、動画編集ツールキット 等。
- ♻️ **自作の業務追従システム** — 毎朝 自動収集 → 差分検知 → ダッシュボード → **失敗時の自動分類・自己回復・通知** まで常時稼働（Node + Playwright）。
- 🎙️ **議事録の自動化** — macOS(Swift / ScreenCaptureKit)でロスレス録音 → Whisper → Claude要約 → Notion。

## 設計の流儀
event-sourcing ／ code-as-config（スキーマ・権限を Git 管理）／ テストで仕様凍結（1円一致・契約テスト）／ 敵対的検証（独立実装で相互チェック）／ プライバシーファースト（機密は端末内）

## 環境 / Tooling
chezmoi（1コマンドで環境復元） ・ restic 暗号化バックアップ ・ Docker ・ Tailscale + Syncthing でマルチマシン運用

## 言語 / Languages
日本語（ネイティブ） ・ 中国語（HSK6級／中国工場とのやり取り可＝**日中ブリッジ**） ・ 英語（ビジネス）

---
📫 お仕事のご相談は **[jeandepain.com](https://jeandepain.com)** へ。
