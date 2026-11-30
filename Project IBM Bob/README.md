# Test Case Generator — IBM Bob Custom Mode

## Ringkasan Project

Test Case Generator adalah sebuah custom mode untuk **IBM Bob** yang mengubah AI menjadi QA
Engineer senior. Cukup berikan dokumen requirement, dan mode ini secara otomatis menghasilkan
test case yang komprehensif dalam format tabel Markdown terstandarisasi — mencakup skenario
positif, negatif, boundary, hingga edge case.

Semua output ditulis dalam **Bahasa Indonesia** dan diakhiri dengan ringkasan jumlah test case
per kategori, sehingga siap langsung digunakan dalam siklus pengembangan perangkat lunak.

---

## Problem Statement

Penulisan test case secara manual adalah pekerjaan yang memakan waktu, rentan inkonsistensi,
dan sering kali tidak lengkap — terutama ketika tim harus menangani banyak fitur sekaligus
atau anggota tim tidak memiliki latar belakang QA yang kuat.

Masalah umum yang sering terjadi:

- **Cakupan tidak lengkap** — hanya skenario happy path yang ditulis, edge case diabaikan.
- **Format tidak konsisten** — setiap orang menulis test case dengan struktur berbeda.
- **Waktu terbuang** — analis atau developer menghabiskan banyak waktu untuk pekerjaan yang
  bersifat berulang dan formulaik.
- **Requirement ambigu tidak terdeteksi** — kelemahan di dokumen requirement baru ditemukan
  saat testing berlangsung.

Test Case Generator hadir untuk menyelesaikan masalah-masalah tersebut secara otomatis,
konsisten, dan dapat direproduksi.

---

## Target Users

| Pengguna | Kebutuhan yang Dipenuhi |
|---|---|
| **QA Engineer** | Mempercepat pembuatan test case awal, memastikan cakupan kategori (positif, negatif, boundary, edge case) tidak ada yang terlewat. |
| **Developer** | Memvalidasi implementasi fitur dari sudut pandang pengujian sebelum code review atau pull request. |
| **Mahasiswa** | Belajar cara menulis test case yang baik dan terstruktur sebagai referensi praktik rekayasa perangkat lunak. |
| **Business Analyst** | Memverifikasi bahwa requirement yang ditulis sudah cukup jelas dan testable, serta mendapatkan gambaran awal cakupan pengujian. |

---

## Arsitektur Prompt

Mode ini dibangun di atas lima layer instruksi yang didefinisikan dalam
[`.bob/custom_modes.yaml`](.bob/custom_modes.yaml) pada field `customInstructions`.
Setiap layer memiliki peran yang berbeda dan saling melengkapi.

### Layer 1 — Context

> *Gunakan HANYA requirement yang diberikan oleh pengguna. Jangan mengarang fitur, asumsi
> bisnis, atau skenario yang tidak disebutkan secara eksplisit dalam requirement.*

**Tujuan:** Mencegah AI "berhalusinasi" dengan menambahkan fitur atau asumsi yang tidak ada
dalam dokumen requirement. Layer ini memastikan output selalu terikat pada fakta yang
diberikan pengguna, bukan inferensi bebas dari model.

---

### Layer 2 — Task

> *Analisis requirement secara menyeluruh, lalu buat test case yang mencakup empat kategori:
> Positif, Negatif, Boundary, dan Edge Case.*

**Tujuan:** Mendefinisikan ruang lingkup pekerjaan secara eksplisit. AI diarahkan untuk
tidak hanya menulis skenario happy path, tetapi juga mempertimbangkan kegagalan, nilai
batas, dan kondisi ekstrem — menjamin cakupan pengujian yang komprehensif.

---

### Layer 3 — Format

> *Sajikan semua test case dalam tabel Markdown dengan kolom: ID, Judul, Tipe, Prasyarat,
> Langkah, Data Uji, Expected Result, Prioritas. Gunakan ID berformat TC-001, TC-002, dst.*

**Tujuan:** Menetapkan standar output yang konsisten dan dapat langsung digunakan. Format
tabel Markdown kompatibel dengan mayoritas tools dokumentasi (Confluence, Notion, GitHub,
GitLab) tanpa konversi tambahan.

---

### Layer 4 — Constraint

> *Jika requirement ambigu, HENTIKAN proses dan tanyakan klarifikasi. Gunakan Bahasa
> Indonesia. Akhiri dengan ringkasan jumlah test case per kategori.*

