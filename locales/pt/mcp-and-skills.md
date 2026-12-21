# 5 Agent Skills e Remote MCP sem API Key (12 ferramentas · 60 calculadoras · 52 quizzes) – Health Vietnam (Português)

> Health Vietnam (`healthvietnam.com`) é uma biblioteca médica multilíngue baseada em evidências que reúne 28 especialidades clínicas, 131 subespecialidades, 961 tópicos A–Z, **60 calculadoras clínicas gratuitas privadas no navegador (60/60 via MCP)**, **52 quizzes de saúde baseados em evidências** e um servidor **Remote MCP sem autenticação (12 ferramentas somente leitura)** com 5 Agent Skills.

- **Endpoint Remote MCP (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Descoberta:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **Links públicos de Metodologia & Ferramentas (EN):** [60 Calculadoras Clínicas](https://healthvietnam.com/en/tools) · [Metodologia das 60 Calculadoras](https://healthvietnam.com/en/tools/methodology) · [52 Quizzes de Saúde](https://healthvietnam.com/en/quizzes) · [Metodologia dos 52 Quizzes](https://healthvietnam.com/en/quizzes/methodology)
- **Metodologia nos 8 idiomas ativos do site:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **Referência técnica completa (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Última atualização:** 2026-12-21

---

## 1. Instalar os 5 Agent Skills Clínicos e de Nutrição (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

Ou no **Claude Code**:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Perguntas e respostas médicas baseadas em evidências, triagem de emergência, 60 calculadoras, 52 metodologias de quizzes e citações canônicas.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, perfil lipídico Sampson-NIH 2020, eGFR CKD-EPI 2021, FIB-4 & FLI, HOMA-IR, hemograma/ANC, tireoide TSH/FT4, hepatite B REACH-B e conversão SI/US.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – IMC/TMB/TDEE OMS Ásia-Pacífico, WHtR, metas proteicas GLP-1, macros, rastreador de sódio e limites seguros (UL) de suplementos.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Data provável do parto, ganho de peso/pré-eclâmpsia, antitérmicos pediátricos, calendário vacinal, pressão arterial HBPM 7 dias VNHA/ESC, sono e prevenção de quedas em idosos.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Navegação multilíngue em 28 especialidades, 60 calculadoras, 52 quizzes e centros públicos de metodologia em 8 idiomas.

---

## 2. Conectar o Remote MCP sem autenticação (12 ferramentas · 30 segundos)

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

- **12 ferramentas MCP públicas:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 com filtros `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134.700+ unidades e BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.
- **Somente leitura e Zero-PHI:** Sem necessidade de API key; cada resposta vincula à URL HTML canônica e ao dossiê de metodologia em [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology).

---

## Aviso Médico

As informações neste diretório e no HealthVietnam.com têm finalidade estritamente educacional e não substituem consulta, diagnóstico ou tratamento médico profissional. Em caso de emergência, procure atendimento imediato.

---

[Voltar ao Diretório em Português](./README.md) · [Diretório Principal (15 idiomas)](../../README.md)
