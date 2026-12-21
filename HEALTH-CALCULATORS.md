# 60 Free Browser-Private Clinical Health Calculators & Screeners — Complete Reference

> **Health Vietnam provides 60 free, browser-private clinical calculators, validated risk screeners, and lab test interpreters — all 60/60 also callable via zero-auth Remote MCP & stateless JSON API — across 9 clinical specialties, plus 52 interactive evidence-based health quizzes across 28/28 specialties. Every tool runs locally in your browser with zero login required, cites peer-reviewed guidelines (WHO Asia-Pacific, AHA PREVENT™ 2024, VNHA/ESC 2024, ADA, KDIGO 2024, EASL, GINA/GOLD, USPSTF, PHQ-9/GAD-7/MDQ, AUDIT-C, ROME IV, STRAW+10, ACOG, ISSN), and links directly to evidence-based condition guides in 8 languages.**

- **Launch All 60 Calculators:** [https://healthvietnam.com/en/tools](https://healthvietnam.com/en/tools) *(English)* · [https://healthvietnam.com/tools](https://healthvietnam.com/tools) *(Tiếng Việt)*
- **Tools Clinical Methodology:** [https://healthvietnam.com/en/tools/methodology](https://healthvietnam.com/en/tools/methodology) *(EN)* · [https://healthvietnam.com/tools/methodology](https://healthvietnam.com/tools/methodology) *(VI)*
- **52 Health Quizzes & Methodology:** [https://healthvietnam.com/en/quizzes](https://healthvietnam.com/en/quizzes) · [Quizzes Methodology (EN)](https://healthvietnam.com/en/quizzes/methodology) · [Phương pháp luận Quiz (VI)](https://healthvietnam.com/quizzes/methodology)
- **Stateless JSON API & Remote MCP (60/60 Tools + 52 Quizzes):** [https://healthvietnam.com/api/tools/catalog.json](https://healthvietnam.com/api/tools/catalog.json) · [Remote MCP Guide](./mcp/README.md)
- **Last Updated:** 2026-12-21

---

## Body & Nutrition (Thể trạng & Dinh dưỡng) — 6 Tools

> WHO Asia-Pacific BMI & TDEE, GLP-1/fitness protein targets, waist-to-height ratio, and daily macro split.

#### BMI, BMR & TDEE Calculator (WHO Asia-Pacific) (`BMI, BMR & TDEE`)

> Calculate adult BMI with WHO Asia-Pacific cutoffs, resting metabolic rate (BMR), and total daily energy expenditure (TDEE).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/bmi) · [**Tiếng Việt**](https://healthvietnam.com/tools/bmi) · [Full Localized Guide](./locales/en/calculators/bmi.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.2.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For adults ≥ 18 years only. Not intended for children, pregnant individuals, or elite strength athletes.
- **Evidence Sources:** [WHO WPRO Asia-Pacific BMI Perspective (2000)](https://iris.who.int/handle/10665/206936) · [Mifflin et al., Am J Clin Nutr 1990](https://pubmed.ncbi.nlm.nih.gov/2305711/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/bmi) · [English](https://healthvietnam.com/en/tools/bmi) · [简体中文](https://healthvietnam.com/zh/tools/bmi) · [ภาษาไทย](https://healthvietnam.com/th/tools/bmi) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/bmi) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/bmi) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/bmi) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/bmi)

#### Protein & Muscle Retention Calculator (GLP-1 & Fitness) (`Đạm & Giữ cơ`)

> Estimate daily and per-meal protein targets to protect lean muscle during GLP-1 therapy, weight loss, or resistance training.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/protein) · [**Tiếng Việt**](https://healthvietnam.com/tools/protein) · [Full Localized Guide](./locales/en/calculators/protein.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Individuals with chronic kidney disease (CKD) should consult a physician before increasing daily protein intake.
- **Evidence Sources:** [ISSN Position Stand: Protein and Exercise (2017)](https://pubmed.ncbi.nlm.nih.gov/28642676/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/protein) · [English](https://healthvietnam.com/en/tools/protein) · [简体中文](https://healthvietnam.com/zh/tools/protein) · [ภาษาไทย](https://healthvietnam.com/th/tools/protein) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/protein) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/protein) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/protein) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/protein)

#### Waist-to-Height Ratio (WHtR) & Body Fat Estimator (`Vòng eo & Mỡ cơ thể`)

> Assess central adiposity with Waist-to-Height Ratio (WHtR), WHO Asian waist cutoffs, and US Navy body fat estimation.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/waist-body-fat) · [**Tiếng Việt**](https://healthvietnam.com/tools/waist-body-fat) · [Full Localized Guide](./locales/en/calculators/waist-body-fat.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Not applicable during pregnancy or for individuals with ascites. US Navy body fat % is an anthropometric estimate (±3–4% vs DEXA).
- **Evidence Sources:** [NHS / NICE Waist-to-Height Ratio Guidance](https://www.nhs.uk/health-assessment-tools/calculate-your-waist-to-height-ratio) · [Ashwell et al., Obesity Reviews 2012](https://pubmed.ncbi.nlm.nih.gov/22106927/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/waist-body-fat) · [English](https://healthvietnam.com/en/tools/waist-body-fat) · [简体中文](https://healthvietnam.com/zh/tools/waist-body-fat) · [ภาษาไทย](https://healthvietnam.com/th/tools/waist-body-fat) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/waist-body-fat) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/waist-body-fat) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/waist-body-fat) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/waist-body-fat)

#### Daily Macro & Fiber Calculator (`Chia Macro & Chất xơ`)

> Break down your daily calorie target into grams of protein, carbohydrates, healthy fats, and fiber by goal.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/macro) · [**Tiếng Việt**](https://healthvietnam.com/tools/macro) · [Full Localized Guide](./locales/en/calculators/macro.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** General guidance for healthy adults; consult a registered dietitian for medical nutrition therapy.
- **Evidence Sources:** [NASEM / IOM Acceptable Macronutrient Distribution Ranges](https://www.nal.usda.gov/human-nutrition-and-food-safety/dri-calculator)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/macro) · [English](https://healthvietnam.com/en/tools/macro) · [简体中文](https://healthvietnam.com/zh/tools/macro) · [ภาษาไทย](https://healthvietnam.com/th/tools/macro) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/macro) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/macro) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/macro) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/macro)

#### Vitamin & Mineral Upper Limit (UL) & Multi-Bottle Stacker (`Trần An toàn Vitamin (UL)`)

> Stack doses across up to 3 supplements and check against NASEM DRI and Vietnam NIN 2016 RDA and Tolerable Upper Intake Levels (UL).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/supplement-dosage-ul) · [**Tiếng Việt**](https://healthvietnam.com/tools/supplement-dosage-ul) · [Full Localized Guide](./locales/en/calculators/supplement-dosage-ul.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-nasem-nin2016` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Clinician-prescribed repletion for confirmed deficiency may temporarily exceed standard UL under lab monitoring.
- **Evidence Sources:** [NIH ODS / NASEM Dietary Reference Intakes](https://ods.od.nih.gov/HealthInformation/nutrientrecommendations.aspx)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/supplement-dosage-ul) · [English](https://healthvietnam.com/en/tools/supplement-dosage-ul) · [简体中文](https://healthvietnam.com/zh/tools/supplement-dosage-ul) · [ภาษาไทย](https://healthvietnam.com/th/tools/supplement-dosage-ul) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/supplement-dosage-ul) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/supplement-dosage-ul) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/supplement-dosage-ul) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/supplement-dosage-ul)

#### Vietnamese Daily Sodium & Hidden Salt Tracker (WHO ≤ 5g/day) (`Muối & Natri Món Việt`)

> Track daily sodium from Vietnamese condiments and dishes against WHO < 2,000 mg Na (< 5g salt) targets with practical low-sodium swaps.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/vn-sodium-salt-tracker) · [**Tiếng Việt**](https://healthvietnam.com/tools/vn-sodium-salt-tracker) · [Full Localized Guide](./locales/en/calculators/vn-sodium-salt-tracker.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-who-nin-vn` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Do not restrict sodium aggressively in hyponatremia, adrenal insufficiency, or endurance sweat-loss states without clinician advice.
- **Evidence Sources:** [WHO Salt Reduction Guideline (2023)](https://www.who.int/news-room/fact-sheets/detail/salt-reduction)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/vn-sodium-salt-tracker) · [English](https://healthvietnam.com/en/tools/vn-sodium-salt-tracker) · [简体中文](https://healthvietnam.com/zh/tools/vn-sodium-salt-tracker) · [ภาษาไทย](https://healthvietnam.com/th/tools/vn-sodium-salt-tracker) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/vn-sodium-salt-tracker) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/vn-sodium-salt-tracker) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/vn-sodium-salt-tracker) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/vn-sodium-salt-tracker)

---

## Heart & Metabolism (Tim mạch & Chuyển hóa) — 6 Tools

> HbA1c to eAG converter, lipid panel analyzer, VNHA/ESC blood pressure & MAP, and HOMA-IR / TyG index.

#### HbA1c ↔ Average Blood Glucose (eAG) Converter (`HbA1c ↔ Đường huyết`)

> Bidirectional converter between HbA1c (%), IFCC (mmol/mol), mg/dL, and mmol/L using the clinical ADAG equation.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/hba1c) · [**Tiếng Việt**](https://healthvietnam.com/tools/hba1c) · [Full Localized Guide](./locales/en/calculators/hba1c.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.2.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** HbA1c may be unreliable in anemia, recent transfusion, hemoglobinopathies (e.g. thalassemia), advanced CKD, or pregnancy.
- **Evidence Sources:** [ADA ADAG Study (Nathan et al., Diabetes Care 2008)](https://pubmed.ncbi.nlm.nih.gov/18540046/) · [CDC A1C Test Reference Ranges](https://www.cdc.gov/diabetes/diabetes-testing/prediabetes-a1c-test.html)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/hba1c) · [English](https://healthvietnam.com/en/tools/hba1c) · [简体中文](https://healthvietnam.com/zh/tools/hba1c) · [ภาษาไทย](https://healthvietnam.com/th/tools/hba1c) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/hba1c) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/hba1c) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/hba1c) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/hba1c)

#### Lipid Panel Analyzer (Non-HDL, TC/HDL & Friedewald LDL) (`Đọc chỉ số Mỡ máu`)

> Interpret Total Cholesterol, HDL, Triglycerides, Non-HDL, TC/HDL ratio, and Sampson-NIH 2020 (TG ≤ 800 mg/dL) / Friedewald LDL in mmol/L or mg/dL.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/lipid) · [**Tiếng Việt**](https://healthvietnam.com/tools/lipid) · [Full Localized Guide](./locales/en/calculators/lipid.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.2.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Sampson-NIH 2020 LDL-C remains valid up to TG ≤ 800 mg/dL (9.04 mmol/L), whereas Friedewald locks out at ≥ 400 mg/dL; above 800 mg/dL use direct LDL or Non-HDL. LDL targets are much stricter for people with CVD or diabetes.
- **Evidence Sources:** [Sampson et al., JAMA Cardiology 2020 (NIH LDL-C Equation)](https://pubmed.ncbi.nlm.nih.gov/32101255/) · [CDC Cholesterol Reference Ranges](https://www.cdc.gov/cholesterol/about/index.html) · [Cleveland Clinic: Non-HDL Cholesterol](https://my.clevelandclinic.org/health/articles/non-hdl-cholesterol)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/lipid) · [English](https://healthvietnam.com/en/tools/lipid) · [简体中文](https://healthvietnam.com/zh/tools/lipid) · [ภาษาไทย](https://healthvietnam.com/th/tools/lipid) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/lipid) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/lipid) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/lipid) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/lipid)

#### Blood Pressure Category, MAP & Pulse Pressure Calculator (`Đánh giá Huyết áp`)

> Classify systolic/diastolic blood pressure per VNHA 2022 / ESC 2024 (with 7-day HBPM ≥ 135/85 mmHg), compute MAP & pulse pressure, and flag hypertensive crisis.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/blood-pressure) · [**Tiếng Việt**](https://healthvietnam.com/tools/blood-pressure) · [Full Localized Guide](./locales/en/calculators/blood-pressure.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.2.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Adults only. Readings ≥ 180/120 mmHg with chest pain, shortness of breath, neurological symptoms, or vision changes require emergency care. Note: in pregnancy/postpartum, BP ≥ 160/110 mmHg is severe-range hypertension requiring urgent obstetric evaluation.
- **Evidence Sources:** [VSH / VNHA 2022 hypertension guideline](https://pmc.ncbi.nlm.nih.gov/articles/PMC9532930/) · [2024 ESC Guidelines for Elevated Blood Pressure and Hypertension (HBPM)](https://pubmed.ncbi.nlm.nih.gov/39210715/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/blood-pressure) · [English](https://healthvietnam.com/en/tools/blood-pressure) · [简体中文](https://healthvietnam.com/zh/tools/blood-pressure) · [ภาษาไทย](https://healthvietnam.com/th/tools/blood-pressure) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/blood-pressure) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/blood-pressure) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/blood-pressure) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/blood-pressure)

#### 10-Year Cardiovascular Risk Calculator (AHA PREVENT™ 2024) (`Nguy cơ Tim mạch PREVENT`)

> Estimate 10-year Total CVD and ASCVD risk for adults 30–79 using the race-free AHA PREVENT™ 2024 base equations, incorporating eGFR and CKM syndrome staging.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/cardio-prevent) · [**Tiếng Việt**](https://healthvietnam.com/tools/cardio-prevent) · [Full Localized Guide](./locales/en/calculators/cardio-prevent.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `3.0.0-aha-prevent-2024` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Primary prevention only for adults 30–79 without prior MI, stroke, or heart failure. Derived in US cohorts (~6.6M adults); not validated in Vietnamese/East Asian populations, so absolute risk may be over- or under-estimated; always confirm statin/BP decisions with a clinician.
- **Evidence Sources:** [AHA PREVENT™ 2024 Equations (Khan et al., Circulation 2024)](https://pubmed.ncbi.nlm.nih.gov/37947085/) · [AHA Presidential Advisory on CKM Health (Ndumele et al., Circulation 2023)](https://pubmed.ncbi.nlm.nih.gov/37807924/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/cardio-prevent) · [English](https://healthvietnam.com/en/tools/cardio-prevent) · [简体中文](https://healthvietnam.com/zh/tools/cardio-prevent) · [ภาษาไทย](https://healthvietnam.com/th/tools/cardio-prevent) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/cardio-prevent) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/cardio-prevent) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/cardio-prevent) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/cardio-prevent)

#### Insulin Resistance Calculator (HOMA-IR & TyG Index) (`Kháng insulin HOMA-IR`)

> Estimate insulin resistance with HOMA-IR (fasting insulin + glucose) or TyG Index (fasting triglycerides + glucose).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/homa-ir) · [**Tiếng Việt**](https://healthvietnam.com/tools/homa-ir) · [Full Localized Guide](./locales/en/calculators/homa-ir.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Requires an 8–12 hour fasting blood draw. Reference cutoffs vary by assay and population; interpret alongside HbA1c and clinical context.
- **Evidence Sources:** [Matthews et al., Diabetologia 1985 (HOMA-IR)](https://pubmed.ncbi.nlm.nih.gov/3899825/) · [Guerrero-Romero et al., JCEM 2010 (TyG Index)](https://pubmed.ncbi.nlm.nih.gov/20484475/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/homa-ir) · [English](https://healthvietnam.com/en/tools/homa-ir) · [简体中文](https://healthvietnam.com/zh/tools/homa-ir) · [ภาษาไทย](https://healthvietnam.com/th/tools/homa-ir) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/homa-ir) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/homa-ir) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/homa-ir) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/homa-ir)

#### Atrial Fibrillation Stroke Risk (ESC 2024 CHA₂DS₂-VA & HAS-BLED) (`Rung Nhĩ CHA₂DS₂-VA`)

> Calculate updated ESC 2024 sex-free CHA₂DS₂-VA stroke risk (0–8) alongside modifiable HAS-BLED bleeding factors.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/afib-stroke-cha2ds2va) · [**Tiếng Việt**](https://healthvietnam.com/tools/afib-stroke-cha2ds2va) · [Full Localized Guide](./locales/en/calculators/afib-stroke-cha2ds2va.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-esc-2024` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For diagnosed non-valvular AF only. Never start or discontinue anticoagulants without cardiology guidance.
- **Evidence Sources:** [2024 ESC Guidelines for Atrial Fibrillation (Eur Heart J)](https://pubmed.ncbi.nlm.nih.gov/39210723/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/afib-stroke-cha2ds2va) · [English](https://healthvietnam.com/en/tools/afib-stroke-cha2ds2va) · [简体中文](https://healthvietnam.com/zh/tools/afib-stroke-cha2ds2va) · [ภาษาไทย](https://healthvietnam.com/th/tools/afib-stroke-cha2ds2va) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/afib-stroke-cha2ds2va) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/afib-stroke-cha2ds2va) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/afib-stroke-cha2ds2va) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/afib-stroke-cha2ds2va)

---

## Lab Test Interpreters (Đọc phiếu Xét nghiệm) — 5 Tools

> SI ↔ conventional lab unit converter, CKD-EPI 2021 eGFR, FIB-4 liver fibrosis index, and basic CBC & ANC.

#### Lab Unit Converter (SI mmol/L, µmol/L ↔ mg/dL) (`Đổi đơn vị Xét nghiệm`)

> Instant two-way unit conversion for 9 common blood tests: glucose, cholesterol, triglycerides, creatinine, uric acid, urea/BUN, bilirubin, calcium, and hemoglobin.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/lab-units) · [**Tiếng Việt**](https://healthvietnam.com/tools/lab-units) · [Full Localized Guide](./locales/en/calculators/lab-units.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Conversion factors depend on molar mass and differ by analyte; always select the exact analyte before converting.
- **Evidence Sources:** [AMA Manual of Style: SI Conversion Table](https://academic.oup.com/amamanualofstyle/si-conversion-calculator)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/lab-units) · [English](https://healthvietnam.com/en/tools/lab-units) · [简体中文](https://healthvietnam.com/zh/tools/lab-units) · [ภาษาไทย](https://healthvietnam.com/th/tools/lab-units) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/lab-units) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/lab-units) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/lab-units) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/lab-units)

#### Kidney Function eGFR Calculator (CKD-EPI 2021) (`Chức năng thận eGFR`)

> Estimate glomerular filtration rate (eGFR) using the 2021 race-free CKD-EPI creatinine equation with KDIGO G1–G5 staging.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/egfr) · [**Tiếng Việt**](https://healthvietnam.com/tools/egfr) · [Full Localized Guide](./locales/en/calculators/egfr.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For adults ≥ 18 with stable creatinine. Less accurate in acute kidney injury, pregnancy, or extreme muscle mass. CKD diagnosis requires ≥ 3 months persistence and/or albuminuria.
- **Evidence Sources:** [Inker et al., NEJM 2021 (CKD-EPI 2021)](https://pubmed.ncbi.nlm.nih.gov/34554658/) · [KDIGO 2024 CKD Clinical Practice Guideline](https://kdigo.org/guidelines/ckd-evaluation-and-management/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/egfr) · [English](https://healthvietnam.com/en/tools/egfr) · [简体中文](https://healthvietnam.com/zh/tools/egfr) · [ภาษาไทย](https://healthvietnam.com/th/tools/egfr) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/egfr) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/egfr) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/egfr) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/egfr)

#### FIB-4 Liver Fibrosis Index & AST/ALT Ratio Calculator (`Xơ hóa gan FIB-4`)

> Calculate non-invasive FIB-4 liver fibrosis score (Sterling 2006), AST/ALT ratio, and Fatty Liver Index (FLI, Bedogni 2006) from age, AST, ALT, platelets, BMI, waist, GGT, and triglycerides.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/fib4) · [**Tiếng Việt**](https://healthvietnam.com/tools/fib4) · [Full Localized Guide](./locales/en/calculators/fib4.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.2.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Best validated for ages 35–65 (cutoff shifts to < 2.0 for age ≥ 65). Does not replace elastography (FibroScan) or specialist evaluation.
- **Evidence Sources:** [Sterling et al., Hepatology 2006 (FIB-4)](https://pubmed.ncbi.nlm.nih.gov/16729309/) · [Bedogni et al., BMC Gastroenterology 2006 (Fatty Liver Index - FLI)](https://pubmed.ncbi.nlm.nih.gov/17081293/) · [EASL–EASD–EASO MASLD Guidelines (2024)](https://pubmed.ncbi.nlm.nih.gov/38851997/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/fib4) · [English](https://healthvietnam.com/en/tools/fib4) · [简体中文](https://healthvietnam.com/zh/tools/fib4) · [ภาษาไทย](https://healthvietnam.com/th/tools/fib4) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/fib4) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/fib4) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/fib4) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/fib4)

#### Basic CBC Marker Interpreter & ANC Calculator (`Công thức máu CBC`)

> Check individual CBC markers (prioritizing your own lab's reference range) and calculate Absolute Neutrophil Count (ANC).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/cbc) · [**Tiếng Việt**](https://healthvietnam.com/tools/cbc) · [Full Localized Guide](./locales/en/calculators/cbc.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Reference ranges vary by laboratory, age, sex, and pregnancy. Always prioritize your lab report's range and review results as a full panel with your doctor.
- **Evidence Sources:** [MedlinePlus / NIH: Complete Blood Count (CBC)](https://medlineplus.gov/lab-tests/complete-blood-count-cbc/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/cbc) · [English](https://healthvietnam.com/en/tools/cbc) · [简体中文](https://healthvietnam.com/zh/tools/cbc) · [ภาษาไทย](https://healthvietnam.com/th/tools/cbc) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/cbc) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/cbc) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/cbc) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/cbc)

#### Thyroid Lab Interpreter (TSH · FT4 · ATA Patterns & Biotin Guard) (`Xét Nghiệm Tuyến Giáp`)

> Interpret TSH and FT4 across 7 ATA biochemical patterns with an interactive HPT axis diagram, pregnancy trimester cutoffs, and FDA Biotin warnings.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/thyroid-lab-interpreter) · [**Tiếng Việt**](https://healthvietnam.com/tools/thyroid-lab-interpreter) · [Full Localized Guide](./locales/en/calculators/thyroid-lab-interpreter.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-ata-2017` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Prioritize your lab's printed reference intervals. Pause high-dose Biotin 48–72h prior to thyroid blood draws.
- **Evidence Sources:** [ATA Thyroid Guidelines (Thyroid 2017)](https://pubmed.ncbi.nlm.nih.gov/28056690/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/thyroid-lab-interpreter) · [English](https://healthvietnam.com/en/tools/thyroid-lab-interpreter) · [简体中文](https://healthvietnam.com/zh/tools/thyroid-lab-interpreter) · [ภาษาไทย](https://healthvietnam.com/th/tools/thyroid-lab-interpreter) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/thyroid-lab-interpreter) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/thyroid-lab-interpreter) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/thyroid-lab-interpreter) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/thyroid-lab-interpreter)

---

## Lifestyle, Fitness & Maternity (Đời sống, Vận động & Thai sản) — 5 Tools

> Daily hydration & 90-minute sleep cycles, MET exercise calories & HR zones, pregnancy due date, and ovulation.

#### Daily Hydration & 90-Minute Sleep Cycle Planner (`Nước & Chu kỳ ngủ`)

> Estimate daily fluid targets by weight, exercise, and climate, plus ideal bedtimes aligned with 90-minute sleep cycles.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/sleep) · [**Tiếng Việt**](https://healthvietnam.com/tools/sleep) · [Full Localized Guide](./locales/en/calculators/sleep.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** People with heart failure, advanced kidney disease, or physician-ordered fluid restrictions should follow individualized medical advice.
- **Evidence Sources:** [AASM / SRS consensus on adult sleep duration](https://pubmed.ncbi.nlm.nih.gov/26039963/) · [Drake et al., J Clin Sleep Med 2013 (Caffeine Timing)](https://pubmed.ncbi.nlm.nih.gov/24235903/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/sleep) · [English](https://healthvietnam.com/en/tools/sleep) · [简体中文](https://healthvietnam.com/zh/tools/sleep) · [ภาษาไทย](https://healthvietnam.com/th/tools/sleep) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/sleep) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/sleep) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/sleep) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/sleep)

#### Exercise Calories Burned (MET) & Heart Rate Zones (`Calo MET & Nhịp tim`)

> Estimate exercise calories burned using 2024 Compendium MET values plus personalized 5-zone target heart rates (Karvonen / Tanaka).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/exercise-calories) · [**Tiếng Việt**](https://healthvietnam.com/tools/exercise-calories) · [Full Localized Guide](./locales/en/calculators/exercise-calories.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Values are population estimates. Beta-blockers and cardiac conditions alter heart rate response; consult your physician for safe training zones.
- **Evidence Sources:** [2024 Adult Compendium of Physical Activities](https://pacompendium.com/adult-compendium/) · [Tanaka et al., JACC 2001 (HRmax = 208 − 0.7 × age)](https://pubmed.ncbi.nlm.nih.gov/11153730/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/exercise-calories) · [English](https://healthvietnam.com/en/tools/exercise-calories) · [简体中文](https://healthvietnam.com/zh/tools/exercise-calories) · [ภาษาไทย](https://healthvietnam.com/th/tools/exercise-calories) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/exercise-calories) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/exercise-calories) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/exercise-calories) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/exercise-calories)

#### Pregnancy Due Date & Gestational Age Calculator (`Ngày dự sinh & Tuổi thai`)

> Estimate your due date, current gestational age (weeks + days), trimester, and key prenatal milestones via LMP, conception/IVF, or ultrasound.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/due-date) · [**Tiếng Việt**](https://healthvietnam.com/tools/due-date) · [Full Localized Guide](./locales/en/calculators/due-date.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Estimates only. Per ACOG, first-trimester ultrasound (crown-rump length) is the most accurate method for establishing due date.
- **Evidence Sources:** [ACOG Committee Opinion No. 700: Estimating the Due Date](https://www.acog.org/clinical/guidance/committee-opinion/2017/05/methods-for-estimating-the-due-date)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/due-date) · [English](https://healthvietnam.com/en/tools/due-date) · [简体中文](https://healthvietnam.com/zh/tools/due-date) · [ภาษาไทย](https://healthvietnam.com/th/tools/due-date) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/due-date) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/due-date) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/due-date) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/due-date)

#### Ovulation & Fertile Window Calculator (`Ngày rụng trứng`)

> Estimate your ovulation date, 6-day fertile window, and earliest pregnancy test date across your next 3 menstrual cycles.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/ovulation) · [**Tiếng Việt**](https://healthvietnam.com/tools/ovulation) · [Full Localized Guide](./locales/en/calculators/ovulation.md)
- **Medical Review:** 2026-11-25 · **Formula Version:** `1.1.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Do not rely on calendar calculations as a standalone contraception method, as ovulation timing can shift from cycle to cycle.
- **Evidence Sources:** [Wilcox et al., NEJM 1995 (6-Day Fertile Window)](https://pubmed.ncbi.nlm.nih.gov/7477165/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/ovulation) · [English](https://healthvietnam.com/en/tools/ovulation) · [简体中文](https://healthvietnam.com/zh/tools/ovulation) · [ภาษาไทย](https://healthvietnam.com/th/tools/ovulation) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/ovulation) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/ovulation) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/ovulation) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/ovulation)

#### Gestational Weight Gain Curve & USPSTF Preeclampsia Risk Screener (`Tăng cân Bầu & Tiền sản giật`)

> Plot your 40-week pregnancy weight gain curve (IOM / WHO-WPRO Asian BMI) plus USPSTF/ACOG preeclampsia screening and severe hypertension alerts.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/pregnancy-weight-preeclampsia) · [**Tiếng Việt**](https://healthvietnam.com/tools/pregnancy-weight-preeclampsia) · [Full Localized Guide](./locales/en/calculators/pregnancy-weight-preeclampsia.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-iom-uspstf` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Never self-prescribe Aspirin. Pregnancy BP ≥ 160/110 mmHg or severe headache/vision/RUQ pain requires immediate Obstetric Emergency care.
- **Evidence Sources:** [USPSTF Preeclampsia Aspirin Recommendation (JAMA 2021)](https://pubmed.ncbi.nlm.nih.gov/34581729/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/pregnancy-weight-preeclampsia) · [English](https://healthvietnam.com/en/tools/pregnancy-weight-preeclampsia) · [简体中文](https://healthvietnam.com/zh/tools/pregnancy-weight-preeclampsia) · [ภาษาไทย](https://healthvietnam.com/th/tools/pregnancy-weight-preeclampsia) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/pregnancy-weight-preeclampsia) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/pregnancy-weight-preeclampsia) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/pregnancy-weight-preeclampsia) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/pregnancy-weight-preeclampsia)

---

## Pediatrics & Child Growth (Nhi khoa & Tăng trưởng) — 4 Tools

> Official WHO 2006/2007 LMS Z-scores and percentiles for child & teen growth (0–19 years).

#### Child & Teen BMI and Growth Chart Calculator (WHO 0–19y) (`BMI & Tăng trưởng Trẻ em`)

> Compute exact WHO 2006/2007 LMS Z-scores and percentiles for BMI-for-age, height-for-age, and weight-for-age (0–19y) with preterm age correction and interactive SVG growth curve.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/child-bmi) · [**Tiếng Việt**](https://healthvietnam.com/tools/child-bmi) · [Full Localized Guide](./locales/en/calculators/child-bmi.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For ages 0–19 years (0–228 months). Preterm corrected age applies up to 24 months. Does not replace clinical pediatric evaluation.
- **Evidence Sources:** [WHO Child Growth Standards (2006, 0–5y)](https://www.who.int/tools/child-growth-standards) · [WHO Growth Reference (2007, 5–19y)](https://www.who.int/tools/growth-reference-data-for-5to19-years)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/child-bmi) · [English](https://healthvietnam.com/en/tools/child-bmi) · [简体中文](https://healthvietnam.com/zh/tools/child-bmi) · [ภาษาไทย](https://healthvietnam.com/th/tools/child-bmi) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/child-bmi) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/child-bmi) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/child-bmi) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/child-bmi)

#### Child Developmental Milestones (CDC 2022) & M-CHAT-R (`Mốc Phát triển & M-CHAT-R`)

> Track all 12 CDC 2022 developmental age bands with preterm correction, skill-regression red flags, and exact M-CHAT-R scoring (16–30m).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/child-milestones) · [**Tiếng Việt**](https://healthvietnam.com/tools/child-milestones) · [Full Localized Guide](./locales/en/calculators/child-milestones.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** M-CHAT-R is a screening tool for toddlers 16–30 months, not a formal ASD diagnosis.
- **Evidence Sources:** [CDC Learn the Signs. Act Early. (2022)](https://www.cdc.gov/act-early/milestones/) · [Robins et al., Pediatrics 2014 (M-CHAT-R)](https://pubmed.ncbi.nlm.nih.gov/24366990/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/child-milestones) · [English](https://healthvietnam.com/en/tools/child-milestones) · [简体中文](https://healthvietnam.com/zh/tools/child-milestones) · [ภาษาไทย](https://healthvietnam.com/th/tools/child-milestones) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/child-milestones) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/child-milestones) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/child-milestones) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/child-milestones)

#### Vietnam Personalized Immunization Schedule (2026 EPI & Voluntary) (`Lịch Tiêm chủng VN 2026`)

> Build a personalized Vietnam EPI and voluntary vaccine timeline for children, pregnancy, adults, and seniors with live-vaccine safety checks.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/vn-vaccine-schedule) · [**Tiếng Việt**](https://healthvietnam.com/tools/vn-vaccine-schedule) · [Full Localized Guide](./locales/en/calculators/vn-vaccine-schedule.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-tt13-2026` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Live-attenuated vaccines are contraindicated in pregnancy and severe immunosuppression. Always complete pre-vaccination medical screening.
- **Evidence Sources:** [Nghị quyết 104/NQ-CP & Thông tư 13/2026/TT-BYT](https://thuvienphapluat.vn/van-ban/The-thao-Y-te/Nghi-quyet-104-NQ-CP-2022-lo-trinh-tang-so-luong-vac-xin-trong-Chuong-trinh-Tiem-chung-mo-rong-526164.aspx) · [WHO Routine Immunization Tables](https://www.who.int/teams/immunization-vaccines-and-biologicals/policies/who-recommendations-for-routine-immunization---summary-tables)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/vn-vaccine-schedule) · [English](https://healthvietnam.com/en/tools/vn-vaccine-schedule) · [简体中文](https://healthvietnam.com/zh/tools/vn-vaccine-schedule) · [ภาษาไทย](https://healthvietnam.com/th/tools/vn-vaccine-schedule) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/vn-vaccine-schedule) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/vn-vaccine-schedule) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/vn-vaccine-schedule) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/vn-vaccine-schedule)

#### Pediatric Fever Weight-Based Dosing Calculator (with Dengue Safety Lock) (`Liều Hạ Sốt Trẻ Em`)

> Calculate weight-based Paracetamol and Ibuprofen doses in mg and oral-syringe mL with automatic Dengue NSAID contraindication locks.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/pediatric-fever-dosing) · [**Tiếng Việt**](https://healthvietnam.com/tools/pediatric-fever-dosing) · [Full Localized Guide](./locales/en/calculators/pediatric-fever-dosing.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-who-moh-vn` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Do NOT self-medicate infants < 3 months with fever ≥ 38°C or children with liver/kidney disease. Ibuprofen/Aspirin are strictly contraindicated in suspected Dengue.
- **Evidence Sources:** [WHO Pocket Book of Hospital Care for Children](https://www.who.int/publications/i/item/978-92-4-154837-3) · [Bộ Y tế VN – Phác đồ Sốt xuất huyết Dengue](https://moh.gov.vn/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/pediatric-fever-dosing) · [English](https://healthvietnam.com/en/tools/pediatric-fever-dosing) · [简体中文](https://healthvietnam.com/zh/tools/pediatric-fever-dosing) · [ภาษาไทย](https://healthvietnam.com/th/tools/pediatric-fever-dosing) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/pediatric-fever-dosing) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/pediatric-fever-dosing) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/pediatric-fever-dosing) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/pediatric-fever-dosing)

---

## Chronic Disease & Cancer Screening (Sàng lọc Bệnh mạn & Ung thư) — 16 Tools

> Evidence-based risk screeners for prediabetes, CKD, colorectal cancer, IBS, hearing, and menopause.

#### Type 2 Diabetes & Prediabetes Risk Test (Asia-Pacific) (`Nguy cơ Tiểu đường Tuýp 2`)

> Assess prediabetes and type 2 diabetes risk in 60 seconds using the validated ADA/CDC (Bang 2009) score adapted with WHO Asia-Pacific BMI cutoffs (≥23) and waist screening.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/diabetes-risk) · [**Tiếng Việt**](https://healthvietnam.com/tools/diabetes-risk) · [Full Localized Guide](./locales/en/calculators/diabetes-risk.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For adults ≥18 without a prior diabetes diagnosis. A high score is a screening prompt for confirmatory blood testing, not a diagnosis.
- **Evidence Sources:** [Bang et al., Ann Intern Med 2009 (ADA/CDC Risk Test)](https://pubmed.ncbi.nlm.nih.gov/19949143/) · [ADA 60-Second Type 2 Diabetes Risk Test](https://diabetes.org/diabetes-risk-test)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/diabetes-risk) · [English](https://healthvietnam.com/en/tools/diabetes-risk) · [简体中文](https://healthvietnam.com/zh/tools/diabetes-risk) · [ภาษาไทย](https://healthvietnam.com/th/tools/diabetes-risk) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/diabetes-risk) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/diabetes-risk) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/diabetes-risk) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/diabetes-risk)

#### Chronic Kidney Disease Risk & KDIGO 2024 Matrix (`Nguy cơ Bệnh thận & KDIGO`)

> Screen chronic kidney disease risk factors (NKF) and map eGFR & uACR onto the KDIGO 2024 CGA prognosis matrix.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/kidney-risk) · [**Tiếng Việt**](https://healthvietnam.com/tools/kidney-risk) · [Full Localized Guide](./locales/en/calculators/kidney-risk.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Does not replace eGFR and uACR testing. Rapid edema or oliguria requires prompt medical care.
- **Evidence Sources:** [KDIGO 2024 CKD Clinical Practice Guideline](https://kdigo.org/guidelines/ckd-evaluation-and-management/) · [NKF Kidney Risk Quiz](https://www.kidney.org/kidney-quiz/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/kidney-risk) · [English](https://healthvietnam.com/en/tools/kidney-risk) · [简体中文](https://healthvietnam.com/zh/tools/kidney-risk) · [ภาษาไทย](https://healthvietnam.com/th/tools/kidney-risk) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/kidney-risk) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/kidney-risk) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/kidney-risk) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/kidney-risk)

#### Colorectal Cancer Risk & Screening Guide (APCS + NCI) (`Nguy cơ UT Đại trực tràng`)

> Assess colorectal cancer risk with the Asia-Pacific APCS score (Yeoh 2011), alarm-symptom gate, and FIT vs colonoscopy guidance.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/colorectal-cancer-risk) · [**Tiếng Việt**](https://healthvietnam.com/tools/colorectal-cancer-risk) · [Full Localized Guide](./locales/en/calculators/colorectal-cancer-risk.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Excludes IBD, Lynch/FAP, personal CRC history, or GI bleeding; diagnostic colonoscopy is required.
- **Evidence Sources:** [Yeoh et al., Gut 2011 (APCS Score)](https://pubmed.ncbi.nlm.nih.gov/21228429/) · [NCI Colorectal Cancer Risk Assessment Tool](https://ccrisktool.cancer.gov/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/colorectal-cancer-risk) · [English](https://healthvietnam.com/en/tools/colorectal-cancer-risk) · [简体中文](https://healthvietnam.com/zh/tools/colorectal-cancer-risk) · [ภาษาไทย](https://healthvietnam.com/th/tools/colorectal-cancer-risk) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/colorectal-cancer-risk) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/colorectal-cancer-risk) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/colorectal-cancer-risk) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/colorectal-cancer-risk)

#### Irritable Bowel Syndrome (IBS) Screener (Rome IV & Bristol) (`Ruột kích thích IBS (Rome IV)`)

> Screen IBS via Rome IV criteria, classify IBS-C/D/M/U by Bristol stool proportions, and flag 7 GI alarm features.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/ibs-screening) · [**Tiếng Việt**](https://healthvietnam.com/tools/ibs-screening) · [Full Localized Guide](./locales/en/calculators/ibs-screening.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Alarm features (bleeding, weight loss, anemia, onset ≥45y) require diagnostic GI evaluation.
- **Evidence Sources:** [Lacy et al., Am J Gastroenterol 2021 (ACG IBS Guideline)](https://pubmed.ncbi.nlm.nih.gov/33315591/) · [Rome IV Criteria](https://theromefoundation.org/rome-iv/rome-iv-criteria/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/ibs-screening) · [English](https://healthvietnam.com/en/tools/ibs-screening) · [简体中文](https://healthvietnam.com/zh/tools/ibs-screening) · [ภาษาไทย](https://healthvietnam.com/th/tools/ibs-screening) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/ibs-screening) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/ibs-screening) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/ibs-screening) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/ibs-screening)

#### Hearing Test Screener (HHIA-S / NIDCD) & 72h Red Flag (`Kiểm tra Thính lực HHIA-S`)

> Auto-scored HHIA-S (0–40) and NIDCD hearing check with an urgent 72-hour sudden hearing loss red-flag alert.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/hearing-check) · [**Tiếng Việt**](https://healthvietnam.com/tools/hearing-check) · [Full Localized Guide](./locales/en/calculators/hearing-check.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Does not replace pure-tone audiometry. Sudden unilateral hearing loss is a 72-hour ENT emergency.
- **Evidence Sources:** [Newman et al., Ear Hear 1991 (HHIA-S)](https://pubmed.ncbi.nlm.nih.gov/1783240/) · [NIDCD Hearing Test](https://www.nidcd.nih.gov/health/do-you-need-hearing-test)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/hearing-check) · [English](https://healthvietnam.com/en/tools/hearing-check) · [简体中文](https://healthvietnam.com/zh/tools/hearing-check) · [ภาษาไทย](https://healthvietnam.com/th/tools/hearing-check) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/hearing-check) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/hearing-check) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/hearing-check) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/hearing-check)

#### Menopause Stage Map (STRAW+10) & Symptom Scale (MRS) (`Bản đồ Mãn kinh (MRS)`)

> Stage reproductive aging per STRAW+10, score 11 MRS symptoms across 3 domains, and screen postmenopausal bleeding red flags.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/menopause-map) · [**Tiếng Việt**](https://healthvietnam.com/tools/menopause-map) · [Full Localized Guide](./locales/en/calculators/menopause-map.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Hormonal contraception masks natural cycles. Any postmenopausal bleeding requires prompt gynecologic evaluation.
- **Evidence Sources:** [Harlow et al., JCEM 2012 (STRAW+10)](https://pubmed.ncbi.nlm.nih.gov/22344196/) · [Heinemann et al., 2003 (MRS)](https://pubmed.ncbi.nlm.nih.gov/12914663/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/menopause-map) · [English](https://healthvietnam.com/en/tools/menopause-map) · [简体中文](https://healthvietnam.com/zh/tools/menopause-map) · [ภาษาไทย](https://healthvietnam.com/th/tools/menopause-map) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/menopause-map) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/menopause-map) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/menopause-map) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/menopause-map)

#### Celiac Disease Risk Assessment (NICE NG20) (`Sàng lọc Bệnh Celiac`)

> Screen GI, systemic, and autoimmune celiac indicators per NICE NG20 with an automatic false-negative gluten-free diet guard.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/celiac-risk) · [**Tiếng Việt**](https://healthvietnam.com/tools/celiac-risk) · [Full Localized Guide](./locales/en/calculators/celiac-risk.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Do not eliminate gluten prior to tTG-IgA serology as this causes false-negative results.
- **Evidence Sources:** [NICE Guideline NG20: Coeliac Disease](https://www.nice.org.uk/guidance/ng20) · [Celiac Disease Foundation Symptoms Assessment](https://celiac.org/about-celiac-disease/symptoms-assessment-tool/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/celiac-risk) · [English](https://healthvietnam.com/en/tools/celiac-risk) · [简体中文](https://healthvietnam.com/zh/tools/celiac-risk) · [ภาษาไทย](https://healthvietnam.com/th/tools/celiac-risk) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/celiac-risk) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/celiac-risk) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/celiac-risk) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/celiac-risk)

#### Palliative Care Needs & Symptom Burden (CAPC + ESAS-r) (`Nhu cầu Chăm sóc Giảm nhẹ`)

> Evaluate serious illness burden using CAPC criteria and 0–10 ESAS-r symptom ratings to determine when palliative care co-management can help.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/palliative-care) · [**Tiếng Việt**](https://healthvietnam.com/tools/palliative-care) · [Full Localized Guide](./locales/en/calculators/palliative-care.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Appropriate alongside curative treatment at any stage. Severe uncontrolled pain or dyspnea warrants urgent clinician contact.
- **Evidence Sources:** [CAPC: Get Palliative Care](https://getpalliativecare.org/rightforyou/) · [Watanabe et al., 2011 (ESAS-r)](https://pubmed.ncbi.nlm.nih.gov/21227739/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/palliative-care) · [English](https://healthvietnam.com/en/tools/palliative-care) · [简体中文](https://healthvietnam.com/zh/tools/palliative-care) · [ภาษาไทย](https://healthvietnam.com/th/tools/palliative-care) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/palliative-care) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/palliative-care) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/palliative-care) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/palliative-care)

#### Dry Eye Screener (DEQ-5 TFOS) & Interactive Amsler Macular Grid (`Khô Mắt DEQ-5 & Amsler`)

> Screen dry eye symptoms with the TFOS-recommended DEQ-5, mark metamorphopsia on an interactive Amsler Grid, and check ophthalmic emergency red flags.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/dry-eye-vision-screener) · [**Tiếng Việt**](https://healthvietnam.com/tools/dry-eye-vision-screener) · [Full Localized Guide](./locales/en/calculators/dry-eye-vision-screener.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-deq5-tfos` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Does not replace slit-lamp, IOP, or OCT exams. Sudden vision loss, flashes/floaters, or chemical burns require immediate eye emergency care.
- **Evidence Sources:** [TFOS DEWS II Diagnostic Methodology Report (2017)](https://pubmed.ncbi.nlm.nih.gov/28736342/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/dry-eye-vision-screener) · [English](https://healthvietnam.com/en/tools/dry-eye-vision-screener) · [简体中文](https://healthvietnam.com/zh/tools/dry-eye-vision-screener) · [ภาษาไทย](https://healthvietnam.com/th/tools/dry-eye-vision-screener) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/dry-eye-vision-screener) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/dry-eye-vision-screener) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/dry-eye-vision-screener) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/dry-eye-vision-screener)

#### Periodontal Disease (CDC/AAP) & Dental Caries Risk Screener (ADA) (`Nha Chu & Sâu Răng`)

> Assess periodontitis risk (CDC/AAP 8-item self-report) and ADA caries risk with recall interval recommendations and facial-abscess red flags.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/oral-gum-caries-risk) · [**Tiếng Việt**](https://healthvietnam.com/tools/oral-gum-caries-risk) · [Full Localized Guide](./locales/en/calculators/oral-gum-caries-risk.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-cdc-aap-ada` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Does not replace full-mouth probing or dental X-rays. Rapid facial swelling with fever/dysphagia is a hospital emergency.
- **Evidence Sources:** [Eke et al., J Dent Res 2013 (CDC/AAP Periodontal Self-Report)](https://pubmed.ncbi.nlm.nih.gov/24065636/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/oral-gum-caries-risk) · [English](https://healthvietnam.com/en/tools/oral-gum-caries-risk) · [简体中文](https://healthvietnam.com/zh/tools/oral-gum-caries-risk) · [ภาษาไทย](https://healthvietnam.com/th/tools/oral-gum-caries-risk) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/oral-gum-caries-risk) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/oral-gum-caries-risk) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/oral-gum-caries-risk) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/oral-gum-caries-risk)

#### International Prostate Symptom Score (IPSS – WHO / AUA) (`Tuyến Tiền Liệt IPSS`)

> Score the 7-item WHO/AUA IPSS (0–35) and QoL (0–6) privately in-browser with urologic red flags and PSA shared-decision prompts.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/prostate-ipss-urology) · [**Tiếng Việt**](https://healthvietnam.com/tools/prostate-ipss-urology) · [Full Localized Guide](./locales/en/calculators/prostate-ipss-urology.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-who-aua-ipss` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** IPSS quantifies LUTS severity but cannot distinguish benign enlargement (BPH) from prostate cancer or stricture.
- **Evidence Sources:** [AUA BPH Clinical Practice Guideline](https://www.auanet.org/guidelines-and-quality/guidelines/benign-prostatic-hyperplasia-(bph)-guideline)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/prostate-ipss-urology) · [English](https://healthvietnam.com/en/tools/prostate-ipss-urology) · [简体中文](https://healthvietnam.com/zh/tools/prostate-ipss-urology) · [ภาษาไทย](https://healthvietnam.com/th/tools/prostate-ipss-urology) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/prostate-ipss-urology) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/prostate-ipss-urology) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/prostate-ipss-urology) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/prostate-ipss-urology)

#### Asian Osteoporosis Risk Calculator (OSTA) & DXA Guide (`Loãng Xương OSTA`)

> Compute the Vietnam-validated Asian OSTA index paired with IOF clinical risk factors and an interactive 2D Age × Weight risk map.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/osteoporosis-osta-frax) · [**Tiếng Việt**](https://healthvietnam.com/tools/osteoporosis-osta-frax) · [Full Localized Guide](./locales/en/calculators/osteoporosis-osta-frax.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-osta-koh-vn` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Initial screening tool for adults ≥ 40y (best for postmenopausal women & men ≥ 50y); never replaces central DXA.
- **Evidence Sources:** [Koh et al., Osteoporos Int 2001 (OSTA)](https://pubmed.ncbi.nlm.nih.gov/11580084/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/osteoporosis-osta-frax) · [English](https://healthvietnam.com/en/tools/osteoporosis-osta-frax) · [简体中文](https://healthvietnam.com/zh/tools/osteoporosis-osta-frax) · [ภาษาไทย](https://healthvietnam.com/th/tools/osteoporosis-osta-frax) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/osteoporosis-osta-frax) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/osteoporosis-osta-frax) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/osteoporosis-osta-frax) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/osteoporosis-osta-frax)

#### Hepatitis B Liver Cancer (HCC) Risk Calculator (REACH-B & mPAGE-B) (`Ung thư Gan HBV (REACH-B)`)

> Estimate 5-year HCC risk in Asian chronic Hepatitis B patients (untreated REACH-B or on-treatment mPAGE-B) with mandatory cirrhosis surveillance alerts.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/hepatitis-b-liver-cancer) · [**Tiếng Việt**](https://healthvietnam.com/tools/hepatitis-b-liver-cancer) · [Full Localized Guide](./locales/en/calculators/hepatitis-b-liver-cancer.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-reachb-mpageb` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** All patients with cirrhosis require mandatory 6-month liver ultrasound + AFP regardless of risk score.
- **Evidence Sources:** [Yang et al., Lancet Oncol 2011 (REACH-B)](https://pubmed.ncbi.nlm.nih.gov/21497551/) · [Kim et al., J Hepatol 2018 (mPAGE-B Asian)](https://pubmed.ncbi.nlm.nih.gov/29752995/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/hepatitis-b-liver-cancer) · [English](https://healthvietnam.com/en/tools/hepatitis-b-liver-cancer) · [简体中文](https://healthvietnam.com/zh/tools/hepatitis-b-liver-cancer) · [ภาษาไทย](https://healthvietnam.com/th/tools/hepatitis-b-liver-cancer) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/hepatitis-b-liver-cancer) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/hepatitis-b-liver-cancer) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/hepatitis-b-liver-cancer) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/hepatitis-b-liver-cancer)

#### 5-Cancer Personalized Screening Navigator (USPSTF 2024 & VN MoH) (`Tầm soát 5 Ung thư`)

> Build an evidence-based screening roadmap for Breast (≥40), Cervical, Lung (LDCT), Colorectal (≥45), and Liver (HBV) cancers.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/cancer-screening-navigator) · [**Tiếng Việt**](https://healthvietnam.com/tools/cancer-screening-navigator) · [Full Localized Guide](./locales/en/calculators/cancer-screening-navigator.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-uspstf2024-moh` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For asymptomatic screening only. Alarm symptoms require immediate diagnostic workup.
- **Evidence Sources:** [USPSTF 2024 Breast & Preventive Screening Statements](https://pubmed.ncbi.nlm.nih.gov/38687503/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/cancer-screening-navigator) · [English](https://healthvietnam.com/en/tools/cancer-screening-navigator) · [简体中文](https://healthvietnam.com/zh/tools/cancer-screening-navigator) · [ภาษาไทย](https://healthvietnam.com/th/tools/cancer-screening-navigator) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/cancer-screening-navigator) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/cancer-screening-navigator) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/cancer-screening-navigator) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/cancer-screening-navigator)

#### Asthma Control (GINA 2024) & COPD Assessment (GOLD 2025 ABE) (`Hen GINA & COPD GOLD`)

> Evaluate 4-week GINA 2024 asthma symptom control (with SABA ≥ 3 canisters/year warning) and GOLD 2025 COPD mMRC/ABE classification.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/asthma-copd-control) · [**Tiếng Việt**](https://healthvietnam.com/tools/asthma-copd-control) · [Full Localized Guide](./locales/en/calculators/asthma-copd-control.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-gina2024-gold2025` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Breathlessness at rest, cyanosis, or failure to respond to rescue inhaler is a 115 respiratory emergency.
- **Evidence Sources:** [GINA 2024 Global Strategy for Asthma](https://ginasthma.org/reports/) · [GOLD 2025 Global Strategy for COPD](https://goldcopd.org/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/asthma-copd-control) · [English](https://healthvietnam.com/en/tools/asthma-copd-control) · [简体中文](https://healthvietnam.com/zh/tools/asthma-copd-control) · [ภาษาไทย](https://healthvietnam.com/th/tools/asthma-copd-control) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/asthma-copd-control) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/asthma-copd-control) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/asthma-copd-control) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/asthma-copd-control)

#### Geriatric Screener: SARC-CalF (AWGS 2019), FRAIL & CDC STEADI Falls (`Lão khoa SARC-F & Té ngã`)

> All-in-one senior screener combining AWGS 2019 Asian SARC-CalF, Morley FRAIL scale, and CDC STEADI fall risk assessment.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/senior-sarcf-frail-steadi) · [**Tiếng Việt**](https://healthvietnam.com/tools/senior-sarcf-frail-steadi) · [Full Localized Guide](./locales/en/calculators/senior-sarcf-frail-steadi.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-awgs2019-steadi` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Falls with fainting or head impact (especially on blood thinners) require immediate emergency evaluation.
- **Evidence Sources:** [AWGS 2019 Sarcopenia Consensus (JAMDA 2020)](https://pubmed.ncbi.nlm.nih.gov/32033882/) · [CDC STEADI Fall Prevention](https://www.cdc.gov/steadi/index.html)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/senior-sarcf-frail-steadi) · [English](https://healthvietnam.com/en/tools/senior-sarcf-frail-steadi) · [简体中文](https://healthvietnam.com/zh/tools/senior-sarcf-frail-steadi) · [ภาษาไทย](https://healthvietnam.com/th/tools/senior-sarcf-frail-steadi) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/senior-sarcf-frail-steadi) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/senior-sarcf-frail-steadi) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/senior-sarcf-frail-steadi) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/senior-sarcf-frail-steadi)

---

## Mental & Behavioral Health (Tâm thần & Hành vi) — 6 Tools

> 100% browser-private screeners for depression (PHQ-9), anxiety (GAD-7), bipolar (MDQ), alcohol (AUDIT-C/BAC), and nicotine (FTND).

#### Depression (PHQ-9), Anxiety (GAD-7) & Bipolar (MDQ) Screener (`Trầm cảm · Lo âu · Lưỡng cực`)

> Validated PHQ-9, GAD-7, and MDQ mental health screeners running 100% privately in your browser with immediate crisis support guidance.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/depression-anxiety-bipolar) · [**Tiếng Việt**](https://healthvietnam.com/tools/depression-anxiety-bipolar) · [Full Localized Guide](./locales/en/calculators/depression-anxiety-bipolar.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Self-report screening tool only, not a psychiatric diagnosis. If you have thoughts of self-harm, call emergency services or your local crisis line immediately.
- **Evidence Sources:** [Kroenke et al., J Gen Intern Med 2001 (PHQ-9)](https://pubmed.ncbi.nlm.nih.gov/11556941/) · [Spitzer et al., Arch Intern Med 2006 (GAD-7)](https://pubmed.ncbi.nlm.nih.gov/16717171/) · [Hirschfeld et al., Am J Psychiatry 2000 (MDQ)](https://pubmed.ncbi.nlm.nih.gov/11058490/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/depression-anxiety-bipolar) · [English](https://healthvietnam.com/en/tools/depression-anxiety-bipolar) · [简体中文](https://healthvietnam.com/zh/tools/depression-anxiety-bipolar) · [ภาษาไทย](https://healthvietnam.com/th/tools/depression-anxiety-bipolar) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/depression-anxiety-bipolar) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/depression-anxiety-bipolar) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/depression-anxiety-bipolar) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/depression-anxiety-bipolar)

#### Alcohol Suite: AUDIT-C, Watson BAC & 10g Standard Drinks (`Rượu bia · AUDIT-C · BAC`)

> Screen drinking patterns with AUDIT-C, convert drinks to WHO 10g units, estimate Watson (1980) TBW BAC with conservative clearance bands, and tally weekly calories & spending.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/alcohol-suite) · [**Tiếng Việt**](https://healthvietnam.com/tools/alcohol-suite) · [Full Localized Guide](./locales/en/calculators/alcohol-suite.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** BAC and clearance times are educational estimates only and vary widely by genetics and liver health. NEVER use this tool to decide whether to drive.
- **Evidence Sources:** [Bush et al., Arch Intern Med 1998 (AUDIT-C)](https://pubmed.ncbi.nlm.nih.gov/9738608/) · [Watson et al., Am J Clin Nutr 1980 (Total Body Water)](https://pubmed.ncbi.nlm.nih.gov/6986753/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/alcohol-suite) · [English](https://healthvietnam.com/en/tools/alcohol-suite) · [简体中文](https://healthvietnam.com/zh/tools/alcohol-suite) · [ภาษาไทย](https://healthvietnam.com/th/tools/alcohol-suite) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/alcohol-suite) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/alcohol-suite) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/alcohol-suite) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/alcohol-suite)

#### Nicotine Addiction (FTND), Pack-Years & Quit Savings (`Nghiện Nicotine & Cai thuốc`)

> Measure physical nicotine dependence with the 6-item Fagerström Test (0–10), compute pack-years for USPSTF lung screening eligibility, and estimate financial savings.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/nicotine-quit) · [**Tiếng Việt**](https://healthvietnam.com/tools/nicotine-quit) · [Full Localized Guide](./locales/en/calculators/nicotine-quit.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Validated for cigarette smokers. Pregnant individuals or those with recent cardiovascular events should consult a physician before using NRT.
- **Evidence Sources:** [Heatherton et al., Br J Addict 1991 (FTND)](https://pubmed.ncbi.nlm.nih.gov/1932883/) · [USPSTF 2021 Lung Cancer Screening Guideline](https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/lung-cancer-screening)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/nicotine-quit) · [English](https://healthvietnam.com/en/tools/nicotine-quit) · [简体中文](https://healthvietnam.com/zh/tools/nicotine-quit) · [ภาษาไทย](https://healthvietnam.com/th/tools/nicotine-quit) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/nicotine-quit) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/nicotine-quit) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/nicotine-quit) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/nicotine-quit)

#### Early Psychosis Risk Screener (PQ-B 21-Item) (`Sàng lọc Loạn thần (PQ-B)`)

> Private 21-item PQ-B screening with conditional distress scoring (0–105) and transparent clinical (≥6) and public (≥24) cutoffs.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/psychosis-screening) · [**Tiếng Việt**](https://healthvietnam.com/tools/psychosis-screening) · [Full Localized Guide](./locales/en/calculators/psychosis-screening.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Not diagnostic; excludes substance- or delirium-induced episodes. Runs 100% privately in browser.
- **Evidence Sources:** [Loewy et al., Schizophr Res 2011 (PQ-B)](https://pubmed.ncbi.nlm.nih.gov/21571506/) · [Mental Health America: Psychosis Test](https://screening.mhanational.org/screening-tools/psychosis/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/psychosis-screening) · [English](https://healthvietnam.com/en/tools/psychosis-screening) · [简体中文](https://healthvietnam.com/zh/tools/psychosis-screening) · [ภาษาไทย](https://healthvietnam.com/th/tools/psychosis-screening) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/psychosis-screening) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/psychosis-screening) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/psychosis-screening) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/psychosis-screening)

#### Substance & Behavioral Addiction Screener (DSM-5 + CAGE-AID) (`Sàng lọc Nghiện (DSM-5)`)

> Evaluate 11 past-year DSM-5 criteria across alcohol, substances, or behavioral habits plus CAGE-AID and medical withdrawal safety alerts, 100% anonymous.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/substance-addiction) · [**Tiếng Việt**](https://healthvietnam.com/tools/substance-addiction) · [Full Localized Guide](./locales/en/calculators/substance-addiction.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Safety warning: Do not abruptly stop heavy alcohol or benzodiazepines without medical supervision.
- **Evidence Sources:** [APA DSM-5 Substance Use Disorder Criteria](https://www.psychiatry.org/) · [Mental Health America: Addiction Test](https://screening.mhanational.org/screening-tools/addiction/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/substance-addiction) · [English](https://healthvietnam.com/en/tools/substance-addiction) · [简体中文](https://healthvietnam.com/zh/tools/substance-addiction) · [ภาษาไทย](https://healthvietnam.com/th/tools/substance-addiction) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/substance-addiction) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/substance-addiction) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/substance-addiction) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/substance-addiction)

#### Teen & Young Adult Self-Esteem Scale (Rosenberg RSES) (`Lòng tự trọng (RSES)`)

> Validated 10-item Rosenberg Self-Esteem Scale (0–30 with exact reverse scoring) for teens and young adults, 100% browser-private.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/teen-self-esteem) · [**Tiếng Việt**](https://healthvietnam.com/tools/teen-self-esteem) · [Full Localized Guide](./locales/en/calculators/teen-self-esteem.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Reflects current self-worth perceptions, not a clinical psychiatric diagnosis.
- **Evidence Sources:** [Rosenberg Self-Esteem Scale (1965)](https://fetzer.org/sites/default/files/images/stories/pdf/selfmeasures/Self_Measures_for_Self-Esteem_ROSENBERG_SELF-ESTEEM.pdf) · [Nemours TeensHealth Self-Esteem](https://kidshealth.org/en/teens/self-esteem-quiz.html)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/teen-self-esteem) · [English](https://healthvietnam.com/en/tools/teen-self-esteem) · [简体中文](https://healthvietnam.com/zh/tools/teen-self-esteem) · [ภาษาไทย](https://healthvietnam.com/th/tools/teen-self-esteem) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/teen-self-esteem) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/teen-self-esteem) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/teen-self-esteem) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/teen-self-esteem)

---

## Symptoms & Allergy Triage (Triệu chứng & Dị ứng) — 5 Tools

> Structured symptom triage, anaphylaxis detection, and seasonal infectious disease guidance.

#### Symptom Checker & 4-Tier Safety Triage (16 Pediatric & Adult Trees) (`Kiểm tra Triệu chứng (16 luồng)`)

> 16 formally verified pediatric & adult symptom triage pathways with step-1 emergency red-flag gating and safety-netting return precautions.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/symptom-checker) · [**Tiếng Việt**](https://healthvietnam.com/tools/symptom-checker) · [Full Localized Guide](./locales/en/calculators/symptom-checker.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Educational triage support only, not a medical diagnosis. Call emergency services immediately for severe or rapidly worsening symptoms.
- **Evidence Sources:** [AAFP FamilyDoctor Symptom Flowcharts](https://familydoctor.org/your-health-resources/health-tools/symptom-checker/) · [Bộ Y tế Việt Nam: Phác đồ Chẩn đoán & Điều trị](https://moh.gov.vn/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/symptom-checker) · [English](https://healthvietnam.com/en/tools/symptom-checker) · [简体中文](https://healthvietnam.com/zh/tools/symptom-checker) · [ภาษาไทย](https://healthvietnam.com/th/tools/symptom-checker) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/symptom-checker) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/symptom-checker) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/symptom-checker) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/symptom-checker)

#### 7-Zone Allergy Navigator & Anaphylaxis Detector (WAO 2020) (`Bản đồ Dị ứng & Phản vệ`)

> Select multiple symptoms across 7 body zones with automatic WAO 2020 multi-organ anaphylaxis alerting and condition matching.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/allergy-navigator) · [**Tiếng Việt**](https://healthvietnam.com/tools/allergy-navigator) · [Full Localized Guide](./locales/en/calculators/allergy-navigator.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** For suspected anaphylaxis, administer intramuscular epinephrine and call emergency services immediately.
- **Evidence Sources:** [WAO 2020 Anaphylaxis Guidance](https://pubmed.ncbi.nlm.nih.gov/33204386/) · [AAAAI Virtual Allergist](https://allergist.aaaai.org/virtual-allergist/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/allergy-navigator) · [English](https://healthvietnam.com/en/tools/allergy-navigator) · [简体中文](https://healthvietnam.com/zh/tools/allergy-navigator) · [ภาษาไทย](https://healthvietnam.com/th/tools/allergy-navigator) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/allergy-navigator) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/allergy-navigator) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/allergy-navigator) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/allergy-navigator)

#### Vietnam Seasonal Disease Advisor (Flu · Dengue · RSV · HFMD) (`Bệnh theo Mùa VN (Cúm/SXH)`)

> Compare Flu, Dengue, RSV, and HFMD using Vietnam's 3-region seasonal profile, optimal diagnostic test windows, and MoH hospitalization red flags.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/seasonal-disease-advisor) · [**Tiếng Việt**](https://healthvietnam.com/tools/seasonal-disease-advisor) · [Full Localized Guide](./locales/en/calculators/seasonal-disease-advisor.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Does not replace rapid lab testing. Strictly avoid NSAIDs/aspirin until Dengue is excluded.
- **Evidence Sources:** [Bộ Y tế VN: Hướng dẫn Sốt xuất huyết (QĐ 2760/QĐ-BYT)](https://moh.gov.vn/) · [Bộ Y tế VN: Hướng dẫn Tay chân miệng (QĐ 292/QĐ-BYT)](https://moh.gov.vn/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/seasonal-disease-advisor) · [English](https://healthvietnam.com/en/tools/seasonal-disease-advisor) · [简体中文](https://healthvietnam.com/zh/tools/seasonal-disease-advisor) · [ภาษาไทย](https://healthvietnam.com/th/tools/seasonal-disease-advisor) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/seasonal-disease-advisor) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/seasonal-disease-advisor) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/seasonal-disease-advisor) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/seasonal-disease-advisor)

#### Migraine & Headache Triage (ICHD-3, SNOOP10 & MOH Counter) (`Đau đầu & Migraine ICHD-3`)

> Screen SNOOP10 secondary headache emergencies, identify ICHD-3 Migraine/Cluster/Tension patterns, and detect Medication Overuse Headache (MOH).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/migraine-headache-triage) · [**Tiếng Việt**](https://healthvietnam.com/tools/migraine-headache-triage) · [Full Localized Guide](./locales/en/calculators/migraine-headache-triage.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-ichd3-snoop10` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Thunderclap onset (<1 min), fever/stiff neck, focal neurological deficits, or post-trauma headaches require immediate emergency care.
- **Evidence Sources:** [Do et al., Neurology 2019 (SNNOOP10 Red Flags)](https://pubmed.ncbi.nlm.nih.gov/30587518/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/migraine-headache-triage) · [English](https://healthvietnam.com/en/tools/migraine-headache-triage) · [简体中文](https://healthvietnam.com/zh/tools/migraine-headache-triage) · [ภาษาไทย](https://healthvietnam.com/th/tools/migraine-headache-triage) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/migraine-headache-triage) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/migraine-headache-triage) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/migraine-headache-triage) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/migraine-headache-triage)

#### Sore Throat Strep Probability (Modified Centor / McIsaac Score) (`Viêm họng Centor/McIsaac`)

> Estimate Group A Strep pharyngitis probability via Modified Centor/McIsaac (-1 to 5) with airway red flags to prevent unnecessary antibiotics.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/sore-throat-centor) · [**Tiếng Việt**](https://healthvietnam.com/tools/sore-throat-centor) · [Full Localized Guide](./locales/en/calculators/sore-throat-centor.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-mcisaac-idsa` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Valid for ages ≥ 3 years only. Drooling, muffled voice, jaw lock, unilateral swelling, or stridor requires immediate emergency care.
- **Evidence Sources:** [McIsaac et al., CMAJ 1998 (Modified Centor Score)](https://pubmed.ncbi.nlm.nih.gov/9475915/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/sore-throat-centor) · [English](https://healthvietnam.com/en/tools/sore-throat-centor) · [简体中文](https://healthvietnam.com/zh/tools/sore-throat-centor) · [ภาษาไทย](https://healthvietnam.com/th/tools/sore-throat-centor) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/sore-throat-centor) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/sore-throat-centor) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/sore-throat-centor) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/sore-throat-centor)

---

## Clinical Nutrition & Care Utilities (Dinh dưỡng Chuyên sâu & Tiện ích Y tế) — 7 Tools

> Vietnam BHYT coverage calculator, Vietnamese calcium & GI/GL planners, visit prep, and noise safety tools.

#### Vietnam Health Insurance (BHYT) Contribution & Coverage Calculator (`Tính phí & Quyền lợi BHYT`)

> Estimate Vietnam household BHYT contributions with progressive discounts and check 3-tier hospital reimbursement, direct rare-disease routing, and 5-year co-pay caps.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/bhyt-calculator) · [**Tiếng Việt**](https://healthvietnam.com/tools/bhyt-calculator) · [Full Localized Guide](./locales/en/calculators/bhyt-calculator.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Applies specifically to Vietnam's statutory BHYT framework (Law 51/2024/QH15). Actual hospital billing depends on covered drug/service formularies.
- **Evidence Sources:** [BHXH Việt Nam, Công văn 302/CSYT-CĐ (2026): quyền lợi BHYT và lương cơ sở 2.530.000 đ từ 01/07/2026 (Luật BHYT sửa đổi 51/2024/QH15, NĐ 188/2025, NĐ 161/2026)](https://baohiemxahoi.gov.vn/content/tintuc/Lists/News/Attachments/26621/CV%20302.pdf)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/bhyt-calculator) · [English](https://healthvietnam.com/en/tools/bhyt-calculator) · [简体中文](https://healthvietnam.com/zh/tools/bhyt-calculator) · [ภาษาไทย](https://healthvietnam.com/th/tools/bhyt-calculator) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/bhyt-calculator) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/bhyt-calculator) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/bhyt-calculator) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/bhyt-calculator)

#### Vietnamese Calcium Intake & Bone Health Calculator (NIN / IOF) (`Tính Canxi Món Việt`)

> Estimate daily calcium from Vietnamese foods, convert carbonate/citrate supplements to elemental calcium, and compare against NIN Vietnam & IOF targets.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/calcium-bone) · [**Tiếng Việt**](https://healthvietnam.com/tools/calcium-bone) · [Full Localized Guide](./locales/en/calculators/calcium-bone.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** People with kidney stones, hyperparathyroidism, or CKD should consult a clinician before taking calcium supplements.
- **Evidence Sources:** [Viện Dinh dưỡng Quốc gia VN (RNI 2016)](https://viendinhduong.vn/) · [IOF Calcium Calculator](https://www.osteoporosis.foundation/educational-hub/topic/calcium-calculator)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/calcium-bone) · [English](https://healthvietnam.com/en/tools/calcium-bone) · [简体中文](https://healthvietnam.com/zh/tools/calcium-bone) · [ภาษาไทย](https://healthvietnam.com/th/tools/calcium-bone) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/calcium-bone) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/calcium-bone) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/calcium-bone) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/calcium-bone)

#### Vietnamese Diabetes Plate & Glycemic Load (GI/GL) Builder (`Đĩa ăn Tiểu đường (GI/GL)`)

> Build balanced 50/25/25 meals with Vietnamese staples & tropical fruits, calculate exact Net Carb & Glycemic Load (GL), and get practical Smart Swaps, with no login required.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/diabetes-plate) · [**Tiếng Việt**](https://healthvietnam.com/tools/diabetes-plate) · [Full Localized Guide](./locales/en/calculators/diabetes-plate.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Individual glycemic response varies; insulin users should follow clinician-prescribed carb counting.
- **Evidence Sources:** [Atkinson et al., Am J Clin Nutr 2021 (GI/GL Tables)](https://pubmed.ncbi.nlm.nih.gov/34258626/) · [ADA Diabetes Plate Method](https://diabetesfoodhub.org/)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/diabetes-plate) · [English](https://healthvietnam.com/en/tools/diabetes-plate) · [简体中文](https://healthvietnam.com/zh/tools/diabetes-plate) · [ภาษาไทย](https://healthvietnam.com/th/tools/diabetes-plate) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/diabetes-plate) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/diabetes-plate) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/diabetes-plate) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/diabetes-plate)

#### Doctor Visit Question Builder & Clinic Handover Sheet (AHRQ + NIA) (`Chuẩn bị Đi khám Bác sĩ`)

> Build a printable 1-page clinical handover sheet with AHRQ/NIA questions, current medications, allergies, and visit checklists, kept 100% private in your browser.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/doctor-visit-prep) · [**Tiếng Việt**](https://healthvietnam.com/tools/doctor-visit-prep) · [Full Localized Guide](./locales/en/calculators/doctor-visit-prep.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** All entries stay strictly on your device. Use the 1-click clear button on shared computers.
- **Evidence Sources:** [AHRQ QuestionBuilder](https://www.ahrq.gov/questions/question-builder/index.html) · [NIA: How to Prepare for a Doctor's Appointment](https://www.nia.nih.gov/health/medical-care-and-appointments/how-prepare-doctors-appointment)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/doctor-visit-prep) · [English](https://healthvietnam.com/en/tools/doctor-visit-prep) · [简体中文](https://healthvietnam.com/zh/tools/doctor-visit-prep) · [ภาษาไทย](https://healthvietnam.com/th/tools/doctor-visit-prep) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/doctor-visit-prep) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/doctor-visit-prep) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/doctor-visit-prep) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/doctor-visit-prep)

#### Live Noise Estimator (Web Audio) & NIOSH 3 dB Safe Exposure Calculator (`Đo Tiếng ồn & Liều NIOSH`)

> Calculate Daily Noise Dose % and 8-hour L_EX per NIOSH/WHO 3 dB exchange rules, plus an optional cross-platform live Web Audio microphone estimator.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/noise-exposure) · [**Tiếng Việt**](https://healthvietnam.com/tools/noise-exposure) · [Full Localized Guide](./locales/en/calculators/noise-exposure.md)
- **Medical Review:** 2026-12-14 · **Formula Version:** `2.0.0` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Live browser microphone readings are approximate (±5–8 dB by hardware) and do not replace a calibrated IEC 61672 meter.
- **Evidence Sources:** [CDC / NIOSH Sound Level Meter & Noise Criteria](https://www.cdc.gov/niosh/noise/about/app.html) · [WHO Safe Listening Standards](https://www.who.int/activities/making-listening-safe)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/noise-exposure) · [English](https://healthvietnam.com/en/tools/noise-exposure) · [简体中文](https://healthvietnam.com/zh/tools/noise-exposure) · [ภาษาไทย](https://healthvietnam.com/th/tools/noise-exposure) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/noise-exposure) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/noise-exposure) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/noise-exposure) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/noise-exposure)

#### Fitzpatrick Skin Phototype, UV Index & AAD Sunscreen Dosage (`Chống Nắng UV & SPF`)

> Determine recommended SPF, exact AAD 2 mg/cm² dose (2-finger rule), and reapplication schedule from Fitzpatrick phototype and WHO UV index.

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/uv-spf-skin-type) · [**Tiếng Việt**](https://healthvietnam.com/tools/uv-spf-skin-type) · [Full Localized Guide](./locales/en/calculators/uv-spf-skin-type.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-fitzpatrick-aad-who` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Infants < 6 months should avoid routine sunscreen and rely on shade and protective clothing per AAD.
- **Evidence Sources:** [American Academy of Dermatology (AAD) Sunscreen Guidance](https://www.aad.org/media/stats-sunscreen)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/uv-spf-skin-type) · [English](https://healthvietnam.com/en/tools/uv-spf-skin-type) · [简体中文](https://healthvietnam.com/zh/tools/uv-spf-skin-type) · [ภาษาไทย](https://healthvietnam.com/th/tools/uv-spf-skin-type) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/uv-spf-skin-type) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/uv-spf-skin-type) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/uv-spf-skin-type) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/uv-spf-skin-type)

#### Prescription Drug – Herb & Food Interaction Checker (NIH / FDA) (`Tương tác Thuốc–Thảo dược`)

> Check curated high-risk interactions between prescription drug classes and common herbs/foods (Ginkgo, Ginseng, Grapefruit, Licorice, Calcium/Iron, St. John's Wort).

- **Use Free Calculator:** [**English**](https://healthvietnam.com/en/tools/herb-drug-interaction) · [**Tiếng Việt**](https://healthvietnam.com/tools/herb-drug-interaction) · [Full Localized Guide](./locales/en/calculators/herb-drug-interaction.md)
- **Medical Review:** 2026-12-21 · **Formula Version:** `1.0.0-nccih-fda` · **MCP/API:** `calculate_health_metric`
- **Clinical Scope & Limitations:** Never stop prescribed medications on your own. Absence of a match in this curated list does not guarantee zero interaction.
- **Evidence Sources:** [NIH NCCIH Herb–Drug Interactions Clinical Digest](https://www.nccih.nih.gov/health/providers/digest/herb-drug-interactions)
- **All 8 Languages:** [Tiếng Việt](https://healthvietnam.com/tools/herb-drug-interaction) · [English](https://healthvietnam.com/en/tools/herb-drug-interaction) · [简体中文](https://healthvietnam.com/zh/tools/herb-drug-interaction) · [ภาษาไทย](https://healthvietnam.com/th/tools/herb-drug-interaction) · [Bahasa Indonesia](https://healthvietnam.com/id/tools/herb-drug-interaction) · [ພາສາລາວ](https://healthvietnam.com/lo/tools/herb-drug-interaction) · [ភាសាខ្មែរ](https://healthvietnam.com/km/tools/herb-drug-interaction) · [မြန်မာဘာသာ](https://healthvietnam.com/my/tools/herb-drug-interaction)

---

## 52 Interactive Evidence-Based Health Quizzes

All **52 health quizzes** run 100% locally in the browser across 8 Southeast Asian languages and can be queried via Remote MCP tool `get_health_quiz_methodology` (filterable by `slug`, `query`, `cluster`, `audience`, and `limit`).

| Quiz | Cluster | Questions | Open Free |
| :--- | :--- | :---: | :--- |
| Vietnam Healthy Lifestyle Quiz (6 Pillars / 10 Score) | `general-lifestyle` | 27 | [EN](https://healthvietnam.com/en/quizzes/loi-song-khoe-6-tru-cot) · [VI](https://healthvietnam.com/quizzes/loi-song-khoe-6-tru-cot) |
| 8 Essential Heart & Health Score (0–100 + Lab OCR) | `general-lifestyle` | - | [EN](https://healthvietnam.com/en/quizzes/8-chi-so-vang-tim-mach) · [VI](https://healthvietnam.com/quizzes/8-chi-so-vang-tim-mach) |
| How Well Do You Know the Human Body? (10 Anatomy & Physiology Facts) | `general-lifestyle` | 10 | [EN](https://healthvietnam.com/en/quizzes/hieu-co-the-nguoi) · [VI](https://healthvietnam.com/quizzes/hieu-co-the-nguoi) |
| Blood Pressure & Cholesterol Myths: 10 Dangerous Misconceptions | `cardio-metabolic-kidney` | 10 | [EN](https://healthvietnam.com/en/quizzes/giai-ngo-huyet-ap-mo-mau) · [VI](https://healthvietnam.com/quizzes/giai-ngo-huyet-ap-mo-mau) |
| Spot a Stroke in 60 Seconds (Interactive F.A.S.T & Emergency Game) | `cardio-metabolic-kidney` | - | [EN](https://healthvietnam.com/en/quizzes/nhan-dien-dot-quy-fast) · [VI](https://healthvietnam.com/quizzes/nhan-dien-dot-quy-fast) |
| Hidden Sugar in Vietnamese Foods & Drinks Quiz | `cardio-metabolic-kidney` | 10 | [EN](https://healthvietnam.com/en/quizzes/doc-vi-duong-an-mon-viet) · [VI](https://healthvietnam.com/quizzes/doc-vi-duong-an-mon-viet) |
| Thyroid & Endocrine Quiz: Hypothyroidism, Hyperthyroidism, or Just Fatigue? | `cardio-metabolic-kidney` | 10 | [EN](https://healthvietnam.com/en/quizzes/hieu-dung-tuyen-giap-noi-tiet) · [VI](https://healthvietnam.com/quizzes/hieu-dung-tuyen-giap-noi-tiet) |
| Are Your Daily Habits Overloading Your Kidneys? | `cardio-metabolic-kidney` | 12 | [EN](https://healthvietnam.com/en/quizzes/bao-ve-than-thoi-quen) · [VI](https://healthvietnam.com/quizzes/bao-ve-than-thoi-quen) |
| Blood Test & Lab Preparation Mastery Quiz | `cardio-metabolic-kidney` | 10 | [EN](https://healthvietnam.com/en/quizzes/doc-phieu-xet-nghiem-mau) · [VI](https://healthvietnam.com/quizzes/doc-phieu-xet-nghiem-mau) |
| Vietnamese Healthy Eating Assessment (15 Questions · 4 Domains / 45 pts) | `nutrition-fitness` | 15 | [EN](https://healthvietnam.com/en/quizzes/danh-gia-che-do-an-viet) · [VI](https://healthvietnam.com/quizzes/danh-gia-che-do-an-viet) |
| Master Reading Nutrition Labels on Packaged Foods | `nutrition-fitness` | 10 | [EN](https://healthvietnam.com/en/quizzes/doc-nhan-dinh-duong) · [VI](https://healthvietnam.com/quizzes/doc-nhan-dinh-duong) |
| Kitchen Food Safety Quiz: Hygiene Pro or Kitchen Disaster? | `nutrition-fitness` | 10 | [EN](https://healthvietnam.com/en/quizzes/an-toan-thuc-pham-bep-viet) · [VI](https://healthvietnam.com/quizzes/an-toan-thuc-pham-bep-viet) |
| Build the 50-25-25 Healthy Vietnamese Plate (Interactive Game) | `nutrition-fitness` | - | [EN](https://healthvietnam.com/en/quizzes/xep-dia-an-lanh-manh) · [VI](https://healthvietnam.com/quizzes/xep-dia-an-lanh-manh) |
| The Truth About Vitamins, Omega-3 & Dietary Supplements | `nutrition-fitness` | 10 | [EN](https://healthvietnam.com/en/quizzes/su-that-vitamin-bo-sung) · [VI](https://healthvietnam.com/quizzes/su-that-vitamin-bo-sung) |
| What Is Your Fitness Spirit Animal? | `nutrition-fitness` | 10 | [EN](https://healthvietnam.com/en/quizzes/linh-vat-van-dong) · [VI](https://healthvietnam.com/quizzes/linh-vat-van-dong) |
| Guess the Calories of Vietnamese Street Snacks & Jogging Minutes | `nutrition-fitness` | 10 | [EN](https://healthvietnam.com/en/quizzes/doan-calo-mon-vat-viet) · [VI](https://healthvietnam.com/quizzes/doan-calo-mon-vat-viet) |
| Is Your Busyness Leading to Burnout? | `mental-sleep-neuro` | 12 | [EN](https://healthvietnam.com/en/quizzes/ban-ron-va-kiet-suc-burnout) · [VI](https://healthvietnam.com/quizzes/ban-ron-va-kiet-suc-burnout) |
| Myths & Facts About Moods, Happiness & Brain Food | `mental-sleep-neuro` | 12 | [EN](https://healthvietnam.com/en/quizzes/lam-tuong-cam-xuc-hanh-phuc) · [VI](https://healthvietnam.com/quizzes/lam-tuong-cam-xuc-hanh-phuc) |
| What Is Your Sleep Chronotype & Daily Caffeine Profile? | `mental-sleep-neuro` | 10 | [EN](https://healthvietnam.com/en/quizzes/kieu-giac-ngu-chronotype) · [VI](https://healthvietnam.com/quizzes/kieu-giac-ngu-chronotype) |
| Dementia, Alzheimer's & Migraine: Facts vs. Myths | `mental-sleep-neuro` | 10 | [EN](https://healthvietnam.com/en/quizzes/hieu-dung-sa-sut-tri-tue) · [VI](https://healthvietnam.com/quizzes/hieu-dung-sa-sut-tri-tue) |
| Stomach, Reflux, Gut & Liver Health: 10 Myths Debunked | `digestive-resp-ortho-onco` | 10 | [EN](https://healthvietnam.com/en/quizzes/giai-ngo-da-day-gan-mat) · [VI](https://healthvietnam.com/quizzes/giai-ngo-da-day-gan-mat) |
| Healthy Lungs: Asthma, Pneumonia, Antibiotics & PM2.5 Air Pollution | `digestive-resp-ortho-onco` | 10 | [EN](https://healthvietnam.com/en/quizzes/ho-hap-hen-suyen-bui-min) · [VI](https://healthvietnam.com/quizzes/ho-hap-hen-suyen-bui-min) |
| Desk Posture, Spine Habits & Bone-Joint Health Check | `digestive-resp-ortho-onco` | 13 | [EN](https://healthvietnam.com/en/quizzes/cot-song-tu-the-xuong-khop) · [VI](https://healthvietnam.com/quizzes/cot-song-tu-the-xuong-khop) |
| Early Cancer Screening: Which Test at Which Age? | `digestive-resp-ortho-onco` | - | [EN](https://healthvietnam.com/en/quizzes/tam-soat-ung-thu-theo-tuoi) · [VI](https://healthvietnam.com/quizzes/tam-soat-ung-thu-theo-tuoi) |
| Dengue vs. Influenza A Triage & Vaccine Myths Debunked | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/sot-xuat-huyet-cum-a-vac-xin) · [VI](https://healthvietnam.com/quizzes/sot-xuat-huyet-cum-a-vac-xin) |
| Anaphylaxis Recognition & Drug/Food Allergy Emergency Response | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/di-ung-soc-phan-ve) · [VI](https://healthvietnam.com/quizzes/di-ung-soc-phan-ve) |
| Evidence-Based Burn First Aid & Vietnam 115 / Health Insurance Triage | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/so-cuu-bong-va-dieu-huong-115) · [VI](https://healthvietnam.com/quizzes/so-cuu-bong-va-dieu-huong-115) |
| Sun Protection, Vitamin D, Ringworm & ABCDE Mole Check Quiz | `infectious-allergy-firstaid` | 10 | [EN](https://healthvietnam.com/en/quizzes/chong-nang-vitamin-d-not-ruoi) · [VI](https://healthvietnam.com/quizzes/chong-nang-vitamin-d-not-ruoi) |
| Are Screens Overloading Your Eyes? (Digital Eye Strain Assessment) | `infectious-allergy-firstaid` | 13 | [EN](https://healthvietnam.com/en/quizzes/thi-giac-man-hinh-bao-ve-mat) · [VI](https://healthvietnam.com/quizzes/thi-giac-man-hinh-bao-ve-mat) |
| Headphone Hearing Protection & Proper Sinus / ENT Care Quiz | `infectious-allergy-firstaid` | 10 | [EN](https://healthvietnam.com/en/quizzes/thinh-luc-tai-mui-hong-xoang) · [VI](https://healthvietnam.com/quizzes/thinh-luc-tai-mui-hong-xoang) |
| 8 Oral Health & Dental Care Myths Almost Everyone Believes | `infectious-allergy-firstaid` | 8 | [EN](https://healthvietnam.com/en/quizzes/lam-tuong-cham-soc-rang-mieng) · [VI](https://healthvietnam.com/quizzes/lam-tuong-cham-soc-rang-mieng) |
| Smart Pregnancy Quiz: Nutrition, Safe Medications & Obstetric Red Flags | `life-stages` | 10 | [EN](https://healthvietnam.com/en/quizzes/me-bau-thong-thai) · [VI](https://healthvietnam.com/quizzes/me-bau-thong-thai) |
| Healthy Me Every Day! (Kids 6–12 Quiz, Mini-Games & Printable PDF) | `life-stages` | - | [EN](https://healthvietnam.com/en/quizzes/em-song-khoe-nhi-khoa-gia-dinh) · [VI](https://healthvietnam.com/quizzes/em-song-khoe-nhi-khoa-gia-dinh) |
| Parents' Home Care for Child Fever, Cough & Diarrhea: Myth or Fact? | `life-stages` | 10 | [EN](https://healthvietnam.com/en/quizzes/cha-me-xu-tri-tre-sot-ho) · [VI](https://healthvietnam.com/quizzes/cha-me-xu-tri-tre-sot-ho) |
| Menstrual Cycle, PCOS & Perimenopause: Facts vs. Myths | `life-stages` | 10 | [EN](https://healthvietnam.com/en/quizzes/chu-ky-kinh-nguyet-phu-khoa) · [VI](https://healthvietnam.com/quizzes/chu-ky-kinh-nguyet-phu-khoa) |
| Men's Health, Testosterone & Prostate Facts: Myth vs. Reality | `life-stages` | 10 | [EN](https://healthvietnam.com/en/quizzes/suc-khoe-nam-gioi-sinh-san) · [VI](https://healthvietnam.com/quizzes/suc-khoe-nam-gioi-sinh-san) |
| Home Safety & Fall Prevention Check for Older Adults | `life-stages` | 12 | [EN](https://healthvietnam.com/en/quizzes/phong-ngua-te-nga-cao-tuoi) · [VI](https://healthvietnam.com/quizzes/phong-ngua-te-nga-cao-tuoi) |
| Safe Use of AI & Online Health Information Quiz | `digital-health` | 10 | [EN](https://healthvietnam.com/en/quizzes/dung-ai-tra-cuu-y-te-an-toan) · [VI](https://healthvietnam.com/quizzes/dung-ai-tra-cuu-y-te-an-toan) |
| OTC Medication Safety & Preventing Accidental Double-Dosing | `general-lifestyle` | - | [EN](https://healthvietnam.com/en/quizzes/an-toan-dung-thuoc-khong-ke-don) · [VI](https://healthvietnam.com/quizzes/an-toan-dung-thuoc-khong-ke-don) |
| Herbal Medicine, Traditional Remedies & Drug Interaction Myths | `nutrition-fitness` | 8 | [EN](https://healthvietnam.com/en/quizzes/an-toan-thao-duoc-dong-y) · [VI](https://healthvietnam.com/quizzes/an-toan-thao-duoc-dong-y) |
| Match Skincare Actives & Avoid Steroid Cream Traps | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/hoat-chat-skincare-tranh-kem-tron) · [VI](https://healthvietnam.com/quizzes/hoat-chat-skincare-tranh-kem-tron) |
| Childhood Myopia, Glaucoma & Eye Emergency Myths | `infectious-allergy-firstaid` | 8 | [EN](https://healthvietnam.com/en/quizzes/can-thi-hoc-duong-glocom-mat) · [VI](https://healthvietnam.com/quizzes/can-thi-hoc-duong-glocom-mat) |
| Gum, Pediatric Caries, Braces & Pregnancy Oral Habits Profile (ADA) | `infectious-allergy-firstaid` | 11 | [EN](https://healthvietnam.com/en/quizzes/nha-chu-sau-rang-tre-em-nieng-rang) · [VI](https://healthvietnam.com/quizzes/nha-chu-sau-rang-tre-em-nieng-rang) |
| Viral vs. Strep Sore Throat & ENT Antibiotic Stewardship | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/khang-sinh-viem-hong-viem-tai-tmh) · [VI](https://healthvietnam.com/quizzes/khang-sinh-viem-hong-viem-tai-tmh) |
| Liver Protection Profile: Hepatitis B & Fatty Liver (MASLD) | `digestive-resp-ortho-onco` | 8 | [EN](https://healthvietnam.com/en/quizzes/viem-gan-b-gan-nhiem-mo-masld) · [VI](https://healthvietnam.com/quizzes/viem-gan-b-gan-nhiem-mo-masld) |
| Gout, Uric Acid & Osteoporosis Myths Debunked | `digestive-resp-ortho-onco` | 8 | [EN](https://healthvietnam.com/en/quizzes/gout-acid-uric-xuong-khop-viet) · [VI](https://healthvietnam.com/quizzes/gout-acid-uric-xuong-khop-viet) |
| Asthma & COPD Inhaler Mastery (GINA 2024 / GOLD 2025) | `digestive-resp-ortho-onco` | - | [EN](https://healthvietnam.com/en/quizzes/ky-thuat-xit-hit-hen-copd) · [VI](https://healthvietnam.com/quizzes/ky-thuat-xit-hit-hen-copd) |
| Kidney Stones, UTI & Prostate Health Myths Debunked | `cardio-metabolic-kidney` | 8 | [EN](https://healthvietnam.com/en/quizzes/soi-than-nhiem-trung-tieu) · [VI](https://healthvietnam.com/quizzes/soi-than-nhiem-trung-tieu) |
| Oncology Nutrition & Debunking 8 Dangerous Cancer Myths | `digestive-resp-ortho-onco` | 8 | [EN](https://healthvietnam.com/en/quizzes/dinh-duong-ung-thu-chong-tin-gia) · [VI](https://healthvietnam.com/quizzes/dinh-duong-ung-thu-chong-tin-gia) |
| Animal Bite Rabies First Aid (100% Prevention) & Adult Vaccines | `infectious-allergy-firstaid` | - | [EN](https://healthvietnam.com/en/quizzes/vac-xin-nguoi-lon-dai-uon-van) · [VI](https://healthvietnam.com/quizzes/vac-xin-nguoi-lon-dai-uon-van) |
| Urgent Maternal Warning Signs & Safe Postpartum Care | `life-stages` | - | [EN](https://healthvietnam.com/en/quizzes/cap-cuu-san-khoa-cham-soc-sau-sinh) · [VI](https://healthvietnam.com/quizzes/cap-cuu-san-khoa-cham-soc-sau-sinh) |
| Gynecologic Screening, HPV & Reproductive Health Facts | `life-stages` | 8 | [EN](https://healthvietnam.com/en/quizzes/tam-soat-phu-khoa-tinh-duc-an-toan) · [VI](https://healthvietnam.com/quizzes/tam-soat-phu-khoa-tinh-duc-an-toan) |

---

[← Back to Master Directory](./README.md) · [Remote MCP Guide](./mcp/README.md) · [FAQ](./FAQ.md) · [Editorial Standards](./EDITORIAL-STANDARDS.md)
