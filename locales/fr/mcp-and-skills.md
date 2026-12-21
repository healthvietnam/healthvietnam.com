# 5 Agent Skills et Remote MCP sans authentification (12 outils · 60 calculateurs · 52 quiz) – Health Vietnam (Français)

> Health Vietnam (`healthvietnam.com`) est une bibliothèque médicale multilingue fondée sur les preuves couvrant 28 spécialités cliniques, 131 sous-spécialités, 961 sujets A–Z, **60 calculateurs cliniques gratuits privés dans le navigateur (60/60 via MCP)**, **52 quiz santé fondés sur les preuves** et un serveur **Remote MCP sans clé API (12 outils en lecture seule)** avec 5 Agent Skills.

- **Endpoint Remote MCP (Zero-Auth Streamable HTTP) :** `https://healthvietnam.com/mcp`
- **Découverte :** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **Liens publics Méthodologie & Outils (EN) :** [60 Calculateurs Cliniques](https://healthvietnam.com/en/tools) · [Méthodologie des 60 Outils](https://healthvietnam.com/en/tools/methodology) · [52 Quiz Santé](https://healthvietnam.com/en/quizzes) · [Méthodologie des 52 Quiz](https://healthvietnam.com/en/quizzes/methodology)
- **Méthodologie dans les 8 langues actives :** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **Référence technique complète (EN) :** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Dernière mise à jour :** 2026-12-21

---

## 1. Installer les 5 Agent Skills Cliniques & Nutrition (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Ou dans **Claude Code** :
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Q&R médicales fondées sur les preuves, triage d'urgence, 60 calculateurs, 52 méthodologies de quiz et citations canoniques.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, lipides Sampson-NIH 2020, eGFR CKD-EPI 2021, FIB-4 & FLI, HOMA-IR, NFS/ANC, thyroïde TSH/FT4, hépatite B REACH-B et unités SI/US.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – IMC/MB/TDEE OMS Asie-Pacifique, WHtR, protéines GLP-1, macros, suivi du sodium et limites supérieures (UL) des compléments.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Date d'accouchement, prise de poids/prééclampsie, antipyrétiques pédiatriques, calendrier vaccinal, tension artérielle HBPM 7 jours VNHA/ESC, sommeil et prévention des chutes seniors.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Navigation multilingue sur 28 spécialités, 60 calculateurs, 52 quiz et les centres de méthodologie en 8 langues.

---

## 2. Connecter le Remote MCP sans authentification (12 outils · 30 secondes)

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

- **12 outils MCP publics :** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 avec filtres `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134 700+ établissements & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.
- **Lecture seule & Zero-PHI :** Aucune clé API requise ; chaque réponse renvoie vers l'URL HTML canonique et le dossier de méthodologie sur [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology).

---

## Avertissement Médical

Les informations de ce répertoire et de HealthVietnam.com sont fournies à titre éducatif uniquement et ne remplacent pas un avis, un diagnostic ou un traitement médical professionnel. En cas d'urgence, contactez immédiatement les secours.

---

[Retour au Répertoire Français](./README.md) · [Répertoire Principal (15 langues)](../../README.md)
