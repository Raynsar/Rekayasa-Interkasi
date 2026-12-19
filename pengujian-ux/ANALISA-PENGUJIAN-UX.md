# Analisa Hasil Kuesioner dan Analisa UX

Proyek: Peningkatan Pengalaman Pelacakan Pesanan Shopee
Pembanding: Situs A (PRD Only) dan Situs B (PRD + UX Skill)

| | Tautan |
|---|---|
| Kuesioner | https://forms.gle/EAtLAixCqtBpPcRU8 |
| Situs A | https://rekaysa-interaksi-b.vercel.app |
| Situs B | https://rekayasa-interkasi-mocha.vercel.app |

## 1. Metode Pengujian

- **Instrumen:** Google Form berisi profil responden, tugas uji, System
  Usability Scale (SUS) 10 butir untuk setiap situs, serta pertanyaan
  perbandingan.
- **Tugas uji yang diukur:** T1, yaitu memilih produk di beranda, mencatat
  harganya, lalu melanjutkan sampai checkout untuk memeriksa kesesuaian harga
  dan rincian biaya. Setiap situs diukur dengan status keberhasilan dan
  tingkat kemudahan (Single Ease Question/SEQ, skala 1–7).
- **Desain:** *within-subject*; setiap responden mencoba Situs A terlebih
  dahulu, kemudian Situs B.
- **Periode pengumpulan:** 15–16 Desember 2026, disebarkan melalui grup
  WhatsApp.
- **Responden:** 13 jawaban masuk; 1 responden tidak bersedia mengisi,
  sehingga **12 jawaban dianalisis**. Identitas responden disamarkan menjadi
  R1–R12 sesuai urutan waktu pengisian.
- **Perhitungan SUS:** butir ganjil = jawaban − 1, butir genap = 5 − jawaban,
  jumlah skor × 2,5 (rentang 0–100). Interpretasi grade mengikuti skala
  kurva Sauro–Lewis, dengan rata-rata umum SUS sebesar 68.
- **Uji statistik:** selisih skor SUS tidak berdistribusi normal
  (Shapiro–Wilk, p = 0,001), sehingga digunakan uji peringkat bertanda
  Wilcoxon untuk data berpasangan, dengan uji t berpasangan sebagai
  pembanding.

## 2. Profil Responden

| Aspek | Rincian |
|---|---|
| Usia | 18–22 tahun: 8 orang · 23–29 tahun: 4 orang |
| Pekerjaan | Mahasiswa: 10 · Pekerja: 1 · Belum bekerja: 1 |
| Frekuensi belanja di Shopee | Beberapa kali sebulan: 6 · Lebih dari sekali seminggu: 3 · Sekali sebulan atau kurang: 3 |
| Perangkat | Ponsel: 10 · Laptop/komputer: 2 |

Seluruh responden merupakan pengguna aktif Shopee, dan sebagian besar
mengakses situs melalui ponsel. Profil ini sesuai dengan sasaran pengguna
pada PRD.

## 3. Hasil Kuesioner

### 3.1 Skor SUS

![Skor SUS per responden](grafik/grafik-1-sus-per-responden.png)

| Metrik | Situs A | Situs B |
|---|---|---|
| Rata-rata skor SUS | **65,0** | **70,2** |
| Simpangan baku | 13,3 | 18,9 |
| Median | 62,5 | 67,5 |
| Rentang | 47,5–87,5 | 47,5–100 |
| Grade (Sauro–Lewis) | C (tepat di batas bawah) | C |
| Posisi terhadap rata-rata umum (68) | Di bawah | Di atas |

Situs B unggul 5,2 poin. Sebanyak 7 dari 12 responden memberi skor lebih
tinggi pada Situs B, 3 responden pada Situs A, dan 2 responden memberi skor
sama. Namun, perbedaan ini **tidak signifikan secara statistik** (Wilcoxon
W = 17,5, p = 0,346; uji t berpasangan t = 1,12, p = 0,288).

**Rata-rata per butir SUS** (skala 1–5; butir bertanda ↑ lebih baik jika
tinggi, ↓ lebih baik jika rendah):

