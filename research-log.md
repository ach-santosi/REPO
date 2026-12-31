# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan & implementasi AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 4 — Implementasi `repo-otak` v1 (Menunggu repo publik OTAK disiapkan & dihubungkan user)
- **Target Hasil:** Repositori publik `repo-otak` v1 + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & cepat di iPhone/iPad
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
| 2026-12-31 | `[S01]` | Kunci 3 pilar berbasis riset untuk `repo-otak` v1: (1) Anti-Lupa (*Knowledge Triage* 5 tipe + *Delta-Only Writes* + auto-index `.py`), (2) Anti-Putar (*No Re-litigation Gate* `decisions.json` + pelacak hipotesis batas 2/2 + *exit criteria*), (3) *Evidence-Gated Anti-Sycophancy* (Klaim→Verifikasi→Putusan, *Anti-Flip Under Pressure*, larangan tolak tanpa data, karantina opini) | `[VERIFIED]` Berbasis riset 2025–2026 (*Compaction Cliff* arXiv:2608.22752, *ACE* arXiv:2510.04618, *HESP* arXiv:2609.33446, *SycEval*, *Ask Don't Tell* arXiv:2602.23971, *MIST* 2026) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 4 desain kecanggihan (1A–1D): (1A) 7 Composable Skills dengan `conflicts_with` & hirarki `Core > Pinned CON > Primary > Secondary > User`, (1B) 2-Layer CI Eval (Python deterministik tiap PR + Promptfoo khusus pemilik/rilis), (1C) 3 Adaptive Tiers dengan verifikasi eksternal/cross-model fresh-context, (1D) *Delta Inbox* (`.ai/inbox/`) + Reusable Workflow (`concurrency: cancel-in-progress: false`, event-driven + `paths-ignore`) | `[VERIFIED]` Berbasis riset 2025–2026 (Agent Skills arXiv:2602.12430 & CoSA 2026, Promptfoo Docs Des 2026, *Self-Correction Blind Spot* 64,5% arXiv:2606.05976, GitHub Actions Docs) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci Spesifikasi **Fase 3A (`repo-proyek`)** & **Fase 3B (`repo-otak`)**: *Delta Inbox* + 5 tipe memori + `DASHBOARD.md` (≤100 baris); `core/*.md` dikompilasi CI jadi `dist/CORE_BUNDLE.md` (≤5 KB) untuk 1x baca mobile; `bootstrap/project-instruction.md` (≤1.800 kar.); 7 skill inti; Reusable Workflows pinned `@v1` | Spesifikasi lengkap tersimpan permanen di `handover-archive.md` bagian `[S01]` agar nol detail hilang di sesi `[S02]` | `[CONFIRMED]` |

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
- **Pertanyaan Kunci:** Memulai implementasi fisik `repo-otak` v1 setelah user menyiapkan repo publik OTAK (nama repo, visibilitas publik, & pemasangan ke Project Antigravity).
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **Antigravity:** Auto-load `AGENTS.md` (batas 24 KB); `research-log.md` dibaca via tool. Catatan *edge case*: jika 2 repo terpasang sekaligus di 1 Project, CWD default jadi `/home/antigravity` (perlu diverifikasi saat repo OTAK dipasang).
  - **ChatGPT vs Claude (Des 2026):** Project Instructions ChatGPT ~8.000 kar.; konektor GitHub bawaan ChatGPT/Claude tercatat *read-only* (Claude Project butuh `Sync now`), sedangkan Remote MCP (`api.githubcopilot.com/mcp/`) mendukung baca-tulis *live*. Uji nyata user: konektor ChatGPT↔GitHub di akunnya bisa **baca-tulis langsung** *(jalur spesifik masih `[OPEN]`)*.
  - **Riset Fase 2 Lengkap:** *Knowledge Triage* 5 tipe (retensi 10%→96%, arXiv:2608.22752); *Delta Updates* (arXiv:2510.04618); *MIST* (karantina opini); *Agent Skills* + *CoSA* (`conflicts_with`); *Self-Correction Blind Spot* 64,5% (arXiv:2606.05976); *Promptfoo* CI security; GitHub Actions (`concurrency: cancel-in-progress: false`, cron auto-disable 60 hari).
- **Dugaan / Perlu Uji Nyata (`[ESTIMASI]`):**
  - Uji nyata *end-to-end* di Fase 4: tulis delta ke `.ai/inbox/` dari ChatGPT & Claude mobile → `rw-memory-sync.yml@v1` → auto-update `DASHBOARD.md` + fallback *pending inbox* jika pindah AI < 40 detik.
- **Titik Buta / Risiko:**
  - Jalur pasti baca-tulis ChatGPT di akun pengguna & perilaku *auto-load* `AGENTS.md` saat 2 repo terpasang di 1 Project Antigravity.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Selesai Fase 0–3 (Fondasi Memori, Riset Lengkap, & Spesifikasi 2-Repo Terkunci)
- **Dicapai:** Mematangkan memori 2-lapis *append-only*; audit benchmark `JanggerID/AI-Orchestra`; riset mendalam berbasis bukti (3 pilar inti + 1A–1D); mengunci spesifikasi lengkap **Fase 3A (`repo-proyek`)** & **Fase 3B (`repo-otak`)** (rincian struktur folder & skema JSON tersimpan utuh di `handover-archive.md` bagian `[S01]`).
- **Belum Selesai:** User sedang menyiapkan repositori publik untuk `repo-otak`; implementasi fisik seluruh file, skrip `.py`, unit test, & Reusable Workflows v1 belum dibuat.
- **Langkah Pertama di Sesi Berikutnya (`[S02]`):** Baca `research-log.md` + cek detail cetak biru `[S01]` di `handover-archive.md`; terima nama/akses repo publik OTAK yang disiapkan user; lalu mulai bangun implementasi `repo-otak` v1 secara bertahap (Milestone 1: `core/` + `dist/CORE_BUNDLE.md` + `bootstrap/` + `registry/`; Milestone 2: 7 `skills/`; Milestone 3: `templates/user-workspace/` + `scripts/*.py` + `tests/`; Milestone 4: `.github/workflows/` + `evals/` Promptfoo + rilis tag `v1.0.0`).
