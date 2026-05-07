# 🚀 CARA CEPAT SETUP (5 MENIT!)

## ✅ Yang Sudah Siap

Website Anda sudah 100% siap dengan:
- 🍜 24 menu makanan/minuman/cemilan
- 🛒 Shopping cart
- ❤️ Favorites
- 💬 WhatsApp order
- 📱 Mobile-friendly
- ✨ Keren banget!

## 📝 3 Langkah Setup GitHub

### Step 1: Buat Repository GitHub
```
1. Pergi ke: https://github.com/new
2. Nama: mason-padang
3. Pilih: Public
4. Klik: Create repository
```

### Step 2: Upload Project
Copy-paste di Terminal (ganti YOURNAME):
```bash
cd "Downloads/untitled folder 3"

git init
git add .
git commit -m "Mason Padang"
git branch -M main
git remote add origin https://github.com/YOURNAME/mason-padang.git
git push -u origin main
```

### Step 3: Update 4 Database URLs di `index.html`

File `index.html` sekarang menggunakan **4 database files terpisah**:
- `db_toko.json` - Info toko
- `db_makanan.json` - Menu makanan
- `db_minuman.json` - Menu minuman
- `db_cemilan.json` - Menu cemilan

**Untuk Lokal** (default):
```javascript
const DB_TOKO = './data/db_toko.json';
const DB_MAKANAN = './data/db_makanan.json';
const DB_MINUMAN = './data/db_minuman.json';
const DB_CEMILAN = './data/db_cemilan.json';
```

**Untuk GitHub** (ganti YOURNAME):
```javascript
const DB_TOKO = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_toko.json';
const DB_MAKANAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_makanan.json';
const DB_MINUMAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_minuman.json';
const DB_CEMILAN = 'https://raw.githubusercontent.com/YOURNAME/mason-padang/main/data/db_cemilan.json';
```

Push lagi:
```bash
git add index.html
git commit -m "Connect GitHub database URLs"
git push
```

**DONE! ✅**

---

## 🔧 Update Nomor WhatsApp (WAJIB!)

Cari nomor di 2 tempat dan ganti:

### Tempat 1: `data/database.json`
```json
"whatsapp": "6281234567890"
```

### Tempat 2: `index.html` (di script)
```javascript
const whatsappNumber = '6281234567890';
```

Format: `62` + nomor tanpa 0 di depan

Contoh:
- Asli: 0812-3456-7890
- Format: 6281234567890

---

## 📝 Cara Tambah Menu

Cukup edit `data/database.json`:

### Template Menu:
```json
{
  "id": 109,
  "nama": "Nama Menu",
  "harga": 15000,
  "deskripsi": "Deskripsi menu...",
  "icon": "🍕",
  "waktuMemasak": "10 menit",
  "levelPedas": "Sedang",
  "rating": "4.8/5",
  "porsi": "1-2 orang",
  "ingredient": "Bahan-bahan",
  "kalori": "300 kkal"
}
```

Contoh menambah menu minuman:
```json
"minuman": [
  { ...menu yang sudah ada... },
  {
    "id": 109,
    "nama": "Es Teh Manis",
    "harga": 6000,
    "deskripsi": "Es teh manis segar",
    "icon": "🧋",
    "waktuMemasak": "2 menit",
    "levelPedas": "Tidak",
    "rating": "4.5/5",
    "porsi": "1 orang",
    "ingredient": "Teh, gula, es",
    "kalori": "80 kkal"
  }
]
```

Setelah edit:
```bash
git add data/database.json
git commit -m "Add Es Teh"
git push
```

**Website auto-update dalam 10 detik! ⚡**

---

## 🎨 Ubah Warna

Edit `index.html` cari `:root` (baris ~20):

```css
--primary-color: #FF6B35;      /* Warna utama */
--secondary-color: #F7931E;    /* Warna sekunder */
```

Pilihan warna:
- Orange: `#FF6B35`
- Green: `#27AE60`
- Blue: `#3498DB`
- Purple: `#9B59B6`
- Red: `#E74C3C`
- Pink: `#E91E63`

---

## 🌐 Deploy Gratis (Optional)

### GitHub Pages:
1. Settings → Pages
2. Source: main branch
3. Live di: `https://YOURNAME.github.io/mason-padang`

### Atau Netlify/Vercel:
- Connect GitHub repo
- Auto-deploy otomatis

---

## 🐛 Jika Ada Error

| Error | Solusi |
|-------|--------|
| Menu tidak muncul | Cek Console (F12), pastikan URL database benar |
| JSON error | Validate di https://jsonlint.com |
| WhatsApp tidak buka | Ganti format nomor: 6281234567890 |
| Database tidak sync | Tunggu 10 detik, refresh (Ctrl+Shift+R) |

---

## 📊 Statistik

- **24 menu** (8 makanan + 8 minuman + 8 cemilan)
- **100% siap** untuk production
- **Responsive** di semua device
- **Database dari GitHub** (mudah diupdate)
- **No coding needed** untuk tambah menu

---

## 💡 File-File Penting

```
mason-padang/
├── index.html              ← Website utama
├── data/
│   └── database.json       ← Database menu (edit di sini!)
├── README.md               ← Dokumentasi lengkap
├── GITHUB_SETUP.md         ← Panduan GitHub
└── CHECKLIST.md            ← Checklist setup
```

---

## ✨ Features

✅ Database terkoneksi GitHub
✅ Shopping cart dengan local storage
✅ Favorites/wishlist
✅ WhatsApp integration
✅ Modal detail menu yang keren
✅ Responsive design (mobile-first)
✅ Animasi smooth
✅ 24 menu items siap
✅ Rating, kalori, ingredients, dll

---

## 🎯 Next Steps

1. [ ] Setup GitHub repository
2. [ ] Upload project
3. [ ] Update DATABASE_URL di index.html
4. [ ] Update nomor WhatsApp (2 tempat)
5. [ ] Test website
6. [ ] Selesai! 🎉

---

**Pertanyaan?** Lihat file `README.md` untuk dokumentasi lengkap.

**Good luck! Happy selling! 🍜✨**
