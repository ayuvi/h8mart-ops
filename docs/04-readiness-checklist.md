# 04 · Governance & Readiness Checklist
**Nama:** Muhammad Ayuvi Laksana Putra | Snapshot 9 Desember 2026
## 1. Credential & Akses
| Pemeriksaan | Status | Bukti |
|---|---|---|
| Credential di n8n | Belum | Credential terlihat pada node; review seluruh export diperlukan |
| Role mcp_reader dan ops_writer terpisah | Belum | Uji INSERT dengan mcp_reader perlu bukti |
| Header Auth | Siap | Webhook sukses dengan token; uji tanpa token masih perlu |
| .env tidak di repo | Siap | git check-ignore .env dan git ls-files .env kosong pada pemeriksaan sebelumnya; ulang sebelum push |
| Kuma placeholder | Siap | Sanitasi enam export dan scan pola 0 temuan; bukan jaminan bebas secret |
| Telegram token hanya di credential | Belum | Scan pola 0 temuan; review lengkap sebelum push |
| Allowlist chat | Belum | Mapping M001 dan gateway sukses; chat asing belum diuji |
| Akses instance dibatasi | Belum | Caddy blok root/signin/rest/MCP (403), health 200; editor melalui tunnel; secure cookie false untuk bootstrap; Google review pending |
## 2. Kesiapan Sistem Existing
| Sistem | Koneksi | Rate/SLA diketahui | Perilaku bila down | PIC |
|---|---|---|---|---|
| Merchant Stock API | HTTP internal mock-api | Belum ditetapkan | Retry, dead-letter, alert | Ops |
| Payment API | HTTP internal mock-api | Belum ditetapkan | 3 percobaan, dead-letter | Finance/Ops |
| Notification API | HTTP internal mock-api | Belum ditetapkan | Jalur error | Ops |
| Telegram | Bot credential + HTTPS trigger | Belum ditetapkan | Investigasi execution | IT/Ops |
| PostgreSQL | Internal Docker | Belum ditetapkan | Error workflow | DBA |
| OpenAI | Chat model via credential | Bergantung model/tier | Fallback CS dirancang, uji perlu bukti | IT/CS |
## 3. Pra-Production
| Pemeriksaan | Status | Bukti |
|---|---|---|
| Error workflow WF1–WF4 | Belum | WF5 execution 140 membuktikan WF4; cek settings export WF1–WF4 dan gateway |
| Retry/dead-letter | Siap | ../evidence/wf5/09-dead-letter-business-keys.png (M009 dan HM-SP-099, attempts 3) |
| Heartbeat dan silent failure serta durasi | Belum | Kuma Up/Down tersedia; evidence durasi di Mac; zero rows/digest kosong perlu bukti |
| Minimasi log | Belum | Alert berisi stack trace panjang; review masking dan credential |
| Rollback | Belum | Raw export tersedia; restore belum diuji |
| Biaya token | Belum | Estimasi ROI tersedia, usage aktual belum diverifikasi |

## 4. Checklist submission
- [ ] Verifikasi file evidence minimum sesuai guide/submission.md dan sensor seluruh rahasia.
- [ ] Pastikan lima workflow inti Published dan gateway Published.
- [ ] Setelah evidence lengkap, deactivate schedule sync/digest sesuai panduan dan publish ulang WF1; pertimbangkan watchdog agar tidak banjir alert setelah sync dihentikan secara sengaja (konfirmasi instruktur).
- [ ] Export ulang bila ada perubahan, sanitasi dan review; push main.
- [ ] Uji production dari luar VPS; gunakan token khusus penilaian via DM saja.
- [ ] Pastikan approval penilai dapat dilanjutkan melalui jalur yang sah; jangan publikasikan signature atau membuka editor tanpa kontrol.
- [ ] VPS tetap hidup sampai penilaian selesai. Rotasi token, hapus key instruktur, terminate VPS setelah izin.
