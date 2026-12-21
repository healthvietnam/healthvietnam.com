# Health Vietnam Agent Skills Pack (5 Clinical & Wellness Skills + 12 Public MCP Tools)

> **Installable, evidence-based health, lab-interpretation, nutrition, family wellness, and multilingual reference skills following the open `SKILL.md` specification – compatible with Claude Code, Cursor, Antigravity, Codex, Windsurf, VS Code Copilot, and OpenClaw.**

Every skill connects seamlessly to the **zero-auth, read-only Health Vietnam Remote MCP server** (`https://healthvietnam.com/mcp`, **12 tools**, **60/60 clinical calculators**, **52 interactive health quiz methodologies**) and enforces strict medical safety guardrails (WHO Asia-Pacific clinical thresholds, emergency red-flag escalation, Zero-PHI privacy, and mandatory canonical citations to localized `https://healthvietnam.com` guides & methodology dossiers).

---

## Included Skills (5)

| Skill | Folder | Best Used For | Public MCP Tools Used |
| :--- | :--- | :--- | :--- |
| **Evidence-Based Medical Q&A** | [`medical-qa-research`](./medical-qa-research/SKILL.md) | Grounded condition, symptom, medication, herb-drug interaction, cancer screening & preventive Q&A across 8 languages with red-flag triage and quiz/methodology links | `search_medical_guides`, `search_medical_hubs`, `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, `get_health_quiz_methodology`, `get_medical_knowledge_graph`, `search_medical_directory` |
| **Clinical Lab Result Interpreter** | [`lab-result-interpreter`](./lab-result-interpreter/SKILL.md) | Interpreting blood & lab reports (HbA1c, Sampson-NIH 2020 lipids, CKD-EPI 2021 eGFR, FIB-4 & Bedogni FLI, HOMA-IR/TyG, CBC/ANC, Thyroid TSH/FT4, Hepatitis B REACH-B/mPAGE-B, SI/US unit conversion) | `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, `search_medical_guides` |
| **Nutrition & Diet Planner (WHO-APAC)** | [`nutrition-and-diet-planner`](./nutrition-and-diet-planner/SKILL.md) | WHO Asia-Pacific BMI/BMR/TDEE, visceral fat WHtR, GLP-1 & fitness protein targets, daily macros, Vietnam sodium/salt tracker, supplement UL safety, diabetes plate & bone calcium | `calculate_health_metric`, `get_clinical_methodology`, `get_health_quiz_methodology`, `search_medical_guides` |
| **Maternal, Family & Heart Wellness** | [`maternal-and-family-wellness`](./maternal-and-family-wellness/SKILL.md) | Pregnancy due date, GWG & preeclampsia risk, ovulation, pediatric fever dosing, VN vaccine schedule, child BMI/milestones, VNHA/ESC 7-day HBPM blood pressure, sleep cycles, senior FRAIL/STEADI & MET zones | `calculate_health_metric`, `get_clinical_methodology`, `get_health_quiz_methodology`, `search_medical_guides` |
| **Southeast Asia 8-Language Navigator** | [`sea-multilingual-health-navigator`](./sea-multilingual-health-navigator/SKILL.md) | Navigating 28 specialties, 60 clinical calculators, 52 health quizzes, public methodology centers & A–Z directories across `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my` | `list_health_topics`, `search_medical_guides`, `search_medical_hubs`, `get_clinical_methodology`, `get_health_quiz_methodology`, `get_medical_knowledge_graph` |

---

## Localized Public Methodology Centers (8 Languages)

Always cite the public Methodology URL matching the user's language (`vi` has no prefix; `en`, `zh`, `th`, `id`, `lo`, `km`, `my` use `/<lang>`):

- **Tiếng Việt (`vi`):** [Phương pháp luận 60 Công cụ](https://healthvietnam.com/tools/methodology) · [Phương pháp luận 52 Trắc nghiệm](https://healthvietnam.com/quizzes/methodology)
- **English (`en`):** [60 Tools Methodology](https://healthvietnam.com/en/tools/methodology) · [52 Quizzes Methodology](https://healthvietnam.com/en/quizzes/methodology)
- **简体中文 (`zh`):** [60项工具方法论](https://healthvietnam.com/zh/tools/methodology) · [52项测验方法论](https://healthvietnam.com/zh/quizzes/methodology)
- **ภาษาไทย (`th`):** [ระเบียบวิธี 60 เครื่องมือ](https://healthvietnam.com/th/tools/methodology) · [ระเบียบวิธี 52 แบบทดสอบ](https://healthvietnam.com/th/quizzes/methodology)
- **Bahasa Indonesia (`id`):** [Metodologi 60 Alat](https://healthvietnam.com/id/tools/methodology) · [Metodologi 52 Kuis](https://healthvietnam.com/id/quizzes/methodology)
- **ພາສາລາວ (`lo`):** [ວິທີການ 60 ເຄື່ອງມື](https://healthvietnam.com/lo/tools/methodology) · [ວິທີການ 52 ແບບທົດສອບ](https://healthvietnam.com/lo/quizzes/methodology)
- **ភាសាខ្មែរ (`km`):** [វិធីសាស្ត្រឧបករណ៍ 60](https://healthvietnam.com/km/tools/methodology) · [វិធីសាស្ត្រតេស្ត 52](https://healthvietnam.com/km/quizzes/methodology)
- **မြန်မာဘာသာ (`my`):** [ကိရိယာ ၆၀ နည်းလမ်း](https://healthvietnam.com/my/tools/methodology) · [ဉာဏ်စမ်း ၅၂ နည်းလမ်း](https://healthvietnam.com/my/quizzes/methodology)

---

## Quick Installation (Under 30 Seconds)

### Option 1 – Universal Skills CLI (Claude Code, Cursor, Codex, Antigravity, Windsurf)
```bash
npx skills add healthvietnam/healthvietnam.com
```

### Option 2 – Claude Code Plugin Marketplace
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

### Option 3 – Manual Copy
Copy any folder from `skills/<skill-name>/` into your agent's skills directory (for example `.claude/skills/`, `.cursor/skills/`, or `.agents/skills/`) and enable the zero-auth Remote MCP server described in [`mcp/README.md`](../mcp/README.md).

---

## Medical Safety & Citation Rules Built Into Every Skill

1. **Always cite canonical HTML URLs** on `https://healthvietnam.com` matching the user's language (including per-tool `/tools/methodology/<slug>` and per-quiz `/quizzes/methodology/<slug>` links when explaining formulas or cutoffs).
2. **Never diagnose or prescribe:** Every skill treats outputs as educational support and explicitly flags urgent emergency signs (chest pain, FAST stroke symptoms, BP >= 180/120 mmHg with symptoms, severe dyspnea, anaphylaxis, neonatal fever/hypothermia, suicidal crisis) for immediate in-person emergency care.
3. **Asia-Pacific clinical accuracy:** Applies WHO WPRO Asia-Pacific cutoffs (overweight BMI >= 23.0, obesity BMI >= 25.0) alongside international standards and clarifies SI (`mmol/L`, `µmol/L`, `pmol/L`) vs conventional (`mg/dL`, `ng/dL`) units.

---

[Back to Master Directory](../README.md) · [Remote MCP Setup Guide (12 Tools)](../mcp/README.md) · [Copy-Paste Prompts](../prompts/README.md)
