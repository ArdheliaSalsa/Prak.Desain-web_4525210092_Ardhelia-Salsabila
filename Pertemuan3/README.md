# Tugas Praktikum Pertemuan 3

## Tugas Individu

Modifikasi profil mahasiswa pada HTML menggunakan minimal 10 property CSS Inline dan 4 format warna yang berbeda.

## 1. Deskripsi

Pada tugas ini saya melakukan perubahan sederhana pada halaman profil mahasiswa menggunakan CSS Inline. Perubahan dilakukan langsung pada atribut `style` di dalam HTML tanpa membuat file CSS terpisah.

Tujuan perubahan adalah membuat tampilan profil sedikit lebih rapi dan menarik, terutama pada warna, ukuran teks, foto, dan bagian paragraf.

## 2. Perubahan yang Dilakukan

Beberapa perubahan yang dilakukan:

1. Mengubah warna background halaman.
2. Mengubah warna dan ukuran judul.
3. Mengubah warna garis `<hr>`.
4. Menambahkan border pada foto.
5. Menambahkan padding pada foto.
6. Mengubah warna heading bagian.
7. Mengatur ukuran font pada teks.
8. Mengatur warna teks.
9. Menambahkan background pada bagian "Tentang Saya".
10. Menambahkan padding pada paragraf.
11. Mengatur `text-align` pada beberapa bagian.
12. Mengatur `line-height` pada halaman dan teks.

## 3. CSS Inline yang Digunakan

Property CSS yang digunakan lebih dari 10, di antaranya:

- `font-family`
- `background-color`
- `margin`
- `line-height`
- `color`
- `font-size`
- `text-align`
- `border`
- `padding`

Semua property tersebut ditulis langsung pada atribut `style`, sehingga tidak menggunakan file CSS terpisah.

## 4. Format Warna

Dalam kode digunakan 4 format warna yang berbeda:

| Format | Contoh |
|---|---|
| HEX | `#ff69b4` |
| RGB | `rgb(255, 105, 180)` |
| RGBA | `rgba(255, 105, 180, 0.1)` |
| HSL | `hsl(330, 100%, 70%)` |

## 5. Dokumentasi Sebelum

Berikut adalah screenshot kode sebelum dilakukan perubahan.

### Screenshot Sebelum 1

![Sebelum 1](sebelum1.png)

### Screenshot Sebelum 2

![Sebelum 2](sebelum2.png)

## 6. Dokumentasi Sesudah

Berikut adalah screenshot kode setelah dilakukan perubahan.

### Screenshot Sesudah 1

![Sesudah 1](sesudah1.png)

### Screenshot Sesudah 2

![Sesudah 2](sesudah2.png)

### Running index.html
<img width="1878" height="1025" alt="image" src="https://github.com/user-attachments/assets/3e32ed6b-9a45-4925-8d62-7ede52a1840b" />
<img width="1912" height="1065" alt="image" src="https://github.com/user-attachments/assets/779c1d99-dd42-4457-9b95-c6e233a62d26" />

### Running index2.html
<img width="1870" height="1001" alt="image" src="https://github.com/user-attachments/assets/1780dcca-e9ed-4b7d-8106-2749aff41b61" />
<img width="1882" height="1036" alt="image" src="https://github.com/user-attachments/assets/ed306b3b-1ef4-4c7f-8d8b-bc7f74f76d09" />

### Running Mobile index.html
<img width="952" height="1007" alt="image" src="https://github.com/user-attachments/assets/2439a16c-44ea-4324-9335-5009195b49cf" />
<img width="942" height="1001" alt="image" src="https://github.com/user-attachments/assets/029a0d75-3d9f-4cd0-b920-9b2f1e5d8d05" />

### Running Mobile index2.html
<img width="935" height="1010" alt="image" src="https://github.com/user-attachments/assets/9b4f7937-e50a-4981-afb5-f1b9c8c96798" />
<img width="947" height="1001" alt="image" src="https://github.com/user-attachments/assets/9fc0ab8b-1305-457a-8ff2-815d2617a67d" />



## 7. Masalah dan Solusi

**Masalah:**
Tampilan awal masih sederhana dan sebagian besar menggunakan warna serta pengaturan CSS yang sama.

**Solusi:**
Saya menambahkan beberapa CSS Inline untuk mengatur warna, ukuran teks, jarak, border, dan background agar tampilan lebih rapi tanpa membuat file CSS baru.

## 8. Kesimpulan
Pertemuan 3 membahas CSS inline dan CSS eksternal. Tugas pertama memodifikasi profil mahasiswa (index.html menjadi index2.html) dengan atribut style langsung pada tag, ibarat memberi stiker warna pada tiap barang satu per satu. Perubahannya meliputi font-family, background-color, margin, line-height, color, font-size, text-align, border, dan padding, dengan lebih dari 10 properti. Empat format warna dipakai: HEX (#ff69b4), RGB, RGBA (transparan), dan HSL. Foto diberi border dan padding, bagian "Tentang Saya" diberi latar transparan, dan garis hr diberi border pink. Tugas kedua, Prak2Tugas1.html, adalah profil Fakultas Teknik Universitas Pancasila yang memakai file css/style2.css lewat tag link, ibarat satu buku panduan gaya untuk seluruh halaman. Isinya gambar gedung, daftar program studi (ol), jalur pendaftaran (ul), dan tautan email, Instagram, serta YouTube. Kendalanya, warna h3 dan h4 tidak berubah karena CSS belum terhubung dan selector belum sesuai. Solusinya menambahkan link rel="stylesheet" di head dan aturan h3 serta h4. Seluruh proses didokumentasikan dengan Git dan README berisi screenshot.
