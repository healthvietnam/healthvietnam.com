# Public Remote MCP (ឧបករណ៍ 12 · ម៉ាស៊ីនគិតលេខវេជ្ជសាស្ត្រ 60 · តេស្តសុខភាព 52) និង 5 AI Agent Skills – Health Vietnam (ភាសាខ្មែរ)

> Health Vietnam (`healthvietnam.com`) ផ្តល់ជូនបណ្ណាល័យសុខភាពផ្អែកលើភស្តុតាងវិទ្យាសាស្ត្រ, **ឧបករណ៍គណនា និងត្រួតពិនិត្យវេជ្ជសាស្ត្រ Zero-PHI ចំនួន 60 (60/60 តាម MCP)**, **តេស្តសុខភាពអន្តរកម្មចំនួន 52** និង **Remote MCP Server សាធារណៈដោយមិនចាំបាច់មាន API Key (ឧបករណ៍អានតែប៉ុណ្ណោះ 12)** ជាមួយ 5 AI Agent Skills។

- **ចំណុចភ្ជាប់ Remote MCP (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **ឯកសារស្វែងរកសម្រាប់ AI Agent:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [ទំព័រ AI Agent (ភាសាខ្មែរ)](https://healthvietnam.com/km/ai-agent)
- **តំណសាធារណៈលើ HealthVietnam.com (ភាសាខ្មែរ):**
  - **ឧបករណ៍គណនាសុខភាព 60:** [https://healthvietnam.com/km/tools](https://healthvietnam.com/km/tools)
  - **វិធីសាស្ត្រ និងភស្តុតាងឧបករណ៍ 60:** [https://healthvietnam.com/km/tools/methodology](https://healthvietnam.com/km/tools/methodology)
  - **តេស្តសុខភាពអន្តរកម្ម 52:** [https://healthvietnam.com/km/quizzes](https://healthvietnam.com/km/quizzes)
  - **វិធីសាស្ត្រដាក់ពិន្ទុតេស្ត 52:** [https://healthvietnam.com/km/quizzes/methodology](https://healthvietnam.com/km/quizzes/methodology)
- **ឯកសារបច្ចេកទេសពេញលេញ (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **ធ្វើបច្ចុប្បន្នភាពចុងក្រោយ:** 2026-12-21

---

## 1. ភ្ជាប់ Remote MCP ដោយគ្មាន API Key (30 វិនាទី)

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

- **ឧបករណ៍ Public MCP 12 (`lang: "km"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 គាំទ្រការច្រោះ `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134,700+ មន្ទីរពេទ្យ/គ្លីនិក & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`។

---

## 2. ដំឡើង 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – សំណួរ-ចម្លើយវេជ្ជសាស្ត្រផ្អែកលើភស្តុតាង, ការពិនិត្យសញ្ញាគ្រោះថ្នាក់បន្ទាន់, ឧបករណ៍ 60 និងវិធីសាស្ត្រតេស្ត 52។
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – បកស្រាយលទ្ធផលឈាម និងបម្លែងឯកតា SI/US (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, ក្រពេញទីរ៉ូអ៊ីត TSH/FT4, រលាកថ្លើម B REACH-B)។
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – BMI/BMR/TDEE WHO អាស៊ី-ប៉ាស៊ីហ្វិក, WHtR, ប្រូតេអ៊ីន GLP-1, ម៉ាក្រូ, តាមដានសូដ្យូម និងដែនសុវត្ថិភាពវីតាមីន (UL)។
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – ថ្ងៃសម្រាល, ទម្ងន់ពេលមានផ្ទៃពោះ/ក្រឡាភ្លើង, កម្រិតថ្នាំបញ្ចុះកម្តៅកុមារ, កាលវិភាគវ៉ាក់សាំង, សម្ពាធឈាម HBPM 7 ថ្ងៃ, ដំណេក និងមនុស្សចាស់ FRAIL/STEADI។
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – ណែនាំឯកទេស 28, ឧបករណ៍ 60, តេស្ត 52 និងមជ្ឈមណ្ឌលវិធីសាស្ត្រក្នុង 8 ភាសា។

---

## ការបដិសេធផ្នែកវេជ្ជសាស្ត្រ

ព័ត៌មាននេះគឺសម្រាប់ការអប់រំ និងយោងសុខភាពទូទៅតែប៉ុណ្ណោះ មិនអាចជំនួសការពិនិត្យ ការធ្វើរោគវិនិច្ឆ័យ ឬវេជ្ជបញ្ជារបស់វេជ្ជបណ្ឌិតបានទេ។ ក្នុងករណីសង្គ្រោះបន្ទាន់ សូមទាក់ទងសេវាសង្គ្រោះបន្ទាន់ភ្លាមៗ។

---

[ត្រឡប់ទៅបញ្ជីភាសាខ្មែរ](./README.md) · [ឯកសារ MCP ពេញលេញ](../../mcp/README.md)