| Butir | Pernyataan singkat | A | B | Lebih baik |
|---|---|---|---|---|
| 1 ↑ | Akan sering menggunakan | 3,67 | 3,83 | B |
| 2 ↓ | Rumit tanpa alasan | 2,42 | 2,50 | A |
| 3 ↑ | Mudah digunakan | 4,00 | 4,00 | Sama |
| 4 ↓ | Butuh bantuan orang lain | 2,42 | 2,83 | A |
| 5 ↑ | Fitur terhubung dengan baik | 3,83 | 4,08 | B |
| 6 ↓ | Banyak yang tidak konsisten | 2,83 | 2,42 | B |
| 7 ↑ | Cepat dipelajari | 3,92 | 4,25 | B |
| 8 ↓ | Merepotkan | 2,50 | 2,00 | B |
| 9 ↑ | Merasa yakin | 3,58 | 4,08 | B |
| 10 ↓ | Perlu banyak belajar dulu | 2,83 | 2,42 | B |

Situs B lebih baik pada 7 dari 10 butir. Selisih terbesar terdapat pada
butir 8 (merepotkan), butir 9 (keyakinan), dan butir 6 (konsistensi).
Situs A sedikit lebih baik pada butir 2 dan 4.

### 3.2 Skor SUS per Responden

| Resp. | Usia | Frekuensi belanja | Perangkat | SUS A | SUS B | Selisih (B−A) | SEQ A | SEQ B | Preferensi |
|---|---|---|---|---|---|---|---|---|---|
| R1 | 18–22 tahun | Lebih dari sekali seminggu | Ponsel | 57,5 | 50,0 | −7,5 | 4 | 4 | Sama saja |
| R2 | 23–29 tahun | Sekali sebulan atau kurang | Ponsel | 67,5 | 70,0 | +2,5 | 5 | 6 | Sama saja |
| R3 | 18–22 tahun | Beberapa kali sebulan | Ponsel | 60,0 | 47,5 | −12,5 | 5 | 6 | Situs B |
| R4 | 18–22 tahun | Beberapa kali sebulan | Laptop/komputer | 87,5 | 97,5 | +10,0 | 6 | 7 | Situs B |
| R5 | 18–22 tahun | Beberapa kali sebulan | Ponsel | 75,0 | 82,5 | +7,5 | 7 | 7 | Situs B |
| R6 | 23–29 tahun | Sekali sebulan atau kurang | Laptop/komputer | 60,0 | 57,5 | −2,5 | 4 | 4 | Sama saja |
| R7 | 18–22 tahun | Beberapa kali sebulan | Ponsel | 50,0 | 50,0 | 0,0 | 6 | 6 | Sama saja |
| R8 | 23–29 tahun | Lebih dari sekali seminggu | Ponsel | 47,5 | 100,0 | +52,5 | 7 | 6 | Situs A |
| R9 | 18–22 tahun | Beberapa kali sebulan | Ponsel | 77,5 | 80,0 | +2,5 | 6 | 5 | Sama saja |
| R10 | 23–29 tahun | Sekali sebulan atau kurang | Ponsel | 50,0 | 55,0 | +5,0 | 3 | 3 | Situs B |
| R11 | 18–22 tahun | Beberapa kali sebulan | Ponsel | 65,0 | 65,0 | 0,0 | 5 | 6 | Sama saja |
| R12 | 18–22 tahun | Lebih dari sekali seminggu | Ponsel | 82,5 | 87,5 | +5,0 | 7 | 7 | Situs B |

### 3.3 Keberhasilan dan Kemudahan Tugas T1

| Metrik | Situs A | Situs B |
|---|---|---|
| Berhasil | 12 dari 12 (100%) | 11 dari 12 (92%) |
| Berhasil, tetapi kesulitan | 0 | 1 (R10) |
| Tidak berhasil | 0 | 0 |
| Rata-rata kemudahan (SEQ 1–7) | 5,42 | 5,58 |

Seluruh responden berhasil menyelesaikan T1 di kedua situs. Rata-rata
kemudahan sedikit lebih tinggi pada Situs B, tetapi selisihnya tidak
signifikan (Wilcoxon p = 0,688).

### 3.4 Preferensi Responden

![Preferensi responden](grafik/grafik-2-preferensi.png)

| Pertanyaan | Situs A | Situs B | Sama saja | Tidak mencoba |
|---|---|---|---|---|
| Lebih disukai secara keseluruhan | 1 | 5 | 6 | – |
| Tampilan lebih jelas dan rapi | 3 | 6 | 3 | – |
| Lebih nyaman di ponsel | 2 | 4 | 4 | 2 |

