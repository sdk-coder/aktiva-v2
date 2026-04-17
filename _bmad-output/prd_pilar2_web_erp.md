# PRD - Pilar 2: Backoffice Web ERP

## 1. Ringkasan Eksekutif
**Pilar 2** adalah "Otak Operasional" dari bisnis retail. Ini adalah aplikasi *Web/Dashboard* utama (dibangun dengan *Vue.js* dan *Backend .NET 10*) yang digunakan oleh *staff admin*, *manager*, dan direksi untuk mengelola data master, arus barang (inventaris), arus kas (keuangan), serta transaksi B2B dan rekapitulasi data dari Kasir POS.

---

## 2. Target Pengguna (Personas) & Manajemen Otorisasi Akses
1. **SysAdmin / Owner Toko:** Kontrol absolut lintas kesatuan. Pengatur *Pricelist Global* dan penghapusan data krusial.
2. **Manajer Area / Regional (Multi-Branch Access):** Karyawan dengan wewenang lintas cabang secara paralel (Misal: Cabang A, B, C), namun buta terhadap Cabang D.
3. **Manager / Supervisor Cabang (Single-Branch, All-Warehouses):** Menguasai mutlak 1 Cabang dan mengotorisasi logistik seluruh gudang di bawah cabangnya.
4. **Staf Spesifik (Single-Branch, Single-Warehouse):** Dikunci hanya beroperasi sebatas 1 Gudang Spesifik.

---

## 3. Fitur Utama & Modul (Business Requirements)

### A. Hierarki Institusi & Master Data Esensial
- **Struktur Institusi:** 1 Entitas Bisnis ➔ Multi-Cabang ➔ Multi-Gudang. Termasuk *Master Terminal POS* untuk pendaftaran mesin kasir offline.
- **Master Barang & Jasa:** Hierarki *Kategori & Brand*. Mendukung *Barang Fisik (Inventory)*, *Jasa (Non-Inventory)*, dan *Digital*.
  - **Serial Number / Batch-Lot Tracking & Expiry Date Management:** Untuk barang bernilai tinggi (elektronik, alat, obat, makanan), pelacakan individual *Serial Number* atau per-*Batch/Lot*. Setiap Batch wajib mencatat **Tanggal Produksi** dan **Tanggal Kedaluwarsa (Expired Date)** pada saat Goods Receipt.
    - Di Master Item terdapat flag `Has Expiry Date` yang mengaktifkan validasi ini.
    - Metode pengeluaran barang expired mengikuti **FEFO (First Expired First Out)** — barang yang lebih cepat kedaluwarsa didahulukan keluar, bukan semata FIFO tanggal masuk.
    - Sistem **memblokir penjualan** barang yang Batch-nya sudah melewati tanggal kedaluwarsa.
    - **Alarm Kedaluwarsa Dini (Pre-Expiry Alert):** Konfigurasi ambang peringatan, misal: sistem memperingatkan staf Gudang jika ada Batch yang akan kedaluwarsa dalam X hari ke depan (contoh: 30 hari). Peringatan muncul di Warehouse Dashboard dan dapat ditembakkan via kanal notifikasi (Email/Telegram).
  - **Auto-Embalage (BOM Ringan Kemasan):** Memotong material pendukung (kardus/plastik) bersamaan penjualan. Opsi: dibebankan ke Struk Pelanggan, atau ditanggung sebagai *COGS* internal.
- **Master Mitra Bisnis & Pricing:**
  - Penggabungan entitas Klien/Vendor satu tabel *(Toggle: IsCustomer & IsSupplier)*.
  - Tersedia *Membership & Loyalty Points* beserta tiering (Reguler/Silver/Platinum).
  - Mesin Otomasi Harga/Promo Bertingkat: berdasarkan Cabang, Kanal, dan Level Member. Termasuk aturan *"Beli 1 Gratis 1"*, diskon grosir, *Happy Hour* yang di-*broadcast* ke semua POS.
- **Master Penomoran Dokumen (Auto-Numbering):**
  - Setiap jenis dokumen (SO, PO, DO, SI, PO, GR, dll) memiliki format nomor otomatis yang bisa dikonfigurasi per Cabang/Gudang. *(Contoh: `SO/JKT-1/2025/0001`, `GR/SBY-2/2025/0055`)*.
  - Format bebas dikustomisasi: Prefix, Kode Cabang, Tahun, Bulan, Nomor Urut.
- **Master Chart of Accounts / CoA (Konfigurasi Buku Besar):**
  - Akuntan perusahaan dapat mendefinisikan sendiri kode dan nama akun (*Chart of Accounts*) sesuai standar pembukuan perusahaan mereka (Misal: PSAK, IFRS).
  - Sistem menyediakan pemetaan *(mapping)* default journal entries per transaksi yang bisa di-*override* agar General Ledger otomatis mengarah ke akun yang tepat.

