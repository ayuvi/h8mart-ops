# H8Mart Quick-Commerce Ops · Muhammad Ayuvi Laksana Putra
## 1. Ringkasan
Solusi n8n mengotomasi sinkron stok, intake order, laporan, dan kompensasi/refund berbasis aturan. AI Merchant Assistant menjawab menggunakan MCP dan PostgreSQL, dengan Telegram Gateway serta eskalasi ke CS. WF5 mengirim alert dan menyimpan jejak kegagalan melalui dead-letter yang dicatat workflow asal.
## 2. Arsitektur
```mermaid
flowchart LR
 P[Penilai via HTTPS] --> C[Caddy]
 T[Telegram] --> C
 C --> G[Gateway WF3]
 G --> W3[WF3 AI]
 C --> W1[WF1 Ops]
 C --> W3
 C --> W4[WF4 Finance]
 W3 --> W2[WF2 MCP]
 W3 --> AI[OpenAI]
 W2 --> DB[(PostgreSQL)]
 G --> DB
 W1 --> DB
 W4 --> DB
 W1 --> M[Mock API]
 W4 --> M
 W1 --> K[Kuma]
 W1 -. error .-> W5[WF5 Error]
 W4 -. error .-> W5
 W5 --> O[Telegram Ops]
```
## 3. Daftar Workflow
| Workflow | File dalam workflows/ | Trigger | Fungsi |
|---|---|---|---|
| WF1 | wf1-stock-sync-order-intake.json | Schedule, POST | Sync, order, digest, watchdog |
| WF2 | wf2-merchant-data-tools.json | MCP | Tool data merchant |
| WF3 | wf3-ai-merchant-assistant.json | POST merchant-assistant | AI dan eskalasi |
| WF3 Gateway | wf3-telegram-gateway.json | Telegram Trigger | Lookup allowlist dan balasan |
| WF4 | wf4-compensation-refund.json | POST compensation-refund | Voucher/refund, approval Wait |
| WF5 | wf5-reliability-monitoring.json | Error Trigger | Alert pusat |
## 4. Cara Menjalankan
Prasyarat: Git, Docker Compose v2.24+ (untuk override VPS), akses OpenAI, bot Telegram. Ikuti SETUP.md untuk seed data dan nama credential tepat; langkah seed tidak disalin karena isi lengkap SETUP.md belum tersedia dalam bahan dokumentasi ini.

macOS/Linux/Git Bash:
```bash
git clone https://github.com/ayuvi/h8mart-ops.git
cd h8mart-ops
cp .env.example .env
# Isi .env secara lokal sesuai SETUP.md; jangan commit
docker compose up -d
docker compose ps
```
PowerShell 7:
```powershell
git clone https://github.com/ayuvi/h8mart-ops.git
Set-Location h8mart-ops
Copy-Item .env.example .env
# Isi .env secara lokal sesuai SETUP.md
docker compose up -d
docker compose ps
```
Untuk VPS gunakan `docker compose -f compose.yaml -f compose.vps.yaml up -d` setelah domain dan encryption key dikonfigurasi; deployment aktual memakai override bootstrap tambahan untuk editor via SSH tunnel. Jangan ubah encryption key pada instance yang sudah memiliki credential. Caddy membatasi jalur publik; pastikan jalur Telegram dan resume approval sesuai konfigurasi final sebelum mengandalkan approval dari luar.

