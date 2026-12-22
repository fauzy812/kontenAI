# Kantor Digital · Storytelling Nusantara (GitHub Pages + Google Apps Script)

Dashboard produksi *mobile-first* untuk alur video pendek 56 detik (**Google Flow Veo 3.1 + Nano Banana 3 + ElevenLabs + Suno AI + CapCut**) yang langsung membaca dan memperbarui spreadsheet **Kantor Digital MVP - Niche 1 Storytelling**.

## Isi Repositori
- `index.html` — Aplikasi web mandiri (HTML + CSS + JavaScript murni). Sudah tertanam snapshot penuh **25/25 cerita**, **175 prompt Veo 3.1**, **25 prompt cover dengan teks hook**, **13 referensi karakter `@Tag`**, **25 subtitle `.SRT`**, **4 Master Track Suno AI**, dan **10 Master Prompt**.
- `Kode.gs` — Backend Google Apps Script (API `GET ?action=ping`, `GET ?action=all`, dan `POST` bebas CORS preflight) untuk dipasang di Google Sheets.
- `README.md` — Panduan pemasangan GitHub Pages dan koneksi `/exec`.

## Langkah 1 — Pasang `Kode.gs` di Google Sheets
1. Buka spreadsheet **Kantor Digital MVP - Niche 1 Storytelling**.
2. Klik menu **Ekstensi → Apps Script**.
3. Hapus contoh kode bawaan di `Kode.gs`, lalu salin & tempel seluruh isi file `Kode.gs` dari paket ini. Klik **Simpan**.
4. Klik **Terapkan (*Deploy*) → Deployment baru → Jenis: Aplikasi Web**:
   - **Jalankan sebagai:** *Saya* (akun pemilik spreadsheet)
   - **Yang memiliki akses:** *Siapa saja* (*Anyone*) — wajib agar GitHub Pages bisa membaca/menulis tanpa halaman login.
5. Klik **Terapkan**, izinkan akses Google, lalu salin URL Web App yang berakhiran **`/exec`**.

> **Penting saat update `Kode.gs` nanti:** Jangan lupa pilih **Terapkan → Kelola deployment → Edit (ikon pensil) → Versi: "Versi baru" → Terapkan** agar URL `/exec` lama langsung memakai kode terbaru.

## Langkah 2 — Upload ke GitHub Pages
1. Buat repositori baru di akun GitHub Anda (misalnya `kantor-digital-storytelling` — pastikan *Public* agar GitHub Pages gratis).
2. Upload `index.html`, `Kode.gs`, dan `README.md` ke *root* repositori lalu **Commit changes**.
3. Buka tab **Settings → Pages**:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` / `/ (root)` → **Save**.
4. Tunggu ~1–2 menit, lalu buka URL `https://fauzy812.github.io/kantor-digital-storytelling/` dari HP dan pilih **Tambahkan ke layar utama (*Add to Home Screen*)**.

## Langkah 3 — Hubungkan ke Data Live Google Sheets
1. Di dashboard GitHub Pages, ketuk ikon **⚙️ (Pengaturan / Sync)** di pojok kanan atas.
2. Tempel URL Web App **`.../exec`** dari Langkah 1.
3. Ketuk **Tes Koneksi** (memeriksa `?action=ping`) untuk memastikan nama spreadsheet dan jumlah baris terbaca.
4. Ketuk **Simpan & Muat Data Live**. Mulai saat itu, perubahan status, tautan TikTok/YT Shorts/Instagram, views, save/share, retensi, dan catatan akan langsung disimpan balik ke Google Sheets.

## Troubleshooting Koneksi `/exec`
- **Gagal membaca JSON / error CORS:** Pastikan *Yang memiliki akses* disetel ke **Siapa saja** (bukan *Hanya saya* atau *Siapa saja dengan Akun Google* yang menampilkan halaman login). Pastikan URL berakhiran `/exec` (bukan `/dev`).
- **Nama tab tidak ditemukan:** `Kode.gs` membaca tepat 4 nama tab berikut: `Paket_Produksi_25_Video`, `Kalender_20_Video`, `Master_Prompt_Niche1`, dan `Bank_Ide_Cerita`.
- **Mode Offline / Perubahan Tertunda:** Bila sinyal HP putus saat mengedit status, perubahan tetap disimpan di `localStorage` dan muncul lencana merah di ikon **⚙️**. Ketuk **Kirim Perubahan Tertunda** saat koneksi kembali normal.
