# Handover Archive — Arsip Permanen Sesi (Append-Only)

> **Aturan Pakai (Lapis 2 — Memori Arsip Permanen):**
> - File ini bersifat **append-only** (**tidak pernah dihapus**).
> - Setiap kali `HANDOVER` dilakukan, blok handover sesi sebelumnya dari `research-log.md` dipindahkan utuh ke bawah file ini dengan ID sesi (`[S01]`, `[S02]`, dst.).
> - Tidak wajib dibaca penuh di awal sesi; agen **wajib mencari/membaca** ID sesi terkait di sini secara *on-demand* setiap kali topik lama muncul kembali atau sebelum mengusulkan ide yang menyerupai entri `[REJECTED]`.
> - Jika ukuran file ini melewati ~500 baris, bekukan menjadi `handover-archive-part1.md` dan buka file baru.

---

*(Belum ada sesi lama yang diarsipkan. Sesi aktif saat ini `[S01]` masih berada di `research-log.md`.)*
