# AIモデル情報 総合概要
_最終更新: 2026年5月 / ファクトチェック済み / 為替レート: 1USD ≈ 158円（2026年5月参照）_

---

## このフォルダについて

各AIカテゴリの詳細レポートをマルチエージェントリサーチにより作成・検証したドキュメント群。

| ファイル | カテゴリ | 収録AI数 |
|---------|---------|---------|
| [01_LLM_チャットAI.md](01_LLM_チャットAI.md) | 大規模言語モデル・チャットAI | 8社 / 16モデル |
| [02_画像生成AI.md](02_画像生成AI.md) | 画像生成AI | 8サービス |
| [03_動画音声生成AI.md](03_動画音声生成AI.md) | 動画・音声生成AI | 動画7 / 音声6 |
| [04_コーディングAI.md](04_コーディングAI.md) | コーディング支援AI | 9サービス |
| [05_ビジネス業務AI.md](05_ビジネス業務AI.md) | ビジネス・業務向けAI | 9サービス |
| [99_検証レポート.md](99_検証レポート.md) | ファクトチェック記録 | - |

---

## カテゴリ別 主要AI一覧

### LLM・チャットAI

（2026年5月参照 / 1USD=158円）

| AI名 | 開発元 | 最大コンテキスト | 入力料金 /1Mトークン | 日本語 | 特徴 |
|------|-------|----------------|---------------------|--------|------|
| Claude Opus 4.7 | Anthropic | 200K | $5.00（約790円） | 優秀 | 最高品質・推論特化・高解像度画像対応 |
| Claude Sonnet 5.2 | Anthropic | 200K | $3.00（約474円） | 優秀 | バランス型・速度＆品質 |
| GPT-5.5 | OpenAI | 2M | $5.00（約790円） | 優秀 | 最高水準のマルチモーダル・超長文脈 |
| GPT-5.4 | OpenAI | 1M | $3.00（約474円） | 優秀 | 高性能推論・コーディング強化 |
| o3 | OpenAI | 200K | $2.00（約316円） | 優秀 | 最高水準の推論・高速化 |
| Gemini 3.1 Pro | Google | 2M | $1.50（約237円） | 優秀 | 最大コンテキスト・マルチモーダル |
| Gemini 3 Flash | Google | 1M | $0.075（約12円） | 優秀 | 超高速・低コスト |
| Grok 4.3 | xAI | 1M | $1.25（約198円） | 良好 | X/Webリアルタイム検索・動画対応 |
| Grok 4.20 | xAI | 2M | $1.50（約237円） | 良好 | 超長文脈・Web検索 |
| Grok 4.1 Fast | xAI | 131K | $0.50（約79円） | 良好 | 低コスト推論特化 |
| Llama 4 Behemoth | Meta | 1M | 無料(OSS) | 良好 | オープンソース最高峰（延期中） |
| Llama 4 Scout | Meta | 10M | 無料(OSS) | 良好 | オープンソース・超長文脈 |
| Mistral Small 4 | Mistral AI | 32K | $0.10（約16円） | 良好 | 超低コスト・推論/ビジョン/コーディング統合 |
| Command R7B | Cohere | 2M | $0.04（約6円） | 良好 | オープンソース・超低コスト |
| Perplexity Sonar Enterprise | Perplexity | - | $325/月 | 良好 | リアルタイムWeb検索・引用特化 |

---

### 画像生成AI

（2026年5月参照 / 1USD=158円）

| AI名 | 開発元 | 無料枠 | 有料最安値/月 | 商用利用 | 強み |
|------|-------|--------|-------------|---------|------|
| Midjourney v8.1 | Midjourney | なし | $10（約1,580円） | 有料プランのみ可 | v8.1で生成速度5倍・2K解像度・テキスト実用化 |
| GPT Image 2 | OpenAI | ChatGPT経由 | ChatGPT Pro $200（約31,600円） | 可（権利は利用者） | API廃止（2026年5月12日）・ChatGPT 2.0統合 |
| Stable Diffusion 4 Ultra | Stability AI | ローカル実行可 | 無料(OSS) | Community License | SD4 Ultraで95%テキスト描画精度 |
| Adobe Firefly | Adobe | Standard: $9.99 | Pro Plus: $54.99（約8,689円） | 可（著作権クリア設計） | 30+外部モデル統合（Google/Runway等） |
| Ideogram | Ideogram | あり | Plus: $9（約1,422円） | 可 | テキスト描画精度最高水準・Basic廃止 |
| FLUX.2 | Black Forest Labs | Schnell: Apache 2.0 | Pro: $9/月 | Schnellは可 | 4MP・10枚参照・ポーズコントロール |
| Imagen 4 | Google | ImageFX経由 | Gemini API $0.04/枚（約6円） | 可 | Imagen 4 Ultra GA・フォトリアリズム最高峰 |
| Leonardo AI | Leonardo AI | Essential | Ultimate: $60/月 | PAYG移行中 | Phoenix & Alchemy v4・Motion v3・3Dテクスチャ |

