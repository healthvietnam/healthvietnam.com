# 5개 AI Agent Skills 및 무인증 Remote MCP (12개 도구 · 60개 계산기 · 52개 퀴즈) – Health Vietnam (한국어)

> Health Vietnam(`healthvietnam.com`)은 28개 임상 진료과·건강 분야, 131개 하위 주제, 961개 A–Z 색인을 제공하는 근거 기반 건강 정보 라이브러리입니다. WHO 아시아-태평양 기준을 반영한 **60종 무료 브라우저 전용 임상 계산기(60/60 MCP 지원)**, **52종 근거 기반 건강 퀴즈**, 그리고 무인증 **Remote MCP 서버(12개 읽기 전용 도구 + 5개 AI Agent Skills)**를 제공합니다.

- **Remote MCP Endpoint (Zero-Auth Streamable HTTP):** `https://healthvietnam.com/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json)
- **공개 방법론 및 도구 링크(영문):** [60개 임상 계산기](https://healthvietnam.com/en/tools) · [60개 도구 방법론(Methodology)](https://healthvietnam.com/en/tools/methodology) · [52개 건강 퀴즈](https://healthvietnam.com/en/quizzes) · [52개 퀴즈 방법론(Methodology)](https://healthvietnam.com/en/quizzes/methodology)
- **8개 활성 언어 공개 방법론:** [VI](https://healthvietnam.com/tools/methodology) · [EN](https://healthvietnam.com/en/tools/methodology) · [ZH](https://healthvietnam.com/zh/tools/methodology) · [TH](https://healthvietnam.com/th/tools/methodology) · [ID](https://healthvietnam.com/id/tools/methodology) · [LO](https://healthvietnam.com/lo/tools/methodology) · [KM](https://healthvietnam.com/km/tools/methodology) · [MY](https://healthvietnam.com/my/tools/methodology)
- **전체 기술 문서(EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **최종 업데이트:** 2026-12-21

---

## 1. 5개 임상·영양 AI Agent Skills 설치 (Claude Code · Cursor · Antigravity · Codex · Windsurf)

```bash
npx skills add healthvietnam/healthvietnam.com
```

또는 **Claude Code**에서:
```text
/plugin marketplace add healthvietnam/healthvietnam.com
/plugin install health-vietnam@healthvietnam-skills
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – 근거 기반 의학 Q&A, 응급 레드플래그 선별, 60개 계산기, 52개 퀴즈 방법론 및 공식 인용.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – HbA1c, Sampson-NIH 2020 지질, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, 갑상선 TSH/FT4, B형간염 REACH-B 및 SI/US 단위 변환.
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – WHO 아시아-태평양 BMI/BMR/TDEE, WHtR, GLP-1 단백질 목표, 매크로, 나트륨 추적기 및 보충제 상한섭취량(UL).
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – 출산예정일, 임신 체중·전자간증, 소아 해열제 용량, 예방접종 일정, VNHA/ESC 7일 가정혈압, 수면 및 노인 낙상 예방.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – 8개 언어로 28개 진료과, 60개 계산기, 52개 퀴즈 및 공개 방법론 센터 탐색.

---

## 2. 무인증 Remote MCP 연결 (12개 도구 · 30초)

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

- **공개 MCP 12개 도구:** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric`(60/60), `get_clinical_methodology`(60/60), `get_health_quiz_methodology`(52/52 `query`/`cluster`/`audience` 검색 지원), `calculate_vn_salary_benefits`(10), `search_medical_directory`(134,700+ 의료기관 & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.
- **읽기 전용 & Zero-PHI:** API 키가 필요 없으며, 모든 응답은 [HealthVietnam.com](https://healthvietnam.com/en/tools/methodology)의 정규 HTML URL과 방법론 문서를 인용합니다.

---

## 의학적 면책 조항

본 디렉토리 및 HealthVietnam.com의 정보는 건강 교육 및 정보 제공 목적이며 의사의 전문적인 진단이나 치료를 대체할 수 없습니다. 응급 상황에서는 즉시 119 또는 가까운 응급실을 이용하세요.

---

[한국어 디렉토리로 돌아가기](./README.md) · [15개 언어 전체 디렉토리](../../README.md)
