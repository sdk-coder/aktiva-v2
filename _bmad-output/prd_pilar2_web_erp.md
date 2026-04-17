# PRD - Pilar 2: Backoffice Web ERP

## 1. Ringkasan Eksekutif
**Pilar 2** adalah "Otak Operasional" dari bisnis retail. Ini adalah aplikasi *Web/Dashboard* utama (dibangun dengan *Vue.js* dan *Backend .NET 10*) yang digunakan oleh *staff admin*, *manager*, dan direksi untuk mengelola data master, arus barang (inventaris), arus kas (keuangan), serta transaksi B2B dan rekapitulasi data dari Kasir POS.

## 2. Target Pengguna (Personas) & Manajemen Otorisasi Akses
1.  **SysAdmin / Owner Toko:** Kontrol absolut lintas kesatuan. Pengatur *Pricelist Global* dan penghapusan data krusial.
2.  **Manajer Area / Regional (Multi-Branch Access):** Karyawan dengan wewenang lintas cabang secara paralel (Misal: Cabang A, B, dan C), namun buta terhadap wilayah Cabang D.
3.  **Manager / Supervisor Cabang (Single-Branch, All-Warehouses):** Menguasai mutlak 1 Cabang dan bertanggung jawab *approval* logistik untuk seluruh pecahan gudang di dalam cabangnya (Toko Utama, Gudang atas, Gudang Retur).
4.  **Staf Spesifik (Single-Branch, Single-Warehouse):** Dikunci hanya beroperasi sebatas wilayah 1 Gudang Spesifik.

## 3. Fitur Utama & Modul (Business Requirements)

### A. Hierarki Institusi & Master Data Esensial
- **Struktur Institusi:** 1 Entitas Bisnis ➔ Multi-Cabang ➔ Multi-Gudang. Termasuk *Master Terminal POS* untuk pendaftaran mesin otorisasi kasir offline.
- **Master Barang & Jasa:** Struktur hirarki *Kategori & Brand*. Men-support *Barang Fisik (Inventory)*, *Jasa (Non-Inventory)*, dan *Digital*.
  - **Auto-Embalage (BOM Ringan Kemasan):** Memotong/Beban material pendukung jualan (kardus/plastik). Opsi penagihan ganda: Bisa membebankan biaya kemasan ke Struk Pelanggan, atau ditelan sebagai tanggungan subsidi *Cost of Goods Sold (COGS)* internal perusahaan.
- **Master Mitra Bisnis & Pricing:** Penggabungan Klien/Vendor. Tersedia *Membership & Loyalty Points*, serta Mesin Otomasi Harga/Promo (Beli 1 gratis 1 / Member diskon) yang di-*broadcast* ke semua POS.

### B. Modul Pembelian Berantai (Purchasing Chain)
- **Rantai B2B Mutlak:** `Purchase Order` ➔ `Goods Receipt` ➔ `Purchase Invoice` (Diterapkan sistem *Approval Manager*).
- **Pembayaran Majemuk (Split-Tender):** Kemampuan 1 faktur dibayar pecah lintas metode.

### C. Modul Gudang / Inventaris (Komprehensif)
- **Inventory Monitoring (FIFO) & Sistem "Daily Snapshot" Stok Mundur:** 
  - Melacak pergerakan aset tanpa celah (Stok minus tidak diizinkan).
  - **Daily Snapshot Engine:** Guna memenuhi kebutuhan pelaporan stok mundur di masa silam *(As-Of Date Retroactive Report)* tanpa meledakkan database 1.000.000 baris, ERP dituntut menjepret memori otomatis tiap akhir hari kerja *(Daily Snapshot)*. Rekaman jepretan ini dipertahankan saldonya dalam usia wajar (misal: 2-3 bulan) agar Manajer bisa memutar waktu langsung, misal melihat *"Kondisi Gudang A per 11 September sore"*.
- **Goods Transfer & Job Costing:** Fasilitas distribusi fisik antar-jemput barang antar cabang, digabung fitur perakitan (BOM Conversion) bahan baku menjadi barang jadi jual dengan menyerap *cost labor*.

### D. Modul Penjualan Web (Sales)
- **Rantai B2B Mutlak:** `Quotation` ➔ `Sales Order` ➔ `Pro Forma Invoice (Surat DP)` ➔ `Delivery Order (Pengiriman)` ➔ `Sales Invoice`. Kehadiran proteksi tameng plafon nilai *Credit Limit Blocker*.
- **Penerimaan B2B *(Split-Payment Ready)*:** Dukungan pelunasan pecah langsung dari Layar ERP Pusat.