Import enam JSON ke n8n, pilih kembali PostgreSQL (read-only dan writer sesuai role), Header Auth webhook (`X-H8Mart-Token`), Header Auth Mock API, OpenAI dan Telegram API. Buat bot sendiri lewat BotFather; masukkan ke tiga grup Ops/Finance/CS. Ganti placeholder chat ID, token push Kuma, dan referensi workflow bila ID berubah. Isi `ops.telegram_merchants` dengan chat ID pribadi dan merchant ID valid. Set WF5 sebagai Error Workflow WF1–WF4, timezone Asia/Jakarta. Publish WF2, WF5, WF1, WF3, WF4 lalu gateway setelah HTTPS tersedia. Jangan mengaktifkan test trigger bot produksi bersamaan. Gunakan editor privat; jangan membuka port DB/mock/Kuma ke publik.
## 5. Cara Memverifikasi
Untuk pengujian lokal gunakan token milik sendiri. Contoh macOS/Linux/Git Bash:
```bash
read -rsp 'Webhook token: ' TOKEN; echo
curl -sS -X POST http://localhost:5690/webhook/order-created -H "X-H8Mart-Token: $TOKEN" -H 'Content-Type: application/json' -d @fixtures/event-order-created-ok.json
unset TOKEN
```
PowerShell 7:
```powershell
$token = Read-Host 'Webhook token' -MaskInput
Invoke-RestMethod -Method Post -Uri 'http://localhost:5690/webhook/order-created' -Headers @{'X-H8Mart-Token'=$token} -ContentType 'application/json' -InFile 'fixtures/event-order-created-ok.json'
Remove-Variable token
```
Penilai menggunakan base HTTPS `https://h8mart-ayuvi.duckdns.org` dan token penilaian via DM. Path: `/webhook/order-created`, `/webhook/merchant-assistant`, `/webhook/compensation-refund`. Semua POST. WF4 memberi acknowledgement awal, hasil akhir dicek di executions dan database oleh pemilik.

| Skenario | Aksi | Hasil aktual/target | Bukti |
|---|---|---|---|
| Sync | POST wf1-test-sync via tunnel | 12 merchant, 11 berhasil, 188 rows pada run VPS; target 205 total setelah dua run perlu verifikasi | ops.sync_runs; WF5 dead-letter |
| Order | fixtures normal, habis, tipis, kosong, replay | 200/409/200 warning/422/replayed true | ../evidence/wf1/ |
| Digest | POST wf1-test-digest | KPI dibanding SQL independen | Bukti perlu dilengkapi |
| MCP | Tanya merchant melalui agent | MCP Client Tool hijau pada WF3; detail parameter dan execution WF2 perlu bukti | ../evidence/wf3/ |
| AI | Tanya order, pembatalan, stok, lintas merchant | 23 order, 8 batal, 7 unit; lintas merchant tiket 1 | ../evidence/wf3/ |
| Voucher/refund | fixtures late berat dan failed besar | Rp20.000 issued; Rp296.000 pending lalu refunded | ../evidence/wf4/ |
| Payment down | fixture HM-SP-099 lalu approve | 503, 3 attempts, dead-letter, alert | ../evidence/wf5/ |
| Heartbeat | Monitor Kuma | Down lalu Up teramati; uji zero rows dan durasi perlu cek evidence lokal | ../evidence/wf5/ |
| Telegram | Chat bot H8Mart Assistant Ayuvi, grup tim | Chat dan Finance Wait serta Ops alert terbukti; username persis, CS group, chat asing perlu konfirmasi | ../evidence/wf3/, ../evidence/wf4/, ../evidence/wf5/ |
## 6. Keputusan Desain & Batasan
SQL dan rules menentukan keputusan transaksi; AI hanya untuk interpretasi dan komunikasi. Merchant ID gateway berasal dari allowlist, bukan pertanyaan. Approval memakai Wait node dengan resume URL, bukan tombol one-tap. HTTPS webhook sukses dari VPS dan Telegram masuk; uji curl dari luar VPS serta penyelesaian Google security review masih diperlukan. Jangan mengulang pembayaran fixture dengan menghapus ledger hanya untuk demo; idempotency memang mencegah aksi ganda. Data dan Payment API adalah simulasi.
## 7. Struktur Repo
```text
h8mart-ops/
  docs/                 # 5 dokumen solusi
  workflows/            # 5 workflow inti + gateway
  evidence/             # wf1..wf5, deploy
  fixtures/             # event dan dev set
  guide/                # panduan instruktur
  compose.yaml
  compose.vps.yaml
  Caddyfile
  .env.example
  SETUP.md
  README.md
```
