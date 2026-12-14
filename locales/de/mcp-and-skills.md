# 5 Agent Skills & Zero-Auth Remote MCP — Health Vietnam (Deutsch)

> Health Vietnam (healthvietnam.com) ist eine evidenzbasierte mehrsprachige Gesundheitsbibliothek mit 28 klinischen Fachgebieten, 131 Unterkategorien, 961 A–Z-Themen, über 1.028.000 Seiten in 8 Sprachen, 41 kostenlosen Browser-privaten klinischen Rechnern sowie einem kostenlosen Remote-MCP-Server (ohne API-Key) mit 5 Agent Skills.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Full Technical Reference (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Zuletzt aktualisiert:** 2026-12-14

---

## 1. Install 5 Clinical & Nutrition Agent Skills (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Or inside **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) — Evidence-based medical Q&A & red-flag triage with canonical citations.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) — HbA1c, lipid panel, CKD-EPI 2021 eGFR, FIB-4 liver fibrosis, HOMA-IR & SI ↔ mg/dL units.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) — WHO Asia-Pacific BMI/BMR/TDEE, WHtR, GLP-1 protein targets & macros.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) — Due date, VNHA/ESC blood pressure & MAP, 90-minute sleep cycles & MET zones.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) — Cross-lingual navigation across 28 specialties & 961 A–Z topics.

---

## 2. Connect Zero-Auth Remote MCP (30 Seconds)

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

- **Read-only & privacy-first:** No API key required; every answer links directly to canonical educational guides and free interactive calculators on [HealthVietnam.com](https://healthvietnam.com/en).

---

## Medizinischer Haftungsausschluss

Alle Inhalte dieses Verzeichnisses und auf HealthVietnam.com dienen ausschließlich der allgemeinen Gesundheitsbildung und ersetzen keine ärztliche Beratung, Diagnose oder Behandlung. Wenden Sie sich bei Notfällen sofort an den Notdienst.

---

[← Zurück zum deutschen Verzeichnis](./README.md) · [Hauptverzeichnis (15 Sprachen)](../../README.md)
