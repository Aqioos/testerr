# 🍜 Mason Padang - Toko Makanan Online

Website toko makanan online modern yang terintegrasi dengan database GitHub untuk kemudahan management menu.

## 🌟 Fitur Utama

✅ **Database Terkoneksi GitHub**
- Semua data menu tersimpan di `data/database.json`
- Mudah menambah/mengubah menu tanpa edit HTML
- Auto-update ketika database di-push ke GitHub

✅ **Fitur E-Commerce**
- 🛒 Shopping cart dengan local storage
- ❤️ Wishlist/Favorite items
- 🔍 Real-time data fetching dari database
- 📱 Responsive design (mobile-first)

✅ **Kategori Menu**
- 🍲 Makanan Utama (8 menu)
- 🥤 Minuman Segar (8 menu)
- 🍪 Cemilan & Dessert (8 menu)

✅ **Integrasi WhatsApp**
- Order langsung via WhatsApp
- Keranjang belanja bisa dikirim
- Format pesan otomatis dan profesional

✅ **Design Premium**
- Gradient colors yang menarik
- Animasi smooth
- Modern UI/UX
- Fully responsive

---

## 📁 Struktur Project

```
mason-padang/
├── index.html              # Main website
├── data/
│   └── database.json       # Database menu
└── README.md               # Dokumentasi
```

---

## 🚀 Cara Setup

### 1️⃣ Lokal (Development)

File website sudah siap digunakan. Cukup buka `index.html` di browser:
- Menu akan ter-load dari `data/database.json`
- Shopping cart tersimpan di localStorage browser
- Favorites juga tersimpan di localStorage

### 2️⃣ Upload ke GitHub & Connect

Ikuti langkah berikut untuk menggunakan GitHub sebagai database:

#### Step 1: Create GitHub Repository
```bash
# Di GitHub, buat repository baru:
# - Nama: mason-padang (atau nama lainnya)
# - Visibility: Public (agar bisa diakses tanpa token)
```

#### Step 2: Push Project ke GitHub
```bash
# Di folder project, jalankan:
git init
git add .
git commit -m "Initial commit - Mason Padang Website"
git branch -M main
git remote add origin https://github.com/USERNAME/mason-padang.git
git push -u origin main
```

#### Step 3: Update URL di index.html

Cari bagian ini di `index.html` (baris ±10 di dalam `<script>`):

```javascript
// SEBELUM (Lokal):
const DATABASE_URL = './data/database.json';

// SESUDAH (GitHub):
const DATABASE_URL = 'https://raw.githubusercontent.com/USERNAME/REPO_NAME/main/data/database.json';
```

**Ganti:**
- `USERNAME` dengan username GitHub Anda
- `REPO_NAME` dengan nama repository Anda

Contoh:
```javascript
const DATABASE_URL = 'https://raw.githubusercontent.com/rahmadkhairil2/mason-padang/main/data/database.json';
```

---

## 📝 Cara Menambah/Mengubah Menu

### Struktur Database

Database JSON memiliki struktur:

```json
{
  "toko": { ... },
  "statistik": { ... },
  "makanan": [ ... ],
  "minuman": [ ... ],
  "cemilan": [ ... ]
}
```

### Template Menu Item

```json
{
  "id": 1,
  "nama": "Rendang Daging",
  "harga": 35000,
  "deskripsi": "Daging sapi empuk dengan santan dan rempah...",
  "icon": "🍲",
  "waktuMemasak": "15-20 menit",
  "levelPedas": "Sedang",
  "rating": "4.8/5",
  "porsi": "1-2 orang",
  "ingredient": "Daging sapi, santan, cabai, bawang, jahe, kunyit",
  "kalori": "350 kkal"
}
```

### Cara Menambah Menu

1. Buka `data/database.json`
2. Cari array yang sesuai (`makanan`, `minuman`, atau `cemilan`)
3. Tambahkan item baru dengan format di atas
4. **PENTING**: ID harus unik untuk setiap kategori
5. Save dan push ke GitHub

Contoh menambah menu minuman:

