# 🏥 Medchain Frontend - Medical Supply Chain Dashboard

Aplikasi frontend modern untuk Medical Supply Chain Management yang terintegrasi dengan **Hyperledger Fabric Blockchain**. Dibangun dengan **Bootstrap 5** dan **Font Awesome 6** untuk UI yang responsif dan modern.

## 📋 Fitur Utama

- ✅ **Dashboard Real-time** - Monitoring status jaringan, produk, dan transaksi
- ✅ **Product Management** - Create, Read, Query, dan Transfer produk
- ✅ **Transaction History** - Lihat riwayat semua transaksi blockchain
- ✅ **Responsive Design** - Kompatibel dengan desktop, tablet, dan mobile
- ✅ **Modern UI** - Bootstrap 5 + Font Awesome 6 icons
- ✅ **API Integration** - Koneksi ke REST API (Langkah 3)
- ✅ **Settings Panel** - Konfigurasi API connection
- ✅ **Export Data** - Export dashboard data sebagai JSON

## 🚀 Quick Start

### 1. Struktur Folder

```
medchain-frontend/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Custom Bootstrap + Font Awesome styles
├── js/
│   ├── api.js          # API helper functions
│   └── app.js          # Main application logic
├── assets/             # Images, icons, etc (jika diperlukan)
└── README.md           # Dokumentasi ini
```

### 2. Buka di Browser

Buka file `index.html` di browser favorit Anda:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Atau gunakan Live Server (jika menggunakan VS Code):
1. Install extension "Live Server"
2. Klik kanan di `index.html` → "Open with Live Server"

### 3. Konfigurasi API Connection

1. Buka aplikasi di browser
2. Scroll ke bagian **Settings**
3. Masukkan API Host dan Port (default: `http://localhost:3000`)
4. Klik **Test Connection** untuk verifikasi

Konfigurasi akan disimpan di **LocalStorage** untuk session berikutnya.

## 📊 Dashboard Components

### Statistics Cards
- **Total Products** - Jumlah total produk di sistem
- **Active Transactions** - Transaksi yang sedang berlangsung
- **Network Participants** - Jumlah peserta jaringan (4: 2 Pharma + 2 Hospital)
- **System Status** - Status kesehatan sistem Fabric

### Quick Actions
- **Add New Product** - Tambah produk ke blockchain
- **Transfer Product** - Transfer produk antar organisasi
- **Query Product** - Cari informasi produk
- **Refresh Status** - Muat ulang data dashboard

### Tables
- **Products Inventory** - Daftar semua produk dengan detail
- **Transaction History** - Riwayat transaksi blockchain

## 🔧 API Integration

Frontend berkomunikasi dengan REST API (Langkah 3) melalui endpoint berikut:

### Health Check
```
GET /api/health
```

### Create Product
```
POST /api/invoke
{
  "functionName": "CreateAsset",
  "args": ["productId", "name", "quantity", "location"]
}
```

### Query Product
```
POST /api/query
{
  "functionName": "ReadAsset",
  "args": ["productId"]
}
```

### Transfer Product
```
POST /api/invoke
{
  "functionName": "TransferAsset",
  "args": ["productId", "quantity", "transferTo"]
}
```

### Get All Products
```
POST /api/query
{
  "functionName": "GetAllAssets",
  "args": []
}
```

## 🎨 Design Features

### Modern Bootstrap 5
- Pre-built components: Cards, Buttons, Tables, Modals, Forms
- Responsive grid system
- Accessibility features built-in

### Font Awesome 6
Icon library lengkap dengan ribuan icon modern:
- Medical icons: `fa-hospital`, `fa-heartbeat`, `fa-pills`
- Navigation icons: `fa-chart-line`, `fa-box`, `fa-exchange-alt`
- Status icons: `fa-check-circle`, `fa-times-circle`
- Business icons: `fa-users`, `fa-truck`, `fa-barcode`

### Custom Styling (css/style.css)
- **Color Scheme** - Professional blue/green/danger palette
- **Animations** - Smooth transitions dan fade-ins
- **Dark Mode** - Automatic dark mode support
- **Responsive** - Mobile-first design
- **Accessibility** - WCAG compliant

## 📱 Responsive Breakpoints

```
- Desktop: >= 1200px
- Tablet: 768px - 1199px
- Mobile: < 768px
```

## 🔐 Security Notes

⚠️ **Production Security Considerations:**

1. **API Authentication** - Tambahkan JWT/OAuth2 authentication
2. **HTTPS Only** - Gunakan HTTPS di production
3. **CORS Configuration** - Setup CORS header di API server
4. **Input Validation** - Validate semua user input
5. **Error Handling** - Jangan expose internal server errors
6. **Rate Limiting** - Implementasi rate limiting di API

## 🔌 Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Latest |
| Firefox | ✅ Latest |
| Safari  | ✅ Latest |
| Edge    | ✅ Latest |
| IE 11   | ❌ Not Supported |

## 📦 Dependencies

Frontend hanya memerlukan CDN links, tidak perlu npm install:

1. **Bootstrap 5.3.3** - UI Framework
   ```html
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
   <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
   ```

2. **Font Awesome 6.4.0** - Icons Library
   ```html
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
   ```

3. **Custom CSS & JavaScript** - Local files

## 🛠️ Development Tips

### Adding New Features

1. **Add HTML markup** di `index.html`
2. **Add CSS styling** di `css/style.css`
3. **Add JavaScript logic** di `js/app.js`
4. **Test di multiple browsers**

### Debugging

1. Open **Browser Console** (F12 → Console)
2. Check logs untuk debugging messages
3. Network tab untuk monitoring API calls
4. Use `console.log()` untuk debug

### LocalStorage Usage

```javascript
// Save configuration
localStorage.setItem('apiHost', 'http://localhost');
localStorage.setItem('apiPort', '3000');

// Load configuration
const host = localStorage.getItem('apiHost');
const port = localStorage.getItem('apiPort');
```

## 🔄 Workflow Integration

### Langkah 1-2: Network Setup ✅
- Fabric network sudah berjalan di Docker
- Channel `medchannel` sudah dibuat
- Semua peer sudah join channel

### Langkah 3: REST API ✅
- Express API server berjalan
- Connected ke Fabric network
- Ready untuk frontend calls

### Langkah 4: Frontend (Current) 🚀
- Dashboard untuk monitoring
- CRUD operations untuk products
- Real-time transaction tracking

## 📞 Integration Checklist

- [ ] REST API server running di `http://localhost:3000`
- [ ] Fabric network running di `fabric-samples/test-network/bft-config`
- [ ] Frontend dapat diakses di browser
- [ ] API test connection successful
- [ ] Dashboard menampilkan data dari blockchain
- [ ] Add/Query/Transfer operations berfungsi

## 🎯 Next Steps

1. **Customize UI** - Sesuaikan warna, logo, dan branding
2. **Add More Features** - Laporan, analytics, user management
3. **Deploy** - Deploy ke web server (nginx, Apache, Node.js)
4. **Monitoring** - Setup logging dan monitoring dashboard
5. **Mobile App** - Develop mobile version (React Native/Flutter)

## 📚 Resources

- [Bootstrap Documentation](https://getbootstrap.com/docs/)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [Hyperledger Fabric Docs](https://hyperledger-fabric.readthedocs.io/)
- [JavaScript Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [LocalStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

## 📝 License

MIT License - Medical Supply Chain Blockchain Project

---

**Built with ❤️ for Medical Supply Chain Transparency**

Medchain Frontend | Hyperledger Fabric | Bootstrap 5 | Font Awesome 6
