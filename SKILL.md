---
name: siap-tka-ui-design-system
description: Standar antarmuka PWA SIAP TKA!: tema netral Slate sebelum memilih jenjang, palet warna per jenjang, fungsi formatTitleCase, navigasi liquid glass 5 tab, responsivitas mobile-first, dan footer penafian resmi. Gunakan saat memodifikasi HTML/CSS, tema, tipografi, header, atau navigasi.
---

# UI & Design System (SIAP TKA!)

Skill ini mengatur **tampilan visual, tipografi judul, dan identitas merek**. Jangan mengatur formula gamifikasi (lihat `siap-tka-gamification-toast`) atau konten soal (lihat `siap-tka-kisi-kisi-resmi`).

## 1. Tema Utama & Palet Warna

- **Tema default (sebelum memilih jenjang)**: gunakan palet **Slate** netral agar tidak identik dengan tema SMA:
  - Aksen utama: `#334155` (Slate 700)
  - Permukaan/latar ringan: `#f1f5f9` (Slate 100)
  - Teks utama: `#0f172a` (Slate 900)
- **Palet spesifik jenjang**:
  - SD/MI: nuansa hangat (oranye/amber)
  - SMP/MTs: nuansa hijau zamrud/teal
  - SMA/MA & SMK/MAK: nuansa biru akademik

## 2. Helper Judul `formatTitleCase(str)`

Gunakan aturan baku berikut pada semua judul bab, kartu, dan label menu:

- Jaga huruf kecil untuk kata hubung/preposisi di tengah judul (`MINOR_WORDS`: `dan`, `atau`, `di`, `ke`, `dari`, `yang`, `untuk`, `pada`, `dalam`, `dengan`, `serta`, `terhadap`, dst.).
- Pertahankan token akronim/istilah baku (`PRESERVED_TOKENS`: `TKA`, `SD`, `MI`, `SMP`, `MTs`, `SMA`, `MA`, `SMK`, `MAK`, `PWA`, `SVG`, `XP`, `PDF`, `CEFR`, `HSK`, `TOPIK`, `UUD`, `NKRI`, `SIG`, `QA`, `HaKI`).
- Kunci pasangan jenjang menggunakan regex `JENJANG_PAIRS` agar selalu tampil sebagai `SD/MI`, `SMP/MTs`, `SMA/MA`, `SMK/MAK`.
- Dukung apostrof di dalam kata (`Qur'an`) agar huruf setelah apostrof tidak keliru dikapitalisasi.
- Tangani kata dalam daftar `AMBIGU` sesuai posisi/konteks.

## 3. Navigasi, Responsivitas & Identitas Resmi

- Pertahankan **floating bottom nav *liquid glass*** dengan 5 tab: `Beranda`, `Materi`, `Latihan`, `Simulasi`, `Profil`.
- Desain mobile-first (`<= 480px`): minimalkan padding bersarang, pakai `span.nowrap-punct` untuk mencegah tanda baca menggantung di awal baris.
- **Footer disclaimer resmi**: tegaskan bahwa SIAP TKA! adalah inisiatif dan inovasi independen PTP di lingkungan Kementerian Agama Kab. Kutai Barat, bukan aplikasi resmi kementerian. Jangan menambahkan logo Kemenag/Kemendikdasmen tanpa izin tertulis.
