# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan & implementasi AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 4 — Implementasi `ach-santosi/OTAK-AI` v1 (M1 PR #1, M2 PR #2, & M3 PR #3 sudah di-merge → eksekusi Milestone 4: `.github/workflows/` + `evals/` Promptfoo + persiapan rilis `v1.0.0`)
- **Target Hasil:** Repositori publik `ach-santosi/OTAK-AI` v1 + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & cepat di iPhone/iPad
- **Di Luar Lingkup (Out of Scope):** Menaruh memori/data pribadi pengguna di `ach-santosi/OTAK-AI`; membangun pabrik software kaku 1-domain seperti `AI-Orchestra`
- **Kendala Utama:** Mobile-first (iPhone/iPad), paket berbayar ChatGPT + Claude + Antigravity, multi-domain (produktivitas + bisnis/riset + teknis/coding)
- **ID Sesi Terakhir:** `[S02]`
- **Terakhir Diperbarui:** 2026-12-31

---

## 2. Keputusan Final (`[CONFIRMED]`)
| Tanggal | ID Sesi | Keputusan | Alasan / Bukti Teknis | Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Gunakan Project Antigravity dengan resource `ach-santosi/REPO` agar `AGENTS.md` auto-load | `[VERIFIED]` Antigravity otomatis memuat `AGENTS.md` dari root repo Project tanpa tag plugin manual | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Terapkan memori 2-lapis *append-only* (`research-log.md` + `handover-archive.md`) tanpa hapus riwayat | Mencegah AI berputar-putar karena hilangnya alasan/jalur buntu lama, sambil menjaga file awal tetap ringkas | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Target 3 platform berbayar (ChatGPT + Claude + Antigravity) untuk cakupan campuran (produktivitas, bisnis/riset, teknis/coding) | Ditetapkan pengguna (`1D 2B 3C`); 1 `repo-otak` lintas 3 platform | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Arsitektur 2 repo: **`ach-santosi/OTAK-AI` (Publik)** = murni aturan inti, skills, template wajib-salin, skrip `.py`/`.yml` (0 data pengguna); **`repo-proyek` (Privat, per pengguna)** = seluruh memori, profil, & aktivitas; diskusi kita tetap disimpan di `ach-santosi/REPO` | `[VERIFIED]` `ach-santosi/OTAK-AI` publik sudah terpasang di Project ini; menghilangkan kebutuhan PAT lintas repo & mendapat menit Actions gratis *unlimited* | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 3 pilar berbasis riset untuk `OTAK-AI` v1: (1) Anti-Lupa (*Knowledge Triage* 5 tipe + *Delta-Only Writes* + auto-index `.py`), (2) Anti-Putar (*No Re-litigation Gate* `decisions.json` + pelacak hipotesis batas 2/2 + *exit criteria*), (3) *Evidence-Gated Anti-Sycophancy* (Klaim→Verifikasi→Putusan, *Anti-Flip Under Pressure*, larangan tolak tanpa data, karantina opini) | `[VERIFIED]` Berbasis riset 2025–2026 (*Compaction Cliff* arXiv:2608.22752, *ACE* arXiv:2510.04618, *HESP* arXiv:2609.33446, *SycEval*, *Ask Don't Tell* arXiv:2602.23971, *MIST* 2026) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 4 desain kecanggihan (1A–1D): (1A) 7 Composable Skills dengan `conflicts_with` & hirarki `Core > Pinned CON > Primary > Secondary > User`, (1B) 2-Layer CI Eval (Python deterministik tiap PR + Promptfoo khusus pemilik/rilis), (1C) 3 Adaptive Tiers dengan verifikasi eksternal/cross-model fresh-context, (1D) *Delta Inbox* (`.ai/inbox/`) + Reusable Workflow (`concurrency: cancel-in-progress: false`, event-driven + `paths-ignore`) | `[VERIFIED]` Berbasis riset 2025–2026 (Agent Skills arXiv:2602.12430 & CoSA 2026, Promptfoo Docs Des 2026, *Self-Correction Blind Spot* 64,5% arXiv:2606.05976, GitHub Actions Docs) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci Spesifikasi **Fase 3A (`repo-proyek`)** & **Fase 3B (`OTAK-AI`)**: *Delta Inbox* + 5 tipe memori + `DASHBOARD.md` (≤100 baris); `core/*.md` dikompilasi CI jadi `dist/CORE_BUNDLE.md` (≤8 KB, aktual 8.004 byte) untuk 1x baca mobile; `bootstrap/project-instruction.md` (≤1.800 kar., aktual 1.691 kar.); 7 skill inti; Reusable Workflows pinned `@v1` | Spesifikasi lengkap tersimpan permanen di `handover-archive.md` bagian `[S01]`; M1 (`46fafab`), M2 (`7530d6f`), & M3 (`581201e`) sudah ter-merge | `[CONFIRMED]` |

---

## 3. Opsi yang Ditolak (`[REJECTED]`) — No Re-litigation Gate
| Tanggal | ID Sesi | Opsi / Ide | Alasan Ditolak + Bukti | Syarat Buka Ulang |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Menghapus log handover lama dari repo | Menghilangkan konteks argumen/jalur buntu sehingga AI di sesi baru berputar-putar mengulang ide yang sama | Hanya jika diganti sistem arsip terindeks lain yang tetap menyimpan riwayat utuh |
| 2026-12-31 | `[S01]` | Memecah arsip ke banyak folder/file kecil sejak awal | *Over-engineering* di tahap awal dan merepotkan navigasi/audit dari iPhone/iPad | Jika `handover-archive.md` melewati ~500 baris |
| 2026-12-31 | `[S01]` | Meniru mentah arsitektur `JanggerID/AI-Orchestra` (7 peran software hardcoded + PR wajib untuk semua aksi) | `[VERIFIED]` Terlalu kaku (hanya pabrik software), birokrasi berat untuk asisten harian mobile, routing peran manual, hanya 1 track linear (`FEAT-01`), & hardcode ke 1 pemilik | Hanya adopsi pola unggulannya (*reusable workflows*, CI validator, anti-loop counter) khusus untuk Tier 3 (*High-Stakes*) |
| 2026-12-31 | `[S01]` | Menumpuk semua keahlian ke 1 *Project Instruction* atau meminta LLM menulis ulang file memori penuh tiap sesi | `[VERIFIED]` Batas *Project Instructions* ChatGPT ~8.000 karakter; penulisan ulang penuh memicu *Context Collapse* (ACE) & *Compaction Cliff* (retensi aturan anjlok ke ~10% setelah 5 putaran) | Tidak ada kecuali batasan model & fenomena *compaction cliff* terselesaikan secara native |
| 2026-12-31 | `[S01]` | *Self-critique* 2-pass internal di chat/konteks yang sama tanpa sinyal eksternal (untuk Tier 2) | `[VERIFIED]` Riset *Self-Correction Illusion* (arXiv:2606.05976; Tsui 2025) membuktikan 64,5% *Self-Correction Blind Spot* & *Confidence Amplification* | Hanya jika evaluasi memakai sinyal eksternal (tool/kode/search), model berbeda, atau sesi baru *fresh-context* |
| 2026-12-31 | `[S01]` | Menjalankan Promptfoo ber-API-key pada PR dari fork eksternal di `OTAK-AI` publik | `[VERIFIED]` Promptfoo Docs (Des 2026) memperingatkan risiko pencurian secret & eksekusi kode arbitrer dari config PR tak terpercaya | Tidak ada — wajib tetap diisolasi khusus pemilik/branch internal |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Pertanyaan Kunci:** Implementasi **Milestone 4** (`.github/workflows/` CI + Reusable Workflows `@v1` + `evals/` Promptfoo 4 suite + persiapan rilis `v1.0.0`), lalu uji nyata *end-to-end* dengan `repo-proyek` privat.
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **Antigravity:** `ach-santosi/OTAK-AI` (publik) & `ach-santosi/REPO` sudah terpasang bersamaan dan auto-load `AGENTS.md` berjalan bersih di `[S02]`.
  - **Milestone 1 (`ach-santosi/OTAK-AI` PR #1 merged `46fafab`):** `dist/CORE_BUNDLE.md` = 8.004 byte (≤ 8.192), `bootstrap/project-instruction.md` = 1.691 karakter (≤ 1.800), 6 JSON Schema kontrak.
  - **Milestone 2 (`ach-santosi/OTAK-AI` PR #2 merged `7530d6f`):** 7 file `skills/*.md` (39–46 baris/file, batas ≤ 150), validator ketat, 11/11 unit test OK.
  - **Milestone 3 (`ach-santosi/OTAK-AI` PR #3 merged `581201e`):** `templates/user-workspace/` lengkap (`DASHBOARD.md` 20/100 baris; `brain-sync.yml` memakai filter `paths` + `!` tanpa mencampur `paths-ignore`), 4 skrip `.py` stdlib murni (`build_dashboard.py`, `validate_workspace.py`, `merge_delta.py`, `sync_template.py`), **19/19 unit test OK**.
  - **Riset Fase 2 Lengkap:** *Knowledge Triage* 5 tipe (retensi 10%→96%, arXiv:2608.22752); *Delta Updates* (arXiv:2510.04618); *MIST* (karantina opini); *Agent Skills* + *CoSA* (`conflicts_with`); *Self-Correction Blind Spot* 64,5% (arXiv:2606.05976); *Promptfoo* CI security; GitHub Actions (`concurrency: cancel-in-progress: false`, cron auto-disable 60 hari).
- **Dugaan / Perlu Uji Nyata (`[ESTIMASI]`):**
  - Uji nyata *end-to-end* setelah M4 + tag `v1` selesai: tulis delta ke `.ai/inbox/` dari ChatGPT & Claude mobile → `rw-memory-sync.yml@v1` → auto-update `DASHBOARD.md` + fallback *pending inbox*.
- **Titik Buta / Risiko:**
  - Jalur pasti baca-tulis ChatGPT di akun pengguna saat integrasi `repo-proyek` nanti.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Selesai Fase 0–3 & Implementasi Milestone 1 (`ach-santosi/OTAK-AI` PR #1)
- **Dicapai:** Memori 2-lapis aktif; audit `AI-Orchestra`; riset lengkap Fase 2; spesifikasi terkunci Fase 3A–3B (`handover-archive.md` `[S01]`); repo publik `ach-santosi/OTAK-AI` dipasang ke Project ini; **Milestone 1 selesai & terverifikasi (5/5 test OK)** di branch `feat/m1-core-kernel` → PR #1 (`https://github.com/ach-santosi/OTAK-AI/pull/1`).
- **Belum Selesai:** Merge PR #1; implementasi Milestone 2 (7 `skills/*.md`), Milestone 3 (`templates/user-workspace/` + skrip Python delta/dashboard/sync + tests), dan Milestone 4 (`.github/workflows/` + `evals/` Promptfoo + rilis `v1.0.0`).
- **Langkah Pertama di Sesi Berikutnya (`[S02]`):** Baca `research-log.md`, pastikan PR #1 sudah di-merge (atau lanjut dari `feat/m1-core-kernel`), lalu bangun **Milestone 2: 7 file `skills/*.md`** + aktifkan `--require-skill-files` di validator.
