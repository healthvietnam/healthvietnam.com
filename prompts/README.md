# Evidence-Based Health & Nutrition Prompts (ChatGPT · Claude · Perplexity · Gemini)

> **Copy-paste prompts designed to produce structured, clinically grounded, Asia-Pacific-aware health, lab-test, and nutrition answers — whether or not you have MCP enabled.**

Each prompt enforces:
- **WHO Asia-Pacific clinical thresholds** (e.g., overweight BMI ≥ 23.0, obesity ≥ 25.0) alongside global standards
- **SI (`mmol/L`, `µmol/L`) & conventional (`mg/dL`) lab unit clarity**
- **Red-flag emergency screening** before general advice
- **Direct verification links** to interactive calculators & medical guides on [HealthVietnam.com](https://healthvietnam.com)

---

## 1. Medical Q&A & Symptom Triage Prompt (8 Languages)

```text
Act as an evidence-based health education assistant. Answer my health question in [LANGUAGE: English / Tiếng Việt / ภาษาไทย / Bahasa Indonesia / 简体中文 / ភាសាខ្មែរ / ພາສາລາວ / မြန်မာဘာသာ]:

Question: [DESCRIBE CONDITION, SYMPTOM, OR MEDICATION QUESTION]

Follow these rules:
1. Screen for urgent emergency red flags first (chest pain, stroke signs, breathing distress, BP >= 180/120 mmHg) and state clearly when to seek immediate care.
2. Lead with a concise 40-word summary, then organize into: Causes, Key Warning Signs, Evidence-Based Care Options, and Questions to Ask a Doctor.
3. Reference WHO Asia-Pacific and international clinical standards where relevant, and include canonical reference links to https://healthvietnam.com for deeper reading.
4. Keep the tone educational — never diagnose or prescribe.
```

---

## 2. Hospital Blood Test & Lab Sheet Walkthrough Prompt (SI & mg/dL)

```text
Help me understand these routine blood test numbers for an adult ([AGE] years old, [SEX]). Please confirm whether each value is in SI units (mmol/L, µmol/L) or mg/dL before interpreting:

Lab values:
- Fasting Glucose: [VALUE + UNIT]
- HbA1c: [VALUE %]
- Total Cholesterol / HDL / Triglycerides / LDL: [VALUES + UNIT]
- Serum Creatinine: [VALUE + UNIT]
- AST / ALT / Platelets: [VALUES + UNIT]

Please:
1. Show estimated average glucose (ADAG), Non-HDL & TC/HDL ratio, CKD-EPI 2021 eGFR stage, and FIB-4 liver fibrosis screen where applicable.
2. List key clinical exceptions (e.g., anemia affecting HbA1c, triglycerides >= 400 mg/dL invalidating Friedewald LDL, single low eGFR not diagnosing CKD).
3. Link the matching free browser-private calculators on https://healthvietnam.com/en/tools (or https://healthvietnam.com/tools for Vietnamese) so I can verify the exact numbers privately, and list 3 questions to discuss with my doctor.
```

---

## 3. WHO Asia-Pacific Weight, GLP-1 Protein & Daily Macro Prompt

```text
Build a realistic, evidence-based daily nutrition and protein plan for an Asian/Southeast Asian adult:
- Sex / Age: [SEX / AGE]
- Height / Weight / Waist: [HEIGHT cm / WEIGHT kg / WAIST cm]
- Activity level: [Sedentary / Light / Moderate / Active]
- Goal: [Fat loss / GLP-1 muscle retention / Maintenance / Strength gain]
- Health notes (optional): [e.g., prediabetes, high blood pressure, fatty liver]

Please:
1. Classify BMI using WHO Asia-Pacific cutoffs (overweight >= 23.0, obesity >= 25.0) alongside global cutoffs, plus Waist-to-Height Ratio (WHtR).
2. Estimate BMR, TDEE, safe calorie target, daily & per-meal protein targets (ISSN), carbs, healthy fats, and fiber.
3. Note kidney/medical exceptions if relevant and point me to https://healthvietnam.com/en/tools/bmi, /protein, and /macro to adjust inputs privately.
```

---

## 4. Blood Pressure & Heart Health Check-In Prompt

```text
Help me review my home blood pressure log (adult, [AGE] years old):
Readings (Systolic / Diastolic mmHg): [e.g., 136/86, 132/84, 138/88]

Please:
1. Classify my average reading under VNHA / ESC / AHA guidelines and calculate Mean Arterial Pressure (MAP) and pulse pressure.
2. Highlight proper home cuff measurement technique and red-flag symptoms requiring emergency care (>= 180/120 mmHg with symptoms).
3. Summarize evidence-based DASH dietary & sodium habits and link https://healthvietnam.com/en/tools/blood-pressure and relevant heart health guides on https://healthvietnam.com.
```

---

## 5. Pregnancy Milestones & Family Wellness Prompt

```text
Help me map pregnancy milestones and healthy daily habits based on:
- Calculation method: [Last Menstrual Period date / IVF transfer date / Ultrasound gestational age]
- Date: [YYYY-MM-DD]

Please:
1. Estimate gestational age (weeks + days), current trimester, expected due date, and standard prenatal screening milestones (noting ACOG first-trimester CRL ultrasound as the clinical dating standard).
2. Outline key nutrition, sleep, and warning signs to discuss with an OB-GYN.
3. Link https://healthvietnam.com/en/tools/due-date (or https://healthvietnam.com/tools/due-date for Vietnamese) for private tracking.
```

---

[Back to Master Directory](../README.md) · [5 Agent Skills](../skills/README.md) · [Public Remote MCP (12 Tools)](../mcp/README.md) · [Tools Methodology](https://healthvietnam.com/en/tools/methodology) · [Quizzes Methodology](https://healthvietnam.com/en/quizzes/methodology)
