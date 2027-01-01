# 🛡️ SiagaEvakuasi — SPAB & Keselamatan Sekolah

<img width="959" height="538" alt="Screenshot 2027-01-01 193227" src="https://github.com/user-attachments/assets/f22d7df8-5a8a-4708-8daf-9bc91a1f5bb4" />

> Aplikasi web untuk memetakan, memantau, dan melatih kesiapan evakuasi sekolah sesuai Standar Pelayanan Administrasi Bangunan (SPAB) — dengan timer simulasi, checklist jalur, dan catatan hambatan fisik.

🔗 **Live Demo:** https://novri3h.github.io/SiagaEvakuasi/
📦 **Repo:** https://github.com/novri3h/SiagaEvakuasi

## 📌 Tentang Proyek

**SiagaEvakuasi** adalah web app manajemen keselamatan sekolah yang membantu guru, kepala sekolah, dan tim SPAB (Standar Pelayanan Administrasi Bangunan) mengelola kesiapan evakuasi secara terstruktur. Aplikasi ini mencakup pemetaan Person In Charge (PIC), timer simulasi evakuasi, checklist kesiapan jalur, dan pencatatan hambatan fisik — semua dalam satu dashboard terpadu.

- **Nama Aplikasi:** SiagaEvakuasi
- **Subtitle:** SPAB & Keselamatan Sekolah
- **Tagline:** *"Dasbor Ringkasan Kesiapan — SMPN 1 Nusantara, Target evakuasi maksimal 5 menit."*
- **Target:** Sekolah SMP/SMA, tim SPAB, guru piket, kepala sekolah
- **Prinsip:** Offline-first, auto-save, siap cetak untuk laporan audit keselamatan.

## 🧭 Navigasi Aplikasi (Sidebar)

### Menu Utama
| Ikon | Menu | Fungsi |
|---|---|---|
| 🏠 | **Dasbor Ringkasan** | Ringkasan kesiapan evakuasi (aktif) |
| 📍 | **Peta & Daftar PIC** | Peta gedung + daftar Person In Charge per rombel |
| ⏱️ | **Timer & Hambatan** | Timer simulasi evakuasi + log hambatan |
| ✅ | **Checklist Jalur** | Checklist kesiapan jalur evakuasi |
| ⚙️ | **Pengaturan & Cetak** | Konfigurasi & cetak laporan |

### Panel Bawah Sidebar
| Elemen | Fungsi |
|---|---|
| 🟢 **Tersimpan otomatis** — 2.7 KB | Indikator auto-save dengan progress bar |
| ☀️ **Mode Terang** | Toggle dark/light mode |
| 🔄 **Reset Data Dummy** | Kembalikan ke data contoh |

## 📊 Dasbor Ringkasan Kesiapan (Dashboard)

### 🔝 Header
- **Judul:** "Dasbor Ringkasan Kesiapan"
- **Subjudul:** "SMPN 1 Nusantara — Target evakuasi maksimal 5 menit."

### ⚡ Tombol Aksi Cepat (kanan atas)
| Tombol | Ikon | Fungsi |
|---|---|---|
| **Mulai Timer Simulasi** | ▶️ | Mulai simulasi evakuasi dengan timer |
| **Tambah PIC** | 👥 | Tambah Person In Charge baru |
| **Cetak Laporan** | 🖨️ | Cetak laporan kesiapan evakuasi |

### 📈 Kartu Metrik (4 KPI)

| Kartu | Nilai | Keterangan |
|---|---|---|
| **Total PIC / Rombel** | **4** | Gedung A & B terpetakan |
| **Waktu Evakuasi Terakhir** | **03:40** | 🟢 Tercapai (≤ 5 mnt) |
| **Checklist Selesai** | **67%** | 4 dari 6 item Baik/Selesai |
| **Hambatan Fisik Tercatat** | **2** | 1 keparahan Tinggi |

### 🚦 Status Kesiapan Jalur (Perlu Tindak Lanjut)

Header: "Status Kesiapan Jalur (Perlu Tindak Lanjut)" + link `Kelola Checklist`

#### Item 1: Papan Arah/Signage — SEDANG DIPERBAIKI 🟡
- **Kriteria:** Rambu jalur evakuasi & tanda Titik Kumpul terlihat jelas di setiap sudut
- **Catatan:** Papan arah Gedung B Lt.1 sedang dicetak ulang.
- **Status:** Tombol `Selesai`

#### Item 2: Jalur Koridor/Tangga — BELUM 🔴
- **Kriteria:** Tangga & koridor bebas dari barang penghalang/meja rusak
- **Catatan:** Segera pindahkan meja rusak di tangga selatan.
- **Status:** Tombol `Selesai`

