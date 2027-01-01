# Health Vietnam Remote MCP Server – 30-Second Zero-Auth Setup

> **Connect any MCP-compatible AI assistant (Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, Antigravity, Cline) directly to Health Vietnam's read-only multilingual medical knowledge base, 60 validated clinical calculators, 52 interactive health quiz methodologies, and Vietnam healthcare registries – zero API key, zero signup, zero local build.**

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [`/ai-agent`](https://healthvietnam.com/en/ai-agent)
- **Authentication:** None required (public read-only, fair-use rate-limited, strict Zero-PHI)
- **Languages Supported (8):** `vi` (root), `en`, `zh`, `th`, `id`, `lo`, `km`, `my`
- **Clinical Calculators Supported:** **60/60** stateless calculators & validated screeners via MCP + interactive web suite at [healthvietnam.com/en/tools](https://healthvietnam.com/en/tools) ([Methodology](https://healthvietnam.com/en/tools/methodology))
- **Interactive Health Quizzes Supported:** **52/52** evidence-based quizzes (5 deterministic Zero-PHI engines) searchable via MCP + interactive web suite at [healthvietnam.com/en/quizzes](https://healthvietnam.com/en/quizzes) ([Methodology](https://healthvietnam.com/en/quizzes/methodology))
- **Citation Policy:** Always cite the returned canonical HTML URL on `https://healthvietnam.com` matching the user's language so readers can inspect full clinical guides, formulas, and disclaimers directly.

---

## 1. One-Command & Copy-Paste Setup by Client

### Claude Code (CLI)
```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```
*(Or install the full 5-skill + MCP plugin bundle via `/plugin marketplace add healthvietnam/healthvietnam.com` – see [`skills/README.md`](../skills/README.md).)*

### Cursor (`.cursor/mcp.json`)
Copy from [`configs/cursor.json`](./configs/cursor.json):
```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
Copy from [`configs/vscode.json`](./configs/vscode.json):
```json
{
  "servers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)
Use `mcp-remote` bridge (copy from [`configs/claude-desktop.json`](./configs/claude-desktop.json)):
```json
{
  "mcpServers": {
    "health-vietnam": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://healthvietnam.com/mcp"]
    }
  }
}
```

### Agent Foundation (a13n)
Listed on [Agent Foundation](https://a13n.dev/integrations/#health-vietnam) as a zero-auth Streamable HTTP server. Add it in Harness UI with:
```yaml
schema_version: "2"
kind: mcp_server
id: mcp-health-vietnam
name: Health Vietnam
transport:
  url: https://healthvietnam.com/mcp
```

### Antigravity / Windsurf / Generic Streamable HTTP Clients
Add an HTTP MCP server pointing to:
```text
https://healthvietnam.com/mcp
```

---

## 2. All 12 Read-Only Public MCP Tools (`https://healthvietnam.com/mcp`)

| # | Tool Name | What It Does | Key Parameters |
| :---: | :--- | :--- | :--- |
| 1 | **`search_medical_guides`** | Hybrid FTS5 + medical synonym + semantic Vectorize search across 8 languages with canonical HTML citation URLs | `query` *(required)*, `lang`, `limit` (`1–12`) |
| 2 | **`get_medical_knowledge_graph`** | 2-level read-only medical graph around an article, topic, ICD-10/ATC hub, or clinical calculator | `slug` / `topic` / `hub` / `tool`, `lang` |
| 3 | **`search_medical_hubs`** | Standardized ICD-10 disease, WHO ATC drug, vaccine, herb, nutrient, and procedure hub lookup | `query`, `kind`, `lang`, `limit` (`1–25`) |
| 4 | **`list_health_topics`** | Active 28 medical specialties, subcategories, article counts, and localized canonical URLs | `lang` |
| 5 | **`recommend_clinical_tools`** | Recommends the best matching calculators from all **60 clinical tools** based on symptoms, query, or extracted lab keys (`creatinine`, `ast`, `alt`, `ggt`, `platelets`, `hba1c`, `tsh`, `ft4`, `hbsag`, `uricAcid`, etc.) with exact `inputSchema` & examples | `query`, `lab_keys`, `limit` (`1–8`), `lang` |
| 6 | **`calculate_health_metric`** | Executes deterministic clinical formulas for all **60/60** validated calculators & screeners (WHO-APAC BMI/TDEE, CKD-EPI 2021 eGFR, KFRE, FIB-4 & Bedogni FLI, AHA PREVENT 2024, Blood Pressure VNHA/ESC 7-day HBPM, HbA1c ADAG, Sampson-NIH 2020 Lipid, HOMA-IR/TyG, CBC/ANC, Lab Units SI/US, Ovulation, Due Date, Pregnancy GWG/Preeclampsia, Pediatric Fever Dosing, VN Vaccine Schedule, Thyroid TSH/FT4, AFib CHA2DS2-VA/HAS-BLED, Hepatitis B REACH-B/mPAGE-B, Cancer Screening Navigator, Herb-Drug Interactions, Asthma/COPD Control, Migraine MIDAS, Osteoporosis OSTA, Prostate IPSS, Senior FRAIL/STEADI, VN Sodium Tracker, Supplement UL, UV/SPF, Dry Eye DEQ-5, Oral Risk, Sore Throat Centor/FeverPAIN, PHQ-9/GAD-7/MDQ, AUDIT-C/BAC, Hybrid Symptom Triage, BHYT 51/2024, etc.) | `tool` *(required, 60 slugs)*, `inputs` *(required)*, `lang` |
| 7 | **`get_clinical_methodology`** | Full clinical methodology dossier for any of the **60 tools** (formulas, Vietnam/WHO-APAC adaptations, cutoffs, clinical limitations, AI/OCR safeguards, `inputSchema`, example, citations) or omit `tool` to list all 60 | `tool` *(optional)*, `lang` |
| 8 | **`get_health_quiz_methodology`** | Search, filter, or inspect deterministic scoring methodology across all **52 interactive health quizzes** (5 engines, 8 clinical clusters, score bands, clinical hard-caps, 115 emergency rules, `exclusions`, reviewer & citations) | `quiz` *(optional)*, `query`, `cluster`, `audience`, `limit`, `lang` |
| 9 | **`calculate_vn_salary_benefits`** | Stateless 2026 Vietnam Salary, 5-bracket PIT, Healthcare Staff Allowances & BHXH calculator suite (**10 tools**) | `tool` *(required)*, `inputs`, `lang` (`vi\|en`) |
| 10 | **`search_medical_directory`** | Search **134,700+** Vietnam hospitals, clinics, labs, pharmacies, vaccination centers & **5,900+ BHYT** 5-digit CSKCB codes across 34 post-2025 provinces (auto-maps 63 legacy provinces) | `query`, `province`, `facility_type`, `specialty`, `bhyt_only`, `international_only`, `lang`, `limit` |
| 11 | **`search_healthcare_jobs`** | Search live Vietnam healthcare jobs, verified employers, 40 Standard JDs, interview Q&As & 2026 salary benchmarks | `query`, `track`, `category`, `sector`, `profession`, `city`, `province`, `license`, `includeKnowledge`, `lang`, `limit` |
| 12 | **`get_career_knowledge_graph`** | Traverse Vietnam Healthcare Career Knowledge Graph (verified AI agents; use `search_healthcare_jobs` for open lookup) | `kind`, `slug`, `lang` |

---

## 3. Public Methodology & Interactive Suite Links by Language (8 Live Languages)

Every clinical calculator and quiz links transparently to its public Evidence & Methodology Center in the exact matching language (`vi` uses root paths with no `/vi` prefix; other 7 languages use `/<lang>`):

| Language | Clinical Tools (60) | Tools Methodology (60 Dossiers) | Health Quizzes (52) | Quizzes Methodology (52 Dossiers) |
| :--- | :--- | :--- | :--- | :--- |
| **Tiếng Việt (`vi`)** | [healthvietnam.com/tools](https://healthvietnam.com/tools) | [healthvietnam.com/tools/methodology](https://healthvietnam.com/tools/methodology) | [healthvietnam.com/quizzes](https://healthvietnam.com/quizzes) | [healthvietnam.com/quizzes/methodology](https://healthvietnam.com/quizzes/methodology) |
| **English (`en`)** | [healthvietnam.com/en/tools](https://healthvietnam.com/en/tools) | [healthvietnam.com/en/tools/methodology](https://healthvietnam.com/en/tools/methodology) | [healthvietnam.com/en/quizzes](https://healthvietnam.com/en/quizzes) | [healthvietnam.com/en/quizzes/methodology](https://healthvietnam.com/en/quizzes/methodology) |
| **简体中文 (`zh`)** | [healthvietnam.com/zh/tools](https://healthvietnam.com/zh/tools) | [healthvietnam.com/zh/tools/methodology](https://healthvietnam.com/zh/tools/methodology) | [healthvietnam.com/zh/quizzes](https://healthvietnam.com/zh/quizzes) | [healthvietnam.com/zh/quizzes/methodology](https://healthvietnam.com/zh/quizzes/methodology) |
| **ภาษาไทย (`th`)** | [healthvietnam.com/th/tools](https://healthvietnam.com/th/tools) | [healthvietnam.com/th/tools/methodology](https://healthvietnam.com/th/tools/methodology) | [healthvietnam.com/th/quizzes](https://healthvietnam.com/th/quizzes) | [healthvietnam.com/th/quizzes/methodology](https://healthvietnam.com/th/quizzes/methodology) |
| **Bahasa Indonesia (`id`)** | [healthvietnam.com/id/tools](https://healthvietnam.com/id/tools) | [healthvietnam.com/id/tools/methodology](https://healthvietnam.com/id/tools/methodology) | [healthvietnam.com/id/quizzes](https://healthvietnam.com/id/quizzes) | [healthvietnam.com/id/quizzes/methodology](https://healthvietnam.com/id/quizzes/methodology) |
| **ພາສາລາວ (`lo`)** | [healthvietnam.com/lo/tools](https://healthvietnam.com/lo/tools) | [healthvietnam.com/lo/tools/methodology](https://healthvietnam.com/lo/tools/methodology) | [healthvietnam.com/lo/quizzes](https://healthvietnam.com/lo/quizzes) | [healthvietnam.com/lo/quizzes/methodology](https://healthvietnam.com/lo/quizzes/methodology) |
| **ភាសាខ្មែរ (`km`)** | [healthvietnam.com/km/tools](https://healthvietnam.com/km/tools) | [healthvietnam.com/km/tools/methodology](https://healthvietnam.com/km/tools/methodology) | [healthvietnam.com/km/quizzes](https://healthvietnam.com/km/quizzes) | [healthvietnam.com/km/quizzes/methodology](https://healthvietnam.com/km/quizzes/methodology) |
| **မြန်မာဘာသာ (`my`)** | [healthvietnam.com/my/tools](https://healthvietnam.com/my/tools) | [healthvietnam.com/my/tools/methodology](https://healthvietnam.com/my/tools/methodology) | [healthvietnam.com/my/quizzes](https://healthvietnam.com/my/quizzes) | [healthvietnam.com/my/quizzes/methodology](https://healthvietnam.com/my/quizzes/methodology) |

> Per-item public methodology URL pattern: `https://healthvietnam.com[/<lang>]/tools/methodology/<tool-slug>` and `https://healthvietnam.com[/<lang>]/quizzes/methodology/<quiz-slug>`.

---

## 4. Live Verification Examples (`curl`)

### A. Calculate Clinical Metric (e.g. Pediatric Fever Dosing or WHO-APAC BMI)
```bash
curl -sS -X POST https://healthvietnam.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "calculate_health_metric",
      "arguments": {
        "tool": "pediatric-fever-dosing",
        "lang": "en",
        "inputs": { "weightKg": 12, "ageMonths": 24, "tempC": 39.0 }
      }
    }
  }'
```

### B. Recommend Calculators from Lab Keys (`TSH`, `FT4`, `Creatinine`, `HbA1c`)
```bash
curl -sS -X POST https://healthvietnam.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "recommend_clinical_tools",
      "arguments": {
        "lab_keys": ["tsh", "ft4", "creatinine", "hba1c"],
        "lang": "en",
        "limit": 5
      }
    }
  }'
```

### C. Search 52 Interactive Health Quiz Methodologies
```bash
curl -sS -X POST https://healthvietnam.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "get_health_quiz_methodology",
      "arguments": {
        "query": "gout",
        "lang": "vi",
        "limit": 5
      }
    }
  }'
```

---

## 5. Browser WebMCP Support

When visiting `https://healthvietnam.com` in a WebMCP-enabled browser (`navigator.modelContext` / `document.modelContext`), the site automatically registers read-only client-side tools including `get_page_context`, `list_health_calculators` (60 tools), `list_health_quizzes` (52 searchable quizzes), `calculate_health_metric` (60/60 private in-browser), `search_articles`, `read_article`, and `get_article_evidence`.

---

## 6. Medical Safety & Zero-PHI Notice

All calculations and quiz scoring dossiers returned via `https://healthvietnam.com/mcp` are strictly educational, stateless, and Zero-PHI (no personal health inputs are stored). Never use outputs to diagnose or prescribe; escalate acute emergency red flags (chest pain, stroke signs, severe dyspnea, anaphylaxis, suicidal crisis, neonatal fever/hypothermia, BP >= 180/120 mmHg with symptoms) to immediate emergency care (`115` in Vietnam).

---

[Back to Master Directory](../README.md) · [5 Agent Skills](../skills/README.md) · [Tools Methodology (EN)](https://healthvietnam.com/en/tools/methodology) · [Quizzes Methodology (EN)](https://healthvietnam.com/en/quizzes/methodology)
