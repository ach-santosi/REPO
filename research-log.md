# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 3A — Desain Skema File & Kontrak Memori `repo-proyek` (`config.json`, `constraints.json`, `decisions.json`, `facts.json`, `delta-schema.json`, `DASHBOARD.md`)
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
| 2026-12-31 | `[S01]` | Kunci 4 desain kecanggihan hasil riset 1A–1D: (1A) 6–8 Composable Skills dengan `conflicts_with` & hirarki `Core > Primary > Secondary > User`, (1B) 2-Layer CI Eval (Python deterministik tiap PR + Promptfoo khusus pemilik/rilis), (1C) 3 Adaptive Tiers dengan verifikasi eksternal/cross-model fresh-context, (1D) *Delta Inbox* (`.ai/inbox/`) + Reusable Workflow (`concurrency: cancel-in-progress: false`, event-driven + `paths-ignore`) | `[VERIFIED]` Berbasis bukti riset 2025–2026 (Agent Skills arXiv:2602.12430 & CoSA 2026, Promptfoo Docs Des 2026, *Self-Correction Blind Spot* 64,5% arXiv:2606.05976, GitHub Actions Docs) | `[CONFIRMED]` |

---

## 3. Opsi yang Ditolak (`[REJECTED]`) — No Re-litigation Gate
| Tanggal | ID Sesi | Opsi / Ide | Alasan Ditolak + Bukti | Syarat Buka Ulang |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Menghapus log handover lama dari repo | Menghilangkan konteks argumen/jalur buntu sehingga AI di sesi baru berputar-putar mengulang ide yang sama | Hanya jika diganti sistem arsip terindeks lain yang tetap menyimpan riwayat utuh |
| 2026-12-31 | `[S01]` | Memecah arsip ke banyak folder/file kecil sejak awal | *Over-engineering* di tahap awal dan merepotkan navigasi/audit dari iPhone/iPad | Jika `handover-archive.md` melewati ~500 baris |
| 2026-12-31 | `[S01]` | Meniru mentah arsitektur `JanggerID/AI-Orchestra` (7 peran software hardcoded + PR wajib untuk semua aksi) | `[VERIFIED]` Terlalu kaku (hanya pabrik software), birokrasi berat untuk asisten harian mobile, routing peran manual, hanya 1 track linear (`FEAT-01`), & hardcode ke 1 pemilik | Hanya adopsi pola unggulannya (*reusable workflows*, CI validator, anti-loop counter) khusus untuk Tier 3 (*High-Stakes*) |
| 2026-12-31 | `[S01]` | Menumpuk semua keahlian ke 1 *Project Instruction* atau meminta LLM menulis ulang file memori penuh tiap sesi | `[VERIFIED]` Batas *Project Instructions* ChatGPT ~8.000 karakter; penulisan ulang penuh memicu *Context Collapse* (ACE) & *Compaction Cliff* (retensi aturan anjlok ke ~10% setelah 5 putaran) | Tidak ada kecuali batasan model & fenomena *compaction cliff* terselesaikan secara native |
| 2026-12-31 | `[S01]` | *Self-critique* 2-pass internal di chat/konteks yang sama tanpa sinyal eksternal (untuk Tier 2) | `[VERIFIED]` Riset *Self-Correction Illusion* (arXiv:2606.05976; Tsui 2025) membuktikan 64,5% *Self-Correction Blind Spot* & *Confidence Amplification* | Hanya jika evaluasi memakai sinyal eksternal (tool/kode/search), model berbeda, atau sesi baru *fresh-context* |
| 2026-12-31 | `[S01]` | Menjalankan Promptfoo ber-API-key pada PR dari fork eksternal di `repo-otak` publik | `[VERIFIED]` Promptfoo Docs (Des 2026) memperingatkan risiko pencurian secret & eksekusi kode arbitrer dari config PR tak terpercaya | Tidak ada — wajib tetap diisolasi khusus pemilik/branch internal |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Pertanyaan Kunci:** Mematangkan skema kontrak file `repo-proyek` (Fase 3A) agar ringan diedit AI/mobile, 100% tervalidasi mesin `.py`, dan bebas *merge conflict*.
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **Antigravity:** Auto-load `AGENTS.md` (batas 24 KB); `research-log.md` dibaca via tool.
  - **ChatGPT vs Claude (Des 2026):** Project Instructions ChatGPT ~8.000 karakter; konektor GitHub bawaan ChatGPT/Claude tercatat *read-only* (Claude Project butuh `Sync now`), sedangkan Remote MCP (`api.githubcopilot.com/mcp/`) mendukung baca-tulis *live*. Uji nyata user: konektor ChatGPT↔GitHub di akunnya bisa **baca-tulis langsung** *(jalur spesifik masih `[OPEN]`)*.
  - **Riset Fase 2 Lengkap:** *Knowledge Triage* 5 tipe (retensi 10%→96%, arXiv:2608.22752); *Delta Updates* (arXiv:2510.04618); *MIST* (karantina opini); *Agent Skills* + *CoSA* (butuh `conflicts_with`); *Self-Correction Blind Spot* 64,5% (arXiv:2606.05976); *Promptfoo* CI security; GitHub Actions (`concurrency: cancel-in-progress: false`, cron mati 60 hari inaktif).
- **Dugaan / Perlu Uji Nyata (`[ESTIMASI]`):**
  - Format skema JSON Fase 3A (`config.json`, `constraints.json`, `decisions.json`, `facts.json`, `delta-schema.json`, `DASHBOARD.md`) & perilaku konektor baca-tulis ChatGPT/Claude saat menulis file JSON kecil ke `.ai/inbox/`.
- **Titik Buta / Risiko:**
  - Jika konektor di suatu platform hanya *read-only*, alur `.ai/inbox/` harus tetap punya *fallback* (keluarkan blok JSON delta siap tempel di GitHub Mobile / Antigravity).

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Fondasi Memori, Riset Fase 2 Lengkap (3 Pilar + 1A–1D), Masuk Fase 3A
- **Dicapai:** Memori 2-lapis aktif; audit `JanggerID/AI-Orchestra`; riset lengkap 3 pilar (Anti-Lupa, Anti-Putar, Anti-Sycophancy) & 4 topik kecanggihan (1A–1D); revisi desain Tier 2 berbasis data *Self-Correction Blind Spot* 64,5%.
- **Belum Selesai:** Mematangkan & mengunci spesifikasi Fase 3A (skema kontrak file `repo-proyek`), lalu lanjut Fase 3B (`Core Kernel` & daftar 6–8 skill).
- **Langkah Pertama di Sesi Berikutnya:** Review & kunci spesifikasi skema Fase 3A, lalu lanjut ke Fase 3B.
