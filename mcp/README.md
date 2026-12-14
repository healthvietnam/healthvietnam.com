# Health Vietnam Remote MCP Server — 30-Second Zero-Auth Setup

> **Connect any MCP-compatible AI assistant (Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, Antigravity, Cline) directly to Health Vietnam's read-only multilingual medical knowledge base and WHO Asia-Pacific clinical calculators — zero API key, zero signup, zero local build.**

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Authentication:** None required (public read-only, rate-limited)
- **Languages Supported (8):** `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`
- **Clinical Calculators Supported:** 37 stateless calculators & validated screeners via MCP + 41 interactive clinical tools on [HealthVietnam.com/en/tools](https://healthvietnam.com/en/tools)
- **Citation Policy:** Always cite the returned canonical HTML URL on `https://healthvietnam.com` so readers can inspect full clinical guides and disclaimers directly.

---

## 1. One-Command & Copy-Paste Setup by Client

### Claude Code (CLI)
```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```
*(Or install the full 5-skill + MCP plugin bundle via `/plugin marketplace add healthvietnam/healthvietnam.com` — see [`skills/README.md`](../skills/README.md).)*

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

### Antigravity / Windsurf / Generic Streamable HTTP Clients
Add an HTTP MCP server pointing to:
```text
https://healthvietnam.com/mcp
```

---

## 2. All 5 Read-Only Clinical & Knowledge Tools

| Tool Name | What It Does | Key Parameters |
| :--- | :--- | :--- |
| **`search_medical_guides`** | Searches evidence-based health articles (conditions, symptoms, drugs, lab tests, nutrition) with canonical HTML URLs | `query` *(required)*, `lang` (`vi\|en\|zh\|lo\|km\|my\|th\|id`), `limit` (`1–12`) |
| **`calculate_health_metric`** | Executes 37 peer-reviewed clinical calculators & screeners (`bmi`, `protein`, `waist-body-fat`, `macro`, `hba1c`, `lipid`, `blood-pressure`, `homa-ir`, `egfr`, `fib4`, `sleep`, `exercise-calories`, `due-date`, `child-bmi`, `diabetes-risk`, `depression-anxiety-bipolar`, `alcohol-suite`, `nicotine-quit`, `bhyt-calculator`, `kidney-risk`, `colorectal-cancer-risk`, `ibs-screening`, `hearing-check`, `menopause-map`, `child-milestones`, `calcium-bone`, `allergy-navigator`, `seasonal-disease-advisor`, `diabetes-plate`, `celiac-risk`, `palliative-care`, `psychosis-screening`, `substance-addiction`, `teen-self-esteem`, `noise-exposure`, `cardio-prevent`, `symptom-checker`) | `tool` *(required)*, `inputs` *(required object)*, `lang` |
| **`get_clinical_methodology`** | Returns exact formula version, clinical standard (WHO-APAC, CKD-EPI 2021, VNHA/ESC, ADAG, ISSN), input schema, citations & last medical review date | `tool` *(optional)*, `lang` |
| **`list_health_topics`** | Lists all 28 medical specialties, 131 sub-specialties, article counts, and localized canonical URLs | `lang` |
| **`get_medical_knowledge_graph`** | Retrieves a 2-level read-only medical graph around an article, specialty, or calculator (linking conditions, drugs, diets, Q&A & related guides) | `slug` / `topic` / `tool`, `lang` |

---

## 3. Live 10-Second Verification Test (`curl`)

Test the live WHO Asia-Pacific BMI, BMR & TDEE calculator immediately — no API key required:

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
        "tool": "bmi",
        "lang": "en",
        "inputs": {
          "sex": "male",
          "age": 34,
          "heightCm": 172,
          "weightKg": 70,
          "activityFactor": 1.375
        }
      }
    }
  }'
```

### Verified Sample Output
```json
{
  "ok": true,
  "tool": "bmi",
  "result": {
    "bmi": 23.7,
    "category": "overweight",
    "severity": "warn",
    "bmr": 1610,
    "tdee": 2214,
    "deficitKcal": 1814,
    "healthyMinKg": 54.7,
    "healthyMaxKg": 67.7
  },
  "metadata": {
    "formulaVersion": "1.2.0",
    "lastMedicalReview": "2026-11-25",
    "clinicalStandard": "WHO Asia-Pacific & international clinical guidelines",
    "canonicalUrl": "https://healthvietnam.com/en/tools/bmi",
    "methodologyUrl": "https://healthvietnam.com/en/tools/methodology"
  }
}
```
Notice how a BMI of `23.7` is accurately flagged as **`overweight`** under **WHO Asia-Pacific cutoffs (≥ 23.0)** rather than missed by Western cutoffs (≥ 25.0), and returns the canonical URL directly for reader verification.

---

## 4. Pair With the 5 Installable Agent Skills

For best clinical accuracy, red-flag screening, and citation formatting, pair this Remote MCP server with the 5 ready-to-use `SKILL.md` playbooks in [`skills/`](../skills/README.md):
- [`medical-qa-research`](../skills/medical-qa-research/SKILL.md)
- [`lab-result-interpreter`](../skills/lab-result-interpreter/SKILL.md)
- [`nutrition-and-diet-planner`](../skills/nutrition-and-diet-planner/SKILL.md)
- [`maternal-and-family-wellness`](../skills/maternal-and-family-wellness/SKILL.md)
- [`sea-multilingual-health-navigator`](../skills/sea-multilingual-health-navigator/SKILL.md)

---

## Usage & Safety Policy

- **Read-only & Interactive Use Only:** This public MCP server is designed for real-time interactive Q&A, clinical calculation, and educational citation. Automated bulk harvesting or scraping is prohibited.
- **Medical Disclaimer:** All outputs are strictly for informational and educational reference and do not replace evaluation, diagnosis, or prescription by a licensed clinician.

---

[← Back to Master Directory](../README.md) · [5 Agent Skills](../skills/README.md) · [41 Web Calculators](../HEALTH-CALCULATORS.md)