### B. Modul Pembelian Berantai (Purchasing Chain)
- **Rantai B2B Mutlak:** `Purchase Order` ➔ `Goods Receipt` ➔ `Purchase Invoice` (Sistem *Approval Manager* wajib aktif di setiap simpul).
- **Model Pembelian yang Didukung:** Tunai (*Cash*), Kredit/Tempo (*Credit Term*), Konsinyasi (*Consignment*).
- **Auto-GR (Bypass Manual Goods Receipt):** Untuk pembelian langsung (*Direct Purchase / Walk-in Supplier*) tanpa PO terencana sebelumnya, sistem mendukung pembuatan **Purchase Invoice Langsung yang secara otomatis membentuk Goods Receipt** di latar belakang. Stok masuk tercatat dan HPP FIFO terhitung dengan benar, tanpa staf harus membuka halaman GR secara terpisah. Nomor GR tetap terbentuk untuk keperluan Audit Trail.
- **Pembayaran Majemuk (Split-Tender) di AP:** Pelunasan 1 tagihan Supplier tidak harus dari 1 sumber. Mendukung kombinasi bebas: *Cash + Transfer Bank + Giro Mundur + Potong Saldo Deposit Vendor* dalam 1 dokumen pembayaran.
- **Manajemen Biaya Pengiriman Masuk:** Biaya ongkir/kargo dari supplier dapat dikapitalisasi masuk sebagai penambah *Cost* HPP Barang yang diterima, bukan sekadar dicatat sebagai biaya operasional terpisah.

### C. Modul Gudang / Inventaris (Komprehensif)
- **Inventory Monitoring (FIFO) & Daily Snapshot Stok Mundur:**
  - Pelacakan granular per transaksi dengan data Batch/Lot & Expiry Date. Stok minus tidak diizinkan secara sistem.
  - **Daily Snapshot Engine:** Jepretan otomatis neraca stok tiap akhir hari, dipertahankan 2-3 bulan, untuk kebutuhan *As-Of-Date Retroactive Report* tanpa membebani *query* live database.
- **Stock Adjustment (Penyesuaian Terlepas):** Koreksi fisik barang rusak/hilang/kedaluwarsa di luar alur bisnis normal. Wajib melalui *Approval* dan memotret jurnal *Waste/Spoilage Expense*.
- **R.M.A (Return Merchandise Authorization / Retur Menggantung):**
  - Retur Pembelian maupun Penjualan tidak wajib selesai instan. Status barang retur masuk ke penampung *"Pending Resolution"* (aset sementara / *Suspense Asset*).
  - Staf Finance/Gudang memilih resolusi akhir: **(1) Tukar Guling Fisik** (GR baru tanpa utang), **(2) Refund Tunai** (uang kembali), atau **(3) Credit Note / Deposit** (potong tagihan berikutnya). Khusus retur transaksi *Cash & Carry*, default resolusi adalah Refund Tunai.
  - Pajak RMA mengikuti tarif historis faktur aslinya *(RMA Tax Legacy)*.
- **Goods Transfer Chain (Mutasi Antar-Cabang):** Data Batch & Expiry Date ikut berpindah bersama stok fisik.
  1. `Transfer Request` (Permintaan dari Gudang A).
  2. `Transfer Out` (Pengiriman fisik dari Gudang Sumber).
  3. `Transfer In / Receipt` (Penerimaan & legalisasi di Gudang Tujuan).
- **Job Costing / Production Assembly (Perakitan):** Konversi bahan baku + biaya tenaga kerja menjadi 1 produk jadi baru. Menelan *cost* komponen ke dalam HPP barang rakitan.
- **Stock Opname:** Pembekuan sesi perhitungan fisik periodik. Sistem membandingkan hasil hitung manual vs data stok sistem. Staf dapat menandai Batch *"Kedaluwarsa / Rusak"* langsung diproses menjadi Stock Adjustment *Waste/Disposal* secara otomatis.

### D. Modul Penjualan Web (Sales)
- **Rantai B2B Mutlak:** `Sales Quotation (SQ)` ➔ `Sales Order (SO)` ➔ `Pro Forma Invoice (Tagihan DP)` ➔ `Delivery Order (DO)` ➔ `Sales Invoice (SI)`.
  - Perbedaan *SQ vs SO*: SQ adalah penawaran tidak mengikat (tidak memotong stok); SO adalah pesanan resmi mengikat stok dan wajib *Approval*.
  - Item bertipe Jasa/Digital melewati (*bypass*) tahap DO.
