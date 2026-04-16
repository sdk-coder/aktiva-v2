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
- **Master Entitas Mitra Bisnis (*Contact / Business Partner Master*):** 
  - Menempatkan Pelanggan (Customer) dan Vendor (Supplier) dalam satu atap arsitektur tabel **"Kontak"**.
  - Satu profil *"Mitra Bisnis A"* dapat memiliki bendera ceklis ganda *(Toggle Status: IsCustomer & IsSupplier)*. Menghindari duplikasi profil ganda bagi perusahaan yang bertindak kulakan sekaligus pembeli. (Sangat menopang fitur *Cross-Settlement* / tutup buku utang disilang dengan piutang dsb).
- **Dynamic Pricing Engine (Sistem Pricelist Bertingkat):**
  - Harga jual sistem **tidak absolut/statis**. 
  - Terdapat matriks *Pricelist* lanjutan yang dapat menimpa *(override)* harga barang dasar tergantung dari tiga sumbu variabel:
    1.  **Cabang (*Branch*):** Harga di lokasi Kota A berbeda dari lokasi Kota B.
    2.  **Kanal (*Channel*):** Harga khusus E-Commerce berbeda dari penjualan Web B2B.
    3.  **Pelanggan Bersyarat (*Customer Pricing*):** Angka harga / diskon VIP khusus per pelanggan atau klasifikasi (*Tiering*).

### B. Modul Pembelian Berantai (Purchasing Chain Flow)
- **Rantai Dokumen:** `Purchase Order (PO)` ➔ `Goods Receipt (Penerimaan)` ➔ `Purchase Invoice (Faktur Pembelian)`.
- **Fleksibilitas:** Men-support Pembelian Tunai, Utang (Credit term basis), Konsinyasi.
- **Approval Workflow (Birokrasi Sistem):** Dokumen bernilai finansial wajib ditandatangani digital (Di- *Approve*) oleh Manajer sebelum tereksekusi.

### C. Modul Inventaris & Akuntansi Biaya (Costing)
- **Metode Evaluasi Cost (COGS - FIFO / Lot Tracking).**
- **Mutasi Stok (Stock Transfer)** antar Gudang/Cabang.
- **Alur Retur & Resolusi Menggantung (R.M.A / *Return Merchandise Authorization*):**
  - Mengingat realita bisnis bahwa Retur Pembelian/Penjualan tidak pernah selesai dalam waktu 1 jam, ERP menyuguhkan status dokumen *"Pending Resolution"* (Menunggu Penyelesaian).
  - *Contoh Alur Retur ke Supplier:* Ketika barang afkir meniggalkan gudang, sistem mendebet sebuah penampung Aset Semu bernama *"Klaim Retur Berjalan"*. Dokumen akan *"mangkrang"* (menunggu) hingga Supplier memberi kepastian. Setelah kepastian didapat, pengguna tinggal memilih 3 macam akhir resolusinya:
    1. **Tukar Guling Fisik:** Perintah mencatat masuk '*Goods Receipt*' barang baru tanpa menimbulkan utang finansial baru.
    2. **Refund Tunai:** Perintah bagi *Finance* untuk menerima pengembalian uang dari *Supplier* via Transfer Bank.
    3. **Deposit/Potong Tagihan (Credit Note):** Menyimpan piutang retur tadi untuk langsung dikurangkan dari faktur tagihan belanja dengan vendor yang bersangkutan di kemudian hari.
- **Kartu Stok (Stock Card)** dan **Stock Opname**.

### D. Modul Penjualan Web (Sales Flow Chain & Mode)
- **Rantai Dokumen Penjualan Ekstensif & *Pro Forma* (*B2B / Wholesale*):**
  - Alur menyeluruh dan mutlak: `Sales Quotation (Penawaran Harga)` ➔ `Sales Order (Pesanan Resmi)` ➔ **`Pro Forma Invoice (Faktur Prabayaran/DP)`** ➔ `Delivery Order (Pengiriman)` ➔ `Sales Invoice (Faktur Akhir)`. 
  - **Fungsi Pro Forma Invoice:** Memfasilitasi penerbitan surat tagihan resmi sementara bagi klien korporasi B2B untuk menyetorkan Uang Muka (*Down Payment* / DP) atau *"Cash Before Delivery"* sebelum pihak gudang merealisasikan perangkaian dan pengiriman barang (*Delivery Order*).
  - Alur Eksekusi Retur (Terkandung dengan Metodelogi R.M.A persis di poin C). Dokumen berstatus gantung dan resolusinya (Tukar fisik/potong deposit) menunggu keputusan akhir.
- **Model Penjualan Web yang Didukung:**
  - *Cash and Carry* Web.
  - Penjualan berbasis Piutang Termin (Kredit/Tempo).
  - Skema transaksi Konsinyasi (Titip Jual).
  - Sinkronisasi mutlak dari struk ritel pos Aplikasi Offline (Pilar 3).
