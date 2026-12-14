# Health Vietnam Agent Skills Pack (5 Clinical & Wellness Skills)

> **Installable, evidence-based health, lab-interpretation, nutrition, and multilingual reference skills following the open `SKILL.md` specification — compatible with Claude Code, Cursor, Antigravity, Codex, Windsurf, VS Code Copilot, and OpenClaw.**

Every skill connects seamlessly to the **zero-auth, read-only Health Vietnam Remote MCP server** (`https://healthvietnam.com/mcp`) and enforces strict medical safety guardrails (WHO Asia-Pacific clinical thresholds, emergency red-flag escalation, and mandatory canonical citations to `https://healthvietnam.com`).

---

## Included Skills (5)

| Skill | Folder | Best Used For | MCP Tools Used |
| :--- | :--- | :--- | :--- |
| **Evidence-Based Medical Q&A** | [`medical-qa-research`](./medical-qa-research/SKILL.md) | Grounded condition, symptom, medication, and preventive care Q&A across 8 languages with canonical citations and red-flag screening | `search_medical_guides`, `get_medical_knowledge_graph` |
| **Clinical Lab Result Interpreter** | [`lab-result-interpreter`](./lab-result-interpreter/SKILL.md) | Interpreting routine blood work (HbA1c, lipids, eGFR CKD-EPI 2021, FIB-4 liver fibrosis, HOMA-IR/TyG, SI ↔ mg/dL units) | `calculate_health_metric`, `get_clinical_methodology`, `search_medical_guides` |
| **Nutrition & Diet Planner (WHO-APAC)** | [`nutrition-and-diet-planner`](./nutrition-and-diet-planner/SKILL.md) | WHO Asia-Pacific BMI/BMR/TDEE, visceral fat WHtR, GLP-1 & fitness protein targets, daily macro/fiber planning & therapeutic diets | `calculate_health_metric`, `search_medical_guides` |
| **Maternal, Sleep & Heart Wellness** | [`maternal-and-family-wellness`](./maternal-and-family-wellness/SKILL.md) | Pregnancy due date & milestones, VNHA/ESC blood pressure & MAP, 90-minute sleep cycles, hydration & MET exercise heart-rate zones | `calculate_health_metric`, `search_medical_guides` |
| **Southeast Asia 8-Language Navigator** | [`sea-multilingual-health-navigator`](./sea-multilingual-health-navigator/SKILL.md) | Navigating 28 specialties, 131 sub-specialties, and A–Z health guides in `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my` | `list_health_topics`, `search_medical_guides`, `get_medical_knowledge_graph` |

---

## Quick Installation (Under 30 Seconds)

### Option 1 — Universal Skills CLI (Claude Code, Cursor, Codex, Antigravity, Windsurf)
```bash
npx skills add healthvietnam/healthvietnam.com
```

### Option 2 — Claude Code Plugin Marketplace
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

### Option 3 — Manual Copy
Copy any folder from `skills/<skill-name>/` into your agent's skills directory (for example `.claude/skills/`, `.cursor/skills/`, or `.agents/skills/`) and enable the zero-auth Remote MCP server described in [`mcp/README.md`](../mcp/README.md).

---

## Medical Safety & Citation Rules Built Into Every Skill

1. **Always cite canonical HTML URLs** on `https://healthvietnam.com` matching the user's language so readers can inspect full clinical guides and interactive calculators directly.
2. **Never diagnose or prescribe:** Every skill treats outputs as educational support and explicitly flags urgent emergency signs (chest pain, stroke symptoms, BP ≥ 180/120 mmHg, severe dyspnea) for immediate in-person emergency care.
3. **Asia-Pacific clinical accuracy:** Applies WHO WPRO Asia-Pacific cutoffs (overweight BMI ≥ 23.0, obesity BMI ≥ 25.0) alongside international standards and clarifies SI (`mmol/L`, `µmol/L`) vs conventional (`mg/dL`) units.

---

[← Back to Master Directory](../README.md) · [Remote MCP Setup Guide](../mcp/README.md) · [Copy-Paste Prompts](../prompts/README.md)