---

### 動画生成AI

（2026年5月参照 / 1USD=158円 / ⚠️ Sora廃止）

| AI名 | 開発元 | 最長動画 | 有料最安値/月 | 特徴 |
|------|-------|---------|-------------|------|
| Kling 3.0 | 快手 | 可変 | Standard $6.99（約1,104円） | Video Arena 1位・ELO 1,243・4K・5言語音声 |
| Seedance 2.0 | ByteDance | 不明 | 要確認 | AI Video ELO 2位・12アセット同時入力 |
| Runway ML Gen-4.5 | Runway | 10秒 | Standard $12（約1,896円） | マルチモデルハブ化・GWM-1世界モデル |
| Veo 3.1 | Google | 1080p | Lite $0.05/動画 | 3.1 Liteで低コスト・Google AI Plus $7.99 |
| Luma Ray2 | Luma AI | 可変 | Plus $30（約4,740円） | 4K対応・3段プラン再編 |
| Pika 2.5 | Pika Labs | 10秒 | Standard $8（約1,264円） | 物理ベースインタラクション追加 |
| Sora（廃止） | OpenAI | - | ❌ 廃止 | 2026年3月24日廃止・API 2026年9月24日終了 |

---

### 音声生成AI

（2026年5月参照 / 1USD=158円）

| AI名 | 種別 | 有料最安値/月 | 特徴 |
|------|------|-------------|------|
| ElevenLabs | 声クローン・TTS | Starter $5（約790円） | 声クローン精度最高・Scaleプラン新設・70言語 |
| Suno AI v5.5 | 音楽生成 | Pro $10（約1,580円） | v5.5で自分の歌声トレーニング可能（Voices機能） |
| Udio | 音楽生成 | Standard $10（約1,580円） | UMG和解・2026年Q2共同プラットフォーム |
| Adobe Podcast | 音声強調・編集 | Premium $9.99（約1,579円） | 後処理ノイズ除去・動画対応・据え置き |
| OpenAI TTS | テキスト読み上げ | API $15/100万文字（約2,370円） | 13ボイス・ストリーミング・据え置き |
| Google NotebookLM | ポッドキャスト生成 | AI Plus $7.99（約1,263円） | Ultra Tier $249.99・Video Overview・Deep Research |

---

### コーディング支援AI

（2026年5月参照 / 1USD=158円）

| AI名 | 開発元 | 無料プラン | 有料最安値/月 | 主な対応IDE | 特徴 |
|------|-------|-----------|-------------|-----------|------|
| Claude Code | Anthropic | APIトークン従量 | Pro $20（約3,160円） | ターミナル | 使用率・愛用率1位（46%）・/ultrareview機能 |
| GitHub Copilot | GitHub (MS) | あり(2K補完/月) | Pro $10→クレジット制（2026年6月〜） | VS Code / JetBrains等 | AI Credit制移行・Max $100/月新設 |
| Cursor | Anysphere | あり | Pro $20（約3,160円） | 独自IDE | Claude/GPT/Sonnet切替可・Ultra $200/月新設 |
| Windsurf 2.0 | Cognition AI | あり | Pro $20（約3,160円） | VS Code / JetBrains | Devin統合・Agent Command Center・Cognition買収 |
| JetBrains AI | JetBrains | あり | AI Pro Business $20（約3,160円） | JetBrains全製品 | Junior エージェント・GPT-5対応 |
| Google Jules | Google | あり | AI Pro 100タスク/日 | VS Code / JetBrains | 非同期タスク実行・Gemini統合 |
| Tabnine | Tabnine | あり | Agentic Platform $59（約9,322円） | 全主要IDE | Tabnine Agents・MCP対応 |
| Replit | Replit | あり | Core $25（約3,950円） | Replit (クラウド) | 料金刷新（2026年2月） |
| Amazon Q Developer | AWS | あり | Pro $19（約3,002円） | VS Code / JetBrains | AWS特化・セキュリティスキャン |