Alasan memilih (boleh lebih dari satu): lebih mudah digunakan (8), lebih
cepat menemukan fitur (6), informasi lebih jelas (4), tombol lebih mudah
ditekan (4), tampilan lebih rapi dan menarik (3), serta lebih sedikit
gangguan iklan/pop-up (2).

### 3.5 Fitur yang Membantu dan Kesulitan

![Fitur yang membantu dan kesulitan](grafik/grafik-3-fitur-kesulitan.png)

| Fitur yang paling membantu | Responden |
|---|---|
| Harga dan rincian biaya yang jelas | 10 |
| Filter dan pencarian pesanan | 10 |
| Estimasi pengiriman dan notifikasi keterlambatan | 7 |
| Tombol "Selesaikan Pesanan" | 5 |
| Tombol tutup iklan | 4 |
| Pelaporan masalah dengan nomor tiket | 4 |

| Kesulitan | Responden |
|---|---|
| Tidak ada kesulitan | 8 |
| Mengisi laporan masalah | 3 |
| Membaca rincian harga | 1 |

### 3.6 Saran Terbuka

| Tema | Ringkasan saran | Responden |
|---|---|---|
| Kejelasan harga | Harga final di awal sempat dikira harga asli sebelum ongkir dan biaya lain | R5 |
| Panduan status | Situs A perlu penjelasan status dan langkah berikutnya seperti Situs B | R4 |
| Metode pembayaran | Pilihan metode pembayaran ditambah | R1 |
| Sudah cukup | Tidak ada saran perbaikan | R2, R9, R11 |

## 4. Analisa UX

### 4.1 Temuan Utama

1. **Situs B cenderung lebih baik, tetapi selisihnya belum meyakinkan.**
   Situs B unggul pada rata-rata SUS (70,2 dibanding 65,0), 7 dari 10 butir
   SUS, dan preferensi (5 responden memilih Situs B, hanya 1 memilih
   Situs A). Namun, kedua situs berada pada grade yang sama (C), uji
   statistik tidak signifikan, dan separuh responden menilai kedua situs
   sama saja. Hal ini sesuai dengan temuan pada dokumen Perbandingan:
   Varian A juga dibangun dengan DESIGN-SYSTEM, INTERACTION-SPEC, dan
   ACCEPTANCE-CRITERIA, sehingga perbedaan antarmuka kedua situs relatif
   kecil.
2. **Situs B lebih unggul pada konsistensi dan rasa percaya diri pengguna.**
   Butir yang paling membedakan adalah "merepotkan" (2,50 → 2,00), "merasa
   yakin" (3,58 → 4,08), dan "tidak konsisten" (2,83 → 2,42). Temuan ini
   sejalan dengan tambahan UX-SPEC (alur, *empty state*, dan pencegahan
   kesalahan) serta aturan konsistensi pada DESIGN-SYSTEM Varian B. Saran R4
   yang meminta penjelasan status dan langkah berikutnya di Situs A
   memperkuat temuan ini.
3. **Kedua situs belum mencapai kategori "baik".** Rata-rata Situs A berada
   di bawah rata-rata umum SUS (68), sedangkan Situs B hanya sedikit di
   atasnya. Butir 4 (butuh bantuan orang lain) pada Situs B (2,83) justru
   lebih buruk daripada Situs A, sehingga masih ada bagian Situs B yang
   belum mudah dipahami tanpa bantuan.
4. **Transparansi harga paling dihargai, tetapi penyajiannya masih
   membingungkan.** "Harga dan rincian biaya yang jelas" dipilih oleh 10 dari
   12 responden, dan T1 berhasil diselesaikan oleh semua responden. Hal ini
   mendukung pain point U1 (harga di beranda berbeda dengan checkout).
   Namun, R5 sempat mengira harga final sebagai harga barang sebelum
   ongkir, sehingga label harga final perlu dibuat lebih tegas.
5. **Filter pesanan dan estimasi pengiriman bernilai tinggi.** Filter dan
   pencarian pesanan (10 responden) serta estimasi dan notifikasi
   keterlambatan (7 responden) termasuk fitur yang paling membantu. Kedua
   fitur ini menjawab pain point status pesanan yang tidak akurat (U2, U5).