### 🚧 Hambatan Fisik Terkini

Header: "Hambatan Fisik Terkini" + link `Catat Hambatan`

#### Hambatan 1: Tangga Selatan Gedung A
- **Keparahan:** 🔴 **Tinggi** (badge merah)
- **Deskripsi:** Tumpukan 2 meja rusak di dekat belokan tangga memperlambat arus turun.

#### Hambatan 2: Koridor Gedung B Lt. 1
- **Keparahan:** 🟡 **Sedang** (badge kuning)
- **Deskripsi:** Rambu arah evakuasi menuju TK-2 mulai pudar dan kurang terlihat.

## ✨ Fitur Unggulan

1. **Dasbor Kesiapan Real-time** — Pantau 4 KPI utama kesiapan evakuasi dalam satu layar.
2. **Timer Simulasi Evakuasi** — Latih evakuasi dengan timer, bandingkan dengan target (≤ 5 menit).
3. **Peta & Daftar PIC** — Petakan Person In Charge per rombel & gedung.
4. **Checklist Jalur Evakuasi** — 6+ item checklist dengan status (Baik/Selesai/Perlu Tindak Lanjut).
5. **Catatan Hambatan Fisik** — Log hambatan dengan tingkat keparahan (Tinggi/Sedang/Rendah).
6. **Cetak Laporan** — Export laporan kesiapan untuk audit SPAB/kepala sekolah.
7. **Auto-Save** — Setiap perubahan tersimpan otomatis di perangkat.
8. **Dark Mode Default** — Nyaman untuk mata, dengan toggle ke Mode Terang.
9. **Reset Data Dummy** — Kembalikan ke data contoh untuk eksplorasi.
10. **Offline-First** — Data tersimpan di `localStorage`, tidak butuh server.

## 🎨 Desain UI/UX

### Palet Warna (Dark Mode)
| Elemen | Warna |
|---|---|
| Background utama | `#020617` (slate-950, sangat gelap) |
| Sidebar | `#0f172a` (slate-900) |
| Panel/kartu | `#0f172a` dengan border `#1e293b` |
| Aksen primer | `#ea580c` (orange-600) |
| Status Tercapai | Hijau (`#10b981`) |
| Status Tinggi | Merah (`#ef4444`) |
| Status Sedang | Kuning (`#eab308`) |
| Status Belum | Oranye (`#f97316`) |
| Teks primer | `#f1f5f9` (slate-100) |
| Teks sekunder | `#94a3b8` (slate-400) |

### Gaya Visual
- **Tema:** Dark mode profesional, mirip dashboard SaaS modern
- **Layout:** Sidebar kiri (240px) + konten utama fleksibel
- **Kartu:** Rounded corners (~12px), border tipis, shadow halus
- **Tipografi:** Sans-serif modern (Inter / system-ui)
- **Ikon:** Outline icons (Lucide/Feather style) + emoji
- **Responsif:** Sidebar bisa di-collapse di mobile

## 🛠️ Tech Stack

- **HTML5** + **CSS3** (custom properties untuk theming)
- **JavaScript** vanilla atau framework (React/Vue)
- **Penyimpanan:** `localStorage` / `IndexedDB`
- **Cetak:** `window.print()` + CSS print media
- **Ikon:** Lucide Icons / Feather Icons
- **Hosting:** GitHub Pages


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Atur **Peta & Daftar PIC** — petakan gedung & tentukan PIC per rombel
3. Lihat **Dasbor Ringkasan** untuk status kesiapan saat ini
4. Jalankan **Timer Simulasi** secara berkala untuk melatih evakuasi
5. Isi **Checklist Jalur** — tandai item yang sudah Baik/Selesai
6. Catat **Hambatan Fisik** dengan tingkat keparahan (Tinggi/Sedang/Rendah)
7. **Cetak Laporan** untuk audit SPAB atau rapat koordinasi
8. Rutin **Reset Data Dummy** untuk eksplorasi fitur

## 🎯 Target Pengguna

- 👨‍🏫 Guru piket & tim SPAB sekolah
- 👩‍💼 Kepala sekolah untuk monitoring kesiapan
- 🏫 Koordinator keselamatan untuk audit berkala
- 🚒 Petugas pemadam kebakaran sekolah (latihan simulasi)

## 📋 Standar Acuan

Aplikasi ini mengacu pada:
- **SPAB** — Standar Pelayanan Administrasi Bangunan sekolah
- **Perka BNPB** — Prosedur evakuasi bencana
- **Target evakuasi maksimal 5 menit** (sesuai standar keselamatan sekolah)

## 📄 Lisensi

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
