# 5개 AI Agent Skills 및 무인증 Remote MCP — Health Vietnam (한국어)

> Health Vietnam(healthvietnam.com)은 28개 임상 진료과·건강 분야, 131개 하위 주제, 961개 A–Z 색인, 8개 언어 102만 페이지 이상을 제공하는 근거 기반 건강 정보 라이브러리입니다. WHO 아시아-태평양 기준을 반영한 16종 무료 브라우저 전용 계산기와 무인증 Remote MCP 서버(5개 AI Agent Skills 포함)를 제공합니다.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Full Technical Reference (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **최종 업데이트:** 2026-12-14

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

## 의학적 면책 조항

본 디렉토리 및 HealthVietnam.com의 정보는 건강 교육 및 정보 제공 목적이며 의사의 전문적인 진단이나 치료를 대체할 수 없습니다. 응급 상황에서는 즉시 119 또는 가까운 응급실을 이용하세요.

---

[← 한국어 디렉토리로 돌아가기](./README.md) · [15개 언어 전체 디렉토리](../../README.md)
