# 5 AI Agent Skills और ज़ीरो-ऑथ Remote MCP (12 टूल्स · 60 कैलकुलेटर · 52 क्विज़) – Health Vietnam (हिन्दी)

> Health Vietnam (`healthvietnam.com`) एक साक्ष्य-आधारित बहुभाषी चिकित्सा और स्वास्थ्य पुस्तकालय है, जिसमें 28 क्लिनिकल विशेषज्ञताएं, 131 उप-विषय, 961 A–Z विषय, WHO एशिया-प्रशांत मानकों वाले **60 निःशुल्क ब्राउज़र-प्राइवेट क्लिनिकल कैलकुलेटर (60/60 MCP के माध्यम से)**, **52 साक्ष्य-आधारित स्वास्थ्य क्विज़** और 5 AI Agent Skills के साथ ज़ीरो-ऑथ **Remote MCP सर्वर (12 रीड-ओनली टूल्स)** शामिल हैं।

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **सार्वजनिक कार्यप्रणाली और टूल्स लिंक (EN):** [60 क्लिनिकल कैलकुलेटर](https://healthvietnam.com/en/tools) · [60 टूल्स कार्यप्रणाली (Methodology)](https://healthvietnam.com/en/tools/methodology) · [52 स्वास्थ्य क्विज़](https://healthvietnam.com/en/quizzes) · [52 क्विज़ कार्यप्रणाली (Methodology)](https://healthvietnam.com/en/quizzes/methodology)
- **8 सक्रिय साइट भाषाओं में कार्यप्रणाली:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **पूर्ण तकनीकी संदर्भ (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **अंतिम अपडेट:** 2026-12-21

---

## 1. 5 क्लिनिकल और पोषण AI Agent Skills इंस्टॉल करें (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

या **Claude Code** में:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – साक्ष्य-आधारित चिकित्सा प्रश्नोत्तर, आपातकालीन रेड-फ्लैग जांच, 60 कैलकुलेटर, 52 क्विज़ कार्यप्रणाली और प्रामाणिक संदर्भ।
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, Sampson-NIH 2020 लिपिड, CKD-EPI 2021 eGFR, FIB-4 व FLI, HOMA-IR, CBC/ANC, थायरॉइड TSH/FT4, हेपेटाइटिस B REACH-B और SI/US यूनिट रूपांतरण।
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO एशिया-प्रशांत BMI/BMR/TDEE, WHtR, GLP-1 प्रोटीन लक्ष्य, मैक्रोज़, सोडियम ट्रैकर और सप्लीमेंट UL सुरक्षा।
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – ड्यू डेट, गर्भावस्था वजन/प्रीक्लेम्पसिया, बच्चों के बुखार की खुराक, टीकाकरण कार्यक्रम, 7-दिन HBPM रक्तचाप, नींद और वरिष्ठ स्वास्थ्य जांच।
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – 8 भाषाओं में 28 विशेषज्ञताओं, 60 कैलकुलेटर, 52 क्विज़ और सार्वजनिक कार्यप्रणाली केंद्रों का नेविगेशन।

---

## 2. ज़ीरो-ऑथ Remote MCP कनेक्ट करें (12 टूल्स · 30 सेकंड)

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

- **12 पब्लिक MCP टूल्स:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 `query`/`cluster`/`audience` फ़िल्टर के साथ), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134,700+ संस्थान व BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`।
- **रीड-ओनली और Zero-PHI:** कोई API कुंजी आवश्यक नहीं; प्रत्येक उत्तर [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology) के प्रामाणिक HTML URL और कार्यप्रणाली पृष्ठ से जुड़ता है।

---

## चिकित्सा अस्वीकरण

इस निर्देशिका और HealthVietnam.com पर दी गई जानकारी केवल स्वास्थ्य शिक्षा और सामान्य संदर्भ के लिए है। यह किसी योग्य डॉक्टर की सलाह, निदान या उपचार का विकल्प नहीं है। आपातकालीन स्थिति में तुरंत चिकित्सा सहायता लें।

---

[हिन्दी निर्देशिका पर वापस जाएं](./README.md) · [15 भाषाओं की मुख्य निर्देशिका](../../README.md)