```json
"minuman": [
  { ... existing items ... },
  {
    "id": 109,
    "nama": "Es Teh Manis",
    "harga": 6000,
    "deskripsi": "Es teh manis tradisional yang menyegarkan",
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

### Push ke GitHub

```bash
git add data/database.json
git commit -m "Add new menu items"
git push
```

Website akan otomatis update dalam beberapa detik!

---

## 🔧 Mengubah Informasi Toko

Edit bagian `"toko"` di `data/database.json`:

```json
"toko": {
  "nama": "Mason Padang",
  "tagline": "Cita Rasa Autentik Padang",
  "alamat": "Jl. Sudirman No. 123, Padang",
  "telepon": "+62 812-3456-7890",
  "whatsapp": "6281234567890",  // ⚠️ GANTI DENGAN NOMOR ADMIN
  "email": "info@masonpadang.com"
}
```

⚠️ **PENTING**: Update nomor WhatsApp di:
- `data/database.json` (field `whatsapp`)
- `index.html` di script (cari `const whatsappNumber`)

---

## 📊 Variabel yang Bisa Diubah

### Di `data/database.json`:

| Field | Keterangan |
|-------|-----------|
| `nama` | Nama toko |
| `tagline` | Tagline toko |
| `alamat` | Alamat fisik |
| `telepon` | Nomor telepon |
| `whatsapp` | Nomor WhatsApp admin (format: 62812xxxxxx) |
| `email` | Email toko |
| `rating` | Rating toko |
| `pelanggan` | Jumlah pelanggan |

---

## 🎨 Kustomisasi Color

Edit file `index.html` di bagian `:root`:

```css
:root {
    --primary-color: #FF6B35;      /* Warna utama (orange) */
    --secondary-color: #F7931E;    /* Warna sekunder (gold) */
    --dark-color: #1a1a1a;         /* Warna text gelap */
    --light-color: #f8f9fa;        /* Background terang */
    --success-color: #25D366;      /* Warna success (hijau WhatsApp) */
}
```

---

## 🌐 Deploy ke Production

### Option 1: GitHub Pages (Gratis)

```bash
# Settings → Pages → Source: main branch
# Website akan live di: https://username.github.io/mason-padang
```

### Option 2: Netlify (Gratis)

1. Push project ke GitHub
2. Sign up di [netlify.com](https://netlify.com)
3. Connect GitHub repository
4. Deploy!

### Option 3: Vercel (Gratis)

1. Sign up di [vercel.com](https://vercel.com)
2. Import GitHub repository
3. Deploy!

---

## 🐛 Troubleshooting

### Menu tidak muncul?
- ✓ Pastikan `data/database.json` ada di folder yang sama
- ✓ Check browser console (F12) untuk error messages
- ✓ Pastikan JSON format valid (gunakan [jsonlint.com](https://jsonlint.com))

### GitHub database tidak update?
- ✓ Tunggu 5-10 detik setelah push
- ✓ Cek hard refresh (Ctrl+Shift+R)
- ✓ Pastikan URL database benar

### WhatsApp tidak terbuka?
- ✓ Ganti nomor `whatsappNumber` dengan format: 62812xxxxxx
- ✓ Jangan pakai +62 atau 0, hanya 62
- ✓ Pastikan nomor 10 digit setelah kode negara

---

## 📱 API Endpoints

Ketika menggunakan GitHub:

```
https://raw.githubusercontent.com/USERNAME/REPO/main/data/database.json
```

Curl example:
```bash
curl https://raw.githubusercontent.com/USERNAME/REPO/main/data/database.json
```

---

## 🔐 Privacy & Security

- ✓ Data tersimpan di GitHub (publik)
- ✓ Tidak ada password atau sensitive data
- ✓ LocalStorage hanya untuk cart & favorites (di browser)
- ✓ WhatsApp integration aman (hanya redirect ke WhatsApp)

---

## 💡 Tips & Tricks

### 1. Batch Update Menu
Kalau perlu update banyak menu, gunakan text editor yang bisa find-replace:
- VSCode
- Sublime Text
- Atom

### 2. Backup Database
Selalu backup `data/database.json` sebelum edit besar-besaran

### 3. Version Control
Gunakan commit messages yang jelas:
```bash
git commit -m "Update: Add Rendang Daging menu"
git commit -m "Fix: Reduce Jus price to 10k"
git commit -m "Add: 3 new dessert items"
```

### 4. Testing Lokal
Sebelum push ke GitHub, test di lokal dulu:
1. Buka `index.html` di browser
2. Check console (F12) untuk errors
3. Test add to cart & WhatsApp order

---

## 📞 Support

Kalau ada error atau pertanyaan:

1. Check console (F12 → Console tab)
2. Lihat error message
3. Verify JSON format
4. Check database URL

---

## 📄 License

Website ini dibuat dengan ❤️ untuk Mason Padang.

---

## 🎯 Development Roadmap

- [ ] Admin dashboard untuk manage menu
- [ ] Payment gateway integration
- [ ] Rating & review sistem
- [ ] Real-time order tracking
- [ ] Multi-language support

---

**Version: 1.0 | Last Updated: May 2026**

Enjoy! 🍜✨
