# 5つのAI Agent Skills ＆ 認証不要Remote MCP（12ツール・60計算ツール・52クイズ）– Health Vietnam (日本語)

> Health Vietnam（`healthvietnam.com`）は、28の臨床診療科・健康分野、131のサブカテゴリ、961のA–Zトピックを網羅するエビデンスベースの医療健康ライブラリです。WHOアジア太平洋基準に対応した**60種の無料ブラウザ完結型臨床計算ツール（60/60 MCP対応）**、**52種のエビデンスベース健康クイズ**、そして認証不要の**Remote MCPサーバー（12個の読み取り専用ツール＋5つのAI Agent Skills）**を提供しています。

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **公開メソドロジー＆ツール一覧（英語）:** [60種の臨床計算ツール](https://healthvietnam.com/en/tools) · [60ツールの科学的根拠・計算式（Methodology）](https://healthvietnam.com/en/tools/methodology) · [52種の健康クイズ](https://healthvietnam.com/en/quizzes) · [52クイズの採点方法論（Methodology）](https://healthvietnam.com/en/quizzes/methodology)
- **8言語の公開メソドロジー直リンク:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **技術リファレンス全文（EN）:** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **最終更新日:** 2026-12-21

---

## 1. 5つの臨床・栄養AI Agent Skillsをインストール（Claude Code · Cursor · Antigravity · Codex · Windsurf）

```bash
npx skills add healthvietnam/healthvietnam.com
```

**Claude Code** での導入:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – エビデンスに基づく医療Q&A、緊急赤旗トリアージ、60計算ツール、52クイズ方法論および正規URL引用。
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c、Sampson-NIH 2020脂質、CKD-EPI 2021 eGFR、FIB-4＆FLI、HOMA-IR、CBC/ANC、甲状腺TSH/FT4、B型肝炎REACH-B、SI/US単位換算。
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHOアジア太平洋BMI/BMR/TDEE、WHtR、GLP-1タンパク質目標、マクロ栄養素、塩分トラッカー、サプリ上限量（UL）。
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – 出産予定日、妊娠体重・妊娠高血圧腎症、小児解熱薬用量、予防接種スケジュール、VNHA/ESC 7日間家庭血圧、睡眠、高齢者転倒予防。
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – 8言語にわたる28診療科・60計算ツール・52クイズ・公開メソドロジーの横断ナビゲーション。

---

## 2. 認証不要Remote MCPへの接続（12ツール・30秒）

```bash
# Claude Code
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

- **公開MCP 12ツール:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric`（60/60）, `get_clinical_methodology`（60/60）, `get_health_quiz_methodology`（52/52・`query`/`cluster`/`audience`検索対応）, `calculate_vn_salary_benefits`（10）, `search_medical_directory`（134,700+医療機関＆BHYT）, `search_healthcare_jobs`, `get_career_knowledge_graph`。
- **読み取り専用・Zero-PHI:** APIキー不要。すべての回答は [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology) の正規HTMLページおよびメソドロジー資料にリンクします。

---

## 医療免責事項

本ディレクトリおよびHealthVietnam.comの情報は教育・情報提供のみを目的としており、医師による診断・治療・医療アドバイスに代わるものではありません。緊急時は直ちに医療機関または救急サービスへご連絡ください。

---

[日本語ディレクトリへ戻る](./README.md) · [全15言語マスターディレクトリ](../../README.md)
