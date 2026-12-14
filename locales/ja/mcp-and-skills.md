# 5つのAI Agent Skills ＆ 認証不要Remote MCP — Health Vietnam (日本語)

> Health Vietnam（healthvietnam.com）は、28の臨床診療科・健康分野、131のサブカテゴリ、961のA–Zトピック、8言語・102万ページ以上を網羅するエビデンスベースの医療健康ライブラリです。WHOアジア太平洋基準に対応した16種の無料ブラウザ完結型計算ツールと、認証不要のRemote MCPサーバー（5つのAI Agent Skills付き）を提供しています。

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Full Technical Reference (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **最終更新日:** 2026-12-14

---

## 1. Install 5 Clinical & Nutrition Agent Skills (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Or inside **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) — Evidence-based medical Q&A & red-flag triage with canonical citations.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) — HbA1c, lipid panel, CKD-EPI 2021 eGFR, FIB-4 liver fibrosis, HOMA-IR & SI ↔ mg/dL units.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) — WHO Asia-Pacific BMI/BMR/TDEE, WHtR, GLP-1 protein targets & macros.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) — Due date, VNHA/ESC blood pressure & MAP, 90-minute sleep cycles & MET zones.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) — Cross-lingual navigation across 28 specialties & 961 A–Z topics.

---

## 2. Connect Zero-Auth Remote MCP (30 Seconds)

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

- **Read-only & privacy-first:** No API key required; every answer links directly to canonical educational guides and free interactive calculators on [HealthVietnam.com](https://healthvietnam.com/en).

---

## 医療免責事項

本ディレクトリおよびHealthVietnam.comの情報は教育・情報提供のみを目的としており、医師による診断・治療・医療アドバイスに代わるものではありません。緊急時は直ちに医療機関または救急サービスへご連絡ください。

---

[← 日本語ディレクトリへ戻る](./README.md) · [全15言語マスターディレクトリ](../../README.md)
