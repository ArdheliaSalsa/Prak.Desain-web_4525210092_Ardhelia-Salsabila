# Form Pendaftaran Kursus Barista

Halaman pendaftaran kursus barista yang dibuat dengan HTML dan CSS. Form ini memakai validasi bawaan HTML5, beberapa jenis input, tiga jenis tombol, dan tampilan yang menyesuaikan layar kecil.

## Struktur Folder

```text
pendaftaran-kursus/
├── index.html
├── style.css
└── README.md
```

## Deskripsi

Pengguna mengisi data diri, memilih sesi dan level kelas, menuliskan alasan mengikuti kursus, lalu mengunggah bukti pembayaran. Pemeriksaan isian dilakukan langsung oleh browser sebelum form dikirim, ibarat satpam di pintu formulir kertas yang menolak data tidak sesuai sebelum sampai ke petugas.

## Perubahan yang Dilakukan

### 1. Validasi HTML5

| Kolom | Atribut | Fungsi |
|---|---|---|
| Nama Lengkap | `required`, `minlength="3"`, `maxlength="50"`, `pattern="[A-Za-z ]+"` | Wajib diisi, 3-50 karakter, hanya huruf dan spasi |
| Email | `type="email"`, `required` | Browser memeriksa format alamat email |
| Nomor HP | `pattern="08[0-9]{8,11}"`, `placeholder`, `title` | Diawali 08 dan total 10-13 digit angka |
| Jenis Kelamin | `type="radio"`, `required` | Wajib memilih satu, karena `name="gender"` sama |
| Sesi | `type="checkbox"`, `name="sesi[]"` | Boleh memilih lebih dari satu |
| Level Kelas | `select`, `required`, opsi pertama `value=""` | Opsi "-- Pilih Level --" ditolak karena bernilai kosong |
| Alasan | `textarea`, `minlength="10"`, `maxlength="200"` | Panjang teks dibatasi 10-200 karakter |
| Bukti Pembayaran | `type="file"`, `accept=".jpg,.jpeg,.png"`, `required` | Dialog file hanya menampilkan gambar JPG dan PNG |

Atribut `enctype="multipart/form-data"` pada tag `form` wajib ada agar file ikut terkirim.

### 2. Tiga Jenis Tombol

| Tombol | Tipe | Perilaku bawaan |
|---|---|---|
| Daftar | `submit` | Memvalidasi lalu mengirim form |
| Reset | `reset` | Mengosongkan seluruh isian |
| Batal | `button` | Tidak melakukan apa-apa sampai diberi aksi |

### 3. Tampilan dengan CSS

- `.box` memusatkan kartu form dengan `max-width: 500px` dan `margin: auto`.
- `box-sizing: border-box` bersama `width: 100%` menjaga kolom tidak melebar keluar kartu.
- `label` memakai `display: block` agar berada di atas kolomnya.
- Border merah lewat `:invalid` menandai isian yang belum benar.
- Warna tombol dibedakan dengan selector atribut `button[type="submit"]`, `button[type="reset"]`, dan `button[type="button"]`.
- `@media (max-width: 480px)` mengurangi padding kartu dan membuat tombol selebar layar.

## Masalah dan Solusi

### Masalah 1: Kolom langsung merah saat halaman dibuka

**Penyebab:** `:invalid` aktif pada setiap kolom `required` yang masih kosong. Aturan `:placeholder-shown:invalid` hanya menolong kolom yang punya `placeholder`, yaitu Nomor HP. `select` dan `textarea` tidak tercakup.

**Solusi:** Gunakan `:user-invalid`, yang baru aktif setelah pengguna berinteraksi dengan kolom.

```css
input:user-invalid,
select:user-invalid,
textarea:user-invalid {
  border-color: red;
}
```

### Masalah 2: Label tidak terhubung ke kolomnya

**Penyebab:** `label` tidak memakai `for` dan input tidak punya `id`, sehingga mengklik teks label tidak memfokuskan kolom dan pembaca layar sulit membacakan form.

**Solusi:** Hubungkan keduanya, dan kelompokkan radio serta checkbox dengan `fieldset` dan `legend`.

