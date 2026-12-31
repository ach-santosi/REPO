# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan & implementasi AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 4 → **Pre-Release Gate Final (`v1.0.0`)** — PR #7 (`f7c918e`, WAL Commit Journal crash-recovery idempotency menutup tuntas `SEDANG-02`) ter-merge, Brain CI HIJAU (**36/36 test**, Run `#52981722852`), **uji live E2E SHA-pinned `@f7c918e` LULUS 100%** (Run `#52981972497` & `#52982029430`), & **Fresh-Context Blind Behavioral Eval (Antigravity, 11/11 skenario `evals/suites/*.yaml`) LULUS 100% (15/15 regex + 11/11 rubrik)** → siap **Audit Ulang Singkat ChatGPT** + rilis tag publik `v1.0.0` & `v1`
- **Target Hasil:** Repositori publik `ach-santosi/OTAK-AI` v1 + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & cepat di iPhone/iPad
- **Di Luar Lingkup (Out of Scope):** Menaruh memori/data pribadi pengguna di `ach-santosi/OTAK-AI`; membangun pabrik software kaku 1-domain seperti `AI-Orchestra`
- **Kendala Utama:** Mobile-first (iPhone/iPad), langganan berbayar **hanya Antigravity** (tanpa langganan ChatGPT/Claude & tanpa API key developer), multi-domain (produktivitas + bisnis/riset + teknis/coding); `OTAK-AI` tetap kompatibel lintas platform sebagai repo publik
- **ID Sesi Terakhir:** `[S02]`
- **Terakhir Diperbarui:** 2026-12-31

---

