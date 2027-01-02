# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Perancangan & implementasi AI Asisten Multi-Talenta sangat canggih berbasis `Konektor/MCP → Project Instructions → GitHub` (2 repo) untuk ChatGPT, Claude, & Antigravity
- **Fase Saat Ini:** Fase 4 → **Pengujian Nyata (*Dogfooding Gate*) `OTAK-AI@596e326` di `ach-santosi/otak-e2e-test` — Tag Publik `v1.0.0` + `v1` Ditahan Hingga Lulus**
- **Target Hasil:** Repositori publik `ach-santosi/OTAK-AI` v1 + template `repo-proyek` (privat pengguna) yang anti-lupa, anti-putar, berani menolak berbasis bukti/data, multi-talenta, & cepat di iPhone/iPad
- **Di Luar Lingkup (Out of Scope):** Menaruh memori/data pribadi pengguna di `ach-santosi/OTAK-AI`; membangun pabrik software kaku 1-domain seperti `AI-Orchestra`
- **Kendala Utama:** Mobile-first (iPhone/iPad), langganan berbayar **hanya Antigravity** (tanpa langganan ChatGPT/Claude & tanpa API key developer), multi-domain (produktivitas + bisnis/riset + teknis/coding); `OTAK-AI` tetap kompatibel lintas platform sebagai repo publik
- **ID Sesi Terakhir:** `[S03]`
- **Terakhir Diperbarui:** 2027-01-01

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
| 2027-01-01 | `[S04]` | **Tahan tag publik `v1.0.0` & `v1` hingga lulus *Dogfooding Gate* nyata (`1B, 2A`):** upgrade `ach-santosi/otak-e2e-test` ke `OTAK-AI@b1ed640` & penuhi 4 kriteria lulus: (1) ≥5–10 sesi nyata lintas domain + `brain-sync.yml` 0 error, (2) ≥20 entri memori nyata + uji `query_memory.py`, (3) uji nyata 3 pilar (*No Re-litigation*, *Anti-Flip*, ≥2 L2 Playbook + L3 Verifier), (4) 0 bug kritis & gesekan mobile dibereskan | Ditetapkan pengguna (`1D` → `1B, 2A`); menjaga kontrak SemVer `v1.0.0` tetap fleksibel selama uji lapangan; reusable workflow berjalan penuh via pin SHA `@b1ed640` | `[CONFIRMED]` |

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
| 2026-12-31 | `[S03]` | Menggunakan Vector DB / Cloud Embedding API untuk retrieval memori `OTAK-AI` | `[VERIFIED]` Melanggar kendala 0 API key & 0 server berbayar, serta tidak dapat diakses konektor GitHub tanpa server/clone lokal di ChatGPT/Claude mobile | Hanya jika tersedia mekanisme embedding native tanpa API key/server di seluruh platform target |
| 2026-12-31 | `[S03]` | Memperpanjang file `skills/*.md` menjadi 500–1.000 baris untuk menambah kedalaman spesialis | `[VERIFIED]` Membakar konteks mobile pada tugas ringan & menurunkan kepatuhan aturan (*Lost in the Middle*); diganti *3-Layer Progressive Disclosure* | Tidak ada — kedalaman wajib dipisah ke L2 Playbook on-demand & L3 Verifier deterministik |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Status Rilis (`ach-santosi/OTAK-AI` `main` = `596e326258e178b880400af2717566c0134232e2`):**
  1. **Putusan Final Re-Audit Independen Tier 3 ChatGPT (`b1ed640`, PR #15):** **`READY`** — seluruh temuan `K-01..K-03`, `S-01..S-04`, `S-08..S-10`, `R-01..R-02` **`CLOSED`**, `RELEASE_NOTES_v1.0.0.md` **`DISCLOSURE VERIFIED`**, dan 5/5 perintah CI publik lulus.
  2. **PR #16 Ter-merge (`596e326`):** Koreksi redaksi 3 mode runtime (termasuk konektor GitHub *read-write* ChatGPT/Claude web & mobile + *Python Sandbox*) di `core/MEMORY_PROTOCOL.md`, `dist/CORE_BUNDLE.md` (`7.878/8.192` B), `bootstrap/project-instruction.md`, `templates/user-workspace/AGENTS.md`, `README.md`, & `RELEASE_NOTES_v1.0.0.md`, serta penambahan 3 panduan rinci (`docs/SETUP_GUIDE.md`, `docs/DAILY_WORKFLOW.md`, `docs/TROUBLESHOOTING.md`).
  3. **PR #17 (`b599259`, `[OPEN]` — Menunggu Re-Audit Tier 3 *Fresh-Context*):** Menyelaraskan seluruh 7 L2 Playbook (`97954db`) + menutup tuntas seluruh 3 temuan Audit Tier 3 ChatGPT (`SEDANG-01` caller `templates/user-workspace/.github/workflows/template-sync.yml` + `sync_template.py` + `validate_brain.py` + unit test; `SEDANG-02` cek kapabilitas konektor, pemisahan `contents: write` vs PR/merge, & wajib bukti commit SHA; `SEDANG-03` prosedur penyediaan source exact *Python Sandbox* & label `EXECUTED` vs `MANUAL REVIEW`) — **Brain CI PR #17 HIJAU** Run **`#53269326476`** (12s, **66/66 test OK**, security audit 0/0/0).
  4. **Status Tag Publik (`[OPEN]` — *Dogfooding Gate*):** Tag `v1.0.0` + `v1` & GitHub Release **ditahan** hingga lulus Audit Tier 3 PR #16+#17 dan pengujian nyata di `ach-santosi/otak-e2e-test` sesuai 4 kriteria lulus (`[S04]`).
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - **`ach-santosi/OTAK-AI` `main` (`596e326258e178b880400af2717566c0134232e2`, PR #16 ter-merge):** **Brain CI `main` HIJAU (Publik)** Run **`#53265346640`** (10s) — `build_brain.py --check` (`7.878/8.192` B), `validate_brain.py`, `validate_workspace.py`, `security_hygiene_audit.py --target .` (`LOLOS`, 0/0/0), & **65/65 unit test OK**.
  - **Live E2E & Blind Eval (*Owner-Supplied*):** Live E2E `ach-santosi/otak-e2e-test` (`@596e326`) `brain-sync` **`#53265400859`** (9s) & `template-sync` (`mode: upgrade`, memperbarui `AGENTS.md` non-destruktif → `d465156`) **`#53265439241`** PASS; Blind Behavioral Eval (`@2f2ee4c`) `14/14` (`23/23` regex) PASS.
- **Keterbatasan Transparan (Tercantum di `RELEASE_NOTES_v1.0.0.md`):**
  - Retrieval berbasis static BM25 + sinonim ID↔EN + *fuzzy* + graf 1–2 hop (bukan *vector embedding* penuh); di *repo-mounted shell* (Antigravity/CLI), hard gate `emit_delta.py` berjalan sebelum push, sedangkan konektor GitHub *read-write* (ChatGPT/Claude web & mobile, gratis/berbayar) menulis & push langsung `.ai/inbox/*.json` dan divalidasi keras oleh CI `merge_delta.py` (opsi *Python Sandbox* untuk L3/JSON bila tersedia; fallback cetak JSON hanya untuk konektor *read-only*); `HYP` terkarantina; L3 verifiers bersifat statis/heuristik (kecuali flag opt-in `--verify-urls`/`--with-external`); Promptfoo manual via `workflow_dispatch` (butuh API key); live E2E privat & blind eval berstatus *owner-supplied*.

---

## 5. Parkir Ide (Simpan untuk Nanti)
- **Pengembangan Tahap Lanjut "Di Atas Profesional" (Tier Pro / v2+ — di luar kendala 0-server/gratis v1):**
  1. **Hard Runtime Interceptor / MCP Proxy:** Server perantara / MCP custom yang mencegat & memvalidasi output LLM sebelum tampil/tersimpan (tidak terbatas pada CLI/CI saja, termasuk untuk klien yang mendukung custom MCP).
  2. **Hybrid Semantic Vector DB / Embedding Layer:** Menggabungkan BM25 + graf kita dengan *dense vector embeddings* (jika suatu saat pemilik mengizinkan API key embedding atau server vektor ringan) untuk pencarian makna lintas istilah total.

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S03]` 2027-01-01 — Upgrade Maksimal 0-Server (PR #8–#15), 7/7 L2 Playbooks + 4 L3 Verifiers, Hardening Keamanan Penuh → Sign-Off Final Tier 3 **`READY`** (`b1ed640`)
- **Dicapai:**
  - **PR #8–#11 (`2f2ee4c`..`7aa496d`):** Hybrid Large-Scale Retrieval (`.ai/memory/search/`, auto-sharding arsip `>500` baris, `query_memory.py`), 4 L2 playbooks awal + 3 L3 verifiers, dan penutupan tuntas audit awal ChatGPT (`K-01..02`, `S-01..05`, `R-01..03`).
  - **PR #12 (`58fca44`, Paket `1A` Maksimal 0-Server):** Hard-gate CLI `scripts/emit_delta.py`, upgrade retrieval (sinonim ID↔EN + *fuzzy* 3-gram/`SequenceMatcher` + graf 2-hop), `evidence_audit.py --verify-urls`, `security_hygiene_audit.py --with-external`, linter baru `claim_citation_linter.py`, serta melengkapi **7/7 L2 Playbooks** (`prd-mvp-spec`, `executive-triage-handoff`, `evidence-backed-writing`). Live E2E `otak-e2e-test` PASS (`#53028456656`, `#53028502239`).
  - **PR #13–#15 (`2df1e49`..`b1ed640`):** Menutup tuntas seluruh temuan audit penuh ChatGPT (`58fca44`): `K-01`/`K-03` (IP-pinned `http.client` + TLS SNI + per-hop redirect SSRF guard), `K-02` (fail-closed `emit_delta.py`), `S-01` (`_assert_no_symlink_ancestors` direct/parent/multi-level), `S-02` (`_atomic_create_exclusive` + uji balapan 8-thread), `S-03` (differential test 6/6 JSON Schema mencakup 19/19 keyword termasuk `not` & Anti-MIST), `S-04` (cross-index integrity), `S-08` (pin SHA 40-kar. semua GitHub Actions), `S-09` (bootstrap sync), `S-10`/`R-01`/`R-02`, & `RELEASE_NOTES_v1.0.0.md`.
  - **Sign-Off Final Tier 3 ChatGPT (`b1ed640ea6db5fd34d5eee54734a3aa72f8935b1`):** Putusan **`READY`** (`S-03 CLOSED`, Brain CI `main` `#53123964600` 5/5 PASS, `security_hygiene_audit` 0/0/0, **65/65 unit test OK**).
  - Ide pengembangan tahap lanjut (*Tier Pro / v2+*) dicatat di **Bagian 5: Parkir Ide** (`Hard Runtime Interceptor / MCP Proxy` & `Hybrid Semantic Vector DB`).
- **Belum Selesai:**
  - Eksekusi tag publik **`v1.0.0`** + **`v1`** dan penerbitan **GitHub Release `v1.0.0`** di `ach-santosi/OTAK-AI` (`b1ed640`).
  - `git push` commit catatan lokal di `ach-santosi/REPO` ke remote `origin/main`.
  - Pembuatan `repo-proyek` pribadi nyata milik pengguna (atau lanjut eksperimen di sandbox `ach-santosi/otak-e2e-test`).
- **Langkah Pertama di Sesi Berikutnya (`[S04]`):** Baca `research-log.md`, tulis 1 baris bukti baca, lalu langsung tanyakan/eksekusi rilis tag publik `v1.0.0` + `v1` & GitHub Release dari `ach-santosi/OTAK-AI@b1ed640` serta `git push` `ach-santosi/REPO`.

