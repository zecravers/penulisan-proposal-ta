# Skill Penulisan Proposal TA D4 TRM Polimedia (2024)

Repositori ini berisi *agent skill* (`SKILL.md`) untuk membantu penulisan, penyuntingan, dan validasi referensi Proposal Tugas Akhir (TA) **Sarjana Terapan (D4) Teknologi Rekayasa Multimedia (TRM) — Jurusan Desain, Politeknik Negeri Media Kreatif (Polimedia)** sesuai **Pedoman TA 2024**, hasil sosialisasi Kaprodi Semester Genap TA 2026/2027, dan alur sitasi **Mendeley**.

## Fitur Utama
- **Kepatuhan Standar D4 TRM Polimedia 2024:** mendukung 3 pilihan bentuk TA (Skripsi, Proyek Akhir ber-HAKI, Publikasi Ilmiah), kertas A4 80 gr, margin kiri/bawah 4 cm & atas/kanan 3 cm, Times New Roman 12 pt, spasi ganda, judul maks. 16 kata, minimal 40 halaman isi (Bab II maks. 25%), minimal 15 buku referensi (10 tahun terakhir), serta batas plagiasi **≤25%** (maks. 3x pengecekan).
- **Alur SIAK & Administrasi Sidang:** panduan pengajuan dan bimbingan lewat `mhs.polimedia.ac.id`, jadwal utama TA 2026/2027, syarat Sertikom/SKPI, dan format sampul hijau (RGB 13-140-68) berpita abu-abu.
- **Evidence-Locked & Anti-Overclaiming:** memastikan setiap klaim terhubung dengan bukti nyata (*hedging* ilmiah) tanpa melebih-lebihkan hasil.
- **AI-Tell Detection & Bahasa Alami:** membersihkan frasa klise khas AI, transisi mekanis berulang, serta mematuhi ejaan baku KBBI dan PUEBI/EYD V.
- **Verifikasi Referensi & Alur Mendeley:** melarang sitasi fiktif, mewajibkan tautan aktif (DOI / Google Scholar / SINTA / GARUDA), dan menyajikan metadata siap impor ke Mendeley format **APA**.

## Struktur Folder yang Disarankan

```text
penulisan-proposal-ta-polimedia/
├── README.md
├── SKILL.md
└── references/
    ├── PDF - PEDOMAN TA 2024.pdf
    └── PDF - Handbook Mendeley.pdf
```

## Cara Menggunakan

1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/zecravers/penulisan-proposal-ta-polimedia.git
   ```
2. Jika AI yang digunakan mendukung *custom skills*, unggah file `SKILL.md` (beserta isi folder `references/`).
3. Jika menggunakan chat biasa, cukup lampirkan file `SKILL.md` di awal percakapan lalu kirimkan draf atau instruksi revisi.

## Contoh Prompt

> *"Tolong rapikan dan revisi draf Bab I Latar Belakang ini sesuai `SKILL.md`. Bentuk TA saya Proyek Akhir. Hapus kalimat khas AI dan overclaiming, lalu carikan 3 jurnal SINTA terbaru dengan DOI yang bisa diklik."*