### E. Modul Keuangan Dasar (Finance & Treasury)
- **Treasury & Bank Reconciliation Engine:** Modul pengurungan sementara metode pembayaran e-Wallet/EDC/QRIS ke ranah *Clearing Undeposited*, untuk kelak "dijodohkan" dengan uang asli di mutasi BCA. Dilengkapi formulir peredaman *Admin Cost / MDR Fee*.
- **Penanganan Cek/Giro Silam:** Opsi mendata giro mundur. Mampu menghidupkan kembali utang yang terlanjur terpotong dengan tombol darurat **"Giro Bounced/Kosong/Seri Tolakan"**.
- **Dynamic & Timeline-Based Tax Engine:**
  - Kapabilitas menghitung 2 pajak rumit sekaligus *(Dual-Taxation: Misal kena PPN 11% berbarengan dipotong PPh -2%)* secara mutlak (*Inclusive/Exclusive*). Fitur ini bukan opsional, ia wujud krusial kewajiban negara.
  - **Date-Effective Tax Timeline:** Penentuan persentase besaran nilai Pajak dilarang statis. Master Pajak wajib berupa skema Jejak Masa (*Timeline History*). *(Misal: Tabel PPN punya baris [Berlaku > 2024-01-01 : 11% coef 1.0], lalu ada baris [Berlaku > 2025-01-01 : 12% coef 0.9])*.
  - **Inheritance Retur (RMA Tax Legacy):** Modul retur wajib diikat pada relasi Faktur murninya. Jika barang dibeli tahun lalu semasa pajak 11% diretur hari ini, nilai *Refund*-nya wajib mengikuti akuntansi lawas 11%, bukan 12% masa kini.

### F. Multi-Department Analytics & Role-Based Dashboard
- UI berkonsep pendaratan aman dan disekat per bagian divisi (*Sales* tdk melihat neraca laba).
- Menggunakan arsitektur _Widget Drag-And-Drop Flexible_ untuk memberikan kemerdekaan tata letak *pin* di level Manajer Area.

### G. Modul Administrasi, Keamanan Inti & Setup Sistem
- **Bot Alarm Sistem Multikanal (Opsional Togel):** Saat terjadi anomali (Misal: Mutasi rugi Rp 5 Juta di Menu _Stock Opname_), *backend* memantik peringatan API keluar. *Engine* penyiaran alarm ini dibikin lentur / _opt-in_. Perusahaan bebas mematikan/menghidupkan sakelar notifikasinya ke berbagai titik gratis maupun berbayar: **Email Notifikasi (Gratis)**, **Telegram Webhooks (Gratis)**, atau menembak ke perpesanan swasta Meta **WhatsApp Gateway (Berbayar)**.
- **Fasilitas Import Opening Balance (Saldo Awal):** Mesin peluncur cut-off tanpa paksa buat dokumen bodong: Cukup unggah nominal Saldo *AP (Utang Asal)*, *AR (Piutang Asal)*, dan *Inventory Start*.
- **Lapis Otoritas (Page-Level Permissions) & Log Jaga Warta (Audit Trail):** Penjagaan sadis tak bisa dihancurkan. *Role* ditahan sampai level sembunyikan tombol *Export*. Kegiatan modifikasi seluruh form rekam mati tertangkap Log Waktu, IP, dan nilai data *Before/After* pelaku.

## 4. Roadmap Eksekusi (Development Phases)
- **FASE 1 (The Core SCM & Absolute Tax Engine):** Fondasi hierarki penahanan stok Cabang, Master Data canggih (Tax Timeline Date-Effective, Dual-Tax PPh/PPN Mutlak masuk fase ini), Rantai Standar Pembelian/Penjualan berurut, Sinkronisasi Terminal POS, dan Pemotongan *Inventory FIFO/Snapshot* Dasar.
- **FASE 2 (Advanced Finance Treasury):** Fitur kenyamanan *Backoffice Accountant*: *Bank Reconciliation Matcher*, *Job Costing System*, Peringatan Notifikasi Webhooks Email/Telegram Alarm, Kapabilitas Pembayaran Pecahan Bebas *(Split-Tender)*, dan Mesin Cek/Giro.
