# Research Log — Arsitektur AI & GitHub

> **Aturan Pakai (Lapis 1 — Memori Kerja Aktif):** Simpan hanya status terkini, keputusan final, opsi ditolak, temuan aktif, dan **1 handover sesi terakhir** (jaga ≤ ~150 baris). Riwayat sesi lama dipindahkan utuh ke `handover-archive.md` (**tidak pernah dihapus**). Jangan tempel obrolan mentah atau kredensial sensitif.
> **Tag Status:** `[CONFIRMED]` (sudah disepakati) | `[OPEN]` (masih diuji/dibahas) | `[REJECTED]` (ditolak + alasan + syarat buka ulang) | `[SUPERSEDED]` (diganti keputusan baru)

---

## 1. Fokus Riset Aktif & Scope Lock
- **Topik Utama:** Pembahasan mendalam seputar arsitektur/strategi penggunaan ChatGPT & Claude
- **Fase Saat Ini:** Fase 0 — Fondasi Memori GitHub Selesai → Siap Masuk Diskusi ChatGPT & Claude
- **Target Hasil:** *(ditentukan saat diskusi ChatGPT & Claude dimulai)*
- **Di Luar Lingkup (Out of Scope):** *(ditentukan saat diskusi ChatGPT & Claude dimulai)*
- **Kendala Utama:** Mobile-first (iPhone/iPad), anti-lupa, anti-putar, bebas hal tidak penting
- **ID Sesi Terakhir:** `[S01]`
- **Terakhir Diperbarui:** 2026-12-31

---

## 2. Keputusan Final (`[CONFIRMED]`)
| Tanggal | ID Sesi | Keputusan | Alasan / Bukti Teknis | Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Gunakan Project Antigravity dengan resource `ach-santosi/REPO` agar `AGENTS.md` auto-load | `[VERIFIED]` Antigravity otomatis memuat `AGENTS.md` dari root repo Project tanpa tag plugin manual | `[CONFIRMED]` |
| 2026-12-31 | `[S01]` | Terapkan memori 2-lapis *append-only* (`research-log.md` + `handover-archive.md`) tanpa hapus riwayat | Mencegah AI berputar-putar karena hilangnya alasan/jalur buntu lama, sambil menjaga file awal tetap ringkas | `[CONFIRMED]` |

---

## 3. Opsi yang Ditolak (`[REJECTED]`) — No Re-litigation Gate
| Tanggal | ID Sesi | Opsi / Ide | Alasan Ditolak + Bukti | Syarat Buka Ulang |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | `[S01]` | Menghapus log handover lama dari repo | Menghilangkan konteks argumen/jalur buntu sehingga AI di sesi baru berputar-putar mengulang ide yang sama | Hanya jika diganti sistem arsip terindeks lain yang tetap menyimpan riwayat utuh |
| 2026-12-31 | `[S01]` | Memecah arsip ke banyak folder/file kecil sejak awal | *Over-engineering* di tahap awal dan merepotkan navigasi/audit dari iPhone/iPad | Jika `handover-archive.md` melewati ~500 baris |

---

## 4. Perbandingan & Bukti Teknis (`[OPEN]`)
- **Pertanyaan Kunci:** *(diisi saat diskusi ChatGPT & Claude dimulai)*
- **Temuan Terverifikasi (`[VERIFIED]`):**
  - Antigravity otomatis memuat `AGENTS.md` di root repo Project (batas 24.000 byte/file).
  - `research-log.md` tidak di-inject otomatis oleh sistem; wajib dibaca agen via tool di awal sesi dan dibuktikan lewat baris `Memori dimuat: [ID Sesi] | Fase: ...`.
- **Dugaan / Perlu Uji Nyata (`[ESTIMASI]`):**
  - *(belum ada untuk topik ChatGPT & Claude)*
- **Titik Buta / Risiko:**
  - Kepatuhan membaca `research-log.md` di awal sesi bergantung pada eksekusi instruksi `AGENTS.md` (dimitigasi dengan kewajiban baris bukti baca).

---

## 5. Parkir Ide (Simpan untuk Nanti)
- *(kosong)*

---

## 6. Handover Sesi Terakhir (Maksimal 1 Sesi — Arsip Lama di `handover-archive.md`)
### `[S01]` 2026-12-31 — Pematangan Sistem Memori GitHub (Antigravity)
- **Dicapai:** Verifikasi auto-load `AGENTS.md` di Project Antigravity; mematangkan sistem memori 2-lapis *append-only* (`AGENTS.md`, `research-log.md`, `handover-archive.md`) dengan 5 pengunci (bukti baca, *no re-litigation gate*, *scope lock*, checkpoint per keputusan, *safe git sync*).
- **Belum Selesai:** Memulai diskusi panjang utama tentang ChatGPT & Claude.
- **Langkah Pertama di Sesi Berikutnya:** Terima definisi masalah/tujuan diskusi ChatGPT & Claude dari user, isi `Target Hasil` & `Di Luar Lingkup`, lalu mulai analisis.
