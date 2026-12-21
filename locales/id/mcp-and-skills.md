# Public Remote MCP (12 Alat · 60 Kalkulator Klinis · 52 Kuis Kesehatan) & 5 AI Agent Skills – Health Vietnam (Bahasa Indonesia)

> Health Vietnam (`healthvietnam.com`) menyediakan perpustakaan kesehatan berbasis bukti, **60 kalkulator & skrining klinis Zero-PHI di browser (60/60 via MCP)**, **52 kuis kesehatan interaktif** dengan 5 mesin penilaian deterministik, serta **Remote MCP Server publik tanpa API key (12 alat read-only)** bersama 5 AI Agent Skills.

- **Endpoint Remote MCP (Streamable HTTP JSON-RPC 2.0):** `https://healthvietnam.com/mcp`
- **Manifes Discovery:** [`/.well-known/mcp.json`](https://healthvietnam.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://healthvietnam.com/.well-known/agent-card.json) · [`/openapi.json`](https://healthvietnam.com/openapi.json) · [Portal AI Agent (ID)](https://healthvietnam.com/id/ai-agent)
- **Tautan Publik di HealthVietnam.com (Bahasa Indonesia):**
  - **60 Kalkulator Klinis:** [https://healthvietnam.com/id/tools](https://healthvietnam.com/id/tools)
  - **Metodologi & Bukti 60 Alat Klinis:** [https://healthvietnam.com/id/tools/methodology](https://healthvietnam.com/id/tools/methodology)
  - **52 Kuis Kesehatan Interaktif:** [https://healthvietnam.com/id/quizzes](https://healthvietnam.com/id/quizzes)
  - **Metodologi Penilaian 52 Kuis:** [https://healthvietnam.com/id/quizzes/methodology](https://healthvietnam.com/id/quizzes/methodology)
- **Referensi Teknis Lengkap (EN):** [`mcp/README.md`](../../mcp/README.md) · [`skills/README.md`](../../skills/README.md)
- **Pembaruan terakhir:** 2026-12-21

---

## 1. Hubungkan Remote MCP Tanpa API Key (30 Detik)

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

- **12 Alat Public MCP (`lang: "id"`):** `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric` (60/60), `get_clinical_methodology` (60/60), `get_health_quiz_methodology` (52/52 dengan filter `query`/`cluster`/`audience`), `calculate_vn_salary_benefits` (10), `search_medical_directory` (134.700+ faskes & BHYT), `search_healthcare_jobs`, `get_career_knowledge_graph`.

---

## 2. Pasang 5 AI Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

1. [`medical-qa-research`](../../skills/medical-qa-research/SKILL.md) – Tanya-jawab medis berbasis bukti, triase tanda bahaya darurat, 60 kalkulator & 52 metodologi kuis.
2. [`lab-result-interpreter`](../../skills/lab-result-interpreter/SKILL.md) – Interpretasi hasil lab & konversi unit SI/US (HbA1c, lipid Sampson-NIH 2020, eGFR CKD-EPI 2021, FIB-4 & FLI, HOMA-IR, CBC/ANC, tiroid TSH/FT4, Hepatitis B REACH-B).
3. [`nutrition-and-diet-planner`](../../skills/nutrition-and-diet-planner/SKILL.md) – BMI/BMR/TDEE WHO Asia-Pasifik, WHtR, target protein GLP-1, makronutrien, pelacak natrium & batas atas aman suplemen (UL).
4. [`maternal-and-family-wellness`](../../skills/maternal-and-family-wellness/SKILL.md) – HPL kehamilan, kenaikan berat/preeklamsia, dosis penurun demam anak, jadwal vaksin, tekanan darah HBPM 7 hari VNHA/ESC, tidur & skrining lansia FRAIL/STEADI.
5. [`sea-multilingual-health-navigator`](../../skills/sea-multilingual-health-navigator/SKILL.md) – Navigasi 28 spesialisasi, 60 kalkulator, 52 kuis & pusat metodologi publik dalam 8 bahasa.

---

## Penafian Medis

Informasi ini hanya untuk edukasi dan referensi kesehatan umum, bukan pengganti konsultasi, diagnosis, atau resep dokter. Untuk kondisi darurat, segera hubungi layanan gawat darurat setempat.

---

[Kembali ke Direktori Bahasa Indonesia](./README.md) · [Panduan Lengkap MCP](../../mcp/README.md)
