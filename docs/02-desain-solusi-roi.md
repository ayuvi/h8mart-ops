# 02 · Desain Solusi + Solution Fit + ROI
**Nama:** Muhammad Ayuvi Laksana Putra
## 1. Arsitektur 5 Workflow
```mermaid
flowchart LR
 S[Schedule] --> W1[WF1 Stock Sync Order Intake Digest]
 H[Webhook order.created] --> W1
 T[Telegram] --> G[WF3 Telegram Gateway]
 G --> W3[WF3 AI Merchant Assistant]
 Q[Webhook merchant-assistant] --> W3
 W3 -->|MCP Client Tool| W2[WF2 Merchant Data Tools]
 W3 --> L[OpenAI]
 W2 --> DB[(PostgreSQL)]
 W1 --> DB
 G --> DB
 E[Webhook compensation-refund] --> W4[WF4 Compensation Refund]
 W4 --> DB
 W1 --> M[Mock API]
 W4 --> M
 W1 --> K[Uptime Kuma]
 W4 --> F[Telegram Finance + Wait]
 W3 --> C[Telegram CS]
 W1 --> O[Telegram Ops]
 W1 -. error .-> W5[WF5 Reliability Monitoring]
 W2 -. error .-> W5
 W3 -. error .-> W5
 W4 -. error .-> W5
 W5 --> O
```
## 2. Keputusan Pendekatan
| Kode | Pertanyaan | Jenis data | Pendekatan | Alasan |
|---|---|---|---|---|
| D1 | Stok cukup? | Qty dan SKU | Rule-based SQL | Tidak boleh menebak stok |
| D2 | Cancel rate/SLA melewati ambang? | KPI numerik | Rule-based | Perhitungan konsisten; ambang perlu dikonfirmasi |
| D3 | Voucher/refund dan approval? | Status, menit, nominal | Rule-based + manusia | Kontrol pembayaran |
| D4 | Mengapa order batal? | Agregat dan bahasa natural | AI + MCP | Interpretasi data terstruktur |
| D5 | Jawaban layak? | Merchant ID, output | Rule-based guardrail + CS | Batasi akses dan eskalasi |
## 3. Estimasi ROI (simulasi, bukan realisasi)
| Komponen | Rumus/asumsi | Angka |
|---|---|---|
| Ops digest | 30 menit manual - 5 menit review, 30 hari | 12,5 jam/bulan |
| CS | 300 pertanyaan × 8 menit × 70% terjawab | 28 jam |
| Finance/Ops | 100 kasus × 5 menit hemat | 8,33 jam |
| Volume | Asumsi, bukan volume aktual | 300 pertanyaan, 100 kompensasi/refund |
| Tarif tenaga | Asumsi | Rp50.000/jam |
| Penghematan | 48,83 jam × Rp50.000 | Rp2.441.667/bulan |
| LLM | Skenario GPT-5.4 mini, 300 × (3.000 input × $1,50 + 500 output × $9)/1 juta | $2,70/bulan; model dan token aktual belum diverifikasi |
| Platform | P = TCO self-hosted bulanan (dokumen 03) | P |
| Net benefit | Rp2.441.667 - P - (2,70 × kurs USD) | Bergantung biaya aktual |
| Payback | Biaya implementasi asumsi Rp2 juta / net benefit positif | Belum final |

Sumber tarif LLM pembanding: https://developers.openai.com/api/docs/pricing (diakses 9 Des 2026). Tidak mengklaim GPT-5.4 mini sebagai model yang dipakai. Risiko: tingkat jawaban benar turun dan volume rendah; jika manfaat hanya 25%, penghematan bruto Rp610.417/bulan, sebelum biaya platform dan LLM. Bila biaya melebihi manfaat, payback tidak tercapai.
## 4. Batas Automasi & Risiko
| Risiko | Dampak | Mitigasi |
|---|---|---|
| Data lintas merchant | Kebocoran | Allowlist chat, guardrail, CS |
| Hallucination | Jawaban salah | MCP, structured output, fallback |
| Payment gagal | Refund tertunda | Retry, idempotency key, dead-letter |
| Stok tidak segar | Order salah | Schedule, heartbeat, watchdog |
| Approval URL bocor | Keputusan tanpa otorisasi | Akses terbatas; signature tidak dipublikasi; identitas approver belum tervalidasi secara kuat |