- **Model Penjualan yang Didukung:** *Cash & Carry*, Kredit/Piutang Termin, Konsinyasi.
- **Auto-DO (Bypass Manual Delivery Order):** Untuk transaksi bertipe *Cash & Carry Web* atau transaksi yang tidak memerlukan proses gudang terpisah, sistem **secara otomatis membentuk dan menyelesaikan Delivery Order** di latar belakang saat Sales Invoice dikonfirmasi. Stok tetap terpotong dengan benar dan Audit Trail tetap merekam DO tersebut — namun staf tidak perlu membuka halaman DO secara manual. Khusus Barang Jasa/Digital, DO di-bypass total (tidak terbentuk sama sekali).
- **Manajemen Biaya Pengiriman Keluar (Shipping Cost):** Ongkir ke pelanggan bisa ditagihkan ke Klien (muncul di Faktur) ATAU ditanggung Toko (masuk Beban Operasional). Terintegrasi di dokumen DO/SI.
- **Proteksi Piutang (*Credit Limit Blocker*):** Blokade otomatis SO jika total tagihan aktif + pesanan baru melebihi plafon kredit klien. Dapat di-*override* oleh Manager dengan catatan alasan.
- **Pelacakan Salesman & Komisi:** Setiap SO/SI dapat dikaitkan dengan nama Salesman. Nilai komisi dihitung otomatis saat Invoice berstatus *Lunas*.
- **Diskon Ad-Hoc:** Diskon manual bisa diaplikasikan di level Total Dokumen maupun per-Baris Item secara bersamaan.
- **Pembayaran Majemuk (Split-Tender) di AR:** Pelunasan Invoice Pelanggan mendukung kombinasi bebas metode bayar: *Cash + E-Wallet + Potong Customer Deposit + Transfer Bank* dalam satu transaksi.

### E. Modul Keuangan Dasar (Finance & Treasury)
- **Customer Wallet / Deposit Management:**
  - Saldo titipan milik Pelanggan (dari DP, Refund Retur, atau setoran awal) tersimpan sebagai liabilitas Toko.
  - Bisa digunakan untuk melunasi Sales Invoice mendatang (auto-deduct), atau dicairkan tunai oleh pelanggan (*Cash Withdrawal*).
- **Treasury & Multi-Channel Payment:**
  - Penerimaan dari E-Wallet (GoPay, ShopeePay), EDC, QRIS, Marketplace masuk ke akun *Clearing / Undeposited Funds* terlebih dahulu — bukan langsung ke rekening Bank.
  - Pembayaran via *Cek / Giro Mundur* menjadikan Invoice berstatus Lunas, namun uang kembali berstatus *"Giro Belum Cair"* hingga tanggal efektif tiba.
  - **Giro Bounced:** Tombol darurat menghidupkan kembali utang/piutang jika Giro Mundur ditolak bank karena saldo kosong.
- **Bank Reconciliation Engine:**
  - Penjodohan (*matching*) mutasi masuk riil di rekening bank vs tumpukan transaksi di akun *Clearing*.
  - Formulir serapan otomatis selisih *Admin Fee / MDR* Payment Gateway ke Beban Biaya.
- **Dynamic & Timeline-Based Tax Engine:**
  - **Dual-Taxation:** Perhitungan PPN (menambah tagihan) + PPh (memotong hasil) secara bersamaan di 1 baris faktur. Wajib ada sejak Fase 1.
  - **Date-Effective Tax Timeline:** Master Pajak berupa baris historis tarif `[2024-01-01 → 11%, coef 1.0] [2025-01-01 → 12%, coef 0.9]`. Faktur mengambil tarif sesuai tanggal transaksinya.
  - **RMA Tax Legacy:** Retur menggembalikan nilai pajak mengikuti tarif di faktur aslinya, bukan tarif hari ini.
  - Mendukung mode *Tax Inclusive* dan *Tax Exclusive* per item.
- **AP / AR Management, Cross-Settlement & Batch Payment:**
  - Pelacakan jatuh tempo utang/piutang lengkap dengan *Aging Schedule* per mitra bisnis.
  - **Batch Payment / Bulk Settlement (AP & AR):**
    - **Sisi AP (Bayar ke Supplier):** 1 dokumen Payment menutup banyak faktur Purchase Invoice sekaligus → 1 transfer bank → semua faktur terpilih lunas.
    - **Sisi AR (Terima dari Customer):** Customer bisa mentransfer 1 nominal sekaligus untuk menutup banyak Sales Invoice yang outstanding. Finance membuat 1 dokumen Receipt → memilih faktur-faktur mana yang dilunasi → semua terpilih berstatus Lunas atomik.
    - **Overpayment Handling:** Jika nominal yang diterima Customer *melebihi* total faktur yang dipilih, selisih lebih otomatis masuk ke **Customer Wallet / Deposit** milik pelanggan tersebut (bukan diabaikan atau dikembalikan manual).
  - **Cross-Settlement / Contra-Entry (Netting):** Untuk Business Partner yang sekaligus Pelanggan & Supplier, sistem mendukung penyelesaian saling-silang dalam 1 dokumen tunggal. Kedua sisi AR & AP ditutup atomik — hanya selisih bersih yang perlu ditransfer secara tunai.
  - Dokumen *Batch Payment* maupun *Cross-Settlement* menghasilkan jurnal *Double Entry* yang menutup semua faktur terkait secara atomik dan teraudit penuh.
