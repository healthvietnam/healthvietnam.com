# 5 Agent Skills & Zero-Auth Remote MCP (12 Tools · 60 Rechner · 52 Quizze) – Health Vietnam (Deutsch)

> Health Vietnam (`healthvietnam.com`) ist eine evidenzbasierte mehrsprachige Gesundheitsbibliothek mit 28 klinischen Fachgebieten, 131 Unterkategorien, 961 A–Z-Themen, **60 kostenlosen Browser-privaten klinischen Rechnern (60/60 via MCP)**, **52 evidenzbasierten Gesundheitsquizzen** sowie einem kostenlosen **Remote-MCP-Server (12 Read-Only-Tools, ohne API-Key)** mit 5 Agent Skills.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **Öffentliche Methodik- & Rechner-Links (EN):** [60 Klinische Rechner](https://healthvietnam.com/en/tools) · [Methodik der 60 Rechner](https://healthvietnam.com/en/tools/methodology) · [52 Gesundheitsquizze](https://healthvietnam.com/en/quizzes) · [Methodik der 52 Quizze](https://healthvietnam.com/en/quizzes/methodology)
- **Methodik in allen 8 Live-Sprachen:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **Vollständige technische Referenz (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Zuletzt aktualisiert:** 2026-12-21

---

## 1. 5 Klinische & Ernährungs-Agent-Skills installieren (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Oder in **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Evidenzbasierte medizinische Q&A, Red-Flag-Triage, 60 Rechner, 52 Quiz-Methodiken & kanonische Quellen.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, Sampson-NIH-2020-Lipide, CKD-EPI-2021-eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, Schilddrüse TSH/FT4, Hepatitis B REACH-B & SI/US-Einheiten.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO-Asia-Pacific-BMI/BMR/TDEE, WHtR, GLP-1-Proteinziele, Makros, Natrium-Tracker & Supplement-Obergrenzen (UL).
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Geburtstermin, Schwangerschaftsgewicht/Präeklampsie, Fieberdosierung für Kinder, Impfplan, VNHA/ESC-7-Tage-HBPM-Blutdruck, Schlaf & Senioren-FRAIL/STEADI.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Mehrsprachige Navigation über 28 Fachgebiete, 60 Rechner, 52 Quizze und alle Methodik-Zentren in 8 Sprachen.

---

## 2. Zero-Auth Remote MCP verbinden (12 Read-Only-Tools · 30 Sekunden)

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

- **12 Public MCP Tools:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 mit `query`/`cluster`/`audience`-Filter), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134.700+ Einrichtungen & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.
- **Read-only & Zero-PHI:** Kein API-Key erforderlich; jede Antwort verlinkt auf die kanonische HTML-URL und das entsprechende Methodik-Dossier auf [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology).

---

## Medizinischer Haftungsausschluss

Alle Inhalte dieses Verzeichnisses und auf HealthVietnam.com dienen ausschließlich der allgemeinen Gesundheitsbildung und ersetzen keine ärztliche Beratung, Diagnose oder Behandlung. Wenden Sie sich bei Notfällen sofort an den Notdienst.

---

[Zurück zum deutschen Verzeichnis](./README.md) · [Hauptverzeichnis (15 Sprachen)](../../README.md)
