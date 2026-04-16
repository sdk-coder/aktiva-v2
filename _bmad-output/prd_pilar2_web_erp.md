# PRD - Pilar 2: Backoffice Web ERP

## 1. Ringkasan Eksekutif
**Pilar 2** adalah "Otak Operasional" dari bisnis retail. Ini adalah aplikasi *Web/Dashboard* utama (dibangun dengan *Vue.js* dan *Backend .NET 10*) yang digunakan oleh *staff admin*, *manager*, dan direksi untuk mengelola data master, arus barang (inventaris), arus kas (keuangan), serta transaksi B2B dan rekapitulasi data dari Kasir POS.

## 2. Target Pengguna (Personas) & Level Otorisasi
1.  **SysAdmin / Owner Toko:** Kontrol penuh, pengatur otoritas akses (*Role-Based Access Control / RBAC*), dan penentu *Pricelist Global*.
2.  **Staf Tersegmen (Multi-Branch/Warehouse Access Matrix):** Karyawan beroperasi di bawah payung *Data Assignment* ketat yang didikte oleh struktur manajerial.
    - Hak akses tembus (*filter scope*) hingga level terbawah. Misalnya, *Staf Gudang A (Cabang 1)* tidak akan bisa mengakses, mengedit, atau melihat dokumen stok/pemesanan milik *Cabang 2*.

## 3. Fitur Utama & Modul (Business Requirements)

### A. Hierarki Institusi & Master Data
- **Struktur *Multi-Branch & Multi-Warehouse*:** 1 Entitas Bisnis ➔ Multi-Cabang ➔ Multi-Gudang.
- **Master Barang (Items & SKU) (Advanced UoM Pricing):** 
  - Dukungan multi-satuan (*Unit of Measure*) beserta rasio konversi terotomatisasi.
  - Opsi *Barang Timbangan* untuk menampung desimal.
- **Dynamic Pricing Engine (Sistem Pricelist Bertingkat):**
  - Harga jual sistem **tidak absolut/statis**. 
  - Terdapat matriks *Pricelist* lanjutan yang dapat menimpa *(override)* harga barang dasar tergantung dari tiga sumbu variabel:
    1.  **Cabang (*Branch*):** Harga di lokasi Kota A berbeda dari lokasi Kota B.
    2.  **Kanal (*Channel*):** Harga khusus E-Commerce berbeda dari penjualan Web B2B.
    3.  **Pelanggan Bersyarat (*Customer Pricing*):** Angka harga / diskon VIP khusus per pelanggan atau klasifikasi (*Tiering*).

### B. Modul Pembelian Berantai (Purchasing Chain Flow)
- **Rantai Dokumen:** `Purchase Order (PO)` ➔ `Goods Receipt (Penerimaan)` ➔ `Purchase Invoice (Faktur Pembelian)`.
- **Fleksibilitas: Pembelian Tunai, Utang (Credit term basis), Konsinyasi.**
- **Approval Workflow (Birokrasi Sistem):** Dokumen bernilai finansial wajib ditandatangani digital (Di- *Approve*) oleh Manajer sebelum tereksekusi.

### C. Modul Inventaris & Akuntansi Biaya (Costing)
- **Metode Evaluasi Cost (COGS - FIFO / Lot Tracking).**
- **Mutasi Stok (Stock Transfer)** antar Gudang/Cabang.
- **Kartu Stok (Stock Card)** dan **Stock Opname**.

### D. Modul Penjualan Web (Sales Flow Chain & Mode)
- **Rantai Dokumen Penjualan:** `Sales Order (Pesanan)` ➔ `Delivery Order (Pengiriman / DO)` ➔ `Sales Invoice (Faktur Tagihan)`. Menghindari barang terkirim tanpa tertagih (*Unbilled DO*).
- **Model Penjualan Web yang Didukung:**
  - *Cash and Carry* Web.
  - Penjualan berbasis Piutang Termin (Kredit/Tempo).
  - Skema transaksi Konsinyasi (Titip Jual).
  - Sinkronisasi mutlak dari struk ritel pos Aplikasi (Pilar 3).

### E. Modul Keuangan Dasar (Finance & Accounting)
- **AP / AR (Hutang / Piutang):** Pengingat riwayat Faktur Tagihan.
- **General Ledger (Jurnal Umum):** Integrasi sistem ganda *(Double Entry)* otomatis.
- **Pelaporan (*Reporting Dashboard*):** *Sales Harian*, *Profit/Loss*, dan *Stock Valuation*.

## 4. Requirement Teknis Terkait
- **Pembatasan Data (*Tenant Context*):** Pemisahan data *(Isolated Database Querying)* berbasis _Subdomain_.
- **Titik Integrasi (API Webhooks):** Endpoint penyedot struk/penerimaan data operasional secara pasif dari sistem Kasir Offline (Pilar 3) dan sinkronisasi E-commerce eksternal masa depan.