- **Periode Akuntansi & Locking (Accounting Period):**
  - Sistem mendukung pembukaan dan penutupan (*lock*) Periode Akuntansi per Bulan/Tahun.
  - Setelah periode dikunci oleh Akuntan, tidak ada dokumen yang bisa dibuat atau dimodifikasi bertanggal di dalam periode tersebut, melindungi data dari manipulasi historis pasca-audit.
- **Export Laporan (Excel / PDF):** Setiap modul (Inventory, Sales, Purchase, Finance) dilengkapi fungsi *Export to Excel* dan *Export to PDF* yang dapat difilter per periode, cabang, dan gudang. Standar minimal laporan: Kartu Stok, Neraca Saldo, Laporan Laba-Rugi, Aging Schedule AR/AP.
- **General Ledger & Auto-Journal (Double Entry):** Setiap transaksi menghasilkan jurnal berpasangan otomatis sesuai pemetaan CoA yang dikonfigurasi Admin.

### F. Multi-Department Analytics & Role-Based Dashboard
- Layar pendaratan murni *role-based*: Sales, Gudang, Finance, dan Direksi masing-masing mendapat *widget* analitik yang berbeda dan relevan.
- Arsitektur *Drag-and-Drop Widget Flexible*: Manajer dapat men-*pin*, memindahkan, atau menyembunyikan panel chart sesuai preferensi operasional harian.
- **Modul Budget & Target Penjualan:** Admin dapat menyetel *Sales Target* per Cabang / per Salesman / per Periode. Dashboard Sales menampilkan persentase pencapaian vs target secara *real-time*.

### G. Modul Administrasi, Keamanan Inti & Setup Sistem
- **Opening Balance (Saldo Awal / Cut-Off):** Formulir impor massal untuk menyuntikkan saldo awal: Stok Fisik + Nilai Modal Barang (HPP), Sisa Hutang AP per Vendor, dan Sisa Piutang AR per Klien — tanpa perlu membuat dokumen transaksi bodong.
- **Granular Page-Level Permissions:** Hak akses turun sampai level tombol/elemen UI. Role *"Staf Junior"* bisa *View* Invoice namun tombol *Edit*, *Delete*, dan *Export* disembunyikan secara sistem.
- **System Audit Trail:** Setiap aksi (*Create, Edit, Delete, Print, Export, Login*) direkam permanen: Timestamp, User, IP Address, Menu, dan nilai *Before/After* per kolom yang diubah.
- **Bot Alarm Multikanal (Opt-In):** Notifikasi anomali sistem (Deviasi stok besar, Approval tertunda, Invoice overdue) dikirim ke: **Email (Gratis)**, **Telegram Bot (Gratis)**, atau **WhatsApp API (Berbayar)**. Setiap kanal dapat diaktifkan/dinonaktifkan secara mandiri.

---

## 4. Roadmap Eksekusi (Development Phases)

### FASE 1 — Core SCM Engine (MVP Layak Operasional)
Fondasi wajib agar bisnis bisa berjalan & bertransaksi:
- Struktur Multi-Branch/Warehouse + RBAC & Data Assignment
- Master Data: Item (Serial/Batch), CoA, Auto-Numbering, Mitra Bisnis, Pricelist
- Alur Pembelian (PO → GR → PI) & Penjualan (SQ → SO → DO → SI)
- Inventory FIFO + Stock Adjustment + Stock Opname + Daily Snapshot
- Dual-Taxation Engine (PPN + PPh) + Date-Effective Tax Timeline
- Customer Wallet / Deposit & Credit Limit Blocker
- Komisi Salesman, Konsinyasi, Auto-Embalage
- Split-Tender Payment (Full Multi-Source Settlement: Cash + Bank + Deposit + Giro)
- Job Costing / Production Assembly BOM
- Audit Trail, Opening Balance, Period Locking, Export Excel/PDF
- API Sinkronisasi Terminal POS (Pilar 3)

### FASE 2 — Advanced Finance & Smart Automations
Fitur penguat kenyamanan Akuntan & Manajemen:
- Bank Reconciliation Engine (Matching Mutasi + MDR Auto-Absorb)
- Giro Mundur + Bounced Check Handler
- R.M.A Pending Resolution (Retur Menggantung)
- Budget & Sales Target per Cabang/Salesman
- Shipping Cost Management (In/Out)
- Bot Alarm Multikanal (Email / Telegram / WhatsApp)
- Drag-and-Drop Dashboard Widget Configurator
