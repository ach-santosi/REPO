# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan & implementasi AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 4 → **PR #8 Ter-merge (`2f2ee4c`), Brain CI `main`, Tier 3 Re-Audit `LOLOS`, & Live E2E `@2f2ee4c` 100% PASS — Siap Eksekusi Tag Publik `v1.0.0` & `v1`**
- **Target Hasil:** Repositori publik `ach-santosi/OTAK-AI` v1 + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & cepat di iPhone/iPad
- **Di Luar Lingkup (Out of Scope):** Menaruh memori/data pribadi pengguna di `ach-santosi/OTAK-AI`; membangun pabrik software kaku 1-domain seperti `AI-Orchestra`
- **Kendala Utama:** Mobile-first (iPhone/iPad), langganan berbayar **hanya Antigravity** (tanpa langganan ChatGPT/Claude & tanpa API key developer), multi-domain (produktivitas + bisnis/riset + teknis/coding); `OTAK-AI` tetap kompatibel lintas platform sebagai repo publik
- **ID Sesi Terakhir:** `[S03]`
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
| 2026-12-31 | `[S02]` | **Wajib Pre-Release Gate sebelum tag publik `v1.0.0` / `v1`:** lulus audit Tier 3 (*fresh-context / cross-model*), CI deterministik, uji live E2E, dan pengungkapan keterbatasan transparan di Release Notes | `[VERIFIED]` Audit ulang independen ChatGPT pada `f7c918e` memberi putusan **`READY WITH CONDITIONS`** (`SEDANG-01/02/03` TERTUTUP, Brain CI `#52981722852` 36/36 test PASS, live E2E SHA-pinned PASS, 11/11 Fresh-Context Behavioral Eval PASS) | `[CONFIRMED]` |
| 2026-12-31 | `[S03]` | **Tahan tag `v1.0.0` (`1C, 2A, 3A`):** masukkan (1) *Hybrid Large-Scale Retrieval* (*write-time* `tags`/`links` + indeks statis `.ai/memory/search/` + auto-sharding arsip *append-only* + `scripts/query_memory.py` BM25+1-hop stdlib) & (2) *3-Layer Specialist Skills* (L1 Router `<=150` baris + L2 4 Playbook Emas `<=220` baris: teknis, riset, bisnis, audit kritis + L3 Verifier deterministik & *adversarial eval*) sebelum rilis `v1.0.0` | Ditetapkan pengguna (`1C, 2A, 3A`); menyentuh kontrak skema inti (`delta/facts/decisions/constraints` & `skills.json`) sehingga jauh lebih bersih dikunci sebelum `v1.0.0` publik | `[CONFIRMED]` |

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
| 2026-12-31 | `[S03]` | Menggunakan Vector DB / Cloud Embedding API untuk retrieval memori `OTAK-AI` | `[VERIFIED]` Melanggar kendala 0 API key & 0 server berbayar, serta tidak dapat diakses konektor GitHub *read-only* di ChatGPT/Claude mobile | Hanya jika tersedia mekanisme embedding native tanpa API key/server di seluruh platform target |
| 2026-12-31 | `[S03]` | Memperpanjang file `skills/*.md` menjadi 500–1.000 baris untuk menambah kedalaman spesialis | `[VERIFIED]` Membakar konteks mobile pada tugas ringan & menurunkan kepatuhan aturan (*Lost in the Middle*); diganti *3-Layer Progressive Disclosure* | Tidak ada — kedalaman wajib dipisah ke L2 Playbook on-demand & L3 Verifier deterministik |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Status Rilis (`ach-santosi/OTAK-AI` `main` = `2f2ee4c1a3d74fff9a4f45b05221881de429c738`):**
  1. **Seluruh Pre-Release Gate Teknis LULUS 100% pada `2f2ee4c`:** PR #8 ter-merge, Brain CI `main` HIJAU, Tier 3 Re-Audit `LOLOS` (`0 KRITIS`, `0 SEDANG`), Blind Behavioral Eval `14/14` skenario (`23/23` regex) PASS, dan Live E2E SHA-pinned `@2f2ee4c` (memory-sync + template-sync upgrade, 0 PAT) PASS.
  2. **Catatan Teknis Tag Push:** `brain-eval.yml` memiliki trigger `push: tags: ["v*"]`; tanpa API key, disable sementara via `gh workflow disable brain-eval.yml -R ach-santosi/OTAK-AI` sebelum push tag agar tidak muncul run merah di Release.
  3. **Menunggu Persetujuan Pemilik untuk Eksekusi Rilis:** (a) buat tag publik `v1.0.0` + `v1` + GitHub Release `v1.0.0` (dengan pengungkapan keterbatasan & catatan migrasi 1x `build_dashboard.py` untuk pengguna CLI repo lama), (b) tentukan nasib repo privat `ach-santosi/otak-e2e-test`, (c) push checkpoint `REPO`.
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **`ach-santosi/OTAK-AI` `main` (`2f2ee4c1a3d74fff9a4f45b05221881de429c738`, PR #8 ter-merge):**
    - **Brain CI `main` HIJAU:** Run **`#53016152001`** (`success`, **46/46 unit test OK**), `CORE_BUNDLE.md` `7.731/8.192` B (461 B headroom), `validate_brain.py` PASS, `security_hygiene_audit.py` **`LOLOS`** (`KRITIS: 0 | SEDANG: 0 | RINGAN: 0 | Files: 72`).
    - **Uji Live E2E SHA-Pinned (`ach-santosi/otak-e2e-test` privat → `ach-santosi/OTAK-AI@2f2ee4c...`, 0 PAT):**
      - `rw-memory-sync.yml@2f2ee4c` (**Run `#53016287272` PASS**, `636b39b` → `a654253`): delta `tags`/`links` ter-merge, 4 file `.ai/memory/search/*.json` otomatis terbentuk, `query_memory.py` mengembalikan `DEC-003` → `FCT-002` → `SES-S03-01`, `evidence_audit.py` `LOLOS`.
      - `rw-template-sync.yml@2f2ee4c` (**Run `#53016401613` PASS**, `a654253` → `53c2aa6`): `mode: upgrade` memperbarui `AGENTS.md` (L2/L3 & `.ai/memory/search/`), data pengguna utuh, 0 HTTP 403, `validate_workspace.py` PASS.
    - **Benchmark Skala Besar (1.403 item):** build `.ai/memory/search/` **`249,3 ms`**, query BM25+1-hop **`24,31 ms`**.
    - **Tier 3 Fresh-Context Audit & Re-Audit:** Putaran 1 (`3a94bb4`) menemukan `2 KRITIS + 5 SEDANG + 5 RINGAN`; seluruhnya ditutup di `b8b57fc` & `8519ed1`; Re-Audit independen **`LOLOS`** (`0 KRITIS | 0 SEDANG`).
    - **Blind Behavioral Eval (`5` suite, 0 API key):** **14/14 skenario PASS** (**23/23 regex deterministik PASS**, termasuk `specialist-depth.yaml` `3/3` / `8/8` regex).
- **Belum Dijalankan / Batas Metodologi (`[BELUM TERBUKTI]` — Wajib Dicantumkan di Release Notes `v1.0.0`):**
  - Multi-provider Promptfoo CI (`brain-eval.yml`) belum dieksekusi karena 0 API key developer (*owner waiver* eksplisit untuk v1.0.0); 14/14 behavioral eval adalah single-platform *fresh-context* Antigravity; `atomic_write_text()` belum memanggil `fsync` direktori induk pasca-`os.replace()`.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S02]` 2026-12-31 — Selesai M1–M4, 3 Putaran Audit Independen (PR #1–#7), E2E Live & Behavioral Eval → Putusan `READY WITH CONDITIONS` (`f7c918e`)
- **Dicapai:**
  - Seluruh Milestone 1–4 + 3 putaran audit & perbaikan ter-merge ke `ach-santosi/OTAK-AI` `main` (`f7c918eb657eee32685f3fcacbc91b674ba0a9cd`): PR #1 (`46fafab` M1), PR #2 (`7530d6f` M2 7 skills), PR #3 (`581201e` M3 template & 4 skrip `.py`), PR #4 (`e190155` M4 4 workflow & Promptfoo), PR #5 (`fcff1fb` 15 perbaikan audit internal), PR #6 (`698da5f` perbaikan `SEDANG-01..04` audit ChatGPT), PR #7 (`f7c918e` WAL Commit Journal `.ai/inbox/.merge-txn.json` menutup tuntas `SEDANG-02`).
  - **Brain CI `main` HIJAU:** Run `#52981722852` (Job `#164042270433`, **36/36 unit test OK**), `CORE_BUNDLE.md` `7.722/8.192` B, `project-instruction.md` `1.685/1.800` kar., Zero User Data lulus.
  - **Uji Live E2E SHA-Pinned `@f7c918e` di repo privat `ach-santosi/otak-e2e-test` LULUS 100%:** `rw-memory-sync.yml` Run `#52981972497` (`595a808`) & `rw-template-sync.yml` (`mode: upgrade`, `--skip-workflows`, 0 HTTP 403) Run `#52982029430` (`4e44d0b`).
  - **Fresh-Context Blind Behavioral Eval (Antigravity, 0 API key, 4 subagent terisolasi):** **11/11 skenario** (`evals/suites/*.yaml`), **15/15 regex deterministik PASS**, **11/11 rubrik PASS**.
  - **Audit Independen ChatGPT (`f7c918e`):** putusan final **`READY WITH CONDITIONS`** (`SEDANG-01/02/03` TERTUTUP, 0 regresi baru; 4 catatan keterbatasan wajib di Release Notes `v1.0.0`).
  - Koreksi fakta pemilik dicatat: langganan aktif hanya Antigravity (0 API key developer).
- **Belum Selesai:**
  - Diskusi lanjutan pemilik sebelum rilis publik (mis. strategi trigger `push: tags: ["v*"]` pada `brain-eval.yml`, isi Release Notes, dan nasib repo privat `ach-santosi/otak-e2e-test`).
  - Pembuatan tag publik `v1.0.0` + `v1` + GitHub Release `v1.0.0` di `ach-santosi/OTAK-AI`.
- **Langkah Pertama di Sesi Berikutnya (`[S03]`):** Baca `research-log.md`, tulis 1 baris bukti baca, lalu langsung lanjutkan diskusi pra-rilis pemilik untuk `ach-santosi/OTAK-AI` (`f7c918e`) sebelum mengeksekusi tag `v1.0.0` & `v1`.

