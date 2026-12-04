---
name: skill-retrieval
description: "Dynamic skill retrieval & curation: retrieve and inject only query-relevant skills on the fly."
version: 1.0.0
author: ChonSong & Hermes
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [skills, retrieval, curation, token-optimization, agentskillos]
---

# Skill Retrieval (Dynamic Skill Curation)

Skill Retrieval memecahkan masalah kelebihan token pada agen yang memiliki ratusan skill terpasang. Alih-alih memuat seluruh pustaka ke context window, sistem mengindeks kemampuan dan menginjeksi top-3 sampai top-20 skill paling relevan secara dinamis.

## Arsitektur

1. **Flat Indexing**: Menyusun seluruh deskripsi skill ke dalam indeks pencarian terstruktur.
2. **Pre-Filtering**: Menyaring kandidat skill teratas berdasarkan kesesuaian semantik / intent pengguna.
3. **LLM Gate / Dynamic Bundle**: Mengelompokkan skill yang relevan dengan level pembebanan:
   - `must` (★): Wajib dimuat untuk tugas saat ini.
   - `should` (▸): Disarankan untuk alur kerja pelengkap.
   - `consider` (·): Opsional jika dibutuhkan penanganan khusus.

## Prosedur Resolusi Nama Skill

1. Jika nama kanonis belum pasti, panggil `skills_list` lebih dulu dan pilih nama persis dari hasilnya.
2. Panggil `skill_view` dengan nama kanonis **tanpa** menambah tanda baca, komentar, status, sufiks diagnosis, atau tebakan apa pun ke argumen nama.
3. Jika pemanggilan gagal, baca alasan kegagalan dan ubah strategi sekali; jangan mengulang argumen identik. Cari ulang melalui `skills_list` atau pilih skill kelas-level terdekat. Jika guardrail melaporkan hasil identik tanpa kemajuan, hentikan retry lookup tersebut; jangan mengganti-ganti alias hanya untuk melewati guardrail karena itu tidak menambah informasi.
4. Setelah nama berhasil dimuat, pertahankan ejaan persis itu untuk seluruh sesi. Nama tampilan, kategori, dan path bukan lisensi untuk “memperbaiki” identifier. Gunakan isi yang sudah tersedia, bukan memuat ulang seluruh skill pada setiap langkah.
5. Sebelum membuka referensi, pilih path persis dari `linked_files` hasil `skill_view`; jangan menebak nama berkas seperti `references/verification.md`. Jika referensi tidak ditemukan, gunakan daftar `available_files` yang dikembalikan untuk memilih referensi relevan; jika tidak ada yang cocok, tandai materi itu belum tersedia tanpa mengarang isinya.
6. Pisahkan kegagalan lookup pendukung dari blocker tugas utama. Tentukan informasi atau prasyarat keselamatan apa yang benar-benar hilang, lalu lanjutkan pekerjaan terotorisasi yang tidak bergantung padanya. Jika panduan wajib belum tersedia, tahan hanya tindakan yang bergantung pada panduan itu dan jelaskan kebutuhan spesifik; kegagalan lookup sendiri tidak membatalkan izin implementasi yang sudah diberikan dan bukan alasan meminta pengguna mengirim `continue` lagi.

**Pitfall:** Jangan menggabungkan catatan seperti `invalid?` atau komentar debugging ke identifier skill — resolver memperlakukan seluruh string sebagai nama literal, sehingga retry identik hanya mengulang kegagalan tanpa menambah bukti.
