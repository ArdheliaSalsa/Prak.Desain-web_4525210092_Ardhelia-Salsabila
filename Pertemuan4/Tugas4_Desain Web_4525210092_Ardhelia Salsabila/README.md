# Arunika Studio

Landing page sederhana untuk Arunika Studio yang dibuat menggunakan HTML dan CSS.

## Struktur Folder

```text
arunika_studio/
├── index.html
├── style.css
└── README.md
```

## Fitur

- Header dengan navigasi Home, Layanan, dan Kontak.
- Hero section dengan judul, deskripsi, dan tombol.
- Tiga card layanan: Desain Kreatif, Fotografi, dan Solusi Digital.
- Bagian kontak dan footer.
- CSS dipisahkan dari HTML.
- Menggunakan box model melalui `box-sizing: border-box`.
- Menggunakan class reusable seperti `.container`, `.button`, dan `.section`.
- Responsive design dengan media query pada layar di bawah 768px.
- Tiga card layanan berubah menjadi satu kolom pada layar kecil.

## CODE HTML
<img width="1286" height="1047" alt="image" src="https://github.com/user-attachments/assets/ab57e791-2799-4a79-a54d-da2f1c90c1f2" />
<img width="1323" height="348" alt="image" src="https://github.com/user-attachments/assets/cd79aa27-56f8-466e-a886-cb0232bd27dd" />

## CODE CSS
<img width="1252" height="1052" alt="image" src="https://github.com/user-attachments/assets/1c967e21-96ba-4d71-8e7f-764ff4d982e7" />
<img width="1363" height="1068" alt="image" src="https://github.com/user-attachments/assets/6a100a10-a371-4a6d-8ea2-c4e9179297c7" />
<img width="1367" height="1037" alt="image" src="https://github.com/user-attachments/assets/c2fb9141-9045-4277-8d0b-63695cafb2b4" />
<img width="1880" height="1121" alt="image" src="https://github.com/user-attachments/assets/09a72d38-b712-43df-96c6-1a8d06712e74" />


## Output
### Before
<img width="1128" height="1038" alt="Screenshot 2026-10-12 132102" src="https://github.com/user-attachments/assets/b8156b0f-8a90-42cd-a059-00657c77d552" />

### After
<img width="1911" height="1021" alt="Screenshot 2026-10-12 132347" src="https://github.com/user-attachments/assets/e66358a7-dbe9-46fd-ae5e-da74acdfec68" />
<img width="1916" height="1023" alt="Screenshot 2026-10-12 132400" src="https://github.com/user-attachments/assets/e3e58bb6-da19-4d64-8ca5-3829714e8b7c" />


## Penjelasan Responsive Design

Pada layar desktop, `.service-grid` menggunakan tiga kolom dengan CSS Grid. Ketika lebar layar kurang dari 768px, media query mengubahnya menjadi `grid-template-columns: 1fr`, sehingga setiap card tampil dalam satu kolom.

## Catatan

Alamat email pada tombol kontak (`hello@arunikastudio.com`) merupakan contoh dan dapat diganti sesuai kebutuhan.
