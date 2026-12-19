# Perbandingan Varian A (PRD Only) dan Varian B (PRD + UX Skill)

Proyek: Peningkatan Pengalaman Pelacakan Pesanan Shopee
Versi dokumen: 1.0

| | Varian A — PRD Only | Varian B — PRD + UX Skill |
|---|---|---|
| Repositori | https://github.com/Raynsar/Rekaysa-Interaksi-B | https://github.com/Raynsar/Rekayasa-Interkasi |
| Situs | https://rekaysa-interaksi-b.vercel.app | https://rekayasa-interkasi-mocha.vercel.app |

## 1. Tujuan

Dokumen ini membandingkan hasil pengembangan dua varian proyek yang memiliki
ruang lingkup fitur yang sama, yaitu tujuh fitur pada PRD (harga final
konsisten, tombol "Selesaikan Pesanan" dan pengingat 24 jam, sinkronisasi
status, filter dan pencarian pesanan, kontrol iklan, estimasi pengiriman dan
notifikasi keterlambatan, serta pelaporan masalah di dalam aplikasi).
Perbedaan kedua varian terletak pada dokumen yang diberikan kepada agen AI
sebagai acuan pengembangan.

## 2. Catatan Keadilan Perbandingan

Varian A tidak sepenuhnya "PRD only". Selain `README.md` (PRD) dan
`CHANGELOG.md`, repositori Varian A juga memuat `DESIGN-SYSTEM.md`,
`INTERACTION-SPEC.md`, dan `ACCEPTANCE-CRITERIA.md`, karena ketiga dokumen
tersebut ditetapkan sebagai sumber acuan Varian A pada `AGENTS.md`. Dengan
demikian, pembeda utama kedua varian adalah:

- `UX-SPEC.md`: arsitektur informasi, spesifikasi halaman, alur pengguna,
  *empty state*, dan pencegahan kesalahan;
- `AGENTS.md`: aturan kerja agen, alur kerja per fase, aturan komponen,
  pengujian, validasi visual, dan pengendalian ruang lingkup;
- `DECISIONS.md`: catatan keputusan dan konflik antardokumen (hanya ada di
  Varian B);
- versi `DESIGN-SYSTEM.md` yang lebih lengkap (lihat bagian 3).

Oleh karena itu, selisih hasil antara kedua varian kemungkinan lebih kecil
daripada selisih antara PRD murni dan PRD + UX Skill.

## 3. Perbandingan Dokumen

| Aspek | Varian A | Varian B |
|---|---|---|
| PRD dalam README | Ada | Ada (ditambah `PRD.md` sebagai sumber) |
| CHANGELOG | Ada | Ada |
| ACCEPTANCE-CRITERIA | Ada (AC-001 s.d. AC-042) | Ada (AC-001 s.d. AC-042) |
| DESIGN-SYSTEM | Ada, tetapi tidak lengkap* | Ada, lengkap 10 bagian |
| INTERACTION-SPEC | Ada | Ada |
| UX-SPEC | Tidak ada | Ada |
| AGENTS | Tidak ada | Ada |
| DECISIONS | Tidak ada | Ada |
| Total kata seluruh dokumen `.md` | ±6.977 | ±11.875 |

\* `DESIGN-SYSTEM.md` Varian A berhenti pada bagian 8 (Design Tokens). Setelah
itu, isi `INTERACTION-SPEC.md` tersalin ke dalam berkas tersebut, sedangkan
bagian Accessibility Guidelines dan Design Consistency Rules tidak ada.
Varian B memuat kedua bagian tersebut.

## 4. Perbandingan Hasil Implementasi

Data diambil dari kode sumber di `apps/web/src` pada kedua repositori.

| Aspek | Varian A | Varian B |
|---|---|---|
| Teknologi | React 19 + Vite + TypeScript | React 19 + Vite + TypeScript |
| Routing | Router buatan sendiri (`utils/router.tsx`) | `react-router-dom` |
| Penyimpanan data | localStorage | localStorage |
| Jumlah halaman | 9 | 9 |
| Jumlah komponen (`.tsx`) | 15 | 21 |
| Struktur komponen | Datar dalam satu folder | Dikelompokkan per domain (`navigation`, `orders`, `layout`, `forms`) |
| Baris kode sumber (tanpa tes) | ±2.723 | ±3.020 |
| Baris CSS | ±1.055 | ±1.571 |
| Atribut `aria-*` | 57 | 76 |
| Warna *hardcode* di komponen | 0 | 0 |
| Berkas tes / kasus uji | 6 / 38 | 9 / 52 |
| Hasil Acceptance Criteria | 42 Pass, 0 Fail | 42 Pass, 0 Fail |
| Tangkapan layar validasi | 76 (4 *breakpoint*) | 26 (*mobile*, tablet, desktop) |

