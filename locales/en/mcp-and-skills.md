# Public Remote MCP (12 Tools · 60 Clinical Calculators · 52 Quizzes) & 5 AI Agent Skills – Health Vietnam (English)

> Health Vietnam (`healthvietnam.com`) provides an evidence-based multilingual health library, **60 Zero-PHI clinical calculators & screeners (60/60 via MCP)**, **52 interactive health quizzes** across 5 deterministic engines, the **Vietnam Medical Facility & BHYT Registry (134,700+ facilities)**, and a **zero-auth public Remote MCP server (12 read-only tools)** paired with 5 AI Agent Skills.

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [AI Agent Portal (EN)](https://healthvietnam.com/en/ai-agent)
- **Public Links on HealthVietnam.com (English):**
  - **60 Clinical Calculators:** [https://healthvietnam.com/en/tools](https://healthvietnam.com/en/tools)
  - **60 Tools Methodology & Evidence Center:** [https://healthvietnam.com/en/tools/methodology](https://healthvietnam.com/en/tools/methodology)
  - **52 Interactive Health Quizzes:** [https://healthvietnam.com/en/quizzes](https://healthvietnam.com/en/quizzes)
  - **52 Quizzes Scoring Methodology & Evidence Center:** [https://healthvietnam.com/en/quizzes/methodology](https://healthvietnam.com/en/quizzes/methodology)
- **Full Technical Reference:** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Last updated:** 2026-12-21

---

## 1. Connect Zero-Auth Remote MCP (30 Seconds)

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

- **12 Read-Only Public MCP Tools (`lang: "en"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 with `query`/`cluster`/`audience` search), `calculate_vn_salary_benefits` (10 tools), `search_medical_directory` (134,700+ facilities & 5,900+ BHYT codes), `search_healthcare_jobs`, `get_career_knowledge_graph`.

---

## 2. Install 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Evidence-based medical Q&A, emergency red-flag triage, 60 calculators & 52 quiz methodologies.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – SI/US blood test interpretation (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, Thyroid TSH/FT4, Hepatitis B REACH-B).
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO Asia-Pacific BMI/BMR/TDEE, WHtR, GLP-1 protein targets, macros, Vietnam sodium tracker & supplement UL safety.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Due date, GWG & preeclampsia, pediatric fever dosing, Vietnam vaccine schedule, VNHA/ESC 7-day HBPM blood pressure, sleep & senior FRAIL/STEADI.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Cross-lingual navigation across 28 specialties, 60 calculators, 52 quizzes & public methodology centers in 8 languages.

---

## Medical Disclaimer

Content is for educational and informational reference only and does not replace professional medical evaluation, diagnosis, or prescription. In an emergency, call local emergency services (`115` in Vietnam) immediately.

---

[Back to English Directory](./README.md) · [Full Remote MCP Setup](../../mcp/README.md)
