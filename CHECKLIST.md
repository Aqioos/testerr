# 🎯 CHECKLIST SETUP GITHUB

## ✅ File yang Sudah Ada

- [x] `index.html` - Website utama (sudah siap)
- [x] `data/db_toko.json` - Info toko
- [x] `data/db_makanan.json` - Menu makanan (8 items)
- [x] `data/db_minuman.json` - Menu minuman (8 items)
- [x] `data/db_cemilan.json` - Menu cemilan (8 items)
- [x] `README.md` - Dokumentasi lengkap
- [x] `GITHUB_SETUP.md` - Panduan GitHub singkat
- [x] `DB_STRUCTURE.md` - Dokumentasi struktur database modular

## 📋 Langkah-Langkah Setup

### 1. Persiapan Lokal (Selesai ✅)
- [x] Website sudah siap dengan 24 menu items
- [x] Database JSON sudah berstruktur dengan baik
- [x] Shopping cart feature sudah ada
- [x] WhatsApp integration siap

### 2. Setup GitHub Repository

**Di halaman ini:**
1. [ ] Buka https://github.com/new
2. [ ] Repository name: `mason-padang`
3. [ ] Pilih **Public** (penting untuk GitHub Pages)
4. [ ] Click **Create repository**

**Output yang akan didapat:**
```
https://github.com/YOURNAME/mason-padang
```

### 3. Upload Project ke GitHub

Buka Terminal dan jalankan (ganti YOURNAME):

```bash
cd /path/ke/folder/project

git init
git add .
git commit -m "Initial commit - Mason Padang Website"
git branch -M main
git remote add origin https://github.com/YOURNAME/mason-padang.git
git push -u origin main
```

### 4. Update Database URLs di index.html

Website sekarang menggunakan **4 database files terpisah** per kategori:
- `db_toko.json` - Info toko
- `db_makanan.json` - Menu makanan
- `db_minuman.json` - Menu minuman
- `db_cemilan.json` - Menu cemilan

File: `index.html` (cari baris ~10-13 di dalam `<script>`)

**Ubah dari:**
```javascript
const DB_TOKO = './data/db_toko.json';
const DB_MAKANAN = './data/db_makanan.json';
const DB_MINUMAN = './data/db_minuman.json';
const DB_CEMILAN = './data/db_cemilan.json';
```

**Ke (ganti YOURNAME):**
```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_cemilan.json';
```

**Contoh (ganti YOURNAME):**
```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_cemilan.json';
```

Setelah update:
```bash
git add index.html
git commit -m "Connect to GitHub database"
git push
```

### 5. Update Nomor WhatsApp (PENTING!)

**Di 2 tempat:**

**1. File: `data/db_toko.json`**
```json
"whatsapp": "6281234567890"  // ← GANTI NOMOR INI
```

**2. File: `index.html` (di dalam `<script>`, cari baris ~120)**
```javascript
const whatsappNumber = '6281234567890';  // ← DAN INI
```

**Format nomor: 62 + nomor tanpa 0 di depan**
- Nomor asli: 0812-3456-7890
- Format WhatsApp: 6281234567890

### 6. Enable GitHub Pages (Opsional - untuk hosting gratis)

1. [ ] Pergi ke Settings repository
2. [ ] Scroll ke **Pages**
3. [ ] Source: **main** branch
4. [ ] Save
5. [ ] Website akan live di: `https://YOURNAME.github.io/mason-padang`

## 🧪 Testing

Setelah upload, test website:

1. [ ] Buka website (lokal atau GitHub Pages)
2. [ ] Buka DevTools (F12)
3. [ ] Cek Console tab
4. [ ] Harus ada: `✅ Database loaded successfully!`
5. [ ] Menu cards harus ter-load (8 makanan, 8 minuman, 8 cemilan)
6. [ ] Click menu untuk buka detail modal
7. [ ] Test add to cart button
8. [ ] Test WhatsApp button

## 📝 Cara Menambah Menu

1. Edit `data/database.json`
2. Cari kategori yang ingin ditambah (makanan/minuman/cemilan)
3. Copy format dari item yang sudah ada
4. Ubah data sesuai kebutuhan
5. Save dan push:

```bash
git add data/database.json
git commit -m "Add: New menu item"
git push
```

Website akan auto-update!

## 🎨 Kustomisasi

### Ubah Warna
File: `index.html` (baris ~20-25, di `:root`)
```css
--primary-color: #FF6B35;      /* Ubah warna utama */
--secondary-color: #F7931E;    /* Ubah warna sekunder */
```

### Ubah Info Toko
File: `data/database.json` (bagian `"toko"`)
```json
"nama": "Mason Padang",
"tagline": "Cita Rasa Autentik Padang",
"alamat": "Jl. Sudirman No. 123, Padang",
"telepon": "+62 812-3456-7890"
```

## 🚨 Troubleshooting

| Problem | Solution |
|---------|----------|
| Menu tidak muncul | Check Console (F12), pastikan URL database benar |
| GitHub database tidak sync | Tunggu 10 detik, cek hard refresh (Ctrl+Shift+R) |
| Error JSON format | Validate di https://jsonlint.com |
| WhatsApp tidak buka | Ganti nomor ke format: 62812xxxxxx (tanpa +62 atau 0) |

## 📊 Menu Count

- Makanan: 8 items (Rendang, Gulai, Soto, Nasi Kuning, Tahu, Ikan, Panggang, Empal)
- Minuman: 8 items (Es Cendol, Jus, Kopi, Teh Tarik, Sotong, Es Coklat, Es Jeruk, Wedang Ronde)
- Cemilan: 8 items (Goreng-Gorengan, Martabak, Krupuk, Lumpia, Perkedel, Pastel, Donat, Tahu Isi)

**Total: 24 menu items**

## ✨ Features

- ✅ Database dari GitHub
- ✅ Shopping cart (local storage)
- ✅ Favorites/Wishlist
- ✅ WhatsApp integration
- ✅ Responsive design
- ✅ Modern UI
- ✅ 24 menu items
- ✅ Detailed menu info (harga, kalori, ingredients, rating, dll)

## 📱 Deployment Options

1. **GitHub Pages** (Gratis) - Langkah 6 di atas
2. **Netlify** (Gratis) - Connect GitHub repo
3. **Vercel** (Gratis) - Connect GitHub repo
4. **Shared hosting** (Berbayar) - Upload via FTP

## 🎓 Learn More

- GitHub: https://github.com/new
- JSON format: https://www.json.org
- GitHub Pages: https://pages.github.com
- Netlify: https://netlify.com
- Vercel: https://vercel.com

---

**Status: Siap untuk Production ✅**

Setelah selesai setup, Anda bisa menambah/mengubah menu cukup dengan edit `data/database.json` dan push ke GitHub!

Website akan auto-update dalam hitungan detik. 🚀

---

**Version: 1.0**
**Last Updated: May 2026**
