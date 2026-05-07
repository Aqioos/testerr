# 📦 Database Modular Structure - Panduan Lengkap

Website sekarang menggunakan **multiple database files** yang terpisah per kategori. Ini lebih terorganisir dan mudah di-manage!

---

## 📁 Struktur Database

```
data/
├── db_toko.json           ← Info toko (nama, alamat, WhatsApp, dll)
├── db_makanan.json        ← Menu makanan (8 items)
├── db_minuman.json        ← Menu minuman (8 items)
└── db_cemilan.json        ← Menu cemilan/dessert (8 items)
```

---

## 📝 Format Setiap File

### 1. `db_toko.json` - Info Toko

```json
{
  "nama": "Mason Padang",
  "tagline": "Cita Rasa Autentik Padang",
  "deskripsi": "...",
  "alamat": "Jl. Sudirman No. 123, Padang",
  "telepon": "+62 812-3456-7890",
  "whatsapp": "6281234567890",
  "email": "info@masonpadang.com",
  "rating": "4.9",
  "pelanggan": "2000+",
  "sejak": "2015"
}
```

### 2. `db_makanan.json`, `db_minuman.json`, `db_cemilan.json` - Menu Items

Array of objects:
```json
[
  {
    "id": 1,
    "nama": "Rendang Daging",
    "harga": 35000,
    "deskripsi": "Daging sapi empuk...",
    "icon": "🍲",
    "waktuMemasak": "15-20 menit",
    "levelPedas": "Sedang",
    "rating": "4.8/5",
    "porsi": "1-2 orang",
    "ingredient": "Daging sapi, santan, cabai, ...",
    "kalori": "350 kkal"
  },
  { ...lebih banyak items... }
]
```

---

## 🔄 Format GitHub URLs

Ketika sudah upload ke GitHub, ganti di `index.html` dengan:

```javascript
// Format untuk file terpisah:
const DB_TOKO = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_cemilan.json';
```

**Contoh:**
```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/db_cemilan.json';
```

---

## ✨ Keuntungan Struktur Ini

✅ **Modular** - File terpisah per kategori
✅ **Mudah di-manage** - Edit category tertentu tanpa buka file besar
✅ **Scalable** - Gampang tambah kategori baru
✅ **Better organization** - Struktur yang jelas
✅ **Faster updates** - Cukup update file yang relevan
✅ **Version control** - Mudah track perubahan per file

---

## 📝 Cara Tambah Menu

### Contoh: Tambah menu makanan

Edit `data/db_makanan.json`:

```json
[
  { ...menu yang sudah ada... },
  {
    "id": 9,
    "nama": "Menu Baru",
    "harga": 25000,
    "deskripsi": "Deskripsi menu baru...",
    "icon": "🍕",
    "waktuMemasak": "15 menit",
    "levelPedas": "Sedang",
    "rating": "4.7/5",
    "porsi": "1-2 orang",
    "ingredient": "Bahan 1, bahan 2, bahan 3",
    "kalori": "300 kkal"
  }
]
```

Push ke GitHub:
```bash
git add data/db_makanan.json
git commit -m "Add: Menu makanan baru"
git push
```

Website auto-update dalam 10 detik! ⚡

---

## 📝 Cara Update Info Toko

Edit `data/db_toko.json`:

```json
{
  "nama": "Mason Padang",
  "tagline": "Cita Rasa Autentik Padang",
  "whatsapp": "6281234567890",  // ← Update nomor di sini
  ...
}
```

Push:
```bash
git add data/db_toko.json
git commit -m "Update: Toko info"
git push
```

---

## 📊 Menu Count per File

- **db_makanan.json**: 8 items (IDs: 1-8)
- **db_minuman.json**: 8 items (IDs: 101-108)
- **db_cemilan.json**: 8 items (IDs: 201-208)

**Total: 24 items**

---

## 🎯 Workflow Update Menu

### Skenario 1: Tambah menu makanan
```bash
# Edit file
nano data/db_makanan.json

# Add menu baru di array
# Commit & push
git add data/db_makanan.json
git commit -m "Add: Rendang baru"
git push
```

### Skenario 2: Ubah harga minuman
```bash
# Edit file
nano data/db_minuman.json

# Ubah harga item
# Commit & push
git add data/db_minuman.json
git commit -m "Update: Harga es cendol"
git push
```

### Skenario 3: Update info toko
```bash
# Edit file
nano data/db_toko.json

# Update nomor WhatsApp, alamat, dll
# Commit & push
git add data/db_toko.json
git commit -m "Update: Nomor WhatsApp baru"
git push
```

---

## ⚠️ PENTING: Update 4 URLs di index.html

Di file `index.html`, cari bagian ini (baris ~10):

```javascript
const DB_TOKO = './data/db_toko.json';
const DB_MAKANAN = './data/db_makanan.json';
const DB_MINUMAN = './data/db_minuman.json';
const DB_CEMILAN = './data/db_cemilan.json';
```

Untuk GitHub, ubah ke:

```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/USERNAME/REPO/main/data/db_cemilan.json';
```

---

## 🧪 Testing Lokal

Struktur database baru sudah tested:
- ✅ All 4 files load correctly
- ✅ Data dari semua kategori render
- ✅ No conflicts dengan IDs
- ✅ Parallel loading (faster!)

---

## 🚀 Keuntungan vs File Tunggal

| Aspek | File Tunggal | File Terpisah |
|-------|-------------|---------------|
| Size | Satu file besar | 4 file kecil |
| Update | Edit satu besar file | Edit file yang relevan |
| Version control | Sulit track | Mudah track |
| Maintenance | Ribet | Mudah |
| Scalability | Terbatas | Unlimited |
| Loading | Sequential | Parallel (lebih cepat!) |

---

## 💡 Future: Tambah Kategori

Kalau mau tambah kategori (misal "promo"), cukup:

1. Buat file `db_promo.json`
2. Add di `index.html`:
   ```javascript
   const DB_PROMO = './data/db_promo.json';
   ```
3. Load di function `loadDatabase()`
4. Add ke `menuData`
5. Render di HTML

Easy! 🎉

---

## 📞 File Locations

```
/Users/Rahmadkhairil2/Downloads/untitled folder 3/data/
├── db_toko.json
├── db_makanan.json
├── db_minuman.json
└── db_cemilan.json
```

---

## ✅ Checklist Setup

- [ ] File 4 database sudah ada di folder `data/`
- [ ] `index.html` sudah update dengan 4 URLs
- [ ] Website buka lokal & muncul semua menu
- [ ] Siap untuk setup GitHub
- [ ] Update 4 URLs dengan GitHub links
- [ ] Test dengan GitHub URLs

---

## 🎯 Recommended Workflow

```
1. Test lokal dengan file terpisah ✓
2. Setup GitHub repository
3. Upload semua files
4. Update 4 URLs di index.html → GitHub URLs
5. Push index.html
6. Test dengan GitHub URLs
7. Done! Sekarang lebih mudah manage menu
```

---

**Version:** 1.0
**Status:** Ready to use! ✅
**Last Updated:** May 2026

Sekarang lebih mudah manage menu dengan database terpisah per kategori! 🍜✨