6. **Pelaporan masalah menjadi titik gesekan utama.** "Mengisi laporan
   masalah" merupakan satu-satunya kesulitan yang muncul lebih dari sekali
   (3 responden), dan fitur ini paling jarang dipilih sebagai fitur yang
   membantu (4 responden).
7. **Kontrol iklan kurang terasa.** Tombol tutup iklan hanya dipilih oleh 4
   responden, dan "lebih sedikit gangguan" hanya disebut oleh 2 responden
   sebagai alasan. Hal ini kemungkinan terjadi karena tugas yang diukur
   tidak menguji iklan secara khusus.

### 4.2 Rekomendasi Perbaikan

| Prioritas | Rekomendasi | Dasar temuan |
|---|---|---|
| Tinggi | Sederhanakan formulir laporan masalah: kategori terisi otomatis sesuai status pesanan, kolom wajib dikurangi, dan contoh deskripsi ditampilkan | Temuan 6 |
| Tinggi | Pertegas label harga final, misalnya "Total bayar Rp… (sudah termasuk ongkir)", dengan rincian yang dapat dibuka langsung di kartu produk | Temuan 4 |
| Sedang | Terapkan panel "status dan langkah berikutnya" Situs B ke Situs A | Temuan 2, saran R4 |
| Sedang | Tambahkan petunjuk singkat (*tooltip* atau *onboarding* satu layar) di halaman pesanan untuk menurunkan kebutuhan bantuan | Temuan 3 (butir 4) |
| Rendah | Pertahankan filter pesanan dan notifikasi keterlambatan, lalu uji ulang dengan tugas khusus | Temuan 5 |
| Rendah | Tambahkan pilihan metode pembayaran pada simulasi checkout | Saran R1 |

## 5. Keterbatasan Pengujian

1. **Jumlah responden kecil (n = 12)**, sehingga perbedaan kecil sulit
   terdeteksi secara statistik dan hasil belum dapat digeneralisasi.
2. **Urutan pengujian tidak diacak.** Seluruh responden mencoba Situs A
   terlebih dahulu, kemudian Situs B, sehingga hasil Situs B berpotensi
   dipengaruhi efek pembelajaran (*learning effect*) karena responden telah
   mengenal tugas yang diberikan.
3. **Hanya tugas T1 yang diukur per situs.** Keberhasilan dan kemudahan
   untuk filter pesanan, penyelesaian pesanan, penutupan iklan, dan
   pelaporan masalah tidak diukur secara langsung, sehingga penilaian fitur
   tersebut hanya berasal dari pertanyaan perbandingan.
4. **Ada indikasi jawaban yang kurang cermat.** R7 memberi nilai 4 pada
   seluruh butir SUS kedua situs, dan R1 memberi nilai 3 pada seluruh butir
   SUS Situs B. Selain itu, R3 dan R8 memilih situs yang skor SUS-nya lebih
   rendah sebagai situs yang lebih disukai, sehingga ada kemungkinan
   responden tertukar antara Situs A dan Situs B. Jika jawaban R1 dan R7
   dikeluarkan (n = 10), rata-rata SUS menjadi 67,3 (A) dan 74,3 (B),
   dengan kesimpulan yang tetap sama (Wilcoxon p = 0,152).
5. **Penyebaran terbatas pada lingkaran pertemanan**, sehingga mayoritas
   responden adalah mahasiswa berusia 18–22 tahun.

## 6. Kesimpulan

Pengujian terhadap 12 responden menunjukkan bahwa Situs B (PRD + UX Skill)
cenderung memberikan pengalaman yang lebih baik daripada Situs A (PRD Only):
skor SUS lebih tinggi (70,2 dibanding 65,0), unggul pada 7 dari 10 butir
SUS, dan lebih banyak dipilih responden. Keunggulan terbesar terdapat pada
konsistensi antarmuka dan rasa percaya diri pengguna, yang sejalan dengan
tambahan UX-SPEC dan aturan desain pada Varian B. Namun, perbedaan tersebut
belum signifikan secara statistik dan kedua situs masih berada di sekitar
rata-rata umum SUS. Perbaikan prioritas adalah menyederhanakan pelaporan
masalah dan mempertegas penyajian harga final, kemudian melakukan pengujian
ulang dengan responden lebih banyak, urutan situs yang diacak, dan tugas uji
untuk setiap fitur.
