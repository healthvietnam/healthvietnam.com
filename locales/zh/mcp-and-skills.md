# 公开 Remote MCP（12项工具 · 60个临床计算器 · 52项健康测验）与 5项 AI Agent Skills – Health Vietnam (简体中文)

> Health Vietnam（`healthvietnam.com`）提供基于循证医学的多语言健康知识库、**60个浏览器本地 Zero-PHI 临床计算器与筛查工具（60/60 接入 MCP）**、**52项循证健康互动测验**（5大确定性评分引擎），以及免密钥公开 **Remote MCP 服务器（12个只读工具）**与 5项 AI Agent Skills。

- **Remote MCP 端点（免认证 Streamable HTTP）：** `https://healthvietnam.com/mcp`
- **机器发现清单：** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [AI Agent 门户（中文）](https://healthvietnam.com/zh/ai-agent)
- **HealthVietnam.com 简体中文公开页面直链：**
  - **60个临床健康计算器：** [https://healthvietnam.com/zh/tools](https://healthvietnam.com/zh/tools)
  - **60项工具方法论与循证依据：** [https://healthvietnam.com/zh/tools/methodology](https://healthvietnam.com/zh/tools/methodology)
  - **52项健康互动测验：** [https://healthvietnam.com/zh/quizzes](https://healthvietnam.com/zh/quizzes)
  - **52项测验评分方法论与循证依据：** [https://healthvietnam.com/zh/quizzes/methodology](https://healthvietnam.com/zh/quizzes/methodology)
- **完整英文技术参考：** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **最后更新：** 2026-12-21

---

## 1. 30秒连接免认证 Remote MCP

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

- **12个公开只读 MCP 工具（`lang: "zh"`）：** `search_medical_guides`、`get_medical_knowledge_graph`、`search_medical_hubs`、`list_health_topics`、`recommend_clinical_tools`、`calculate_health_metric`（60/60）、`get_clinical_methodology`（60/60）、`get_health_quiz_methodology`（52/52，支持 `query`/`cluster`/`audience` 筛选）、`calculate_vn_salary_benefits`（10项）、`search_medical_directory`（134,700+ 医疗机构与 BHYT）、`search_healthcare_jobs`、`get_career_knowledge_graph`。

---

## 2. 安装 5项 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – 循证医学问答、急症红旗分诊、60个计算器与 52项测验方法论。
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – 检验单解读与 SI/US 单位换算（HbA1c、Sampson-NIH 2020 血脂、CKD-EPI 2021 eGFR、FIB-4 与 FLI、HOMA-IR、血常规/ANC、甲状腺 TSH/FT4、乙肝 REACH-B）。
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO 亚太标准 BMI/BMR/TDEE、WHtR、GLP-1 蛋白质目标、宏量营养素、钠盐追踪与膳食补充剂安全上限（UL）。
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – 预产期、孕期体重与子痫前期、儿童退烧药剂量、疫苗接种表、VNHA/ESC 7天家庭血压、睡眠与老年衰弱防跌倒。
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – 8种语言的 28个临床专科、60个计算器、52项测验与公开方法论中心导航。

---

## 医疗免责声明

本页面及 HealthVietnam.com 内容仅供健康科普与教育参考，不可替代执业医师的诊断或处方。遇紧急医疗情况请立即拨打当地急救电话（越南为 115）。

---

[返回简体中文目录](./README.md) · [完整 MCP 配置文档](../../mcp/README.md)