```html
<label for="nama">Nama Lengkap</label>
<input type="text" id="nama" name="nama" required>
```

### Masalah 3: Teks pilihan radio dan checkbox tidak bisa diklik

**Penyebab:** Teks "Laki-laki", "Perempuan", dan nama sesi hanya teks biasa di samping input.

**Solusi:** Bungkus input dan teksnya dengan `label`.

```html
<label><input type="radio" name="gender" value="Laki-laki" required> Laki-laki</label>
```

### Masalah 4: Checkbox sesi bisa dikosongkan

**Penyebab:** HTML tidak punya cara bawaan untuk mewajibkan minimal satu checkbox dalam satu grup.

**Solusi:** Periksa dengan JavaScript sebelum form dikirim, lalu tampilkan pesan dengan `setCustomValidity()`.

### Masalah 5: Tombol Batal tidak berfungsi

**Penyebab:** `type="button"` memang tidak punya aksi bawaan.

**Solusi:** Beri perilaku lewat JavaScript, misalnya kembali ke halaman lain atau memanggil `form.reset()` dengan konfirmasi.

```html
<button type="button" onclick="window.location.href='index.html'">Batal</button>
```

### Masalah 6: File unggahan tidak dibatasi dengan benar

**Penyebab:** `accept` hanya menyaring pada dialog pilih file dan mudah dilewati. Ukuran file juga tidak dibatasi.

**Solusi:** Periksa `file.type` dan `file.size` dengan JavaScript. Validasi ulang di server tetap wajib.

### Masalah 7: Pola nama terlalu ketat

**Penyebab:** `[A-Za-z ]+` menolak nama seperti "D'Angelo" atau "Siti Nur-Aini".

**Solusi:** Longgarkan polanya dan sesuaikan teks `title`.

```html
pattern="[A-Za-z' .\-]+"
```

### Masalah 8: Keyboard ponsel tidak berupa tombol angka

**Penyebab:** Nomor HP memakai `type="text"`.

**Solusi:** Gunakan `type="tel"` dengan `inputmode="numeric"`, lalu tambahkan `input[type="tel"]` ke selector CSS agar gayanya tetap berlaku.

### Masalah 9: Data belum dikirim ke mana pun

**Penyebab:** `action="#"` belum mengarah ke pemroses data. Nama `sesi[]` adalah konvensi PHP.

**Solusi:** Isi `action` dengan alamat pemroses, dan pastikan sisi server membaca nama `sesi[]` sesuai bahasa yang dipakai.

### Masalah 10: Tombol tidak memberi umpan balik

**Penyebab:** CSS belum mengatur `:hover` dan `:focus`.

**Solusi:**

```css
button:hover { opacity: 0.85; }
button:focus-visible { outline: 2px solid #4b2e1e; }
```

## Cara Menjalankan

1. Simpan `index.html` dan `style.css` dalam satu folder.
2. Buka `index.html` di browser.
3. Untuk menguji tampilan mobile, buka Developer Tools lalu aktifkan device toolbar.

## Catatan

Validasi HTML5 hanya perlindungan di sisi pengguna dan bisa dilewati lewat Developer Tools. Jika form dipakai sungguhan, data wajib diperiksa ulang di server.

## Kesimpulan

Dari praktikum ini saya memahami penggunaan atribut validasi HTML5, perbedaan tipe input, tiga jenis tombol, serta penataan form dengan CSS yang responsif. Saya juga memahami keterbatasan validasi sisi pengguna dan perlunya JavaScript serta validasi server untuk kasus yang tidak bisa ditangani HTML saja.

## 6. Bukti Screenshot

Bukti tampilan dan pengujian tersedia di folder `image/`:

- ![Hasil Desktop Kosong](image/dekstop-kosong.png) – Tampilan form kosong pada desktop.
- ![Hasil Desktop Salah](image/desktop-inputsalah.png) – Tampilan form dengan input salah pada desktop.
- ![Hasil Mobile Kosong](image/mobile-kosong.png) – Tampilan form kosong pada perangkat mobile.
- ![Hasil Mobile Salah](image/mobile-inputsalah.png) – Tampilan form dengan input salah pada perangkat mobile.

