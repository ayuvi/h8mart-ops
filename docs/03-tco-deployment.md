# 03 · TCO 12 Bulan + Keputusan Deployment
**Nama:** Muhammad Ayuvi Laksana Putra
## 1. Opsi yang Dibandingkan
| Opsi | Bentuk | Awal | Bulanan | 12 bulan | Catatan |
|---|---|---|---|---|---|
| Cloud | n8n Starter | €0 asumsi setup | €20 minimum, billed annually | €240 minimum | Kuota eksekusi harus disesuaikan; belum termasuk DB/mock/API |
| Self-hosted | EC2 + Docker | Rp0 perangkat | P = biaya AWS + admin | 12P | Kontrol jaringan dan data |
| On-premise | Server organisasi | H (harga pengadaan belum tersedia) | listrik + admin + backup | H + 12 × biaya bulanan | Kontrol fisik, butuh operasi internal |

Referensi 9 Des 2026: https://n8n.io/pricing/ ; https://aws.amazon.com/ec2/pricing/on-demand/ ; https://aws.amazon.com/ebs/pricing/ ; https://aws.amazon.com/vpc/pricing/ . Tarif AWS region, kurs aktual, dan biaya backup belum terverifikasi dari billing; tidak diisi dengan angka rekaan. Rumus self-hosted: P = kurs USD × (730 × tarif instance per jam + kapasitas EBS × tarif GB-bulan + snapshot GB × tarif + 730 × tarif IPv4 + egress) + 2 jam admin × Rp50.000. Domain DuckDNS digunakan; biaya domain diasumsikan nol. LLM dihitung terpisah dalam ROI. Kredit AWS bukan biaya berkelanjutan.
## 2. Keputusan & Justifikasi
Self-hosted VPS dipilih untuk kontrol jaringan dan reproduksibilitas Docker Compose; memungkinkan HTTPS untuk Telegram dan penilai. Database serta MCP tidak diekspos langsung. Data lab sintetis; untuk produksi nyata perlu minimisasi data, pengaturan retensi dan evaluasi UU PDP.
## 3. Rencana Deployment (final)
| Item | Nilai |
|---|---|
| Penyedia | AWS EC2 Ubuntu; 2 CPU, RAM sekitar 4 GiB, filesystem 58 GiB, swap 2 GiB teramati; tipe instance/region dan volume billing perlu konfirmasi |
| Services | n8n 2.44.7, task-runners, PostgreSQL 16, PostgREST, mock-api, Kuma, Caddy |
| Variabel | DOMAIN_NAME, SSL_EMAIL, N8N_ENCRYPTION_KEY, WEBHOOK_URL, WEBHOOK_TOKEN; nilai rahasia tidak dicantumkan |
| DB n8n | Backend persistence belum dikonfirmasi; database bisnis PostgreSQL h8mart |
| HTTPS | DuckDNS + Caddy; domain h8mart-ayuvi.duckdns.org; API HTTPS teruji, Google security review masih belum dikonfirmasi selesai |
| Production URL | /webhook/order-created, /webhook/merchant-assistant, /webhook/compensation-refund; token via DM |
| Backup | Enam export workflow raw di luar repo, versi sanitized untuk submission. Rencana backup DB harian dan restore rehearsal; belum terbukti |
## 4. Bukti Verifikasi
| Bukti | File |
|---|---|
| Docker VPS | ../evidence/deploy/01-vps-docker-ps.png |
| HTTPS webhook | ../evidence/deploy/03-vps-production-webhook.png (uji dari VPS, bukan luar VPS) |
| DNS ownership | ../evidence/deploy/04-domain-ownership.png |
| Security issue | ../evidence/deploy/05-google-security-issue.png |
| HTTPS browser tanpa warning, curl dari luar VPS | Belum ada bukti final |
