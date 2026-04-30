# Product Brief: Aktiva V2 (Retail ERP SaaS)

## 1. Visi & Tujuan
Mentransformasi aplikasi ERP retail dan POS yang sudah ada menjadi platform **SaaS (Software as a Service)** komprehensif bernama **Aktiva V2**. Platform ini memungkinkan pengguna baru untuk daftar mandiri (*self-service*) dan dihubungkan dalam ekosistem cloud terkemuka, dengan tetap memperhatikan keandalan 100% pada operasional transaksi toko.

## 2. Strategi Arsitektur & Teknologi Induk
Sistem V2 ini didesain menggunakan kombinasi **Vue.js + .NET 10** dalam corak modular:

- **Frontend Web:** Vue.js (Single Page Application / PWA).
- **Backend Sistem:** .NET 10 dengan paradigma **Modular / Distributed Monolith**.
  - Aplikasi dipecah ke dalam proyek/API domain besar (*Sales, Purchase, Warehouse, Finance, Report*).
  - Tidak membebani secara infra seperti microservices sejati, sehingga sangat mudah untuk di-_deploy_, di-_scale_, dan di-_maintain_ sekaligus.
- **Database Cloud:** SQL Server.
- **Sistem Multi-tenancy (Isolasi Database):**
  - **Satu Klien = Satu Database Fisik**. Memberikan jaminan performa absolut dan keamanan.
  - **Resolusi Tenant berbasis Subdomain / Custom Domain**. Terdapat satu *Control Plane DB* yang membaca Domain permintaan (misal: `clientA.aktivas.id`) lalu mengarahkan semua *query* selanjutnya menuju *Connection String* Client A secara dinamis di level Middleware.

## 3. Cakupan Produk (4 Pilar Utama)

### A. Landing Page + Tenant Control Panel + Super Admin Control Plane
- Pilar SaaS Portal dibagi menjadi **dua aplikasi web terpisah** yang memakai infrastruktur **Control Plane DB** yang sama:
  1. **Tenant Control Panel:** Pintu gerbang mandiri untuk *tenant owner* melakukan registrasi, *free trial*, konfigurasi *billing*, penambahan cabang, aktivasi aplikasi, dan sinkronisasi sub-domain/custom domain klien.
  2. **Super Admin Control Plane:** Aplikasi internal Aktiva untuk mengelola tenant secara global, aplikasi yang tersedia di platform, aktivasi/deaktivasi tenant, pengaturan paket harga dan kuota, kontrol promo/free trial, pemantauan provisioning, validasi status pembayaran, penanganan tiket dukungan, serta kebijakan suspensi/grace period.
- Kedua aplikasi berbagi data Control Plane seperti tenant, subscription, invoice, pricing plan, entitlement, provisioning job, domain verification, dan support ticket, tetapi memiliki **deployment, domain, role, permission, layout, dan audit trail** yang terpisah.
- Super Admin tidak menjadi bagian dari database operasional tenant. Akses terhadap data tenant harus dibatasi, diaudit, dan hanya digunakan untuk kebutuhan support/operasional yang sah.

### B. Aplikasi Backoffice ERP (Web)
- Pusat operasi retail berkapasitas besar:
  - *Master Data Management*
  - *Inventory Management*
  - *Purchasing & Sales*
  - *Finance & Accounting*
  - Dashboard Pelaporan Bisnis (*Reporting*).

### C. Aplikasi Kasir Desktop (Cash On Carry POS)
- Frontline toko untuk kasir, arsitektur *Offline First*. Sinkronisasi master data (Tarik / *Pull*) dan transaksi (Kirim / *Push*) secara periodik.
- **Standar Skalabilitas Cabang (Dual Mode):**
  1.  **Mode Standalone (SQLite):** Untuk toko ringan dengan antrean tunggal / kasir mandiri. Ekstra ringan tanpa perlu setelan server lokal.
  2.  **Mode Client-Server Lokal:** Menempatkan satu server lokal *offline* di toko untuk melayani dan berbagi data sinkron antar banyak kasir yang terkoneksi pada jaringan lokal yang sama (*queue* antrean).

### D. Aplikasi Mobile untuk Warehouse
- Fokus pada mobilitas tinggi staf:
  - Eksekusi *Receiving* (Penerimaan PO / DO).
  - Eksekusi mobil *Stock Opname* (Scan Barcode/Kamera).
  - *Picking / Packing* opsional.
  - Dirancang non-sales, murni operasional stok.

---

## 4. Roadmap Pengembangan Masa Depan 🚀
Pengembangan jangka menengah/panjang (*Future Scope*) untuk memastikan **Aktiva V2** menjadi *ERP* revolusioner dan tetap relevan menghadapi ekosistem digital:

1. **Omnichannel E-Commerce Integration:**
   - Integrasi otomatis melalui *Rest API* dua arah dengan *Marketplace* raksasa (Tokopedia, Shopee, TikTok Shop, dll) untuk sinkronisasi pesanan dan stok inventaris secara *real-time*.
2. **Embedded AI Capabilities (Kecerdasan Buatan Terintegrasi):**
   - **Tanya & Analisa Data (*Data Chatter*):** Pengguna dapat me-kueri laporan operasional maupun analitik profit/tren dengan percakapan natural/prompt.
   - **Smart Selling (*Prompt to Sales*):** Membuat *Sales Order* atau *Quotation* hanya bermodalkan *prompting* natural (Misal: *"Tolong pesankan 50 unit barang X untuk Klien Y besok pagi"*).
   - **Computer Vision (AI OCR):** Verifikasi barang masuk (*receiving*) dan ekstraksi *Purchase Invoice* / Surat Jalan vendor secara instan hanya menggunakan *scan* pindaian (kamera/dokumen).
3. **Public Web API (*Developer Portal Ecosystem*):**
   - Menyediakan dokumentasi *Public API* (Misal pakai Swagger/OpenAPI) sehingga klien berskala enterprise bisa mengintegrasikan aplikasi internal buatan mereka sendiri, atau menggunakan *POS Hardware/Software Vendor Lain* agar data nyambung secara langsung ke ERP Aktiva..
