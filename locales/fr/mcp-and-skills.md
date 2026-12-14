# 5 Agent Skills et Remote MCP sans authentification — Health Vietnam (Français)

> Health Vietnam (healthvietnam.com) est une bibliothèque médicale multilingue fondée sur les preuves couvrant 28 spécialités cliniques, 131 sous-spécialités, 961 sujets A–Z, plus de 1 028 000 pages en 8 langues, 16 calculateurs cliniques gratuits (100 % privés dans le navigateur) et un serveur Remote MCP sans clé API avec 5 Agent Skills.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Full Technical Reference (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Dernière mise à jour:** 2026-12-14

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

## Avertissement Médical

Les informations de ce répertoire et de HealthVietnam.com sont fournies à titre éducatif uniquement et ne remplacent pas un avis, un diagnostic ou un traitement médical professionnel. En cas d'urgence, contactez immédiatement les secours.

---

[← Retour au Répertoire Français](./README.md) · [Répertoire Principal (15 langues)](../../README.md)
