# 01 · BRD Ringkas + Process Map As-Is / To-Be · H8Mart Quick-Commerce Ops
**Nama:** Muhammad Ayuvi Laksana Putra | **Tanggal:** 9 Desember 2026
## 1. BRD Ringkas
| Item | Isi | Sumber |
|---|---|---|
| Masalah bisnis | Stok tidak sinkron menimbulkan penolakan order; analisis pembatalan membutuhkan penarikan data; refund membutuhkan kontrol; kegagalan integrasi perlu terdeteksi | Fixtures WF1–WF5 dan data-contract.md |
| Tujuan | Stok tetap 205 baris setelah sinkron ulang (target); order normal 200, stok habis 409, input kosong 422; satu transaksi per business key; monitoring 20 menit | fixtures/README.md; hasil uji 9 Des |
| Stakeholder | Merchant, pelanggan, Ops, Finance, CS, IT administrator | guide/telegram-bot.md |
| Volume | Seed VPS: 12.540 order, 25.030 item, 205 stok; 12 merchant; sync 15 menit, digest 07.00 WIB, watchdog 5 menit | SQL VPS dan canvas WF1 |
| BR1 | Validasi event dan stok; stok tipis jika sisa <=2; replay order tidak menambah baris | WF1 hasil uji |
| BR2 | Voucher Rp20.000 bila terlambat >=30 menit dan status active/delivered; refund untuk failed dan captured; >Rp100.000 perlu approval | Node Tentukan Kebijakan WF4 |
| BR3 | Merchant hanya boleh melihat data sendiri; pertanyaan tidak layak dieskalasi; retry dan dead-letter untuk kegagalan | WF3/WF5 hasil uji |
| Scope | Stock sync, intake, digest, MCP, AI, voucher/refund mock, monitoring | Lima workflow inti + gateway Telegram |
| Out of scope | Pembayaran nyata, integrasi kurir nyata, penggantian manusia sepenuhnya | Batas lab |
## 2. Process Map As-Is (hipotesis proses manual)
```mermaid
flowchart TD
 A([Order atau event]) --> B[Ops cek stok dan status]
 B --> C{Stok cukup?}
 C -- Tidak --> E[Ops menolak dan mencatat masalah]
 C -- Ya --> F[Ops mencatat order]
 F --> G[Ops meninjau SLA dan pembatalan]
 G --> H{Refund perlu persetujuan?}
 H -- Ya --> I[Finance meninjau]
 H -- Tidak --> J[Ops memproses tindakan]
 I --> J
 J --> K[CS memberi informasi]
 E --> K
```
## 3. Process Map To-Be
```mermaid
flowchart TD
 T1([Schedule atau webhook]) --> P1[WF1 sinkron dan validasi]
 P1 --> D1{Stok cukup?}
 D1 -- Ya --> P2[Catat order]
 D1 -- Tidak --> E[Respon ditolak]
 T2([Digest]) --> D2{KPI melewati ambang?}
 D2 --> O[Telegram Ops]
 T3([Event gagal atau terlambat]) --> D3{Kebijakan kompensasi}
 D3 -- Approval --> H1[Finance: manusia]
 D3 -- Otomatis --> P3[Mock Payment]
 H1 -- Setuju --> P3
 H1 -- Tolak --> X[Catat penolakan]
 T4([Chat merchant]) --> D4[AI dan MCP]
 D4 --> D5{Lolos guardrail?}
 D5 -- Ya --> P4[Balas merchant]
 D5 -- Tidak --> H2[CS: manusia]
 P1 -. Error .-> R[WF5 alert]
 P3 -. Error .-> R
```
## 4. Tabel Translasi ke Automation Flow
| Kode | Manual | Elemen n8n | Nama node / workflow | Alasan |
|---|---|---|---|---|
| P1 | Cek stok API | HTTP Request | Ambil Stok Merchant API | Retry terkontrol |
| D1/P2 | Cek dan catat order | PostgreSQL | Cek Stok dan Catat Order Atomik | Menjaga konsistensi |
| D2 | Hitung KPI | PostgreSQL | Hitung KPI Harian | Agregasi deterministik; ambang KPI perlu konfirmasi |
| D3 | Tentukan hak kompensasi | Code | Tentukan Kebijakan | Aturan transparan |
| H1 | Persetujuan | Telegram + Wait | Minta Approval Finance / Tunggu Finance | Human-in-the-loop |
| D4 | Analisis pembatalan | AI Agent + MCP | Asisten Merchant | Menjawab dalam bahasa natural |
| D5 | Validasi respons | IF | Lolos Guardrail? | Cegah jawaban tidak layak |
| H2 | Buat tiket | PostgreSQL | Buat Tiket CS | Audit trail |
| R | Investigasi error | Error Trigger | WF5 Reliability & Monitoring | Alert terpusat |
## 5. Langkah yang Sengaja Tidak Diautomasi
| Langkah | Alasan | Bentuk |
|---|---|---|
| Persetujuan refund besar | Risiko finansial | Wait dan keputusan Finance |
| Pertanyaan di luar akses/data | Perlu penilaian manusia | Eskalasi CS |
| Pemulihan kegagalan permanen | Perlu investigasi | Dead-letter dan alert |
## 6. Asumsi & pertanyaan terbuka
As-is adalah model konseptual, bukan observasi proses perusahaan nyata. Ambang KPI digest dan hasil uji konkurensi belum dikonfirmasi. Semua transaksi memakai data sintetis dan mock API.
