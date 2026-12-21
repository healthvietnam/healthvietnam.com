# Remote MCP Công khai (12 Công cụ · 60 Máy tính Lâm sàng · 52 Trắc nghiệm) & 5 AI Agent Skills – Health Vietnam (Tiếng Việt)

> Health Vietnam (`healthvietnam.com`) cung cấp kho tri thức y khoa dựa trên bằng chứng, **60 công cụ tính chỉ số & sàng lọc lâm sàng Zero-PHI (60/60 qua MCP)**, **52 bài trắc nghiệm sức khỏe** theo 5 engine xác định, **Trang vàng Y tế & BHYT (134.700+ cơ sở)**, cùng **Remote MCP Server công khai (12 công cụ chỉ đọc, không cần API key)** và 5 AI Agent Skills.

- **Điểm cuối Remote MCP (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Tài liệu khám phá máy đọc:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [Cổng AI Agent (Tiếng Việt)](https://healthvietnam.com/ai-agent)
- **Liên kết công khai trên HealthVietnam.com (Tiếng Việt):**
  - **60 Công cụ Lâm sàng:** [https://healthvietnam.com/tools](https://healthvietnam.com/tools)
  - **Phương pháp luận & Bằng chứng 60 Công cụ:** [https://healthvietnam.com/tools/methodology](https://healthvietnam.com/tools/methodology)
  - **52 Trắc nghiệm Sức khỏe:** [https://healthvietnam.com/quizzes](https://healthvietnam.com/quizzes)
  - **Phương pháp luận & Engine 52 Trắc nghiệm:** [https://healthvietnam.com/quizzes/methodology](https://healthvietnam.com/quizzes/methodology)
- **Tài liệu kỹ thuật đầy đủ (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Cập nhật lần cuối:** 2026-12-21

---

## 1. Kết nối Remote MCP không cần API key (30 giây)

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

- **12 công cụ MCP chỉ đọc (`lang: "vi"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 hỗ trợ lọc `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10 công cụ lương/BHXH 2026), `search_medical_directory` (134.700+ cơ sở y tế & 5.900+ mã BHYT 5 chữ số), `search_healthcare_jobs`, `get_career_knowledge_graph`.

---

## 2. Cài đặt 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Hỏi đáp y khoa có dẫn chứng, sàng lọc cờ đỏ 115, 60 công cụ & 52 trắc nghiệm.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – Đọc phiếu xét nghiệm SI/US (HbA1c, Sampson-NIH 2020 Lipid, CKD-EPI 2021 eGFR, FIB-4 & FLI, HOMA-IR, CBC/ANC, Tuyến giáp TSH/FT4, Viêm gan B REACH-B).
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – BMI/BMR/TDEE WHO Châu Á, WHtR, đạm GLP-1, macro, theo dõi muối Natri Việt Nam & giới hạn an toàn vi chất UL.
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – Ngày dự sinh, tăng cân thai kỳ/tiền sản giật, liều hạ sốt trẻ em, lịch tiêm chủng VN, huyết áp HBPM 7 ngày VNHA/ESC, giấc ngủ & người cao tuổi FRAIL/STEADI.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Điều hướng 28 chuyên khoa, 60 công cụ, 52 trắc nghiệm & trung tâm phương pháp luận trên 8 ngôn ngữ.

---

## Miễn trừ trách nhiệm y khoa

Nội dung chỉ phục vụ tham khảo và giáo dục sức khỏe, không thay thế thăm khám, chẩn đoán hoặc kê đơn của bác sĩ. Trong trường hợp cấp cứu, hãy gọi ngay **115** hoặc tới cơ sở y tế gần nhất.

---

[Quay lại Danh bạ Tiếng Việt](./README.md) · [Tài liệu MCP đầy đủ](../../mcp/README.md)