## 5. Analisis

1. **Kelengkapan fitur setara.** Kedua varian mengimplementasikan tujuh fitur
   yang sama dan sama-sama lulus 42 Acceptance Criteria. Artinya, PRD yang
   dilengkapi DESIGN-SYSTEM, INTERACTION-SPEC, dan ACCEPTANCE-CRITERIA sudah
   cukup untuk menghasilkan fitur yang benar secara fungsional.
2. **Struktur kode lebih rapi pada Varian B.** Aturan arsitektur komponen pada
   `AGENTS.md` menghasilkan komponen yang lebih kecil dan dikelompokkan per
   domain (21 komponen dibanding 15), sehingga kode lebih mudah dirawat.
3. **Aksesibilitas lebih diperhatikan pada Varian B.** Varian B memiliki
   bagian Accessibility Guidelines pada DESIGN-SYSTEM dan menghasilkan lebih
   banyak atribut `aria-*` (76 dibanding 57).
4. **Pengujian lebih luas pada Varian B.** Persyaratan pengujian di
   `AGENTS.md` menghasilkan 52 kasus uji, termasuk uji *hook* dan integrasi,
   dibanding 38 kasus uji pada Varian A.
5. **Keputusan lebih terlacak pada Varian B.** `DECISIONS.md` mencatat
   keputusan per fase dan konflik antardokumen, sehingga alasan di balik
   setiap pilihan dapat ditelusuri. Varian A hanya mencatat keputusan di
   CHANGELOG.
6. **Kualitas dokumen memengaruhi hasil.** Kesalahan salin pada
   `DESIGN-SYSTEM.md` Varian A menunjukkan bahwa tanpa aturan kerja yang
   ketat, inkonsistensi dokumen lebih mudah lolos.
7. **Kelebihan Varian A.** Validasi visual Varian A lebih banyak (76
   tangkapan layar pada empat lebar layar), dan proyeknya lebih ringan karena
   tidak memakai pustaka routing tambahan.

## 6. Hasil Pengujian UX

Pengujian dilakukan dengan kuesioner kepada 12 responden. Rincian lengkap
terdapat pada dokumen Analisa Pengujian UX.

| Metrik | Varian A | Varian B |
|---|---|---|
| Rata-rata skor SUS | 65,0 | 70,2 |
| Grade SUS (Sauro–Lewis) | C | C |
| Butir SUS yang lebih baik | 2 dari 10 | 7 dari 10 |
| Keberhasilan tugas T1 | 12 dari 12 | 11 dari 12 (1 berhasil dengan kesulitan) |
| Rata-rata kemudahan T1 (SEQ 1–7) | 5,42 | 5,58 |
| Lebih disukai responden | 1 responden | 5 responden (6 menjawab sama saja) |

Selisih skor SUS tidak signifikan secara statistik (Wilcoxon p = 0,346).

## 7. Kesimpulan

Penambahan UX Skill (UX-SPEC, AGENTS, dan DESIGN-SYSTEM yang lengkap) tidak
mengubah kelengkapan fitur, tetapi meningkatkan kualitas proses dan hasil:
kode lebih terstruktur, aksesibilitas lebih baik, cakupan pengujian lebih
luas, dan keputusan lebih terdokumentasi. Dari sisi pengguna, Varian B
cenderung lebih baik, terutama pada konsistensi dan rasa percaya diri saat
menggunakan situs, tetapi selisihnya kecil dan belum signifikan. Hal ini
wajar karena Varian A juga dibangun dengan DESIGN-SYSTEM, INTERACTION-SPEC,
dan ACCEPTANCE-CRITERIA, sehingga pembeda kedua varian terbatas pada
UX-SPEC, AGENTS, dan kelengkapan DESIGN-SYSTEM.