- **Proteksi Piutang (*Credit Limit Blocker*):**
  - Mencegah tereksekusinya dokumen *Sales Order* untuk klien tipe cicilan yang total pesanan barunya + nilai penunggakannya melebihi *Batas Plafon Kredit* yang diizinkan untuk profil mereka.
- **Penjejakan Komisi & Promosi Dinamis:**
  - Mampu mencatut nama **Salesman** pelaksana (tenaga penjual lapangan) ke dalam dokumen penjualan agar komisi cair jika tagihan lunas.
  - Aplikasi merespons pengaplikasian ekstra Diskon secara manual (_ad-hoc display_) baik pada total nilai Dokumen/Nota maupun persentase/potongan spesifik per-Baris.

### E. Modul Keuangan Dasar (Finance & Accounting)
- **Dynamic Tax Engine (Mesin Kalkulasi Pajak):**
  - Kapabilitas sistem yang sanggup merespons gejolak tarif pajak (Misal: pergeseran PPN dari 11% menjadi 12%) secara dinamis.
  - Sistem memiliki formula pelekatan persentase pajak per baris jenis komoditas, dengan mode perhitungan dinamis apakah harga dasar tersebut *Tax Inclusive* (Sudah termasuk pajak) atau *Tax Exclusive* (Belum dilabeli pajak).
- **Manajemen Deposit Pelanggan (Customer Wallet/Deposit):**
  - **Saldo Titipan B2B:** Mendukung fasilitas simpanan uang pelanggan *(Customer Credit Balance)*. Jika pelanggan menitipkan uangnya di awal (Deposit Tunai), atau mempunyai sisa *Refund* dari retur (*Credit Note*), saldo tersebut tersimpan rapi sebagai kewajiban (*liability*) toko.
  - **Pemotongan Otomatis:** Pegawai Finance bisa menggunakan saldo uang deposit ini untuk membayar / melunasi *Sales Invoice* milik pelanggan tersebut di waktu mendatang.
  - **Pencairan (Cash Withdrawal):** Fasilitas bagi pelanggan untuk mencairkan sebagian saldo deposit kembali ke rekening bank mereka jika mereka sudah tidak ingin menahan saldo di toko.
- **AP / AR (Hutang / Piutang):** Pengingat riwayat Faktur Tagihan. Kehadiran Pro Forma dan DP otomatis akan dikalkulasi sebagai Faktor Pengurang Nilai AR.
- **General Ledger (Jurnal Umum):** Integrasi sistem ganda *(Double Entry)* otomatis.

### F. Multi-Department Analytics & Role-Based Dashboard
Sistem ERP **tidak menggunakan satu buah rancangan Dashboard/Homepage tunggal**. Layar pendaratan beranda (*analytic widgets*) bersifat sangat dinamis dan berubah 100% mengikuti Jabatan Hak Akses Karyawan (*Role-Based*) yang *Log In*:
- **Executive/Admin Dashboard:** Ruang kemudi *helicopter-view* khusus bagi direksi/Owner. Menyoroti total pergerakan uang & *revenue* gabungan mult-cabang, perbandingan grafik Tahun ke Tahun (YoY), indikator *Fraud*, serta beban perusahaan keseluruhan.
- **Sales Dashboard:** Tampilan khusus armada Penjual. Fokus memperlihatkan *Top Selling Items* bulan ini, status nilai target penjualan harian/bulanan personal, jumlah tagihan *Quotation* yang masih *'gantung'/pending*, dan kalkulasi komisi berjalan.
- **Warehouse Dashboard (Logistik):** Visualisasi kaku bagi Kepala Gudang. Radar pengingat: "Daftar Barang yang menyentuh batas kritis Stok Habis (*Reorder Point*)", deretan antrean surat *Delivery Order (DO)* yang terancam tenggat pengiriman, serta manifest penerimaan truk kontainer hari ini.
- **Finance Dashboard (Keuangan):** Monitor denyut nadi keuangan (*Cashflow Indicator*). Alarm visual mencolok bagi *Invoice Customer* yang gagal bayar masuk tanggal kedaluwarsa utang (*Aging Schedule*), kewajiban pembayaran tempo ke Master Vendor, dan neraca riwayat bank harian.

## 4. Requirement Teknis Terkait
- **Pembatasan Data (*Tenant Context*):** Pemisahan data *(Isolated Database Querying)* berbasis _Subdomain_.
- **Titik Integrasi (API Webhooks):** Endpoint penyedot struk/penerimaan data operasional secara pasif dari sistem Kasir Offline (Pilar 3) dan sinkronisasi E-commerce eksternal masa depan.