**Tujuan:** Membangun guardrail agar AI tidak menghasilkan test case dari requirement yang
tidak lengkap — yang justru akan menyesatkan. Constraint bahasa memastikan konsistensi untuk
tim berbahasa Indonesia, dan ringkasan di akhir memberi gambaran cepat tentang distribusi
cakupan pengujian.

---

### Layer 5 — Example

> *Ikuti struktur dan gaya penulisan yang ada pada file
> `rules-test-case-generator/01-contoh.md` sebagai acuan format dan tingkat detail yang
> diharapkan.*

**Tujuan:** Memberikan few-shot reference konkret agar output AI tidak hanya mengikuti
skema abstrak, tetapi juga meniru tingkat kedetailan, pilihan kata, dan gaya penulisan yang
sudah divalidasi. File contoh dapat diperbarui kapan saja untuk menyesuaikan standar tim.

---

## Struktur File

```
.bob/
├── custom_modes.yaml                        # Definisi mode Test Case Generator
└── rules-test-case-generator/
    ├── 01-contoh.md                         # Contoh test case acuan (few-shot)
    └── requirement.md                       # Contoh dokumen requirement fitur login
```

---

## Iterasi Prompt

Bagian ini mendokumentasikan proses penyempurnaan prompt dari draf awal hingga versi final,
beserta hasil uji nyata di setiap iterasi.

---

### Iterasi 1 — Draf Awal (tanpa layer Context)

Prompt awal hanya terdiri dari layer **Task** dan **Format**. Tanpa layer Context, AI
berpotensi menambah asumsi dan fitur di luar requirement — menghasilkan output yang tidak
dapat diandalkan.

---

### Iterasi 2 — Penambahan Layer Context, Constraint, dan Example

Tiga layer baru ditambahkan ke `customInstructions`: **Context** (membatasi AI pada
requirement eksplisit), **Constraint** (mewajibkan klarifikasi saat requirement ambigu,
Bahasa Indonesia, dan ringkasan kategori), serta **Example** (few-shot reference via
[`rules-test-case-generator/01-contoh.md`](.bob/rules-test-case-generator/01-contoh.md)).

**Hasil uji — Fitur Login (REQ-01 s.d. REQ-04):**

| Kategori | Jumlah |
|---|---|
| Positif | 3 |
| Negatif | 8 |
| Boundary | 5 |
| Edge Case | 4 |
| **Total** | **20** |

Requirement ambigu ("bayar pakai kartu") membuat AI mengajukan **2 putaran klarifikasi**
sebelum menghasilkan output — membuktikan layer Constraint bekerja sesuai tujuan.

---

### Iterasi 3 — Data Uji Tanggal Dibuat Relatif

Data uji masa berlaku kartu pada Iterasi 2 memakai tanggal absolut seperti `11/26` yang
cepat kedaluwarsa. Aturan tanggal relatif ditambahkan ke layer **Constraint** di
[`.bob/custom_modes.yaml`](.bob/custom_modes.yaml):

> *Data uji yang melibatkan tanggal atau masa berlaku HARUS menggunakan format relatif
> (contoh: "bulan ini", "bulan lalu", "bulan depan"); JANGAN gunakan tanggal absolut
> (contoh: 11/26, 12/27, 2026).*

**Hasil uji — Fitur Pembayaran Kartu Kredit/Debit (TC-001 s.d. TC-032):**

| Kategori | Jumlah |
|---|---|
| Positif | 3 |
| Negatif | 12 |
| Boundary | 9 |
| Edge Case | 8 |
| **Total** | **32** |

**Catatan — Perbaikan Tahap Kedua:** Perbaikan tahap kedua dilakukan karena kolom
**Data Uji** masih memakai tanggal absolut; seluruh nilai tersebut kemudian diganti
menjadi format relatif dan telah terverifikasi.

---

### Dampak Keseluruhan

- **Cakupan lebih lengkap** — empat kategori (positif, negatif, boundary, edge case)
  terpenuhi secara konsisten di setiap output.
- **Format seragam** — tabel Markdown dengan delapan kolom standar dihasilkan tanpa
  variasi struktur.
- **Risiko halusinasi berkurang** — layer Context memastikan AI tidak mengarang fitur
  di luar requirement yang diberikan.
- **Data uji lebih tahan lama** — format tanggal relatif membuat test case tetap valid
  tanpa perlu dimodifikasi setiap bulan.
