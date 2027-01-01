# Handover Archive — Arsip Permanen Sesi (Append-Only)

> **Aturan Pakai (Lapis 2 — Memori Arsip Permanen):**
> - File ini bersifat **append-only** (**tidak pernah dihapus**).
> - Setiap kali `HANDOVER` dilakukan, blok handover sesi sebelumnya dari `research-log.md` dipindahkan utuh ke bawah file ini dengan ID sesi (`[S01]`, `[S02]`, dst.).
> - Tidak wajib dibaca penuh di awal sesi; agen **wajib mencari/membaca** ID sesi terkait di sini secara *on-demand* setiap kali topik lama muncul kembali atau sebelum mengusulkan ide yang menyerupai entri `[REJECTED]`.
> - Jika ukuran file ini melewati ~500 baris, bekukan menjadi `handover-archive-part1.md` dan buka file baru.

---

## `[S01]` 2026-12-31 — Arsip Lengkap Riset & Spesifikasi Terkunci (Fase 0–3)

### Ringkasan Sesi `[S01]`
- **Dicapai:**
  1. Verifikasi auto-load `AGENTS.md` (batas 24 KB) di Project Antigravity (`ach-santosi/REPO`) & pematangan sistem memori 2-lapis *append-only* (`AGENTS.md`, `research-log.md`, `handover-archive.md`).
  2. Riset platform ChatGPT vs Claude (Des 2026) & audit penuh repo referensi `JanggerID/AI-Orchestra` (adopsi *reusable workflows*, CI validator, anti-loop counter khusus Tier 3; tolak arsitektur 1-domain software kaku & PR wajib semua aksi).
  3. Riset berbasis bukti untuk 3 pilar inti + 4 aspek kecanggihan (1A–1D):
     - Anti-Lupa: *Knowledge Triage* 5 tipe (arXiv:2608.22752, retensi aturan kritis 10%→96%) + *Delta-Only Writes* (ACE arXiv:2510.04618) + *Auto-Dashboard* `.py`.
     - Anti-Putar: *No Re-litigation Gate* (`decisions.json`) + *tried_hypotheses* batas `2/2` & *fingerprint* + *exit criteria* (`goal`, `done_when`, `out_of_scope`; HESP arXiv:2609.33446).
     - Anti-Sycophancy: *Evidence-Gated Pushback* (`Klaim → Verifikasi → Putusan`), *Anti-Flip Under Pressure*, larangan menolak tanpa data, & karantina opini (*Anti-MIST* 2026).
     - *Self-Correction Blind Spot* 64,5% (arXiv:2606.05976): tolak self-critique 2-pass di chat yang sama; wajib sinyal eksternal (Tier 2) & *Cross-Model / Fresh-Context Audit* (Tier 3).
  4. Mengunci spesifikasi lengkap **Fase 3A (`repo-proyek`)** & **Fase 3B (`repo-otak`)**.

### Cetak Biru Terkunci — Fase 3A: `repo-proyek` (Privat Pengguna)
```text
repo-proyek/ (PRIVAT — MILIK PENGGUNA)
├── AGENTS.md                       # Penunjuk tipis ke repo-otak publik (auto-load di Antigravity)
├── DASHBOARD.md                    # AUTO-GENERATED (<= 100 baris): Pinned constraints + peta track aktif
├── PROFILE.md                      # Profil, gaya bahasa, & preferensi personal (Tipe 4: Preferences)
├── LESSONS.md                      # Koreksi perilaku AI per pengguna (Tipe 4: Procedural)
├── .github/workflows/
│   └── brain-sync.yml              # 1 file pemanggil Reusable Workflow dari repo-otak@v1
├── .ai/
│   ├── config.json                 # Zero-hardcode: schema_version, brain_repo, brain_version, owner_handle, language, timezone, default_tier, tier3_require_pr
│   ├── inbox/                      # DELTA-ONLY WRITES: YYYYMMDD-HHMMSS-<platform>-<id>.json
│   ├── memory/
│   │   ├── constraints.json        # Tipe 1: immutable_verbatim (dilarang dirangkum; hanya status -> revoked)
│   │   ├── decisions.json          # Tipe 2: [CONFIRMED]/[REJECTED]; REJECTED wajib evidence + reopen_condition + archive_ref
│   │   ├── facts.json              # Tipe 3: epistemic_status ("verified" wajib source + verified_at + ttl_days | "hypothesis" dikarantina)
│   │   └── index.json              # AUTO-GENERATED: Indeks cepat lintas track & tag
│   └── sessions/
│       └── archive.md              # Tipe 5: Log episodik append-only (tidak pernah dihapus)
└── tracks/<slug-aktivitas>/
    ├── state.json                  # goal, done_when, out_of_scope, stage, tried_hypotheses (batas 2/2 + hash -> ESCALATION_REQUIRED)
    └── notes.md                    # Dokumen kerja track
```
- **Mitigasi *Edge Cases* Fase 3A:** AI baca `DASHBOARD.md` + cek file pending di `.ai/inbox/` (atasi jeda Actions 15–40 detik); mode fallback *read-only* tetap mencetak blok JSON delta siap salin; `concurrency: { group: memory-sync, cancel-in-progress: false }` + `paths-ignore` pada file output mesin.