---

### ビジネス・業務向けAI

（2026年5月参照 / 1USD=158円）

| AI名 | 開発元 | 料金/ユーザー/月 | 日本語 | 主な用途 |
|------|-------|----------------|--------|---------|
| Microsoft 365 Copilot | Microsoft | Business $18（約2,844円・促販） | 優秀 | Office全製品AI化・Agent Mode搭載 |
| Notion AI | Notion | Business $20（約3,160円・カスタムエージェント従量制） | 良好 | ドキュメント作成・Workers搭載 |
| Salesforce Agentforce | Salesforce | Foundations 20万Flex Credits無料 | 良好 | CRM・Agent Orchestration・Summer 2026対応 |
| Google Workspace Gemini | Google | Starter $7（約1,106円） | 優秀 | Workspace Intelligence・Drive Projects新機能 |
| Slack AI | Slack | Pro $7.25（約1,146円・標準統合） | 良好 | チャンネル要約・アドオン廃止完了 |
| HubSpot Breeze | HubSpot | 成果課金 $0.50/会話 | 良好 | GPT-5ベース・Audit Cards搭載 |
| Zapier Agents | Zapier | Starter $19.99（約3,160円） | 良好 | Tables/Forms統合・MCPサポート |
| Dify | LangGenius | Pro $59/月（約9,322円） | 良好 | Agent Node・CoT/ToT/GoT対応 |
| Make | Make | Core $10.59（約1,673円） | 良好 | カスタムAI接続全プラン対応 |

---

## 用途別 AIツール選定ガイド

### コスト最優先（低予算・スモールスタート）
- **LLM**: Gemini 2.5 Flash（$0.075/1M）、Mistral Large 3（$0.50/1M）
- **画像生成**: Stable Diffusion（OSS無料）、Ideogram（無料枠あり）
- **動画生成**: Kling AI（無料66クレジット/日）
- **コーディング**: GitHub Copilot Free / Windsurf Free

### 品質最優先（ベストクオリティ）
- **LLM**: Claude Opus 4.7 / GPT-4.1 / o3
- **画像生成**: Midjourney v7 / Adobe Firefly 3
- **動画生成**: Google Veo 3 / Runway Gen-4.5
- **音声生成**: ElevenLabs

### 日本語・日本市場対応
- **LLM**: Claude 3.5 Sonnet / Gemini 2.5 Pro（日本語ネイティブ）
- **画像生成**: Midjourney v7（日本語プロンプト対応強化）
- **ビジネスAI**: Microsoft 365 Copilot / Google Workspace Gemini

### エンタープライズ・セキュリティ重視
- **コーディングAI**: Tabnine（オンプレ・ゼロデータ保持）
- **LLM**: Claude（Enterprise）/ Azure OpenAI Service
- **業務AI**: Microsoft 365 Copilot（SOC 2 / ISO 27001）

### 開発者・API活用
- **LLM API**: Claude API / OpenAI API / Gemini API
- **コーディング**: Claude Code / GitHub Copilot API
- **画像API**: DALL-E 3 API ($0.04/枚) / Imagen 3 API ($0.03/枚)
- **音声API**: OpenAI TTS API / ElevenLabs API

---

## AIトレンド 2025年のポイント

1. **マルチモーダル標準化**: テキスト・画像・音声・動画を1モデルで処理が当たり前に
2. **エージェント化**: 複数ツールを自律実行するAIエージェントが急拡大（Agentforce, Claude Code等）
3. **料金の急速な低下**: o3が80%値下げ、Gemini Flash超低価格化など競争激化
4. **音声×動画の統合**: Sora 2・Veo 3など動画と音声の同時生成が主流に
5. **コーディングAIの買収合戦**: Windsurf（Google→Cognition）、Jules（Windsurf人材獲得）
6. **ビジネスAIの標準統合**: Microsoft/Google/Slackが全プランにAIを標準搭載

---

_詳細情報は各カテゴリのmdファイルを参照。料金は2025年5月時点。為替レートにより円換算は変動あり。_
