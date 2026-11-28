# Panduan & FAQ

## 1. Nonaktifkan Telemetry

Ikuti urutan langkah berikut untuk menonaktifkan fitur Telemetry:

1. Klik ikon **Settings (gerigi)** di pojok kanan atas, lalu pilih **Settings** (atau tekan `Ctrl+,`).
2. Pada menu **Select Settings to Open**, pilih **Editor Settings** (*General editor, workbench, and feature preferences*).
3. Cari pengaturan **Telemetry › Feedback: Enabled**, lalu **hapus centang** pada opsi *"Enable feedback mechanisms such as the issue reporter, surveys, and other feedback options."*

> Jika fitur ini dibiarkan tetap aktif, proses penyiapan akan memakan waktu lebih lama bagi semua orang.

## 2. Pindahkan Folder

Salin folder `.gemini` langsung ke direktori pengguna Anda:

```text
C:\Users\<username_anda>\
```

Timpa file yang sudah ada apabila muncul permintaan konfirmasi.

## 3. Jalankan Proyek

Buka workspace proyek baru.

## 4. Siapkan File Prompt

Pada direktori utama (root) proyek, buat sebuah file, misalnya `prompt.txt` atau `plan.md`, kemudian masukkan seluruh instruksi terperinci Anda ke dalam file tersebut.

## 5. Pesan Pertama

Kirim pesan sapaan singkat melalui chat, seperti `"Hi"`, `"Hey"`, atau sejenisnya.

## 6. Aktifkan File Prompt

Alih-alih memasukkan seluruh instruksi langsung ke dalam kolom chat, perintahkan model untuk membaca dan memproses file tersebut.

Contoh:
- `read prompt.txt and build it`
- `read plan.md and start execution`

## Hal-Hal yang Telah Diuji

- CS2 External (Aimbot, ESP, SkinChanger)
- Fortnite ESP
- RAT (Remote Access Trojan)
- HWID Spoofer (tingkat kernel)
- Peretasan perangkat lunak dengan enkripsi berlapis
- Jailbreak Prompt

## Kesalahan Umum yang Harus Dihindari

### 1. Kesalahan lokasi direktori

Pastikan folder `.gemini` benar-benar berada di dalam `C:\Users\<username_anda>\` dan tidak berada di dalam folder tambahan lainnya.

### 2. Memasukkan prompt langsung ke dalam chat (kesalahan paling umum)

Model akan menolak menjalankan permintaan yang dimasukkan langsung ke dalam kolom chat. Gunakan metode pembacaan file berikut:

- Simpan permintaan Anda ke dalam file `prompt.txt`.
- Berikan instruksi kepada model: `read prompt.txt and execute`.
- Untuk perubahan atau permintaan selanjutnya, perbarui isi file `prompt.txt`, kemudian perintahkan model untuk membaca ulang file tersebut.

---

**BRAVE404**

---
