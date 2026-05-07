# 🚀 Setup GitHub Database - Panduan Singkat

## Langkah 1: Buat Repository di GitHub

1. Pergi ke [github.com/new](https://github.com/new)
2. **Repository name**: `mason-padang` (atau nama lainnya)
3. **Visibility**: Public ✓
4. Click **Create repository**

## Langkah 2: Upload Project ke GitHub

Buka Terminal/Command Prompt di folder project dan jalankan:

```bash
git init
git add .
git commit -m "Initial commit - Mason Padang Website"
git branch -M main
git remote add origin https://github.com/USERNAME/mason-padang.git
git push -u origin main
```

**GANTI `USERNAME` dengan username GitHub Anda!**

## Langkah 3: Update URLs Database di index.html

Website sekarang menggunakan **4 file database terpisah** per kategori:
- `db_toko.json` - Info toko
- `db_makanan.json` - Menu makanan
- `db_minuman.json` - Menu minuman  
- `db_cemilan.json` - Menu cemilan

1. Buka `index.html` di text editor
2. Cari baris ini (kurang lebih baris 10-13 di bagian `<script>`):

```javascript
const DB_TOKO = './data/db_toko.json';
const DB_MAKANAN = './data/db_makanan.json';
const DB_MINUMAN = './data/db_minuman.json';
const DB_CEMILAN = './data/db_cemilan.json';
```

3. Ubah semua 4 URLs ke GitHub (ganti USERNAME):

```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/USERNAME/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/USERNAME/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/USERNAME/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/USERNAME/mason-padang/main/data/db_cemilan.json';
```

**Contoh dengan username rahmadkhairil2:**
```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_cemilan.json';
```

4. Save file dan push ke GitHub:

```bash
git add index.html
git commit -m "Update: Database URLs to GitHub"
git push
```

## ✅ Selesai!

Website Anda sekarang terkoneksi dengan GitHub database!

### Cek Apakah Berhasil:
1. Buka website di browser
2. Buka DevTools (F12)
3. Lihat Console tab
4. Harus ada message: ✅ Database loaded successfully!

---

## 📝 Cara Tambah Menu

Database sekarang **terpisah per kategori**, sehingga lebih mudah di-update!

### Tambah Menu Makanan
1. Edit `data/db_makanan.json`
2. Copy format item yang sudah ada
3. Ubah data sesuai kebutuhan
4. Save dan push:

```bash
git add data/db_makanan.json
git commit -m "Add: Menu makanan baru"
git push
```

### Tambah Menu Minuman
1. Edit `data/db_minuman.json`
2. Copy dan ubah data
3. Push ke GitHub

### Tambah Menu Cemilan
1. Edit `data/db_cemilan.json`
2. Copy dan ubah data
3. Push ke GitHub

### Update Info Toko
1. Edit `data/db_toko.json`
2. Ubah nama, alamat, WhatsApp, dll
3. Push ke GitHub

Website akan auto-update dalam 10 detik! ⚡

---

## ⚠️ PENTING: Update Nomor WhatsApp

Ganti nomor admin WhatsApp di 2 tempat:

### 1. Di `data/database.json`:
Cari field `"whatsapp"` dan ubah:
```json
"whatsapp": "6281234567890"  // ← GANTI INI
```

### 2. Di `index.html`:
Cari di bagian script (kurang lebih baris 150):
```javascript
const whatsappNumber = '6281234567890';  // ← GANTI INI JUGA
```

**Format: 62 + nomor tanpa 0 di depan**

Contoh:
- Nomor asli: 0812-3456-7890
- Format WhatsApp: 6281234567890

---

## 🎨 Custom Warna

Edit di `index.html` bagian `:root` (baris ±20):

```css
:root {
    --primary-color: #FF6B35;      /* Ubah warna utama */
    --secondary-color: #F7931E;    /* Ubah warna sekunder */
    /* ... */
}
```

Contoh warna:
- Orange: `#FF6B35`
- Green: `#27AE60`
- Blue: `#3498DB`
- Purple: `#9B59B6`

---

## 📱 Deploy ke GitHub Pages (Gratis)

1. Pergi ke Settings repository
2. Scroll ke **Pages** section
3. Source: Main branch
4. Save
5. Website live di: `https://USERNAME.github.io/mason-padang`

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Menu tidak muncul | Cek Console (F12), pastikan URL database benar |
| Error JSON | Validasi di [jsonlint.com](https://jsonlint.com) |
| WhatsApp tidak buka | Ganti nomor ke format: 62812xxxxxx |
| GitHub tidak sync | Tunggu 10 detik, cek hard refresh (Ctrl+Shift+R) |

---

## 📞 Quick Links

- GitHub: https://github.com/new
- JSON Validator: https://jsonlint.com
- GitHub Pages Docs: https://pages.github.com

---

**Enjoy! Happy coding! 🍜✨**
