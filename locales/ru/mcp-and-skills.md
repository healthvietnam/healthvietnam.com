# ИИ-навыки (5 Skills) и Remote MCP без API-ключа (12 инструментов · 60 калькуляторов · 52 теста) – Health Vietnam (Русский)

> Health Vietnam (`healthvietnam.com`) — научно обоснованная многоязычная медицинская библиотека, охватывающая 28 клинических специальностей, 131 подкатегорию, 961 тему A–Z, **60 бесплатных браузерных клинических калькуляторов (60/60 через MCP)**, **52 доказательных теста о здоровье** и открытый **Remote MCP-сервер (12 инструментов только для чтения)** с 5 ИИ-навыками.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **Публичные ссылки на методологию и инструменты (EN):** [60 клинических калькуляторов](https://healthvietnam.com/en/tools) · [Методология 60 калькуляторов](https://healthvietnam.com/en/tools/methodology) · [52 теста о здоровье](https://healthvietnam.com/en/quizzes) · [Методология 52 тестов](https://healthvietnam.com/en/quizzes/methodology)
- **Методология на всех 8 активных языках сайта:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **Полная техническая документация (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Последнее обновление:** 2026-12-21

---

## 1. Установка 5 клинических и нутрициологических Agent Skills (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Или в **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Доказательные медицинские ответы, скрининг «красных флагов», 60 калькуляторов, 52 методологии тестов и канонические ссылки.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, липидограмма Sampson-NIH 2020, СКФ CKD-EPI 2021, FIB-4 и FLI, HOMA-IR, ОАК/АНЧ, щитовидная железа TSH/FT4, гепатит B REACH-B и перевод единиц СИ/США.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – ИМТ/BMR/TDEE ВОЗ АТР, WHtR, нормы белка при терапии GLP-1, макросы, учет натрия и верхние допустимые пределы (UL) добавок.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Срок родов, набор веса и преэклампсия, дозировка жаропонижающих у детей, календарь прививок, 7-дневный домашний мониторинг АД VNHA/ESC, сон и профилактика падений у пожилых.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Многоязычная навигация по 28 специальностям, 60 калькуляторам, 52 тестам и центрам методологии на 8 языках.

---

## 2. Подключение Remote MCP без API-ключа (12 инструментов · 30 секунд)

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

- **12 публичных инструментов MCP:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 с фильтрами `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134 700+ медучреждений и BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.
- **Только чтение и Zero-PHI:** API-ключ не требуется; каждый ответ ссылается на канонический HTML-адрес и досье методологии на [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology).

---

## Медицинский отказ от ответственности

Материалы данного справочника и сайта HealthVietnam.com носят исключительно информационно-образовательный характер и не заменяют очную консультацию, диагностику или лечение у квалифицированного врача. При неотложных состояниях немедленно вызывайте скорую помощь.

---

[Назад к русскому справочнику](./README.md) · [Главный справочник (15 языков)](../../README.md)
