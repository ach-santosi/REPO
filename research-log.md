# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 2 — Riset Mendalam Aspek Kecanggihan Inti (sebelum masuk spesifikasi & implementasi `repo-otak` v1)
- **Target Hasil:** Blueprint & implementasi `repo-otak` (publik) + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & nyaman dari iPhone/iPad
- **Di Luar Lingkup (Out of Scope):** Menaruh memori/data pribadi pengguna di `repo-otak`; membangun pabrik software kaku 1-domain seperti `AI-Orchestra`
- **Kendala Utama:** Mobile-first (iPhone/iPad), paket berbayar ChatGPT + Claude + Antigravity, multi-domain (produktivitas + bisnis/riset + teknis/coding)
- **ID Sesi Terakhir:** `[S01]`
- **Terakhir Diperbarui:** 2026-12-31

---

## 2. Keputusan Final (`[CONFIRMED]`)
| Tanggal | ID Sesi | Keputusan | Alasan / Bukti Teknis | Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Gunakan Project Antigravity dengan resource `ach-santosi/REPO` agar `AGENTS.md` auto-load | `[VERIFIED]` Antigravity otomatis memuat `AGENTS.md` dari root repo Project tanpa tag plugin manual | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Terapkan memori 2-lapis *append-only* (`research-log.md` + `handover-archive.md`) tanpa hapus riwayat | Mencegah AI berputar-putar karena hilangnya alasan/jalur buntu lama, sambil menjaga file awal tetap ringkas | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Target 3 platform berbayar (ChatGPT + Claude + Antigravity) untuk cakupan campuran (produktivitas, bisnis/riset, teknis/coding) | Ditetapkan pengguna (`1D 2B 3C`); 1 `repo-otak` lintas 3 platform | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Arsitektur 2 repo: **`repo-otak` (Publik)** = murni aturan inti, skills, template wajib-salin, skrip `.py`/`.yml` (0 data pengguna); **`repo-proyek` (Privat, per pengguna)** = seluruh memori, profil, & aktivitas | `[VERIFIED]` `repo-otak` publik menghilangkan kebutuhan Fine-Grained PAT lintas repo untuk tarik template & mendapat menit GitHub Actions gratis *unlimited* | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 3 pilar berbasis riset untuk `repo-otak` v1: (1) Anti-Lupa (*Knowledge Triage* 5 tipe + *Delta-Only Writes* + auto-index `.py`), (2) Anti-Putar (*No Re-litigation Gate* `decisions.json` + pelacak hipotesis batas 2/2 + *exit criteria*), (3) *Evidence-Gated Anti-Sycophancy* (Klaim→Verifikasi→Putusan, *Anti-Flip Under Pressure*, larangan tolak tanpa data, karantina opini) | `[VERIFIED]` Berbasis bukti riset 2025–2026 (*Compaction Cliff* arXiv:2608.22752, *ACE* arXiv:2510.04618, *HESP* arXiv:2609.33446, *SycEval*, *Ask Don't Tell* arXiv:2602.23971, *MIST* 2026) | `[CONFIRMED]` |

---

## 3. Opsi yang Ditolak (`[REJECTED]`) — No Re-litigation Gate
| Tanggal | ID Sesi | Opsi / Ide | Alasan Ditolak + Bukti | Syarat Buka Ulang |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Menghapus log handover lama dari repo | Menghilangkan konteks argumen/jalur buntu sehingga AI di sesi baru berputar-putar mengulang ide yang sama | Hanya jika diganti sistem arsip terindeks lain yang tetap menyimpan riwayat utuh |
| 2026-12-31 | `[S01]` | Memecah arsip ke banyak folder/file kecil sejak awal | *Over-engineering* di tahap awal dan merepotkan navigasi/audit dari iPhone/iPad | Jika `handover-archive.md` melewati ~500 baris |
| 2026-12-31 | `[S01]` | Meniru mentah arsitektur `JanggerID/AI-Orchestra` (7 peran software hardcoded + PR wajib untuk semua aksi) | `[VERIFIED]` Terlalu kaku (hanya pabrik software), birokrasi berat untuk asisten harian mobile, routing peran manual, hanya 1 track linear (`FEAT-01`), & hardcode ke 1 pemilik | Hanya adopsi pola unggulannya (*reusable workflows*, CI validator, anti-loop counter) khusus untuk Tier 3 (*High-Stakes*) |
| 2026-12-31 | `[S01]` | Menumpuk semua keahlian ke 1 *Project Instruction* atau meminta LLM menulis ulang file memori penuh tiap sesi | `[VERIFIED]` Batas *Project Instructions* ChatGPT ~8.000 karakter; penulisan ulang penuh memicu *Context Collapse* (ACE) & *Compaction Cliff* (retensi aturan anjlok ke ~10% setelah 5 putaran) | Tidak ada kecuali batasan model & fenomena *compaction cliff* terselesaikan secara native |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Pertanyaan Kunci:** Riset lanjutan aspek kecanggihan tambahan (routing multi-skill, automated evals kepatuhan AI, cross-model critic loop, dll.) sebelum spesifikasi v1.
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **Antigravity:** Auto-load `AGENTS.md` (batas 24 KB); `research-log.md` dibaca via tool.
  - **ChatGPT vs Claude (Des 2026):** Project Instructions ChatGPT ~8.000 karakter; konektor GitHub bawaan ChatGPT/Claude tercatat *read-only* (Claude Project butuh klik `Sync now` manual), sedangkan Remote MCP (`api.githubcopilot.com/mcp/`, bisa filter `/readonly` atau `X-MCP-Toolsets`) mendukung baca-tulis *live* (Claude Pro/Max mendukung custom remote MCP lintas Web/Desktop/iOS; dokumentasi OpenAI menempatkan custom MCP write penuh untuk Business/Enterprise/Edu).
  - **Uji Nyata User:** Pengguna mengonfirmasi konektor ChatGPT↔GitHub di akunnya bisa **baca-tulis langsung** *(jalur spesifik & pengujian di dalam Project/mobile belum dirinci — tetap dicatat sebagai `[OPEN]`)*.
  - **Audit `JanggerID/AI-Orchestra`:** Punya kekuatan di *reusable workflows* (`workflow_call`), pemisahan `[PROMPT]` vs `[CI-CHECK]`, `GUARDRAILS-39.md`, & `attempts.json`; lemah di fleksibilitas multi-talenta, birokrasi harian, routing manual, & multi-track.
  - **Riset 3 Pilar:** *Knowledge Triage* menaikkan retensi aturan kritis 10%→96% (arXiv:2608.22752); *Delta Updates* mencegah *context collapse* (arXiv:2510.04618); *MIST Benchmark* (2026) membuktikan opini user yang masuk memori sebagai fakta memicu *memory-induced sycophancy*.
- **Dugaan / Perlu Uji Nyata (`[ESTIMASI]`):**
  - Arsitektur 6 lompatan: *Adaptive Execution Tiers* (Tier 1 Fast / Tier 2 Deep / Tier 3 Production Gate), *Composable Skill Engine*, *Multi-Track Auto-Dashboard*, *Self-Improving `LESSONS.md`*, *Zero-Hardcode Plug-and-Play*, & *Cross-Platform Bridge*.
- **Titik Buta / Risiko:**
  - Jalur pasti baca-tulis ChatGPT di akun pengguna (Custom MCP vs Codex vs built-in plugin) serta perilakunya di iPhone/iPad & di dalam Project belum diverifikasi detailnya.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Fondasi Memori, Audit `AI-Orchestra`, & Riset 3 Pilar Inti
- **Dicapai:** Memori 2-lapis aktif; riset platform ChatGPT/Claude/MCP; audit penuh `JanggerID/AI-Orchestra`; mengunci arsitektur 2-repo (`repo-otak` publik + `repo-proyek` privat) dan 3 pilar riset (Anti-Lupa, Anti-Putar, *Evidence-Gated Anti-Sycophancy*).
- **Belum Selesai:** Riset tambahan aspek kecanggihan lain (dipilih `1B` oleh user), lalu perancangan spesifikasi teknis `repo-otak` v1.
- **Langkah Pertama di Sesi Berikutnya:** Jalankan riset lanjutan sesuai topik kecanggihan yang dipilih user.
