# Public Remote MCP (12 เครื่องมือ · 60 เครื่องมือคำนวณคลินิก · 52 แบบทดสอบสุขภาพ) และ 5 AI Agent Skills – Health Vietnam (ภาษาไทย)

> Health Vietnam (`healthvietnam.com`) ให้บริการคลังความรู้สุขภาพเชิงประจักษ์, **เครื่องมือคำนวณและคัดกรองทางคลินิก Zero-PHI 60 รายการ (60/60 ผ่าน MCP)**, **แบบทดสอบสุขภาพเชิงประจักษ์ 52 ชุด** พร้อม **Remote MCP Server สาธารณะแบบไม่ต้องใช้ API Key (12 เครื่องมือแบบอ่านอย่างเดียว)** และ 5 AI Agent Skills

- **ปลายทาง Remote MCP (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **ไฟล์ค้นพบสำหรับ AI Agent:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [พอร์ทัล AI Agent (ภาษาไทย)](https://healthvietnam.com/th/ai-agent)
- **ลิงก์สาธารณะบน HealthVietnam.com (ภาษาไทย):**
  - **60 เครื่องมือคำนวณทางคลินิก:** [https://healthvietnam.com/th/tools](https://healthvietnam.com/th/tools)
  - **ศูนย์ระเบียบวิธีและหลักฐาน 60 เครื่องมือ:** [https://healthvietnam.com/th/tools/methodology](https://healthvietnam.com/th/tools/methodology)
  - **52 แบบทดสอบสุขภาพ:** [https://healthvietnam.com/th/quizzes](https://healthvietnam.com/th/quizzes)
  - **ศูนย์ระเบียบวิธีให้คะแนน 52 แบบทดสอบ:** [https://healthvietnam.com/th/quizzes/methodology](https://healthvietnam.com/th/quizzes/methodology)
- **เอกสารทางเทคนิคฉบับเต็ม (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **อัปเดตล่าสุด:** 2026-12-21

---

## 1. เชื่อมต่อ Remote MCP ไม่ต้องใช้ API Key (30 วินาที)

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

- **12 เครื่องมือ Public MCP (`lang: "th"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 รองรับการค้นหา `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134,700+ สถานพยาบาล & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`

---

## 2. ติดตั้ง 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – ถาม-ตอบการแพทย์เชิงประจักษ์ คัดกรองสัญญาณอันตรายฉุกเฉิน 60 เครื่องมือ และ 52 ระเบียบวิธีแบบทดสอบ
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – อ่านผลตรวจเลือดและแปลงหน่วย SI/US (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, ไทรอยด์ TSH/FT4, ไวรัสตับอักเสบบี REACH-B)
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – BMI/BMR/TDEE เกณฑ์ WHO เอเชียแปซิฟิก, WHtR, โปรตีนสำหรับ GLP-1, แมโคร, ติดตามโซเดียม และขีดจำกัดความปลอดภัยอาหารเสริม (UL)
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – กำหนดคลอด, น้ำหนักครรภ์/ครรภ์เป็นพิษ, ขนาดยาลดไข้เด็ก, ตารางวัคซีน, ความดันโลหิต HBPM 7 วัน, การนอน และคัดกรองผู้สูงอายุ FRAIL/STEADI
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – นำทาง 28 สาขาเฉพาะทาง 60 เครื่องมือ 52 แบบทดสอบ และศูนย์ระเบียบวิธีใน 8 ภาษา

---

## ข้อจำกัดความรับผิดชอบทางการแพทย์

ข้อมูลนี้จัดทำขึ้นเพื่อการศึกษาและอ้างอิงด้านสุขภาพเท่านั้น ไม่สามารถใช้แทนการตรวจวินิจฉัยหรือการสั่งยาโดยแพทย์ หากมีภาวะฉุกเฉินโปรดติดต่อสายด่วนฉุกเฉินทันที

---

[กลับไปที่สารบัญภาษาไทย](./README.md) · [คู่มือตั้งค่า MCP ฉบับเต็ม](../../mcp/README.md)
