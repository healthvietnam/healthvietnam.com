# Health Vietnam – 60 Free Clinical Tools, 52 Health Quizzes, Open Multilingual Health Directory, 5 Agent Skills & Zero-Auth Public MCP (12 Tools)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25181432.svg)](https://doi.org/10.5281/zenodo.25181432)
[![Skills.sh](https://img.shields.io/badge/skills.sh-5%20Agent%20Skills-0f766e)](https://www.skills.sh/healthvietnam/healthvietnam.com)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-emerald.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Remote MCP](https://img.shields.io/badge/MCP-12%20Read--Only%20Tools%20%C2%B7%20Zero--Auth-047857)](https://healthvietnam.com/mcp)
[![60 Clinical Tools](https://img.shields.io/badge/Clinical%20Tools-60%20Free%20%26%20Zero--PHI-0f7a8a)](https://healthvietnam.com/en/tools)
[![52 Health Quizzes](https://img.shields.io/badge/Health%20Quizzes-52%20Evidence--Based-0f7a8a)](https://healthvietnam.com/en/quizzes)
[![60 MCP APIs](https://img.shields.io/badge/MCP%20%26%20JSON%20APIs-60%2F60%20Calculators%20%2B%2052%20Quizzes-047857)](https://healthvietnam.com/api/tools/catalog.json)

> **Health Vietnam ([healthvietnam.com](https://healthvietnam.com)) combines an open 8-language evidence-based health reference directory (28 clinical specialties, 131 sub-specialties, 961 A–Z topics, >1,028,000 pages) with 5 installable AI Agent Skills (`SKILL.md`), a zero-auth Public Remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools), 60 free browser-private clinical calculators & screeners (60/60 via MCP), and 52 evidence-based interactive health quizzes calibrated for WHO Asia-Pacific and international medical guidelines.**

- **Official Website:** [https://healthvietnam.com](https://healthvietnam.com) *(Vietnamese)* · [https://healthvietnam.com/en](https://healthvietnam.com/en) *(English)*
- **Public Methodology Centers:** [60 Tools Methodology (EN)](https://healthvietnam.com/en/tools/methodology) · [Phương pháp luận 60 Công cụ (VI)](https://healthvietnam.com/tools/methodology) · [52 Quizzes Methodology (EN)](https://healthvietnam.com/en/quizzes/methodology) · [Phương pháp luận 52 Trắc nghiệm (VI)](https://healthvietnam.com/quizzes/methodology)
- **Archival CERN DOI (Zenodo Dataset):** [https://doi.org/10.5281/zenodo.25181432](https://doi.org/10.5281/zenodo.25181432) · [Zenodo Record](https://zenodo.org/records/25181432)
- **Public Mirrors & Indexes:** [Vercel Skills.sh](https://www.skills.sh/healthvietnam/healthvietnam.com) · [Public Google Doc Guide](https://docs.google.com/document/d/e/2PACX-1vQ6sOU6cqqDWc-_QIw6gUMrlHq6Pc_UnftdP8bD7oYErHxOeHSFaORczqfe-FJFDGg4v1YuNoU2K_IT/pub) · [Public Google Sheet Directory](https://docs.google.com/spreadsheets/d/e/2PACX-1vSpJ67IeEWVDM08x79yseaA6a_kj3E3A-H_evk_8IvoMktK2pc990NVfRKDgsY7q92Qr7hqGpiDlC2T/pubhtml) · [Dev.to](https://dev.to/healthvietnam) · [Hashnode](https://healthvietnam.hashnode.dev)
- **Last Updated:** 2026-12-21
- **Languages Covered (15):** 8 live site editions (`vi`, `en`, `zh`, `km`, `lo`, `my`, `th`, `id`) + 7 global reference gateways (`ru` Русский, `pt` Português, `fr` Français, `de` Deutsch, `ja` 日本語, `ko` 한국어, `hi` हिन्दी)
- **What's Inside:**
  - **60 Free Clinical Tools Across 9 Domains ([Live Hub](https://healthvietnam.com/en/tools) · [Methodology Center](https://healthvietnam.com/en/tools/methodology)):** AHA PREVENT 2024 cardiovascular risk, CKD-EPI 2021 eGFR & KFRE, FIB-4 & Bedogni FLI liver screening, Sampson-NIH 2020 Lipid, VNHA/ESC 7-day HBPM Blood Pressure, HbA1c/HOMA-IR/CBC/Lab Units, WHO Asia-Pacific BMI/TDEE/GLP-1 Protein, Pediatric Fever Dosing, Vietnam Vaccine Schedule, Thyroid TSH/FT4, AFib CHA2DS2-VA/HAS-BLED, Hepatitis B REACH-B/mPAGE-B, Cancer Screening Navigator, Herb-Drug Interactions, Asthma/COPD, Migraine MIDAS, Osteoporosis OSTA, Prostate IPSS, Senior FRAIL/STEADI, VN Sodium Tracker, Supplement UL, UV/SPF, Dry Eye DEQ-5, Oral Risk, Pregnancy GWG/Preeclampsia, Sore Throat Centor/FeverPAIN, 16-pathway hybrid Symptom Triage, PHQ-9/GAD-7/MDQ & AUDIT-C/BAC, Vietnam BHYT 51/2024, plus zero-storage AI Lab Report OCR (**60/60 callable via Remote MCP & JSON API**)
  - **52 Interactive Health Quizzes Across 8 Clusters & 5 Deterministic Engines ([Live Hub](https://healthvietnam.com/en/quizzes) · [Quiz Methodology Center](https://healthvietnam.com/en/quizzes/methodology)):** Searchable via MCP `get_health_quiz_methodology` (`query`, `cluster`, `audience`) and Browser WebMCP `list_health_quizzes`
  - **5 Installable Agent Skills ([`skills/`](./skills/README.md)):** Medical Q&A, Lab Result Interpreter, WHO Asia-Pacific Nutrition & GLP-1 Planner, Maternal/Family/Heart Wellness, and 8-Language SEA Health Navigator (Claude Code, Cursor, Antigravity, Codex, Windsurf)
  - **Zero-Auth Public Remote MCP ([`mcp/`](./mcp/README.md)):** Public read-only Streamable HTTP server (`https://healthvietnam.com/mcp`) with **12 clinical, quiz methodology, medical directory & knowledge tools** – no API key required
  - **Curated Prompts & Cursor Rule ([`prompts/`](./prompts/README.md) · [`.cursor/rules/`](./.cursor/rules/health-vietnam-reference.mdc)):** Copy-paste clinical & nutrition prompts for ChatGPT, Claude, Perplexity, Gemini & Cursor
  - **2,235+ Structured Health Guides ([`locales/`](./locales) · [`topics/`](./topics)):** Complete 15-language coverage including native `mcp-and-skills.md` portals for all 15 languages

> **Quick Navigation:** [30-Second AI & MCP Setup](#30-second-setup-agent-skills--zero-auth-remote-mcp) · [15 Languages](#15-language-global--southeast-asia-health-directories) · [Tools Methodology](https://healthvietnam.com/en/tools/methodology) · [Quizzes Methodology](https://healthvietnam.com/en/quizzes/methodology) · [6 Thematic Hubs](#6-cross-lingual-thematic-hubs) · [28 Specialties](#28-clinical--wellness-specialties) · [Comparisons](./COMPARISONS.md) · [FAQ](./FAQ.md) · [Editorial Standards](./EDITORIAL-STANDARDS.md)

---

## 30-Second Setup: Agent Skills & Zero-Auth Remote MCP

### 1. Install All 5 Clinical & Nutrition Agent Skills
```bash
# Universal Agent Skills CLI (Claude Code, Cursor, Codex, Antigravity, Windsurf)
npx skills add healthvietnam/healthvietnam.com
```
Or inside **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

### 2. Connect the Zero-Auth Remote Health MCP Server
```bash
# Claude Code
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```
Or drop into **Cursor** (`.cursor/mcp.json`) / **VS Code** (`.vscode/mcp.json`) — see all ready-to-copy client configs and live `curl` tests in [`mcp/README.md`](./mcp/README.md):
```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

| Skill / Tool Bundle | What It Solves | Direct Link |
| :--- | :--- | :--- |
| **`medical-qa-research`** | Evidence-based symptom, condition, drug, herb-drug interaction & preventive Q&A in 8 languages with red-flag triage & canonical citations | [`skills/medical-qa-research/SKILL.md`](./skills/medical-qa-research/SKILL.md) |
| **`lab-result-interpreter`** | Routine & specialty lab interpretation (HbA1c, Sampson-NIH 2020 lipids, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, Thyroid TSH/FT4, HBV REACH-B, SI/US units) | [`skills/lab-result-interpreter/SKILL.md`](./skills/lab-result-interpreter/SKILL.md) |
| **`nutrition-and-diet-planner`** | WHO Asia-Pacific BMI/BMR/TDEE (>=23/>=25), WHtR, GLP-1 protein targets, macros, VN sodium tracker & supplement UL safety | [`skills/nutrition-and-diet-planner/SKILL.md`](./skills/nutrition-and-diet-planner/SKILL.md) |
| **`maternal-and-family-wellness`** | Due date, GWG/preeclampsia, pediatric fever dosing, VN vaccines, VNHA/ESC 7-day HBPM blood pressure, sleep & senior FRAIL/STEADI | [`skills/maternal-and-family-wellness/SKILL.md`](./skills/maternal-and-family-wellness/SKILL.md) |
| **`sea-multilingual-health-navigator`** | Cross-lingual navigation across 28 specialties, 60 tools, 52 quizzes & public methodology centers in `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my` | [`skills/sea-multilingual-health-navigator/SKILL.md`](./skills/sea-multilingual-health-navigator/SKILL.md) |
| **Zero-Auth Public Remote MCP (12 tools)** | Live read-only `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 searchable), `calculate_vn_salary_benefits`, `search_medical_directory`, `search_healthcare_jobs`, `get_career_knowledge_graph` | [`mcp/README.md`](./mcp/README.md) |
| **ChatGPT / Claude / Perplexity Prompts** | Copy-paste clinical & nutrition prompts (works without MCP) + Cursor Rule | [`prompts/README.md`](./prompts/README.md) · [`.cursor/rules/`](./.cursor/rules/health-vietnam-reference.mdc) |

---

## Why This Directory Exists

Patients, caregivers, and families across Vietnam and Southeast Asia often struggle to find medically structured, evidence-based health explanations and lab-result interpreters in their native language – especially ones calibrated to **WHO Asia-Pacific thresholds** (such as lower BMI cutoffs for Asian populations) and **hospital SI lab units** (`mmol/L`, `µmol/L`, `g/L`).

This open reference directory maps the complete editorial structure of **[HealthVietnam.com](https://healthvietnam.com)** across all 8 languages so readers and search assistants can jump straight to the exact specialty, condition, symptom guide, A–Z index, clinical calculator, quiz, or public methodology dossier they need.

| Key Metric | Verified Value (as of 2026-12-21) | Source / Direct Portal |
| :--- | :--- | :--- |
| **Total Indexed Multilingual Pages** | **1,028,809 pages** across 8 languages | [HealthVietnam.com](https://healthvietnam.com) |
| **Languages Covered** | **8 active languages** (`vi`, `en`, `zh`, `km`, `lo`, `my`, `th`, `id`) | [15-Language Table](#15-language-global--southeast-asia-health-directories) |
| **Clinical & Wellness Specialties** | **28 root specialties · 131 sub-specialties** | [Conditions & Specialties](https://healthvietnam.com/en/conditions) |
| **A–Z Indexed Topics per Language** | **961 unique topics** (663 Health A–Z + 298 Recipes & Ingredients A–Z) | [Health A–Z](https://healthvietnam.com/en/health-a-z) |
| **Free Clinical Calculators** | **60 calculators & screeners (60/60 MCP APIs)** (100% browser-private, Zero-PHI, WHO-APAC adapted) | [60 Tools Hub](https://healthvietnam.com/en/tools) · [Methodology](https://healthvietnam.com/en/tools/methodology) |
| **Interactive Health Quizzes** | **52 evidence-based quizzes (5 engines · searchable via MCP & WebMCP)** | [52 Quizzes Hub](https://healthvietnam.com/en/quizzes) · [Methodology](https://healthvietnam.com/en/quizzes/methodology) |
| **Editorial Governance & Corrections** | Honest tiered review, primary citations & public correction workflow | [About & Transparency](https://healthvietnam.com/en/pages/about) · [Contact & Corrections](https://healthvietnam.com/en/pages/contact) |

---

## 15-Language Global & Southeast Asia Health Directories

Each language directory below links directly to its localized **MCP & Skills guide** and verified canonical **HealthVietnam.com** Tools, Quizzes & Public Methodology portals:

| Language | Primary Region | Indexed Pages | Local Markdown Directory | Official Website Portals (Localized Methodology) |
| :--- | :--- | :---: | :--- | :--- |
| **Tiếng Việt** (Vietnamese) | Vietnam | 206,110 | [Directory](./locales/vi/README.md) · [MCP & Skills](./locales/vi/mcp-and-skills.md) | [Home](https://healthvietnam.com/) · [60 Tools](https://healthvietnam.com/tools) · [Tools Method](https://healthvietnam.com/tools/methodology) · [52 Quizzes](https://healthvietnam.com/quizzes) · [Quizzes Method](https://healthvietnam.com/quizzes/methodology) |
| **English** (English) | International & SEA | 206,718 | [Directory](./locales/en/README.md) · [MCP & Skills](./locales/en/mcp-and-skills.md) | [Home](https://healthvietnam.com/en) · [60 Tools](https://healthvietnam.com/en/tools) · [Tools Method](https://healthvietnam.com/en/tools/methodology) · [52 Quizzes](https://healthvietnam.com/en/quizzes) · [Quizzes Method](https://healthvietnam.com/en/quizzes/methodology) |
| **简体中文** (Chinese (Simplified)) | Greater China & SEA | 206,840 | [Directory](./locales/zh/README.md) · [MCP & Skills](./locales/zh/mcp-and-skills.md) | [Home](https://healthvietnam.com/zh) · [60 Tools](https://healthvietnam.com/zh/tools) · [Tools Method](https://healthvietnam.com/zh/tools/methodology) · [52 Quizzes](https://healthvietnam.com/zh/quizzes) · [Quizzes Method](https://healthvietnam.com/zh/quizzes/methodology) |
| **ភាសាខ្មែរ** (Khmer) | Cambodia | 203,458 | [Directory](./locales/km/README.md) · [MCP & Skills](./locales/km/mcp-and-skills.md) | [Home](https://healthvietnam.com/km) · [60 Tools](https://healthvietnam.com/km/tools) · [Tools Method](https://healthvietnam.com/km/tools/methodology) · [52 Quizzes](https://healthvietnam.com/km/quizzes) · [Quizzes Method](https://healthvietnam.com/km/quizzes/methodology) |
| **ພາສາລາວ** (Lao) | Laos | 51,422 | [Directory](./locales/lo/README.md) · [MCP & Skills](./locales/lo/mcp-and-skills.md) | [Home](https://healthvietnam.com/lo) · [60 Tools](https://healthvietnam.com/lo/tools) · [Tools Method](https://healthvietnam.com/lo/tools/methodology) · [52 Quizzes](https://healthvietnam.com/lo/quizzes) · [Quizzes Method](https://healthvietnam.com/lo/quizzes/methodology) |
| **မြန်မာဘာသာ** (Burmese) | Myanmar | 51,422 | [Directory](./locales/my/README.md) · [MCP & Skills](./locales/my/mcp-and-skills.md) | [Home](https://healthvietnam.com/my) · [60 Tools](https://healthvietnam.com/my/tools) · [Tools Method](https://healthvietnam.com/my/tools/methodology) · [52 Quizzes](https://healthvietnam.com/my/quizzes) · [Quizzes Method](https://healthvietnam.com/my/quizzes/methodology) |
| **ภาษาไทย** (Thai) | Thailand | 51,421 | [Directory](./locales/th/README.md) · [MCP & Skills](./locales/th/mcp-and-skills.md) | [Home](https://healthvietnam.com/th) · [60 Tools](https://healthvietnam.com/th/tools) · [Tools Method](https://healthvietnam.com/th/tools/methodology) · [52 Quizzes](https://healthvietnam.com/th/quizzes) · [Quizzes Method](https://healthvietnam.com/th/quizzes/methodology) |
| **Bahasa Indonesia** (Indonesian) | Indonesia | 51,418 | [Directory](./locales/id/README.md) · [MCP & Skills](./locales/id/mcp-and-skills.md) | [Home](https://healthvietnam.com/id) · [60 Tools](https://healthvietnam.com/id/tools) · [Tools Method](https://healthvietnam.com/id/tools/methodology) · [52 Quizzes](https://healthvietnam.com/id/quizzes) · [Quizzes Method](https://healthvietnam.com/id/quizzes/methodology) |
| **Русский** (Russian) | Russia, Eastern Europe & Central Asia | Global Gateway -> EN | [Directory](./locales/ru/README.md) · [MCP & Skills](./locales/ru/mcp-and-skills.md) · [FAQ](./locales/ru/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **Português** (Portuguese) | Brazil, Portugal & Lusophone World | Global Gateway -> EN | [Directory](./locales/pt/README.md) · [MCP & Skills](./locales/pt/mcp-and-skills.md) · [FAQ](./locales/pt/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **Français** (French) | France, Canada, Belgium, Switzerland & Francophonie | Global Gateway -> EN | [Directory](./locales/fr/README.md) · [MCP & Skills](./locales/fr/mcp-and-skills.md) · [FAQ](./locales/fr/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **Deutsch** (German) | Germany, Austria & Switzerland (DACH) | Global Gateway -> EN | [Directory](./locales/de/README.md) · [MCP & Skills](./locales/de/mcp-and-skills.md) · [FAQ](./locales/de/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **日本語** (Japanese) | Japan | Global Gateway -> EN | [Directory](./locales/ja/README.md) · [MCP & Skills](./locales/ja/mcp-and-skills.md) · [FAQ](./locales/ja/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **한국어** (Korean) | South Korea | Global Gateway -> EN | [Directory](./locales/ko/README.md) · [MCP & Skills](./locales/ko/mcp-and-skills.md) · [FAQ](./locales/ko/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |
| **हिन्दी** (Hindi) | India & South Asia | Global Gateway -> EN | [Directory](./locales/hi/README.md) · [MCP & Skills](./locales/hi/mcp-and-skills.md) · [FAQ](./locales/hi/faq.md) | [Home (EN)](https://healthvietnam.com/en) · [60 Tools (EN)](https://healthvietnam.com/en/tools) · [Tools Method (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Method (EN)](https://healthvietnam.com/en/quizzes/methodology) |

---

## 6 Cross-Lingual Thematic Hubs

Explore curated cross-language guides organized by the most common real-world patient & family needs:

1. **[Chronic Conditions & Lab Test Interpretation](./topics/chronic-conditions-and-lab-tests.md)** — Hypertension, diabetes & HbA1c, cholesterol/lipids, fatty liver (FIB-4), chronic kidney disease (eGFR), complete blood count (CBC), heart & vascular health.
2. **[Clinical Nutrition, Therapeutic Diets & Supplements](./topics/nutrition-diets-and-supplements.md)** — Weight management, diabetes & DASH diets, calorie/macro planning, GLP-1 protein targets, vitamins, minerals, omega-3, probiotics, and herbal safety.
3. **[Mental Health, Stress & Sleep Science](./topics/mental-health-and-sleep.md)** — Anxiety, depression, burnout, insomnia, circadian rhythm, 90-minute sleep cycles, CBT basics, and stress recovery.
4. **[Women's Health, Pregnancy & Pediatrics](./topics/women-pregnancy-and-pediatrics.md)** — Trimester-by-trimester prenatal care, due date & ovulation calculators, postpartum recovery, gynecology, and infant/child growth & vaccination.
5. **[Fitness, Dermatology & Healthy Aging](./topics/fitness-skincare-and-healthy-aging.md)** — Evidence-based strength & cardio training, heart rate zones, acne/eczema/dermatology, fall prevention, bone density, and geriatric polypharmacy safety.
6. **[Healthy Recipes, Ingredients & Southeast Asia Preventive Care](./topics/healthy-recipes-and-sea-wellness.md)** — 298 culinary & whole-food ingredient guides, infectious disease & vaccine schedules, first aid, and preventive family care across Southeast Asia.

---

## 60 Free Clinical Calculators, Risk Screeners & Lab Interpreters

> **Built for real clinical impact — 100% free, zero login, browser-private:** All **60 tools** across **9 medical domains** on [HealthVietnam.com/tools](https://healthvietnam.com/en/tools) cite peer-reviewed international & Vietnamese clinical standards (**AHA PREVENT™ 2024, WHO Asia-Pacific, CKD-EPI 2021, KDIGO 2024, VNHA/ESC 2024, ADA, EASL, GINA/GOLD, USPSTF, PHQ-9/GAD-7/MDQ, ROME IV, STRAW+10, ACOG, ISSN, MoH Vietnam**), support both **SI (`mmol/L`, `µmol/L`, `g/L`) and US (`mg/dL`)** lab units, include zero-storage **AI Lab Report OCR** on lab tools, and expose **all 60/60 tools via Zero-Auth Remote MCP & JSON API** (`MCP` tag below). Review exact formulas at [Tools Clinical Methodology](https://healthvietnam.com/en/tools/methodology) or open the [Complete Reference (`HEALTH-CALCULATORS.md`)](./HEALTH-CALCULATORS.md).

### Body & Nutrition (Thể trạng & Dinh dưỡng) — 6 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [BMI, BMR & TDEE Calculator (WHO Asia-Pacific)](./locales/en/calculators/bmi.md) · `MCP` | Calculate adult BMI with WHO Asia-Pacific cutoffs, resting metabolic rate (BMR), and total daily energy expenditure (TDEE). | [EN](https://healthvietnam.com/en/tools/bmi) · [VI](https://healthvietnam.com/tools/bmi) |
| [Protein & Muscle Retention Calculator (GLP-1 & Fitness)](./locales/en/calculators/protein.md) · `MCP` | Estimate daily and per-meal protein targets to protect lean muscle during GLP-1 therapy, weight loss, or resistance training. | [EN](https://healthvietnam.com/en/tools/protein) · [VI](https://healthvietnam.com/tools/protein) |
| [Waist-to-Height Ratio (WHtR) & Body Fat Estimator](./locales/en/calculators/waist-body-fat.md) · `MCP` | Assess central adiposity with Waist-to-Height Ratio (WHtR), WHO Asian waist cutoffs, and US Navy body fat estimation. | [EN](https://healthvietnam.com/en/tools/waist-body-fat) · [VI](https://healthvietnam.com/tools/waist-body-fat) |
| [Daily Macro & Fiber Calculator](./locales/en/calculators/macro.md) · `MCP` | Break down your daily calorie target into grams of protein, carbohydrates, healthy fats, and fiber by goal. | [EN](https://healthvietnam.com/en/tools/macro) · [VI](https://healthvietnam.com/tools/macro) |
| [Vitamin & Mineral Upper Limit (UL) & Multi-Bottle Stacker](./locales/en/calculators/supplement-dosage-ul.md) · `MCP` | Stack doses across up to 3 supplements and check against NASEM DRI and Vietnam NIN 2016 RDA and Tolerable Upper Intake Levels (UL). | [EN](https://healthvietnam.com/en/tools/supplement-dosage-ul) · [VI](https://healthvietnam.com/tools/supplement-dosage-ul) |
| [Vietnamese Daily Sodium & Hidden Salt Tracker (WHO ≤ 5g/day)](./locales/en/calculators/vn-sodium-salt-tracker.md) · `MCP` | Track daily sodium from Vietnamese condiments and dishes against WHO < 2,000 mg Na (< 5g salt) targets with practical low-sodium swaps. | [EN](https://healthvietnam.com/en/tools/vn-sodium-salt-tracker) · [VI](https://healthvietnam.com/tools/vn-sodium-salt-tracker) |

### Heart & Metabolism (Tim mạch & Chuyển hóa) — 6 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [HbA1c ↔ Average Blood Glucose (eAG) Converter](./locales/en/calculators/hba1c.md) · `MCP` | Bidirectional converter between HbA1c (%), IFCC (mmol/mol), mg/dL, and mmol/L using the clinical ADAG equation. | [EN](https://healthvietnam.com/en/tools/hba1c) · [VI](https://healthvietnam.com/tools/hba1c) |
| [Lipid Panel Analyzer (Non-HDL, TC/HDL & Friedewald LDL)](./locales/en/calculators/lipid.md) · `MCP` | Interpret Total Cholesterol, HDL, Triglycerides, Non-HDL, TC/HDL ratio, and Sampson-NIH 2020 (TG ≤ 800 mg/dL) / Friedewald LDL in mmol/L or mg/dL. | [EN](https://healthvietnam.com/en/tools/lipid) · [VI](https://healthvietnam.com/tools/lipid) |
| [Blood Pressure Category, MAP & Pulse Pressure Calculator](./locales/en/calculators/blood-pressure.md) · `MCP` | Classify systolic/diastolic blood pressure per VNHA 2022 / ESC 2024 (with 7-day HBPM ≥ 135/85 mmHg), compute MAP & pulse pressure, and flag hypertensive crisis. | [EN](https://healthvietnam.com/en/tools/blood-pressure) · [VI](https://healthvietnam.com/tools/blood-pressure) |
| [10-Year Cardiovascular Risk Calculator (AHA PREVENT™ 2024)](./locales/en/calculators/cardio-prevent.md) · `MCP` | Estimate 10-year Total CVD and ASCVD risk for adults 30–79 using the race-free AHA PREVENT™ 2024 base equations, incorporating eGFR and CKM syndrome staging. | [EN](https://healthvietnam.com/en/tools/cardio-prevent) · [VI](https://healthvietnam.com/tools/cardio-prevent) |
| [Insulin Resistance Calculator (HOMA-IR & TyG Index)](./locales/en/calculators/homa-ir.md) · `MCP` | Estimate insulin resistance with HOMA-IR (fasting insulin + glucose) or TyG Index (fasting triglycerides + glucose). | [EN](https://healthvietnam.com/en/tools/homa-ir) · [VI](https://healthvietnam.com/tools/homa-ir) |
| [Atrial Fibrillation Stroke Risk (ESC 2024 CHA₂DS₂-VA & HAS-BLED)](./locales/en/calculators/afib-stroke-cha2ds2va.md) · `MCP` | Calculate updated ESC 2024 sex-free CHA₂DS₂-VA stroke risk (0–8) alongside modifiable HAS-BLED bleeding factors. | [EN](https://healthvietnam.com/en/tools/afib-stroke-cha2ds2va) · [VI](https://healthvietnam.com/tools/afib-stroke-cha2ds2va) |

### Lab Test Interpreters (Đọc phiếu Xét nghiệm) — 5 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Lab Unit Converter (SI mmol/L, µmol/L ↔ mg/dL)](./locales/en/calculators/lab-units.md) · `MCP` | Instant two-way unit conversion for 9 common blood tests: glucose, cholesterol, triglycerides, creatinine, uric acid, urea/BUN, bilirubin, calcium, and hemoglobin. | [EN](https://healthvietnam.com/en/tools/lab-units) · [VI](https://healthvietnam.com/tools/lab-units) |
| [Kidney Function eGFR Calculator (CKD-EPI 2021)](./locales/en/calculators/egfr.md) · `MCP` | Estimate glomerular filtration rate (eGFR) using the 2021 race-free CKD-EPI creatinine equation with KDIGO G1–G5 staging. | [EN](https://healthvietnam.com/en/tools/egfr) · [VI](https://healthvietnam.com/tools/egfr) |
| [FIB-4 Liver Fibrosis Index & AST/ALT Ratio Calculator](./locales/en/calculators/fib4.md) · `MCP` | Calculate non-invasive FIB-4 liver fibrosis score (Sterling 2006), AST/ALT ratio, and Fatty Liver Index (FLI, Bedogni 2006) from age, AST, ALT, platelets, BMI, waist, GGT, and triglycerides. | [EN](https://healthvietnam.com/en/tools/fib4) · [VI](https://healthvietnam.com/tools/fib4) |
| [Basic CBC Marker Interpreter & ANC Calculator](./locales/en/calculators/cbc.md) · `MCP` | Check individual CBC markers (prioritizing your own lab's reference range) and calculate Absolute Neutrophil Count (ANC). | [EN](https://healthvietnam.com/en/tools/cbc) · [VI](https://healthvietnam.com/tools/cbc) |
| [Thyroid Lab Interpreter (TSH · FT4 · ATA Patterns & Biotin Guard)](./locales/en/calculators/thyroid-lab-interpreter.md) · `MCP` | Interpret TSH and FT4 across 7 ATA biochemical patterns with an interactive HPT axis diagram, pregnancy trimester cutoffs, and FDA Biotin warnings. | [EN](https://healthvietnam.com/en/tools/thyroid-lab-interpreter) · [VI](https://healthvietnam.com/tools/thyroid-lab-interpreter) |

### Lifestyle, Fitness & Maternity (Đời sống, Vận động & Thai sản) — 5 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Daily Hydration & 90-Minute Sleep Cycle Planner](./locales/en/calculators/sleep.md) · `MCP` | Estimate daily fluid targets by weight, exercise, and climate, plus ideal bedtimes aligned with 90-minute sleep cycles. | [EN](https://healthvietnam.com/en/tools/sleep) · [VI](https://healthvietnam.com/tools/sleep) |
| [Exercise Calories Burned (MET) & Heart Rate Zones](./locales/en/calculators/exercise-calories.md) · `MCP` | Estimate exercise calories burned using 2024 Compendium MET values plus personalized 5-zone target heart rates (Karvonen / Tanaka). | [EN](https://healthvietnam.com/en/tools/exercise-calories) · [VI](https://healthvietnam.com/tools/exercise-calories) |
| [Pregnancy Due Date & Gestational Age Calculator](./locales/en/calculators/due-date.md) · `MCP` | Estimate your due date, current gestational age (weeks + days), trimester, and key prenatal milestones via LMP, conception/IVF, or ultrasound. | [EN](https://healthvietnam.com/en/tools/due-date) · [VI](https://healthvietnam.com/tools/due-date) |
| [Ovulation & Fertile Window Calculator](./locales/en/calculators/ovulation.md) · `MCP` | Estimate your ovulation date, 6-day fertile window, and earliest pregnancy test date across your next 3 menstrual cycles. | [EN](https://healthvietnam.com/en/tools/ovulation) · [VI](https://healthvietnam.com/tools/ovulation) |
| [Gestational Weight Gain Curve & USPSTF Preeclampsia Risk Screener](./locales/en/calculators/pregnancy-weight-preeclampsia.md) · `MCP` | Plot your 40-week pregnancy weight gain curve (IOM / WHO-WPRO Asian BMI) plus USPSTF/ACOG preeclampsia screening and severe hypertension alerts. | [EN](https://healthvietnam.com/en/tools/pregnancy-weight-preeclampsia) · [VI](https://healthvietnam.com/tools/pregnancy-weight-preeclampsia) |

### Pediatrics & Child Growth (Nhi khoa & Tăng trưởng) — 4 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Child & Teen BMI and Growth Chart Calculator (WHO 0–19y)](./locales/en/calculators/child-bmi.md) · `MCP` | Compute exact WHO 2006/2007 LMS Z-scores and percentiles for BMI-for-age, height-for-age, and weight-for-age (0–19y) with preterm age correction and interactive SVG growth curve. | [EN](https://healthvietnam.com/en/tools/child-bmi) · [VI](https://healthvietnam.com/tools/child-bmi) |
| [Child Developmental Milestones (CDC 2022) & M-CHAT-R](./locales/en/calculators/child-milestones.md) · `MCP` | Track all 12 CDC 2022 developmental age bands with preterm correction, skill-regression red flags, and exact M-CHAT-R scoring (16–30m). | [EN](https://healthvietnam.com/en/tools/child-milestones) · [VI](https://healthvietnam.com/tools/child-milestones) |
| [Vietnam Personalized Immunization Schedule (2026 EPI & Voluntary)](./locales/en/calculators/vn-vaccine-schedule.md) · `MCP` | Build a personalized Vietnam EPI and voluntary vaccine timeline for children, pregnancy, adults, and seniors with live-vaccine safety checks. | [EN](https://healthvietnam.com/en/tools/vn-vaccine-schedule) · [VI](https://healthvietnam.com/tools/vn-vaccine-schedule) |
| [Pediatric Fever Weight-Based Dosing Calculator (with Dengue Safety Lock)](./locales/en/calculators/pediatric-fever-dosing.md) · `MCP` | Calculate weight-based Paracetamol and Ibuprofen doses in mg and oral-syringe mL with automatic Dengue NSAID contraindication locks. | [EN](https://healthvietnam.com/en/tools/pediatric-fever-dosing) · [VI](https://healthvietnam.com/tools/pediatric-fever-dosing) |

### Chronic Disease & Cancer Screening (Sàng lọc Bệnh mạn & Ung thư) — 16 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Type 2 Diabetes & Prediabetes Risk Test (Asia-Pacific)](./locales/en/calculators/diabetes-risk.md) · `MCP` | Assess prediabetes and type 2 diabetes risk in 60 seconds using the validated ADA/CDC (Bang 2009) score adapted with WHO Asia-Pacific BMI cutoffs (≥23) and waist screening. | [EN](https://healthvietnam.com/en/tools/diabetes-risk) · [VI](https://healthvietnam.com/tools/diabetes-risk) |
| [Chronic Kidney Disease Risk & KDIGO 2024 Matrix](./locales/en/calculators/kidney-risk.md) · `MCP` | Screen chronic kidney disease risk factors (NKF) and map eGFR & uACR onto the KDIGO 2024 CGA prognosis matrix. | [EN](https://healthvietnam.com/en/tools/kidney-risk) · [VI](https://healthvietnam.com/tools/kidney-risk) |
| [Colorectal Cancer Risk & Screening Guide (APCS + NCI)](./locales/en/calculators/colorectal-cancer-risk.md) · `MCP` | Assess colorectal cancer risk with the Asia-Pacific APCS score (Yeoh 2011), alarm-symptom gate, and FIT vs colonoscopy guidance. | [EN](https://healthvietnam.com/en/tools/colorectal-cancer-risk) · [VI](https://healthvietnam.com/tools/colorectal-cancer-risk) |
| [Irritable Bowel Syndrome (IBS) Screener (Rome IV & Bristol)](./locales/en/calculators/ibs-screening.md) · `MCP` | Screen IBS via Rome IV criteria, classify IBS-C/D/M/U by Bristol stool proportions, and flag 7 GI alarm features. | [EN](https://healthvietnam.com/en/tools/ibs-screening) · [VI](https://healthvietnam.com/tools/ibs-screening) |
| [Hearing Test Screener (HHIA-S / NIDCD) & 72h Red Flag](./locales/en/calculators/hearing-check.md) · `MCP` | Auto-scored HHIA-S (0–40) and NIDCD hearing check with an urgent 72-hour sudden hearing loss red-flag alert. | [EN](https://healthvietnam.com/en/tools/hearing-check) · [VI](https://healthvietnam.com/tools/hearing-check) |
| [Menopause Stage Map (STRAW+10) & Symptom Scale (MRS)](./locales/en/calculators/menopause-map.md) · `MCP` | Stage reproductive aging per STRAW+10, score 11 MRS symptoms across 3 domains, and screen postmenopausal bleeding red flags. | [EN](https://healthvietnam.com/en/tools/menopause-map) · [VI](https://healthvietnam.com/tools/menopause-map) |
| [Celiac Disease Risk Assessment (NICE NG20)](./locales/en/calculators/celiac-risk.md) · `MCP` | Screen GI, systemic, and autoimmune celiac indicators per NICE NG20 with an automatic false-negative gluten-free diet guard. | [EN](https://healthvietnam.com/en/tools/celiac-risk) · [VI](https://healthvietnam.com/tools/celiac-risk) |
| [Palliative Care Needs & Symptom Burden (CAPC + ESAS-r)](./locales/en/calculators/palliative-care.md) · `MCP` | Evaluate serious illness burden using CAPC criteria and 0–10 ESAS-r symptom ratings to determine when palliative care co-management can help. | [EN](https://healthvietnam.com/en/tools/palliative-care) · [VI](https://healthvietnam.com/tools/palliative-care) |
| [Dry Eye Screener (DEQ-5 TFOS) & Interactive Amsler Macular Grid](./locales/en/calculators/dry-eye-vision-screener.md) · `MCP` | Screen dry eye symptoms with the TFOS-recommended DEQ-5, mark metamorphopsia on an interactive Amsler Grid, and check ophthalmic emergency red flags. | [EN](https://healthvietnam.com/en/tools/dry-eye-vision-screener) · [VI](https://healthvietnam.com/tools/dry-eye-vision-screener) |
| [Periodontal Disease (CDC/AAP) & Dental Caries Risk Screener (ADA)](./locales/en/calculators/oral-gum-caries-risk.md) · `MCP` | Assess periodontitis risk (CDC/AAP 8-item self-report) and ADA caries risk with recall interval recommendations and facial-abscess red flags. | [EN](https://healthvietnam.com/en/tools/oral-gum-caries-risk) · [VI](https://healthvietnam.com/tools/oral-gum-caries-risk) |
| [International Prostate Symptom Score (IPSS – WHO / AUA)](./locales/en/calculators/prostate-ipss-urology.md) · `MCP` | Score the 7-item WHO/AUA IPSS (0–35) and QoL (0–6) privately in-browser with urologic red flags and PSA shared-decision prompts. | [EN](https://healthvietnam.com/en/tools/prostate-ipss-urology) · [VI](https://healthvietnam.com/tools/prostate-ipss-urology) |
| [Asian Osteoporosis Risk Calculator (OSTA) & DXA Guide](./locales/en/calculators/osteoporosis-osta-frax.md) · `MCP` | Compute the Vietnam-validated Asian OSTA index paired with IOF clinical risk factors and an interactive 2D Age × Weight risk map. | [EN](https://healthvietnam.com/en/tools/osteoporosis-osta-frax) · [VI](https://healthvietnam.com/tools/osteoporosis-osta-frax) |
| [Hepatitis B Liver Cancer (HCC) Risk Calculator (REACH-B & mPAGE-B)](./locales/en/calculators/hepatitis-b-liver-cancer.md) · `MCP` | Estimate 5-year HCC risk in Asian chronic Hepatitis B patients (untreated REACH-B or on-treatment mPAGE-B) with mandatory cirrhosis surveillance alerts. | [EN](https://healthvietnam.com/en/tools/hepatitis-b-liver-cancer) · [VI](https://healthvietnam.com/tools/hepatitis-b-liver-cancer) |
| [5-Cancer Personalized Screening Navigator (USPSTF 2024 & VN MoH)](./locales/en/calculators/cancer-screening-navigator.md) · `MCP` | Build an evidence-based screening roadmap for Breast (≥40), Cervical, Lung (LDCT), Colorectal (≥45), and Liver (HBV) cancers. | [EN](https://healthvietnam.com/en/tools/cancer-screening-navigator) · [VI](https://healthvietnam.com/tools/cancer-screening-navigator) |
| [Asthma Control (GINA 2024) & COPD Assessment (GOLD 2025 ABE)](./locales/en/calculators/asthma-copd-control.md) · `MCP` | Evaluate 4-week GINA 2024 asthma symptom control (with SABA ≥ 3 canisters/year warning) and GOLD 2025 COPD mMRC/ABE classification. | [EN](https://healthvietnam.com/en/tools/asthma-copd-control) · [VI](https://healthvietnam.com/tools/asthma-copd-control) |
| [Geriatric Screener: SARC-CalF (AWGS 2019), FRAIL & CDC STEADI Falls](./locales/en/calculators/senior-sarcf-frail-steadi.md) · `MCP` | All-in-one senior screener combining AWGS 2019 Asian SARC-CalF, Morley FRAIL scale, and CDC STEADI fall risk assessment. | [EN](https://healthvietnam.com/en/tools/senior-sarcf-frail-steadi) · [VI](https://healthvietnam.com/tools/senior-sarcf-frail-steadi) |

### Mental & Behavioral Health (Tâm thần & Hành vi) — 6 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Depression (PHQ-9), Anxiety (GAD-7) & Bipolar (MDQ) Screener](./locales/en/calculators/depression-anxiety-bipolar.md) · `MCP` | Validated PHQ-9, GAD-7, and MDQ mental health screeners running 100% privately in your browser with immediate crisis support guidance. | [EN](https://healthvietnam.com/en/tools/depression-anxiety-bipolar) · [VI](https://healthvietnam.com/tools/depression-anxiety-bipolar) |
| [Alcohol Suite: AUDIT-C, Watson BAC & 10g Standard Drinks](./locales/en/calculators/alcohol-suite.md) · `MCP` | Screen drinking patterns with AUDIT-C, convert drinks to WHO 10g units, estimate Watson (1980) TBW BAC with conservative clearance bands, and tally weekly calories & spending. | [EN](https://healthvietnam.com/en/tools/alcohol-suite) · [VI](https://healthvietnam.com/tools/alcohol-suite) |
| [Nicotine Addiction (FTND), Pack-Years & Quit Savings](./locales/en/calculators/nicotine-quit.md) · `MCP` | Measure physical nicotine dependence with the 6-item Fagerström Test (0–10), compute pack-years for USPSTF lung screening eligibility, and estimate financial savings. | [EN](https://healthvietnam.com/en/tools/nicotine-quit) · [VI](https://healthvietnam.com/tools/nicotine-quit) |
| [Early Psychosis Risk Screener (PQ-B 21-Item)](./locales/en/calculators/psychosis-screening.md) · `MCP` | Private 21-item PQ-B screening with conditional distress scoring (0–105) and transparent clinical (≥6) and public (≥24) cutoffs. | [EN](https://healthvietnam.com/en/tools/psychosis-screening) · [VI](https://healthvietnam.com/tools/psychosis-screening) |
| [Substance & Behavioral Addiction Screener (DSM-5 + CAGE-AID)](./locales/en/calculators/substance-addiction.md) · `MCP` | Evaluate 11 past-year DSM-5 criteria across alcohol, substances, or behavioral habits plus CAGE-AID and medical withdrawal safety alerts, 100% anonymous. | [EN](https://healthvietnam.com/en/tools/substance-addiction) · [VI](https://healthvietnam.com/tools/substance-addiction) |
| [Teen & Young Adult Self-Esteem Scale (Rosenberg RSES)](./locales/en/calculators/teen-self-esteem.md) · `MCP` | Validated 10-item Rosenberg Self-Esteem Scale (0–30 with exact reverse scoring) for teens and young adults, 100% browser-private. | [EN](https://healthvietnam.com/en/tools/teen-self-esteem) · [VI](https://healthvietnam.com/tools/teen-self-esteem) |

### Symptoms & Allergy Triage (Triệu chứng & Dị ứng) — 5 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Symptom Checker & 4-Tier Safety Triage (16 Pediatric & Adult Trees)](./locales/en/calculators/symptom-checker.md) · `MCP` | 16 formally verified pediatric & adult symptom triage pathways with step-1 emergency red-flag gating and safety-netting return precautions. | [EN](https://healthvietnam.com/en/tools/symptom-checker) · [VI](https://healthvietnam.com/tools/symptom-checker) |
| [7-Zone Allergy Navigator & Anaphylaxis Detector (WAO 2020)](./locales/en/calculators/allergy-navigator.md) · `MCP` | Select multiple symptoms across 7 body zones with automatic WAO 2020 multi-organ anaphylaxis alerting and condition matching. | [EN](https://healthvietnam.com/en/tools/allergy-navigator) · [VI](https://healthvietnam.com/tools/allergy-navigator) |
| [Vietnam Seasonal Disease Advisor (Flu · Dengue · RSV · HFMD)](./locales/en/calculators/seasonal-disease-advisor.md) · `MCP` | Compare Flu, Dengue, RSV, and HFMD using Vietnam's 3-region seasonal profile, optimal diagnostic test windows, and MoH hospitalization red flags. | [EN](https://healthvietnam.com/en/tools/seasonal-disease-advisor) · [VI](https://healthvietnam.com/tools/seasonal-disease-advisor) |
| [Migraine & Headache Triage (ICHD-3, SNOOP10 & MOH Counter)](./locales/en/calculators/migraine-headache-triage.md) · `MCP` | Screen SNOOP10 secondary headache emergencies, identify ICHD-3 Migraine/Cluster/Tension patterns, and detect Medication Overuse Headache (MOH). | [EN](https://healthvietnam.com/en/tools/migraine-headache-triage) · [VI](https://healthvietnam.com/tools/migraine-headache-triage) |
| [Sore Throat Strep Probability (Modified Centor / McIsaac Score)](./locales/en/calculators/sore-throat-centor.md) · `MCP` | Estimate Group A Strep pharyngitis probability via Modified Centor/McIsaac (-1 to 5) with airway red flags to prevent unnecessary antibiotics. | [EN](https://healthvietnam.com/en/tools/sore-throat-centor) · [VI](https://healthvietnam.com/tools/sore-throat-centor) |

### Clinical Nutrition & Care Utilities (Dinh dưỡng Chuyên sâu & Tiện ích Y tế) — 7 Tools

| Clinical Tool | What It Measures & Clinical Standard | Open Free |
| :--- | :--- | :--- |
| [Vietnam Health Insurance (BHYT) Contribution & Coverage Calculator](./locales/en/calculators/bhyt-calculator.md) · `MCP` | Estimate Vietnam household BHYT contributions with progressive discounts and check 3-tier hospital reimbursement, direct rare-disease routing, and 5-year co-pay caps. | [EN](https://healthvietnam.com/en/tools/bhyt-calculator) · [VI](https://healthvietnam.com/tools/bhyt-calculator) |
| [Vietnamese Calcium Intake & Bone Health Calculator (NIN / IOF)](./locales/en/calculators/calcium-bone.md) · `MCP` | Estimate daily calcium from Vietnamese foods, convert carbonate/citrate supplements to elemental calcium, and compare against NIN Vietnam & IOF targets. | [EN](https://healthvietnam.com/en/tools/calcium-bone) · [VI](https://healthvietnam.com/tools/calcium-bone) |
| [Vietnamese Diabetes Plate & Glycemic Load (GI/GL) Builder](./locales/en/calculators/diabetes-plate.md) · `MCP` | Build balanced 50/25/25 meals with Vietnamese staples & tropical fruits, calculate exact Net Carb & Glycemic Load (GL), and get practical Smart Swaps, with no login required. | [EN](https://healthvietnam.com/en/tools/diabetes-plate) · [VI](https://healthvietnam.com/tools/diabetes-plate) |
| [Doctor Visit Question Builder & Clinic Handover Sheet (AHRQ + NIA)](./locales/en/calculators/doctor-visit-prep.md) · `MCP` | Build a printable 1-page clinical handover sheet with AHRQ/NIA questions, current medications, allergies, and visit checklists, kept 100% private in your browser. | [EN](https://healthvietnam.com/en/tools/doctor-visit-prep) · [VI](https://healthvietnam.com/tools/doctor-visit-prep) |
| [Live Noise Estimator (Web Audio) & NIOSH 3 dB Safe Exposure Calculator](./locales/en/calculators/noise-exposure.md) · `MCP` | Calculate Daily Noise Dose % and 8-hour L_EX per NIOSH/WHO 3 dB exchange rules, plus an optional cross-platform live Web Audio microphone estimator. | [EN](https://healthvietnam.com/en/tools/noise-exposure) · [VI](https://healthvietnam.com/tools/noise-exposure) |
| [Fitzpatrick Skin Phototype, UV Index & AAD Sunscreen Dosage](./locales/en/calculators/uv-spf-skin-type.md) · `MCP` | Determine recommended SPF, exact AAD 2 mg/cm² dose (2-finger rule), and reapplication schedule from Fitzpatrick phototype and WHO UV index. | [EN](https://healthvietnam.com/en/tools/uv-spf-skin-type) · [VI](https://healthvietnam.com/tools/uv-spf-skin-type) |
| [Prescription Drug – Herb & Food Interaction Checker (NIH / FDA)](./locales/en/calculators/herb-drug-interaction.md) · `MCP` | Check curated high-risk interactions between prescription drug classes and common herbs/foods (Ginkgo, Ginseng, Grapefruit, Licorice, Calcium/Iron, St. John's Wort). | [EN](https://healthvietnam.com/en/tools/herb-drug-interaction) · [VI](https://healthvietnam.com/tools/herb-drug-interaction) |

---

## 52 Interactive Evidence-Based Health Quizzes (28/28 Specialties)

> **Zero login, 100% browser-private:** Health Vietnam's **52 health quizzes** span all **28 medical & wellness specialties** across **8 clinical clusters**, powered by **6 scoring engines** (`knowledge_trivia`, `lifestyle_profile`, `composite_biometric`, `persona_archetype`, `interactive_edu_game`, `clinical_screener`) with transparent rubrics, red-flag safety escalations, and primary peer-reviewed citations. Explore via [English Quizzes](https://healthvietnam.com/en/quizzes) · [Tiếng Việt](https://healthvietnam.com/quizzes) · [Quizzes Methodology (EN)](https://healthvietnam.com/en/quizzes/methodology) · [Phương pháp luận (VI)](https://healthvietnam.com/quizzes/methodology) · or query programmatically via Remote MCP `get_health_quiz_methodology`.

| Quiz Cluster | Count | Clinical & Wellness Focus | Open Free |
| :--- | :---: | :--- | :--- |
| **General Lifestyle & Daily Habits** (`general-lifestyle`) | 4 | Daily wellness, hydration, preventive checkups, stress habits | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Cardio, Metabolic & Kidney** (`cardio-metabolic-kidney`) | 7 | AHA Life's Essential 8, blood pressure, diabetes, lipids, CKD, gout | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Nutrition, Diets & Fitness** (`nutrition-fitness`) | 8 | Plate balance, protein, sodium/GI, sports hydration, bone & supplement myths | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Mental Health, Sleep & Neurology** (`mental-sleep-neuro`) | 4 | Chronotypes, sleep hygiene, burnout, anxiety, headaches, brain aging | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Digestive, Respiratory, MSK & Oncology** (`digestive-resp-ortho-onco`) | 8 | GERD/IBS, asthma/COPD, joint/back pain, cancer screening awareness, eye/ENT/dental | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Infectious Disease, Allergy & First Aid** (`infectious-allergy-firstaid`) | 12 | Dengue/flu/RSV triage, vaccines, food/skin allergies, emergency first aid | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Women's, Men's, Pregnancy, Pediatric & Senior Care** (`life-stages`) | 8 | Prenatal milestones, menopause, parenting, men's health, healthy aging & fall safety | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |
| **Digital Health & Screen Ergonomics** (`digital-health`) | 1 | Screen eye strain, posture, health literacy, misinformation defense | [EN](https://healthvietnam.com/en/quizzes) · [VI](https://healthvietnam.com/quizzes) |

---
## 28 Clinical & Wellness Specialties

| Specialty (English / Tiếng Việt) | Guides per Language | Key Sub-Specialties | Official Web Hub |
| :--- | :---: | :--- | :--- |
| [Heart & Blood Pressure](./locales/en/categories/tim-mach/README.md) / [Tim mạch & huyết áp](./locales/vi/categories/tim-mach/README.md) | 11,577 | Blood Pressure & Cholesterol, Heart Disease & Heart Failure, Arrhythmia & Vascular Health | [EN](https://healthvietnam.com/en/heart-blood-pressure) · [VI](https://healthvietnam.com/tim-mach) |
| [Diabetes & Endocrinology](./locales/en/categories/tieu-duong-noi-tiet/README.md) / [Tiểu đường & nội tiết](./locales/vi/categories/tieu-duong-noi-tiet/README.md) | 6,929 | Diabetes (Type 1, 2 & Gestational), Thyroid & Endocrine Disorders | [EN](https://healthvietnam.com/en/diabetes-endocrinology) · [VI](https://healthvietnam.com/tieu-duong-noi-tiet) |
| [Digestive & Liver Health](./locales/en/categories/tieu-hoa-gan-mat/README.md) / [Tiêu hóa, gan mật](./locales/vi/categories/tieu-hoa-gan-mat/README.md) | 13,080 | Stomach & Esophagus, Bowel & Colon Conditions, Liver, Gallbladder & Pancreas (+1) | [EN](https://healthvietnam.com/en/digestive-liver-health) · [VI](https://healthvietnam.com/tieu-hoa-gan-mat) |
| [Respiratory Health](./locales/en/categories/ho-hap/README.md) / [Hô hấp](./locales/vi/categories/ho-hap/README.md) | 6,680 | COPD, Cystic Fibrosis, Asthma (+3) | [EN](https://healthvietnam.com/en/respiratory-health) · [VI](https://healthvietnam.com/ho-hap) |
| [Kidney & Urinary Health](./locales/en/categories/than-tiet-nieu/README.md) / [Thận & tiết niệu](./locales/vi/categories/than-tiet-nieu/README.md) | 4,540 | Peyronie’s Disease, Chronic Kidney Disease, Urinary Tract Infections (+3) | [EN](https://healthvietnam.com/en/kidney-urinary-health) · [VI](https://healthvietnam.com/than-tiet-nieu) |
| [Bones, Joints & Muscles](./locales/en/categories/xuong-khop/README.md) / [Xương khớp & cơ](./locales/vi/categories/xuong-khop/README.md) | 11,428 | Leg, Foot & Ankle, Hip & Knee, Orthopedic Surgery (+3) | [EN](https://healthvietnam.com/en/bones-joints-muscles) · [VI](https://healthvietnam.com/xuong-khop) |
| [Brain & Nervous System](./locales/en/categories/than-kinh/README.md) / [Thần kinh](./locales/vi/categories/than-kinh/README.md) | 7,650 | Headache & Migraine, Alzheimer's, Parkinson's & Memory, Stroke, Epilepsy & Brain Injury (+1) | [EN](https://healthvietnam.com/en/brain-nervous-system) · [VI](https://healthvietnam.com/than-kinh) |
| [Mental Health & Sleep](./locales/en/categories/tam-ly-giac-ngu/README.md) / [Sức khỏe tinh thần & giấc ngủ](./locales/vi/categories/tam-ly-giac-ngu/README.md) | 12,978 | Anxiety, Sleep Disorders, ADHD (+3) | [EN](https://healthvietnam.com/en/mental-health-sleep) · [VI](https://healthvietnam.com/tam-ly-giac-ngu) |
| [Cancer](./locales/en/categories/ung-thu/README.md) / [Ung thư](./locales/vi/categories/ung-thu/README.md) | 8,991 | Breast Cancer, Lung Cancer, Liver & GI Cancer (+3) | [EN](https://healthvietnam.com/en/cancer) · [VI](https://healthvietnam.com/ung-thu) |
| [Eye Health](./locales/en/categories/mat/README.md) / [Mắt](./locales/vi/categories/mat/README.md) | 5,058 | Glaucoma, Cataracts, More Eye Issues & Safety (+3) | [EN](https://healthvietnam.com/en/eye-health) · [VI](https://healthvietnam.com/mat) |
| [Ear, Nose & Throat](./locales/en/categories/tai-mui-hong/README.md) / [Tai mũi họng](./locales/vi/categories/tai-mui-hong/README.md) | 4,941 | ENT Disorders, Pediatric ENT Disorders, Thrush (+3) | [EN](https://healthvietnam.com/en/ear-nose-throat) · [VI](https://healthvietnam.com/tai-mui-hong) |
| [Dental Health](./locales/en/categories/rang-ham-mat/README.md) / [Răng hàm mặt](./locales/vi/categories/rang-ham-mat/README.md) | 4,975 | Dental Conditions, Orthodontics, Pediatric Dentistry (+2) | [EN](https://healthvietnam.com/en/dental-health) · [VI](https://healthvietnam.com/rang-ham-mat) |
| [Skin & Beauty](./locales/en/categories/da-lieu-lam-dep/README.md) / [Da liễu & làm đẹp](./locales/vi/categories/da-lieu-lam-dep/README.md) | 16,310 | Skin Conditions, Hair, Scalp & Nails, Skincare & Beauty | [EN](https://healthvietnam.com/en/skin-beauty) · [VI](https://healthvietnam.com/da-lieu-lam-dep) |
| [Women's Health](./locales/en/categories/phu-khoa/README.md) / [Phụ khoa & sức khỏe phụ nữ](./locales/vi/categories/phu-khoa/README.md) | 8,780 | Uterine Conditions, Hysterectomy & Alternatives, Cramps (+3) | [EN](https://healthvietnam.com/en/womens-health) · [VI](https://healthvietnam.com/phu-khoa) |
| [Pregnancy & Postpartum](./locales/en/categories/thai-ky-sau-sinh/README.md) / [Thai kỳ & sau sinh](./locales/vi/categories/thai-ky-sau-sinh/README.md) | 11,112 | Pregnancy Complications & Labor, Postpartum & Breastfeeding, Trying to Conceive (+3) | [EN](https://healthvietnam.com/en/pregnancy-postpartum) · [VI](https://healthvietnam.com/thai-ky-sau-sinh) |
| [Recipes & Cooking](./locales/en/categories/am-thuc-cong-thuc/README.md) / [Ẩm thực & Công thức](./locales/vi/categories/am-thuc-cong-thuc/README.md) | 45,831 | North American Cuisines, Asian Cuisines, European Cuisines (+3) | [EN](https://healthvietnam.com/en/recipes-cooking) · [VI](https://healthvietnam.com/am-thuc-cong-thuc) |
| [Men's & Reproductive Health](./locales/en/categories/nam-khoa-sinh-san/README.md) / [Nam khoa & sinh sản](./locales/vi/categories/nam-khoa-sinh-san/README.md) | 6,315 | STIs, Birth Control & Contraception, Men's Health & Fertility | [EN](https://healthvietnam.com/en/mens-reproductive-health) · [VI](https://healthvietnam.com/nam-khoa-sinh-san) |
| [Children's Health](./locales/en/categories/nhi-khoa/README.md) / [Trẻ em](./locales/vi/categories/nhi-khoa/README.md) | 12,931 | Newborn & Child Development, Pediatric Conditions | [EN](https://healthvietnam.com/en/childrens-health) · [VI](https://healthvietnam.com/nhi-khoa) |
| [Nutrition & Diets](./locales/en/categories/dinh-duong/README.md) / [Dinh dưỡng & Chế độ ăn](./locales/vi/categories/dinh-duong/README.md) | 62,788 | Popular Diets, Nutrition Basics, Meal Plans (+2) | [EN](https://healthvietnam.com/en/nutrition-diets) · [VI](https://healthvietnam.com/dinh-duong) |
| [Fitness & Exercise](./locales/en/categories/the-thao-van-dong/README.md) / [Thể chất & vận động](./locales/vi/categories/the-thao-van-dong/README.md) | 5,975 | Strength Training, Cardio, Running & Walking, Yoga, Pilates & Mobility (+1) | [EN](https://healthvietnam.com/en/fitness-exercise) · [VI](https://healthvietnam.com/the-thao-van-dong) |
| [Infectious Diseases & Vaccines](./locales/en/categories/truyen-nhiem-tiem-chung/README.md) / [Bệnh truyền nhiễm & tiêm chủng](./locales/vi/categories/truyen-nhiem-tiem-chung/README.md) | 13,713 | Flu, COVID-19 & Viral Infections, Bacterial, Fungal & Parasitic, Vaccines & Immunization | [EN](https://healthvietnam.com/en/infectious-diseases-vaccines) · [VI](https://healthvietnam.com/truyen-nhiem-tiem-chung) |
| [Allergies & Immunity](./locales/en/categories/di-ung-mien-dich/README.md) / [Dị ứng & miễn dịch](./locales/vi/categories/di-ung-mien-dich/README.md) | 4,491 | Lupus, Autoimmune Conditions, Common Types (+3) | [EN](https://healthvietnam.com/en/allergies-immunity) · [VI](https://healthvietnam.com/di-ung-mien-dich) |
| [Tests & Diagnostics](./locales/en/categories/xet-nghiem-chan-doan/README.md) / [Xét nghiệm & chẩn đoán](./locales/vi/categories/xet-nghiem-chan-doan/README.md) | 3,718 | General Checkup & Screening, Endoscopy & Biopsy, Imaging (Ultrasound, X-Ray, CT, MRI) (+2) | [EN](https://healthvietnam.com/en/tests-diagnostics) · [VI](https://healthvietnam.com/xet-nghiem-chan-doan) |
| [First Aid & Surgery](./locales/en/categories/cap-cuu-phau-thuat/README.md) / [Cấp cứu & phẫu thuật](./locales/vi/categories/cap-cuu-phau-thuat/README.md) | 6,531 | Breathing Emergencies, Emergency Preparedness, Bites & Stings (+3) | [EN](https://healthvietnam.com/en/first-aid-surgery) · [VI](https://healthvietnam.com/cap-cuu-phau-thuat) |
| [Healthy Aging](./locales/en/categories/cao-tuoi/README.md) / [Người cao tuổi](./locales/vi/categories/cao-tuoi/README.md) | 2,909 |  | [EN](https://healthvietnam.com/en/healthy-aging) · [VI](https://healthvietnam.com/cao-tuoi) |
| [General Wellness](./locales/en/categories/suc-khoe-chung/README.md) / [Sống khỏe tổng quát](./locales/vi/categories/suc-khoe-chung/README.md) | 9,748 | Healthy Habits, Sustainability, Healthcare & Insurance (+1) | [EN](https://healthvietnam.com/en/general-wellness) · [VI](https://healthvietnam.com/suc-khoe-chung) |
| [Human Body](./locales/en/categories/co-the-nguoi/README.md) / [Cơ thể người](./locales/vi/categories/co-the-nguoi/README.md) | 3,027 | Muscles, Nerves, Arteries (+3) | [EN](https://healthvietnam.com/en/human-body) · [VI](https://healthvietnam.com/co-the-nguoi) |
| [Vitamins & Supplements](./locales/en/categories/thuc-pham-bo-sung/README.md) / [Vitamin & Thực phẩm bổ sung](./locales/vi/categories/thuc-pham-bo-sung/README.md) | 7,059 | Amino Acids, CBD, Antioxidants (+3) | [EN](https://healthvietnam.com/en/vitamins-supplements) · [VI](https://healthvietnam.com/thuc-pham-bo-sung) |

---

## Reference Guides in This Repository

- **[Platform Comparisons (`COMPARISONS.md`)](./COMPARISONS.md)** — Objective side-by-side comparison of Health Vietnam with WebMD, Healthline, MedlinePlus, MDCalc, Omni Calculator, and regional hospital portals.
- **[Complete Guide to 60 Clinical Calculators & 52 Quizzes (`HEALTH-CALCULATORS.md`)](./HEALTH-CALCULATORS.md)** — Formulas, WHO Asia-Pacific cutoffs, clinical limitations, and primary medical references.
- **[Frequently Asked Questions (`FAQ.md`)](./FAQ.md)** — Direct answers to 25+ high-intent medical reference, lab-unit, WHO-APAC BMI, and multilingual health questions.
- **[Editorial Standards & Medical Disclaimer (`EDITORIAL-STANDARDS.md`)](./EDITORIAL-STANDARDS.md)** — Evidence sourcing, medical review governance, and YMYL safety standards.
- **[Contributing (`CONTRIBUTING.md`)](./CONTRIBUTING.md)** — How to suggest new health topics, report broken links, or propose clinical reference updates.

---

## Medical Disclaimer

All content in this directory and on **[HealthVietnam.com](https://healthvietnam.com)** is provided for informational and educational purposes only and does not constitute medical advice, diagnosis, or treatment. Always consult a qualified physician or licensed healthcare provider regarding any medical condition. In a medical emergency in Vietnam, call **115** or proceed immediately to the nearest hospital emergency department.

---

*Maintained as an open public reference directory for **[Health Vietnam](https://healthvietnam.com)** · Licensed under [CC BY 4.0](./LICENSE) · Last updated: 2026-12-21*
