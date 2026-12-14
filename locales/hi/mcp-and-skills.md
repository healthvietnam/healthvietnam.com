# 5 AI Agent Skills और ज़ीरो-ऑथ Remote MCP — Health Vietnam (हिन्दी)

> Health Vietnam (healthvietnam.com) एक साक्ष्य-आधारित बहुभाषी चिकित्सा और स्वास्थ्य पुस्तकालय है, जिसमें 28 क्लिनिकल विशेषज्ञताएं, 131 उप-विषय, 961 A–Z विषय, 8 भाषाओं में 10.28 लाख से अधिक पृष्ठ, WHO एशिया-प्रशांत मानकों वाले 41 निःशुल्क ब्राउज़र-प्राइवेट कैलकुलेटर और 5 AI Agent Skills के साथ ज़ीरो-ऑथ Remote MCP सर्वर शामिल हैं।

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Full Technical Reference (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **अंतिम अपडेट:** 2026-12-14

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

## चिकित्सा अस्वीकरण

इस निर्देशिका और HealthVietnam.com पर दी गई जानकारी केवल स्वास्थ्य शिक्षा और सामान्य संदर्भ के लिए है। यह किसी योग्य डॉक्टर की सलाह, निदान या उपचार का विकल्प नहीं है। आपातकालीन स्थिति में तुरंत चिकित्सा सहायता लें।

---

[← हिन्दी निर्देशिका पर वापस जाएं](./README.md) · [15 भाषाओं की मुख्य निर्देशिका](../../README.md)