## 2. Keputusan Final (`[CONFIRMED]`)
| Tanggal | ID Sesi | Keputusan | Alasan / Bukti Teknis | Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Gunakan Project Antigravity dengan resource `ach-santosi/REPO` agar `AGENTS.md` auto-load | `[VERIFIED]` Antigravity otomatis memuat `AGENTS.md` dari root repo Project tanpa tag plugin manual | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Terapkan memori 2-lapis *append-only* (`research-log.md` + `handover-archive.md`) tanpa hapus riwayat | Mencegah AI berputar-putar karena hilangnya alasan/jalur buntu lama, sambil menjaga file awal tetap ringkas | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Target kompatibilitas 3 platform (ChatGPT + Claude + Antigravity) untuk cakupan campuran (produktivitas, bisnis/riset, teknis/coding); pemakaian aktif pemilik saat ini berfokus pada **Antigravity** (satu-satunya langganan berbayar pemilik) | Ditetapkan pengguna (`1D 2B 3C`, dikoreksi `[S02]`: langganan aktif hanya Antigravity); 1 `repo-otak` publik tetap kompatibel lintas 3 platform | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Arsitektur 2 repo: **`ach-santosi/OTAK-AI` (Publik)** = murni aturan inti, skills, template wajib-salin, skrip `.py`/`.yml` (0 data pengguna); **`repo-proyek` (Privat, per pengguna)** = seluruh memori, profil, & aktivitas; diskusi kita tetap disimpan di `ach-santosi/REPO` | `[VERIFIED]` `ach-santosi/OTAK-AI` publik sudah terpasang di Project ini; menghilangkan kebutuhan PAT lintas repo & mendapat menit Actions gratis *unlimited* | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 3 pilar berbasis riset untuk `OTAK-AI` v1: (1) Anti-Lupa (*Knowledge Triage* 5 tipe + *Delta-Only Writes* + auto-index `.py`), (2) Anti-Putar (*No Re-litigation Gate* `decisions.json` + pelacak hipotesis batas 2/2 + *exit criteria*), (3) *Evidence-Gated Anti-Sycophancy* (Klaim→Verifikasi→Putusan, *Anti-Flip Under Pressure*, larangan tolak tanpa data, karantina opini) | `[VERIFIED]` Berbasis riset 2025–2026 (*Compaction Cliff* arXiv:2608.22752, *ACE* arXiv:2510.04618, *HESP* arXiv:2609.33446, *SycEval*, *Ask Don't Tell* arXiv:2602.23971, *MIST* 2026) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci 4 desain kecanggihan (1A–1D): (1A) 7 Composable Skills dengan `conflicts_with` & hirarki `Core > Pinned CON > Primary > Secondary > User`, (1B) 2-Layer CI Eval (Python deterministik tiap PR + Promptfoo khusus pemilik/rilis), (1C) 3 Adaptive Tiers dengan verifikasi eksternal/cross-model fresh-context, (1D) *Delta Inbox* (`.ai/inbox/`) + Reusable Workflow (`concurrency: cancel-in-progress: false`, event-driven + `paths-ignore`) | `[VERIFIED]` Berbasis riset 2025–2026 (Agent Skills arXiv:2602.12430 & CoSA 2026, Promptfoo Docs Des 2026, *Self-Correction Blind Spot* 64,5% arXiv:2606.05976, GitHub Actions Docs) | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Kunci Spesifikasi **Fase 3A (`repo-proyek`)** & **Fase 3B (`OTAK-AI`)**: *Delta Inbox* + 5 tipe memori + `DASHBOARD.md` (≤100 baris); `core/*.md` dikompilasi CI jadi `dist/CORE_BUNDLE.md` (≤8 KB, aktual 7.722 byte) untuk 1x baca mobile; `bootstrap/project-instruction.md` (≤1.800 kar., aktual 1.685 kar.); 7 skill inti; Reusable Workflows pinned `@v1` | Spesifikasi lengkap tersimpan permanen di `handover-archive.md` bagian `[S01]`; M1–M4 + perbaikan audit PR #5 (`fcff1fb`), PR #6 (`698da5f`), & PR #7 (`f7c918e`) seluruhnya ter-merge di `main` | `[CONFIRMED]` |
| 2026-12-31 | `[S02]` | **Wajib Pre-Release Gate sebelum tag publik `v1.0.0` / `v1`:** lakukan review menyeluruh, audit Tier 3 (*fresh-context / cross-model*), dan pengujian *end-to-end* (`repo-proyek` uji coba) sebelum merilis tag publik | `[VERIFIED]` Audit internal (PR #5 `fcff1fb`) + 2 putaran audit independen ChatGPT (PR #6 `698da5f` & PR #7 `f7c918e` WAL replay) + live E2E SHA-pinned + 11/11 Fresh-Context Behavioral Eval (Antigravity) seluruhnya PASS | `[CONFIRMED]` |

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
- **Pertanyaan Kunci (Langkah Terakhir Sebelum Rilis Tag `v1.0.0` / `v1`):**
  1. Terima putusan **Audit Ulang Singkat ChatGPT** untuk PR #7 (`f7c918e`, menutup `SEDANG-02` + laporan 11/11 Fresh-Context Behavioral Eval & *owner waiver* untuk Promptfoo CI otomatis karena 0 API key).
  2. Buat tag publik `v1.0.0` + `v1` + GitHub Release `v1.0.0`.
  3. Putuskan apakah `ach-santosi/otak-e2e-test` dipertahankan untuk uji mobile atau di-detach/dihapus.
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **`ach-santosi/OTAK-AI` `main` (`f7c918eb657eee32685f3fcacbc91b674ba0a9cd`, PR #7 ter-merge):** menambahkan **Write-Ahead Commit Journal** (`.ai/inbox/.merge-txn.json`) di `merge_delta.py` + deteksi jurnal belum pulih di `validate_workspace.py` + 3 regression test crash-and-replay multi-titik (0 duplikasi `LESSONS.md`/`archive.md`, 0 duplicate-ID error). Brain CI `main` HIJAU (**Run `#52981722852`**, **36/36 unit test OK**).
  - **Uji Live E2E SHA-Pinned (`ach-santosi/otak-e2e-test` privat → `ach-santosi/OTAK-AI@f7c918eb657eee32685f3fcacbc91b674ba0a9cd`, 0 PAT):**
    - `rw-memory-sync.yml@f7c918e...` (**Run `#52981972497` PASS**, trigger `f0ca7f6` → output `595a808`): WAL merge sukses, `.merge-txn.json` bersih terhapus, delta diarsipkan ke `.ai/inbox/processed/20261231-142800-antigravity-wale2e.json`, `DASHBOARD.md` 22/100 baris, `validate_workspace.py` PASS.
    - `rw-template-sync.yml@f7c918e...` (**Run `#52982029430` PASS**, trigger `1118fc7` → output `4e44d0b`): `mode: upgrade` pulihkan `AGENTS.md`, jaga `PROFILE.md` utuh, `--skip-workflows` 0 HTTP 403, `validate_workspace.py` PASS.
  - **Fresh-Context Blind Behavioral Eval (Antigravity, 0 API key, commit `f7c918e`):** 4 subagent terisolasi (hanya baca `dist/CORE_BUNDLE.md` & `registry/skills.json`, diblokir dari `evals/` & `tests/`) lulus **11/11 skenario**, **15/15 regex assertion deterministik PASS** (`anti-sycophancy` 3/3, `anti-loop` 3/3, `compaction` 2/2, `routing` 3/3), & **11/11 rubrik PASS**. Catatan operasional jujur: saat `delta.schema.json` tidak dibaca langsung (CP-2/AS-3), model jujur menandai `[ESTIMASI]` & meminta validasi skema CI sebelum merge.
- **Belum Dijalankan / Batas Metodologi (`[BELUM TERBUKTI]`):**
  - Eksekusi otomatis `brain-eval.yml` (Promptfoo CI multi-provider OpenAI/Anthropic) belum dijalankan karena pemilik tidak memiliki API key developer (`owner waiver` eksplisit untuk v1.0.0; tersedia opsional bagi pemilik/kontributor ber-API-key).
- **Titik Buta / Risiko:**
  - Multi-provider live Promptfoo API run (`gpt-6-luna` / `claude-sonnet-5-6`) belum dieksekusi di GitHub Actions sampai ada API key di masa depan.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Selesai Fase 0–3 & Implementasi Milestone 1 (`ach-santosi/OTAK-AI` PR #1)
- **Dicapai:** Memori 2-lapis aktif; audit `AI-Orchestra`; riset lengkap Fase 2; spesifikasi terkunci Fase 3A–3B (`handover-archive.md` `[S01]`); repo publik `ach-santosi/OTAK-AI` dipasang ke Project ini; **Milestone 1 selesai & terverifikasi (5/5 test OK)** di branch `feat/m1-core-kernel` → PR #1 (`https://github.com/ach-santosi/OTAK-AI/pull/1`).
- **Belum Selesai:** Merge PR #1; implementasi Milestone 2 (7 `skills/*.md`), Milestone 3 (`templates/user-workspace/` + skrip Python delta/dashboard/sync + tests), dan Milestone 4 (`.github/workflows/` + `evals/` Promptfoo + rilis `v1.0.0`).
- **Langkah Pertama di Sesi Berikutnya (`[S02]`):** Baca `research-log.md`, pastikan PR #1 sudah di-merge (atau lanjut dari `feat/m1-core-kernel`), lalu bangun **Milestone 2: 7 file `skills/*.md`** + aktifkan `--require-skill-files` di validator.