### Cetak Biru Terkunci — Fase 3B: `repo-otak` (Publik, Zero User Data)
```text
repo-otak/ (PUBLIK — ZERO USER DATA)
├── AGENTS.md                         # Auto-load Antigravity (menunjuk dist/CORE_BUNDLE.md)
├── README.md                         # Panduan 3 langkah Plug-and-Play publik
├── core/
│   ├── KERNEL.md                     # Aturan kognitif utama + hirarki prioritas: Core > Pinned CON > Primary (1) > Secondary (1-2) > User Prefs
│   ├── TIERS.md                      # Tier 1 Fast / Tier 2 Deep (verifikasi eksternal) / Tier 3 High-Stakes (PR + CI + Cross-Model Fresh Audit)
│   ├── EPISTEMIC.md                  # Evidence-Gated Anti-Sycophancy & Anti-Flip Under Pressure
│   └── MEMORY_PROTOCOL.md            # Urutan baca (DASHBOARD + pending inbox) & Delta-Only Writes
├── dist/CORE_BUNDLE.md               # AUTO-COMPILED (<= 5 KB) untuk 1x baca cepat di mobile
├── bootstrap/
│   ├── project-instruction.md        # <= 1.800 karakter (ChatGPT & Claude Projects)
│   └── cross-model-audit-prompt.md   # Prompt sesi bersih (fresh-context) untuk Auditor Tier 3
├── registry/
│   ├── skills.json                   # 7 skill inti: id, file, triggers, default_tier, composable_with, conflicts_with, requires_external_verification
│   └── schemas/                      # JSON Schema resmi (config, constraints, decisions, facts, delta, state)
├── skills/                           # 7 Modul Talenta (<= 150 baris/file, on-demand):
│   ├── research-analyst.md
│   ├── strategy-business.md
│   ├── product-architect.md
│   ├── systems-engineer.md
│   ├── critical-auditor.md
│   ├── executive-ops.md
│   └── writing-comms.md
├── templates/user-workspace/         # Cetak biru lengkap repo-proyek (Fase 3A) + brain-sync.yml
├── scripts/                          # build_brain.py, merge_delta.py, build_dashboard.py, validate_workspace.py, validate_brain.py, sync_template.py
├── evals/                            # Promptfoo (promptfooconfig.yaml + 4 suite: anti-sycophancy, anti-loop, compaction, routing)
├── tests/                            # Unit test Python deterministik untuk scripts/*.py
└── .github/workflows/
    ├── brain-ci.yml                  # Setiap PR: Python deterministik + unit test + secret scan
    ├── brain-eval.yml                # Manual/rilis tag: Promptfoo ber-API-key (terisolasi dari fork)
    ├── rw-memory-sync.yml            # Reusable Workflow (@v1) untuk repo-proyek pengguna
    └── rw-template-sync.yml          # Reusable Workflow (@v1) 1-klik init/upgrade template
```
- **Header Bukti Wajib di Respons Sesi:** `Memori: [Sync/Pending] | Tier: [1/2/3] | Skill: [primary (+ secondary)]`.
- **Rencana Implementasi `[S02]` (4 Milestone):** M1 (`core/` + `build_brain.py` + `dist/` + `bootstrap/` + `registry/`) → M2 (7 `skills/`) → M3 (`templates/user-workspace/` + `scripts/` + `tests/`) → M4 (`.github/workflows/` + `evals/` + rilis `v1.0.0`).

### `[S01]` 2026-12-31 — Selesai Fase 0–3 & Implementasi Milestone 1 (`ach-santosi/OTAK-AI` PR #1)
- **Dicapai:** Memori 2-lapis aktif; audit `AI-Orchestra`; riset lengkap Fase 2; spesifikasi terkunci Fase 3A–3B (`handover-archive.md` `[S01]`); repo publik `ach-santosi/OTAK-AI` dipasang ke Project ini; **Milestone 1 selesai & terverifikasi (5/5 test OK)** di branch `feat/m1-core-kernel` → PR #1 (`https://github.com/ach-santosi/OTAK-AI/pull/1`).
- **Belum Selesai:** Merge PR #1; implementasi Milestone 2 (7 `skills/*.md`), Milestone 3 (`templates/user-workspace/` + skrip Python delta/dashboard/sync + tests), dan Milestone 4 (`.github/workflows/` + `evals/` Promptfoo + rilis `v1.0.0`).
- **Langkah Pertama di Sesi Berikutnya (`[S02]`):** Baca `research-log.md`, pastikan PR #1 sudah di-merge (atau lanjut dari `feat/m1-core-kernel`), lalu bangun **Milestone 2: 7 file `skills/*.md`** + aktifkan `--require-skill-files` di validator.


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
