# Public Remote MCP (12 ເຄື່ອງມື · 60 ເຄື່ອງຄິດໄລ່ຄລີນິກ · 52 ແບບທົດສອບສຸຂະພາບ) ແລະ 5 AI Agent Skills – Health Vietnam (ພາສາລາວ)

> Health Vietnam (`healthvietnam.com`) ໃຫ້ບໍລິການຄັງຄວາມຮູ້ສຸຂະພາບອີງຕາມຫຼັກຖານທາງການແພດ, **60 ເຄື່ອງມືຄິດໄລ່ ແລະ ຄັດກອງທາງຄລີນິກ Zero-PHI (60/60 ຜ່ານ MCP)**, **52 ແບບທົດສອບສຸຂະພາບ** ພ້ອມ **Remote MCP Server ສາທາລະນະແບບບໍ່ຕ້ອງໃຊ້ API Key (12 ເຄື່ອງມືອ່ານຢ່າງດຽວ)** ແລະ 5 AI Agent Skills.

- **ປາຍທາງ Remote MCP (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **ເອກະສານຄົ້ນພົບສຳລັບ AI Agent:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [ໜ້າ AI Agent (ພາສາລາວ)](https://healthvietnam.com/lo/ai-agent)
- **ລິ້ງສາທາລະນະເທິງ HealthVietnam.com (ພາສາລາວ):**
  - **60 ເຄື່ອງມືຄິດໄລ່ຄລີນິກ:** [https://healthvietnam.com/lo/tools](https://healthvietnam.com/lo/tools)
  - **ວິທີການ ແລະ ຫຼັກຖານວິທະຍາສາດ 60 ເຄື່ອງມື:** [https://healthvietnam.com/lo/tools/methodology](https://healthvietnam.com/lo/tools/methodology)
  - **52 ແບບທົດສອບສຸຂະພາບ:** [https://healthvietnam.com/lo/quizzes](https://healthvietnam.com/lo/quizzes)
  - **ວິທີການຄິດໄລ່ຄະແນນ 52 ແບບທົດສອບ:** [https://healthvietnam.com/lo/quizzes/methodology](https://healthvietnam.com/lo/quizzes/methodology)
- **ເອກະສານເຕັກນິກສະບັບເຕັມ (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **ອັບເດດລ່າສຸດ:** 2026-12-21

---

## 1. ເຊື່ອມຕໍ່ Remote MCP ບໍ່ຕ້ອງໃຊ້ API Key (30 ວິນາທີ)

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

- **12 ເຄື່ອງມື Public MCP (`lang: "lo"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 ຮອງຮັບການກັ່ນຕອງ `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134,700+ ສະຖານພະຍາບານ & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.

---

## 2. ຕິດຕັ້ງ 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – ຖາມ-ຕອບການແພດທີ່ມີຫຼັກຖານອ້າງອີງ, ກວດສັນຍານສຸກເສີນ, 60 ເຄື່ອງມື ແລະ 52 ວິທີການແບບທົດສອບ.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – ອ່ານຜົນກວດເລືອດ ແລະ ປ່ຽນໜ່ວຍ SI/US (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, ຕ່ອມໄທຣອຍ TSH/FT4, ຕັບອັກເສບ B REACH-B).
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – BMI/BMR/TDEE WHO ອາຊີ-ປາຊີຟິກ, WHtR, ໂປຣຕີນ GLP-1, ແມັກໂຄຣ, ຕິດຕາມໂຊດຽມ ແລະ ຂອບເຂດປອດໄພອາຫານເສີມ (UL).
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – ວັນກຳນົດຄອດ, ນ້ຳໜັກຖືພາ/ພິດແຫ່ງຄັນ, ປະລິມານຢາຫຼຸດໄຂ້ເດັກ, ຕາຕະລາງວັກຊີນ, ຄວາມດັນເລືອດ HBPM 7 ວັນ, ການນອນ ແລະ ຜູ້ສູງອາຍຸ FRAIL/STEADI.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – ນຳທາງ 28 ຂະແໜງການແພດ, 60 ເຄື່ອງມື, 52 ແບບທົດສອບ ແລະ ສູນວິທີການໃນ 8 ພາສາ.

---

## ຂໍ້ປະຕິເສດຄວາມຮັບຜິດຊອບທາງການແພດ

ຂໍ້ມູນນີ້ແມ່ນເພື່ອການສຶກສາ ແລະ ອ້າງອີງທົ່ວໄປເທົ່ານັ້ນ, ບໍ່ສາມາດທົດແທນການກວດວິນິດໄສ ຫຼື ການສັ່ງຢາຈາກແພດໄດ້. ໃນກໍລະນີສຸກເສີນ ກະລຸນາຕິດຕໍ່ບໍລິການສຸກເສີນທັນທີ.

---

[ກັບຄືນສູ່ສາລະບານພາສາລາວ](./README.md) · [ຄູ່ມື MCP ສະບັບເຕັມ](../../mcp/README.md)
