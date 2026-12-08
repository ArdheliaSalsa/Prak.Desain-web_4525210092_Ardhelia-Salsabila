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

### Output Mobile
<img width="952" height="1005" alt="image" src="https://github.com/user-attachments/assets/52eedd9f-2568-4df5-a55b-a19697376822" />
<img width="945" height="1011" alt="image" src="https://github.com/user-attachments/assets/4c78341f-6a6d-49d4-b023-dd13ff23de5e" />


## Ringkasan
Pertemuan 4 adalah landing page Arunika Studio, studio kreatif, yang terdiri dari index.html, style.css, dan README.md. Struktur halaman memakai elemen semantik: header berisi logo dan navigasi, main dengan section hero, layanan, dan kontak, lalu footer. Seperti denah rumah yang punya ruang tamu, dapur, dan kamar, tiap bagian punya tempat yang jelas. Bagian layanan menampilkan tiga kartu: Desain Kreatif, Fotografi, dan Solusi Digital. CSS terpisah dari HTML dan menerapkan box-sizing: border-box agar padding dan border tidak menambah lebar elemen. Class reusable seperti .container, .button, dan .section menghindari penulisan ulang. Tata letak memakai Flexbox untuk navigasi dan footer, serta CSS Grid tiga kolom untuk kartu. Lebar kontainer memakai min(1100px, 90%), sedangkan ukuran judul memakai clamp() agar menyesuaikan layar. Untuk responsive design, media query pada lebar di bawah 768px mengubah grid menjadi satu kolom, menumpuk navigasi, dan mengurangi padding. Warna bertema pink-ungu, dilengkapi efek hover pada tombol dan tautan serta scroll-behavior smooth untuk perpindahan antarbagian yang halus.
