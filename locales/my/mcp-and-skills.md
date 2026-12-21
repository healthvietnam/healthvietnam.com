# Public Remote MCP (ကိရိယာ ၁၂ ခု · ဆေးဘက်ဆိုင်ရာ တွက်ချက်ကိရိယာ ၆၀ ခု · ကျန်းမာရေး ဉာဏ်စမ်း ၅၂ ခု) နှင့် 5 AI Agent Skills – Health Vietnam (မြန်မာဘာသာ)

> Health Vietnam (`healthvietnam.com`) သည် သက်သေအထောက်အထားအခြေခံ ကျန်းမာရေးစာကြည့်တိုက်၊ **ဘရောက်ဆာတွင်း Zero-PHI ဆေးဘက်ဆိုင်ရာ တွက်ချက်ကိရိယာ ၆၀ ခု (60/60 MCP မှတစ်ဆင့်)**၊ **ကျန်းမာရေး ဉာဏ်စမ်း ၅၂ ခု** နှင့် API Key မလိုသော အများသုံး **Remote MCP Server (ဖတ်ရှုရန်သာ ကိရိယာ ၁၂ ခု)** နှင့် 5 AI Agent Skills ကို ပေးအပ်ထားပါသည်။

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [AI Agent စာမျက်နှာ (မြန်မာ)](https://healthvietnam.com/my/ai-agent)
- **HealthVietnam.com ပေါ်ရှိ အများသုံးလင့်ခ်များ (မြန်မာဘာသာ):**
  - **ဆေးဘက်ဆိုင်ရာ တွက်ချက်ကိရိယာ ၆၀ ခု:** [https://healthvietnam.com/my/tools](https://healthvietnam.com/my/tools)
  - **ကိရိယာ ၆၀ ခု၏ တွက်ချက်နည်းလမ်းနှင့် သက်သေအထောက်အထား:** [https://healthvietnam.com/my/tools/methodology](https://healthvietnam.com/my/tools/methodology)
  - **ကျန်းမာရေး ဉာဏ်စမ်း ၅၂ ခု:** [https://healthvietnam.com/my/quizzes](https://healthvietnam.com/my/quizzes)
  - **ဉာဏ်စမ်း ၅၂ ခု၏ အမှတ်ပေးနည်းလမ်းနှင့် သက်သေအထောက်အထား:** [https://healthvietnam.com/my/quizzes/methodology](https://healthvietnam.com/my/quizzes/methodology)
- **နည်းပညာအညွှန်းအပြည့်အစုံ (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **နောက်ဆုံးအပ်ဒိတ်:** 2026-12-21

---

## 1. API Key မလိုဘဲ Remote MCP ချိတ်ဆက်ရန် (စက္ကန့် ၃၀)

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

- **အများသုံး MCP ကိရိယာ ၁၂ ခု (`lang: "my"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 `query`/`cluster`/`audience` စစ်ထုတ်နိုင်), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134,700+ ဆေးရုံ/ဆေးခန်း & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`။

---

## 2. AI Agent Skills ၅ ခု တပ်ဆင်ရန်

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – သက်သေအထောက်အထားအခြေခံ ကျန်းမာရေး အမေးအဖြေ၊ အရေးပေါ် အနီရောင်သတိပေးချက် စစ်ဆေးခြင်း၊ ကိရိယာ ၆၀ နှင့် ဉာဏ်စမ်း ၅၂ နည်းလမ်းများ။
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – သွေးစစ်ချက် ဖတ်ရှုခြင်းနှင့် SI/US ယူနစ်ပြောင်းလဲခြင်း (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, သိုင်းရွိုက် TSH/FT4, အသည်းရောင် B REACH-B)။
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO အာရှ-ပစိဖိတ် BMI/BMR/TDEE, WHtR, GLP-1 ပရိုတင်းပန်းတိုင်၊ မက်ခရို၊ ဆိုဒီယမ်နှင့် ဖြည့်စွက်စာ အများဆုံးဘေးကင်းပမာဏ (UL)။
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – မီးဖွားရက်၊ ကိုယ်ဝန်ဆောင် ကိုယ်အလေးချိန်/ကိုယ်ဝန်ဆိပ်တက်၊ ကလေးအဖျားကျဆေးပမာဏ၊ ကာကွယ်ဆေးဇယား၊ ၇ ရက် အိမ်တွင်းသွေးပေါင်ချိန် HBPM၊ အိပ်စက်ခြင်းနှင့် သက်ကြီးရွယ်အို FRAIL/STEADI။
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – ဘာသာစကား ၈ မျိုးဖြင့် အထူးကုဘာသာရပ် ၂၈ ခု၊ ကိရိယာ ၆၀၊ ဉာဏ်စမ်း ၅၂ နှင့် အများသုံး နည်းလမ်းဗဟိုများ ရှာဖွေရန်။

---

## ဆေးဘက်ဆိုင်ရာ သတိပေးချက်

ဤအချက်အလက်များသည် ကျန်းမာရေး ပညာပေးနှင့် ကိုးကားရန်အတွက်သာ ဖြစ်ပြီး ဆရာဝန်၏ စစ်ဆေးမှု၊ ရောဂါရှာဖွေမှု သို့မဟုတ် ဆေးညွှန်းကို အစားထိုးနိုင်ခြင်းမရှိပါ။ အရေးပေါ်အခြေအနေတွင် နီးစပ်ရာ အရေးပေါ်ဌာနသို့ ချက်ချင်းဆက်သွယ်ပါ။

---

[မြန်မာဘာသာ လမ်းညွှန်သို့ ပြန်သွားရန်](./README.md) · [MCP လမ်းညွှန်အပြည့်အစုံ](../../mcp/README.md)
