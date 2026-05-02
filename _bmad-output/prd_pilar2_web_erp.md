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
  - **Master Terminal POS:** Admin dapat mendaftarkan terminal kasir per Cabang/Gudang, mengatur kode terminal, mode POS (*Standalone* atau *Local Server Client*), metode pembayaran yang diizinkan, printer profile, status aktif/suspend/revoke, dan token aktivasi/pairing. Saat POS pertama kali diaktifkan, terminal wajib melakukan pairing ke Web ERP agar Device ID terikat ke Cabang/Gudang yang benar. Konfigurasi terminal disinkronkan ke POS agar transaksi offline tetap mengikuti aturan pusat.
- **Master Barang & Jasa:** Hierarki *Kategori & Brand*. Mendukung *Barang Fisik (Inventory)*, *Jasa (Non-Inventory)*, dan *Digital*.
  - **Serial Number / Batch-Lot Tracking & Expiry Date Management:** Untuk barang bernilai tinggi (elektronik, alat, obat, makanan), pelacakan individual *Serial Number* atau per-*Batch/Lot*. Setiap Batch wajib mencatat **Tanggal Produksi** dan **Tanggal Kedaluwarsa (Expired Date)** pada saat Goods Receipt.
    - Di Master Item terdapat flag `Has Expiry Date` yang mengaktifkan validasi ini. **Tanggal Kedaluwarsa wajib diisi saat Goods Receipt** jika flag ini aktif — sistem memblokir konfirmasi GR jika field kosong.
    - Metode pengeluaran barang mengikuti **FIFO (First In First Out)** — barang yang pertama kali masuk didahulukan keluar.
    - Sistem **memblokir penjualan** barang yang Batch-nya sudah melewati tanggal kedaluwarsa. Jika Batch yang sudah diblokir dikembalikan melalui void atau retur, sistem mengevaluasi ulang status kedaluwarsa terhadap tanggal hari ini sebelum mengembalikannya ke stok tersedia.
    - **Alarm Kedaluwarsa Dini (Pre-Expiry Alert):** Konfigurasi ambang peringatan, misal: sistem memperingatkan staf Gudang jika ada Batch yang akan kedaluwarsa dalam X hari ke depan (contoh: 30 hari). Peringatan muncul di Warehouse Dashboard dan dapat ditembakkan via kanal notifikasi (Email/Telegram).
  - **Auto-Embalage (BOM Ringan Kemasan):** Memotong material pendukung (kardus/plastik) bersamaan penjualan. Opsi: dibebankan ke Struk Pelanggan, atau ditanggung sebagai *COGS* internal.
  - **Master Embalase Rule:** Admin dapat mengatur aturan embalase per Cabang dan Kanal (*POS*, Web Sales, atau semua kanal). Rule minimal mencakup material embalase, pemicu (*per transaksi*, *per item*, *per kategori item*, atau manual), perhitungan kuantitas, mode biaya (*dibebankan ke Customer* atau *ditanggung Toko*), harga jual embalase bila ditagihkan, serta akun biaya/COGS bila ditanggung internal.
- **Master Mitra Bisnis & Pricing:**
  - Penggabungan entitas Klien/Vendor satu tabel *(Toggle: IsCustomer & IsSupplier)*.
  - Tersedia *Membership & Loyalty Points* beserta tiering (Reguler/Silver/Platinum).
  - Mesin Otomasi Harga/Promo Bertingkat: berdasarkan Cabang, Kanal, dan Level Member. Termasuk aturan *"Beli 1 Gratis 1"*, diskon grosir, *Happy Hour* yang di-*broadcast* ke semua POS.
  - **Clone Pricelist antar Cabang:** Admin dapat menyalin (*clone*) konfigurasi Pricelist dari satu Cabang ke Cabang lain sebagai titik awal, lalu memodifikasi perbedaannya — menghindari input ulang dari nol saat membuka cabang baru.
- **Master Sales Person / Sales Team:**
  - Sales Person dikelola sebagai master tersendiri, terpisah dari Master Mitra Bisnis. Data minimal mencakup kode, nama, cabang utama, status aktif, dan tautan opsional ke User login internal.
  - Untuk sales eksternal/agen, Sales Person dapat ditautkan secara opsional ke Master Mitra Bisnis agar data pembayaran komisi dan pajak tetap bisa dikelola tanpa mencampur domain customer/supplier dengan struktur tim sales internal.
- **Min/Max Stock & Reorder Point (per Item per Gudang):**
  - Di Master Item, tiap SKU dapat dikonfigurasi dengan: **Minimum Stock Level** (ambang batas alarm stok kritis), **Maximum Stock Level** (batas pengisian gudang), dan **Reorder Quantity** (jumlah standar yang dipesan ulang).
  - Konfigurasi ini bersifat per-gudang, bukan global — Gudang Pusat Jakarta bisa punya min-stock berbeda dari Cabang Surabaya untuk SKU yang sama.
  - Warehouse Dashboard membaca nilai ini sebagai dasar kalkulasi alarm *"Reorder Point Alert"*.
- **Konsinyasi — Pemisahan Kepemilikan Stok:**
  - Barang konsinyasi dari Supplier **tidak dicatat sebagai aset Toko** sampai terjual. Sistem membedakan dua jenis stok: **(1) Stok Reguler** (milik Toko, masuk neraca), **(2) Stok Konsinyasi** (milik Supplier, dicatat off-balance dalam Buku Konsinyasi terpisah).
  - COGS hanya diakui saat barang konsinyasi terjual — bukan saat diterima.
  - Laporan Konsinyasi mencakup: Stok Titipan Saat Ini, Penjualan Bulan Ini, dan Tagihan ke Supplier (Rekonsiliasi Konsinyasi).
  - **Penarikan Konsinyasi oleh Supplier:** Supplier dapat menarik kembali sisa stok konsinyasi yang belum terjual. Sistem menyediakan alur *Consignment Withdrawal* — stok dihapus dari Buku Konsinyasi tanpa pengakuan COGS, dan Finance menerima notifikasi untuk menyelesaikan rekonsiliasi penjualan parsial yang sudah terjadi.
- **Master Penomoran Dokumen (Auto-Numbering):**
  - Setiap jenis dokumen (SO, PO, DO, SI, GR, dll) memiliki format nomor otomatis yang bisa dikonfigurasi per Cabang/Gudang. *(Contoh: `SO/JKT-1/2025/0001`)*.
  - Format bebas dikustomisasi: Prefix, Kode Cabang, Tahun, Bulan, Nomor Urut.
- **Document Template Engine (Kustomisasi Cetak):**
  - Setiap jenis dokumen cetak (Sales Invoice, Purchase Order, Delivery Order, dll) memiliki *template* yang dapat dikustomisasi per Tenant: logo perusahaan, warna, kop surat, kolom yang ditampilkan, dan footer/catatan.
  - Mendukung ekspor ke PDF dan print langsung dari browser.
- **Master Chart of Accounts / CoA (Konfigurasi Buku Besar):**
  - Akuntan perusahaan dapat mendefinisikan sendiri kode dan nama akun (*Chart of Accounts*) sesuai standar pembukuan perusahaan mereka (Misal: PSAK, IFRS).
  - Sistem menyediakan pemetaan *(mapping)* default journal entries per transaksi yang bisa di-*override* agar General Ledger otomatis mengarah ke akun yang tepat.

### B. Modul Pembelian Berantai (Purchasing Chain)
- **Rantai B2B Mutlak:** `Purchase Order` ➔ `Goods Receipt` ➔ `Purchase Invoice` (Sistem *Approval Manager* wajib aktif di setiap simpul).
- **Model Pembelian yang Didukung:** Tunai (*Cash*), Kredit/Tempo (*Credit Term*), Konsinyasi (*Consignment*).
- **Auto-GR (Bypass Manual Goods Receipt):** Berlaku khusus untuk transaksi **Pembelian Langsung (*Direct Purchase / Walk-in Supplier*)** tanpa PO terencana sebelumnya. Sistem secara otomatis membentuk Goods Receipt di latar belakang saat Purchase Invoice dikonfirmasi — stok masuk tercatat dan HPP FIFO terhitung dengan benar tanpa staf harus membuka halaman GR secara terpisah. Nomor GR tetap terbentuk untuk Audit Trail. **Void pada Purchase Invoice langsung ini secara otomatis juga memvoid Goods Receipt yang terbentuk bersamanya.**
  - Jika sebagian atau seluruh stok dari GR tersebut sudah terpakai di transaksi lain sebelum void dilakukan, sistem **memblokir Void** dan menampilkan daftar transaksi yang mengonsumsi stok tersebut.
- **Pembayaran Majemuk (Split-Tender) di AP:** Pelunasan 1 tagihan Supplier tidak harus dari 1 sumber. Mendukung kombinasi bebas: *Cash + Transfer Bank + Giro Mundur + Potong Saldo Deposit Vendor* dalam 1 dokumen pembayaran.
- **Manajemen Biaya Pengiriman Masuk:** Biaya ongkir/kargo dari supplier dapat dikapitalisasi masuk sebagai penambah *Cost* HPP Barang yang diterima, bukan sekadar dicatat sebagai biaya operasional terpisah.

### C. Modul Gudang / Inventaris (Komprehensif)
- **Inventory Monitoring (FIFO) & Daily Snapshot Stok Mundur:**
  - Pelacakan granular per transaksi dengan data Batch/Lot & Expiry Date. Stok minus tidak diizinkan secara sistem — transaksi bersamaan (*concurrent*) yang berpotensi menghasilkan stok negatif ditolak secara otomatis dengan mekanisme penguncian serial per item per gudang.
  - **Daily Snapshot Engine:** Jepretan otomatis neraca stok tiap akhir hari, dipertahankan 2-3 bulan, untuk kebutuhan *As-Of-Date Retroactive Report* tanpa membebani *query* live database.
- **Stock Adjustment (Penyesuaian Terlepas):** Koreksi fisik barang rusak/hilang/kedaluwarsa di luar alur bisnis normal. Wajib melalui *Approval* dan memotret jurnal *Waste/Spoilage Expense*.
- **R.M.A (Return Merchandise Authorization / Retur Menggantung):**
  - Retur Pembelian maupun Penjualan tidak wajib selesai instan. Status barang retur masuk ke penampung *"Pending Resolution"* (aset sementara / *Suspense Asset*).
  - Staf Finance/Gudang memilih resolusi akhir: **(1) Tukar Guling Fisik** (GR baru tanpa utang), **(2) Refund Tunai** (uang kembali), atau **(3) Credit Note / Deposit** (potong tagihan berikutnya). Khusus retur transaksi *Cash & Carry*, default resolusi adalah Refund Tunai.
    - Jika resolusi *Tukar Guling Fisik* dipilih namun barang pengganti dari Supplier sudah tidak tersedia atau *discontinued*, sistem memaksa pemilihan resolusi alternatif (Refund Tunai atau Credit Note).
  - Pajak RMA mengikuti tarif historis faktur aslinya *(RMA Tax Legacy)*. Jika faktur asli berada dalam **Periode Akuntansi yang sudah dikunci**, jurnal pajak RMA diposting ke periode berjalan dengan flag *"RMA – Period Adjusted"*.
- **Goods Transfer Chain (Mutasi Antar-Cabang):** Data Batch & Expiry Date ikut berpindah bersama stok fisik.
  1. `Transfer Request` (Permintaan dari Gudang A).
  2. `Transfer Out` (Pengiriman fisik dari Gudang Sumber) — stok berpindah ke status **In-Transit**, tidak tersedia di gudang sumber maupun tujuan.
  3. `Transfer In / Receipt` (Penerimaan & legalisasi di Gudang Tujuan) — stok berpindah dari *In-Transit* ke stok aktif gudang tujuan.
  - Jika Transfer In tidak dikonfirmasi dalam batas waktu yang dikonfigurasi, sistem mengirim alert ke Manager cabang terkait. Transfer dapat dibatalkan dari sisi gudang sumber selama Transfer In belum dikonfirmasi — stok dikembalikan ke gudang sumber.
- **Job Costing / Production Assembly (Perakitan):** Konversi bahan baku + biaya tenaga kerja menjadi 1 produk jadi baru. Menelan *cost* komponen ke dalam HPP barang rakitan.
  - Pada saat Assembly Job dibuat, sistem **mereservasi seluruh kuantitas komponen BOM** yang dibutuhkan. Jika salah satu komponen tidak mencukupi, job ditolak. Komponen yang sudah direservasi tidak dapat dialokasikan ke transaksi lain hingga job selesai atau dibatalkan.
- **Stock Opname:** Pembekuan sesi perhitungan fisik periodik. Sistem membandingkan hasil hitung manual vs data stok sistem. Staf dapat menandai Batch *"Kedaluwarsa / Rusak"* langsung diproses menjadi Stock Adjustment *Waste/Disposal* secara otomatis.
  - Saat sesi Opname dibuka, sistem membekukan **snapshot stok awal** sebagai baseline. Transaksi yang berjalan selama sesi Opname tetap dicatat secara normal, namun selisih adjustment dihitung terhadap snapshot awal — bukan stok real-time — sehingga transaksi berjalan tidak mengacaukan hasil perhitungan fisik.

### D. Modul Penjualan Web (Sales)
- **Rantai B2B Mutlak:** `Sales Quotation (SQ)` ➔ `Sales Order (SO)` ➔ `Pro Forma Invoice (Tagihan DP)` ➔ `Delivery Order (DO)` ➔ `Sales Invoice (SI)`.
  - Perbedaan *SQ vs SO*: SQ adalah penawaran tidak mengikat (tidak memotong stok); SO adalah pesanan resmi mengikat stok dan wajib *Approval*.
  - Jika terdapat perubahan harga pricelist antara tanggal SQ dan tanggal konversi ke SO, sistem menampilkan **peringatan perbandingan harga**. User memilih: gunakan harga SQ (kunci harga lama) atau terapkan harga baru. Pilihan tercatat di Audit Trail.
  - Item bertipe Jasa/Digital melewati (*bypass*) tahap DO.
- **Model Penjualan yang Didukung:** *Cash & Carry*, Kredit/Piutang Termin, Konsinyasi.
- **Auto-DO (Bypass Manual Delivery Order):** Berlaku khusus untuk transaksi bertipe **Penjualan Langsung (*Cash & Carry Web*)** yang tidak memerlukan proses gudang terpisah. Sistem secara otomatis membentuk dan menyelesaikan Delivery Order di latar belakang saat Sales Invoice dikonfirmasi — stok terpotong dengan benar dan Audit Trail tetap merekam DO tersebut tanpa staf harus membuka halaman DO secara manual. Khusus Barang Jasa/Digital, DO di-bypass total (tidak terbentuk sama sekali). **Void pada Sales Invoice ini secara otomatis juga memvoid Delivery Order yang terbentuk bersamanya.**
- **Manajemen Biaya Pengiriman Keluar (Shipping Cost):** Ongkir ke pelanggan bisa ditagihkan ke Klien (muncul di Faktur) ATAU ditanggung Toko (masuk Beban Operasional). Terintegrasi di dokumen DO/SI.
- **Proteksi Piutang (*Credit Limit Blocker*):** Blokade otomatis SO jika total tagihan aktif + pesanan baru melebihi plafon kredit klien. Dapat di-*override* oleh Manager dengan catatan alasan wajib yang tercatat di Audit Trail. Jika pelanggan yang sama memicu blokir kembali dalam periode tertentu (configurable), sistem mengirim eskalasi notifikasi ke level lebih tinggi (SysAdmin/Direktur) — bukan hanya re-notif Manager yang sama.
- **Pelacakan Salesman & Komisi:** Setiap SO/SI dapat dikaitkan dengan Sales Person. Nilai komisi dihitung dan diakui **hanya saat Invoice berstatus Lunas Penuh** — pembayaran parsial tidak memicu perhitungan komisi proporsional. Jika Invoice dilunasi melalui beberapa tahap pembayaran, komisi dihitung saat pembayaran terakhir yang melengkapi pelunasan.
- **Diskon Ad-Hoc:** Diskon manual bisa diaplikasikan di level Total Dokumen maupun per-Baris Item secara bersamaan.
- **Pembayaran Majemuk (Split-Tender) di AR:** Pelunasan Invoice Pelanggan mendukung kombinasi bebas metode bayar: *Cash + E-Wallet + Potong Customer Deposit + Transfer Bank* dalam satu transaksi.
- **Invoice Void & Invoice Revisi (Koreksi Dokumen Resmi):**
  - Invoice yang sudah berstatus *Lunas* **tidak dapat diedit langsung** demi menjaga integritas akuntansi dan Audit Trail.
  - Sistem mendukung dua pendekatan koreksi resmi:
    - **(1) Invoice Void + Invoice Baru:** Invoice asli di-*void* (dibatalkan dengan jurnal pembalik / *reversal entry*), lalu diterbitkan Invoice baru yang benar. Cocok jika koreksinya besar dan menyeluruh. Saat Invoice di-void, seluruh komponen pembayaran dikembalikan ke sumber asalnya secara otomatis: saldo **Customer Wallet / Deposit** dikreditkan kembali, dan metode pembayaran lain dicatat sebagai *Refund Pending*.
    - **(2) Invoice Revisi (Credit Note / Debit Note):** Diterbitkan dokumen koreksi selisih terhadap Invoice asli yang tetap hidup. Credit Note menurunkan nilai tagihan, Debit Note menaikkan nilai tagihan. Cocok untuk koreksi parsial kecil.

### E. Modul Keuangan Dasar (Finance & Treasury)
- **Customer Wallet / Deposit Management:**
  - Saldo titipan milik Pelanggan (dari DP, Refund Retur, atau setoran awal) tersimpan sebagai liabilitas Toko.
  - Bisa digunakan untuk melunasi Sales Invoice mendatang (auto-deduct), atau dicairkan tunai oleh pelanggan (*Cash Withdrawal*).
- **Treasury & Multi-Channel Payment:**
  - Penerimaan dari E-Wallet (GoPay, ShopeePay), EDC, QRIS, Marketplace masuk ke akun *Clearing / Undeposited Funds* terlebih dahulu — bukan langsung ke rekening Bank.
  - **Master Payment Method & Channel:** Admin dapat mengatur metode pembayaran dan channel/provider per Cabang, seperti Cash, Transfer Bank, EDC Debit/Credit, QRIS, E-Wallet, Marketplace, Customer Deposit, dan Giro. Setiap channel dapat memiliki akun *Clearing*, rekening settlement, status aktif, serta aturan sinkronisasi ke POS.
  - **MDR & Surcharge Setting:** Channel pembayaran dapat memiliki aturan MDR/Admin Fee berbasis persen, nominal tetap, atau kombinasi. Surcharge dapat dinonaktifkan, ditagihkan ke Customer, atau ditanggung Toko. Jika ditagihkan ke Customer, nilai surcharge muncul di struk/invoice; jika ditanggung Toko, selisih settlement diposting sebagai Beban MDR/Admin Fee saat rekonsiliasi.
  - Pembayaran via *Cek / Giro Mundur* menjadikan Invoice berstatus Lunas, namun uang kembali berstatus *"Giro Belum Cair"* hingga tanggal efektif tiba.
  - **Giro Bounced:** Tombol darurat menghidupkan kembali utang/piutang jika Giro Mundur ditolak bank karena saldo kosong. Jika Giro yang di-Bounce sebelumnya sudah digunakan sebagai dasar **Cross-Settlement** dengan faktur lain, sistem memblokir proses Bounce langsung dan mengharuskan pembatalan Cross-Settlement terlebih dahulu sebelum piutang/utang dapat dihidupkan kembali.
- **Bank Reconciliation Engine:**
  - Penjodohan (*matching*) mutasi masuk riil di rekening bank vs tumpukan transaksi di akun *Clearing*.
  - Formulir serapan otomatis selisih *Admin Fee / MDR* Payment Gateway ke Beban Biaya.
- **Dynamic & Timeline-Based Tax Engine:**
  - **Dual-Taxation:** Perhitungan PPN (menambah tagihan) + PPh (memotong hasil) secara bersamaan di 1 baris faktur. Wajib ada sejak Fase 1.
  - **Date-Effective Tax Timeline:** Master Pajak berupa baris historis tarif `[2024-01-01 → 11%, coef 1.0] [2025-01-01 → 12%, coef 0.9]`. Faktur mengambil tarif berdasarkan **tanggal dokumen transaksi** (bukan tanggal konfirmasi sistem). Untuk transaksi di hari yang sama dengan tanggal efektif perubahan tarif, tarif baru berlaku mulai pukul 00:00 zona waktu server yang dikonfigurasi secara konsisten di seluruh sistem.
  - **RMA Tax Legacy:** Retur menggembalikan nilai pajak mengikuti tarif di faktur aslinya, bukan tarif hari ini.
  - Mendukung mode *Tax Inclusive* dan *Tax Exclusive* per item.
- **AP / AR Management, Cross-Settlement & Batch Payment:**
  - Pelacakan jatuh tempo utang/piutang lengkap dengan *Aging Schedule* per mitra bisnis.
  - **Batch Payment / Bulk Settlement (AP & AR):**
    - **Sisi AP (Bayar ke Supplier):** 1 dokumen Payment menutup banyak faktur Purchase Invoice sekaligus → 1 transfer bank → semua faktur terpilih lunas.
    - **Sisi AR (Terima dari Customer):** Customer bisa mentransfer 1 nominal sekaligus untuk menutup banyak Sales Invoice yang outstanding. Finance membuat 1 dokumen Receipt → memilih faktur-faktur mana yang dilunasi → semua terpilih berstatus Lunas atomik.
    - **Overpayment Handling:** Jika nominal yang diterima Customer *melebihi* total faktur yang dipilih, selisih lebih otomatis masuk ke **Customer Wallet / Deposit** milik pelanggan tersebut (bukan diabaikan atau dikembalikan manual). Sebelum mereverse kredit Overpayment yang sudah masuk ke Wallet, sistem memverifikasi saldo Wallet mencukupi — jika saldo sudah terpakai sebagian untuk transaksi lain, sistem memblokir reverse otomatis dan menampilkan daftar transaksi yang menggunakan saldo tersebut.
  - **Cross-Settlement / Contra-Entry (Netting):** Untuk Business Partner yang sekaligus Pelanggan & Supplier, sistem mendukung penyelesaian saling-silang dalam 1 dokumen tunggal. Kedua sisi AR & AP ditutup atomik — hanya selisih bersih yang perlu ditransfer secara tunai.
  - Dokumen *Batch Payment* maupun *Cross-Settlement* menghasilkan jurnal *Double Entry* yang menutup semua faktur terkait secara atomik dan teraudit penuh.
- **Periode Akuntansi & Locking (Accounting Period):**
  - Sistem mendukung pembukaan dan penutupan (*lock*) Periode Akuntansi per Bulan/Tahun.
  - Setelah periode dikunci oleh Akuntan, tidak ada dokumen yang bisa dibuat atau dimodifikasi bertanggal di dalam periode tersebut, melindungi data dari manipulasi historis pasca-audit. Validasi ini mencakup **semua jenis input tanggal termasuk backdate**, dan berlaku untuk **semua role termasuk SysAdmin** — tidak ada role yang dapat bypass penguncian periode.
- **Report Center (Pusat Unduhan Laporan — Background Processing):** Seluruh fungsi generate laporan (Excel/PDF) **tidak diproses secara langsung (synchronous)** — melainkan diantrikan sebagai *background job* di server. User menekan tombol *"Generate Report"*, memilih filter (periode, cabang, gudang, dll), lalu melanjutkan pekerjaan tanpa menunggu. Saat laporan selesai diproses, notifikasi in-app muncul dan file tersedia untuk diunduh di halaman **Report Center**.
  - **Halaman Report Center** menjadi satu-satunya tempat pengunduhan laporan. Menampilkan riwayat semua permintaan laporan milik user, dengan status: *Antrian (Queued)*, *Sedang Diproses (Processing)*, *Siap Diunduh (Ready)*, atau *Kedaluwarsa (Expired)*.
  - File laporan tersimpan di server secara **permanen hingga masa simpan habis**, terlepas dari status sesi atau login user. Jika sesi user berakhir sebelum laporan selesai diproses, notifikasi *"Laporan Siap"* dikirim ulang saat login berikutnya.
  - File laporan memiliki masa simpan terbatas yang dapat dikonfigurasi (default: 7 hari). Setelah masa simpan habis, file dihapus otomatis dan user perlu men-*generate* ulang jika masih dibutuhkan.
  - **Dedup per User:** Jika user men-generate laporan dengan filter identik dalam rentang waktu singkat (configurable, default: 5 menit), sistem mengarahkan ke job yang sedang berjalan — tidak membuat job baru — untuk menghindari beban server berlebih.
  - Akses ke Report Center dan ke setiap jenis laporan dikontrol oleh **Matriks Hak Akses** yang sama dengan modul lainnya.
  - **Standar minimal laporan yang tersedia:** Kartu Stok per Item/Gudang, Aging Schedule AR/AP, Laporan Penjualan (per Periode / Salesman / Cabang), Laporan Pembelian, Laporan Stok Opname, dan Neraca Saldo.
- **General Ledger & Auto-Journal (Double Entry):** Setiap transaksi menghasilkan jurnal berpasangan otomatis sesuai pemetaan CoA yang dikonfigurasi Admin.

### F. Multi-Department Analytics & Role-Based Dashboard
- Layar pendaratan murni *role-based*: Sales, Gudang, Finance, dan Direksi masing-masing mendapat *widget* analitik yang berbeda dan relevan.
- Arsitektur *Drag-and-Drop Widget Flexible*: Manajer dapat men-*pin*, memindahkan, atau menyembunyikan panel chart sesuai preferensi operasional harian.
- **Modul Budget & Target Penjualan:** Admin dapat menyetel *Sales Target* sederhana per Cabang dan/atau per Sales Person dengan periode **Bulanan** atau **Tahunan**. Dashboard Sales menampilkan persentase pencapaian vs target secara *real-time*.

### G. Modul Administrasi, Keamanan Inti & Setup Sistem
- **Opening Balance (Saldo Awal / Cut-Off):** Formulir impor massal untuk menyuntikkan saldo awal: Stok Fisik + Nilai Modal Barang (HPP), Sisa Hutang AP per Vendor, dan Sisa Piutang AR per Klien — tanpa perlu membuat dokumen transaksi bodong.
- **Granular Page-Level Permissions (Matriks Hak Akses):** Hak akses dikonfigurasi melalui Matriks Role-Permission. Setiap Role memiliki kombinasi izin yang dapat disetel secara granular: **Lihat (View)**, **Buat (Create)**, **Edit**, **Void/Batal**, **Hapus (Delete)**, dan **Ekspor (Export)**. Izin berlaku sampai level elemen UI — tombol action disembunyikan secara sistem bagi Role yang tidak memiliki izin terkait.
- **Approval Delegation / Proxy Authority:** User dengan hak Approval dapat mendelegasikan wewenang persetujuannya secara sementara kepada User lain dalam rentang tanggal tertentu. Delegasi tercatat di Audit Trail dan otomatis hangus setelah periode berakhir.
  - Jika masa Delegasi berakhir sementara masih ada dokumen dalam status *Pending Approval* yang diarahkan ke delegatee, sistem secara otomatis **mengembalikan routing dokumen ke approver asli** dan mengirim notifikasi kepada keduanya.
- **Sistem Approval Berjenjang (In-App):** Dokumen yang memerlukan persetujuan (PO, SO, Stock Adjustment, dll) mengalir melalui rantai approval berbasis aplikasi. Konfigurasi mencakup: siapa approver per level, dan pengaturan batas waktu SLA respons. Jika approver tidak merespons dalam batas waktu yang dikonfigurasi, sistem mengirim notifikasi pengingat ke approver bersangkutan. Jika tetap tidak ada respons, eskalasi otomatis dikirimkan ke SuperAdmin dan alert muncul di Dashboard untuk ditindaklanjuti.
  - Jika **Approval Delegation aktif** saat SLA terlampaui, eskalasi dikirim berdasarkan siapa yang saat ini memegang wewenang approval (delegatee aktif), bukan approver asli — kecuali delegasi sudah berakhir pada saat eskalasi terjadi.
- **Concurrent Edit Protection:** Jika sebuah dokumen sedang dibuka dalam mode *edit* oleh User A, sistem menampilkan peringatan kepada User B: *"Dokumen ini sedang diedit oleh [Nama User] sejak [Waktu]. Anda hanya dapat melihat versi saat ini."* Melindungi dari kondisi *race condition* data tertimpa secara diam-diam.
- **Transaction Document Attachment (Lampiran Dokumen Pendukung):**
  - Setiap dokumen transaksi (SO, SI, PO, GR, PI, Payment, dll) dapat dilampiri satu atau lebih file pendukung dalam format PDF, JPG, PNG, atau Excel.
  - Contoh penggunaan: Faktur Pajak dari Supplier dilampirkan ke Purchase Invoice; Bukti Potong PPh dilampirkan ke Payment; Surat Jalan fisik di-scan dan dilampirkan ke Delivery Order.
  - File tersimpan aman di cloud storage dan dapat diakses kembali kapan saja dari halaman detail transaksi, mendukung kebutuhan audit dan compliance perpajakan.
- **System Audit Trail:** Setiap aksi (*Create, Edit, Delete, Print, Export, Login, Delegation*) direkam permanen: Timestamp, User, IP Address, Menu, dan nilai *Before/After* per kolom yang diubah.
- **Bot Alarm Multikanal (Opt-In):** Notifikasi anomali sistem (Deviasi stok besar, Approval tertunda, Invoice overdue) dikirim ke: **Email (Gratis)**, **Telegram Bot (Gratis)**, atau **WhatsApp API (Berbayar)**. Setiap kanal dapat diaktifkan/dinonaktifkan secara mandiri.

---

## 4. Roadmap Eksekusi (Development Phases)

### FASE 1 — Core SCM Engine (MVP Layak Operasional)
Fondasi wajib agar bisnis bisa berjalan & bertransaksi:
- Struktur Multi-Branch/Warehouse + RBAC & Data Assignment
- Master Data: Item (Serial/Batch), CoA, Auto-Numbering, Mitra Bisnis, Pricelist, Sales Person, Terminal POS, Payment Method/Channel, Embalase Rule
- Alur Pembelian (PO → GR → PI) & Penjualan (SQ → SO → DO → SI)
- Inventory FIFO + Stock Adjustment + Stock Opname + Daily Snapshot
- Dual-Taxation Engine (PPN + PPh) + Date-Effective Tax Timeline
- Customer Wallet / Deposit & Credit Limit Blocker
- Komisi Salesman, Konsinyasi, Auto-Embalage
- Split-Tender Payment (Full Multi-Source Settlement: Cash + Bank + Deposit + Giro) + Payment Channel Setting (EDC/QRIS/E-Wallet, MDR, Surcharge)
- Job Costing / Production Assembly BOM
- Min/Max Stock & Reorder Point per Item per Gudang
- Konsinyasi Stok Terpisah (Off-Balance Consignment Book)
- Approval Delegation / Proxy Authority
- Document Template Engine (Kustomisasi Print Invoice/PO/DO)
- Transaction Document Attachment (Lampiran Bukti Pendukung per Transaksi)
- Audit Trail, Opening Balance, Period Locking
- Report Center (Background Export Excel/PDF — Queue & Download)
- Bot Alarm Multikanal (Email / Telegram / WhatsApp)
- API Sinkronisasi Terminal POS (Pilar 3)

### FASE 2 — Advanced Finance & Smart Automations
Fitur penguat kenyamanan Akuntan & Manajemen:
- Bank Reconciliation Engine (Matching Mutasi + MDR Auto-Absorb)
- Giro Mundur + Bounced Check Handler
- R.M.A Pending Resolution (Retur Menggantung)
- Payment on Account / Unallocated Payment (Penampung Bayar Tanpa Keterangan Invoice)
- E-Faktur / Coretax DJP API Integration (Pembuatan & Pelaporan Faktur Pajak)
- Budget & Sales Target per Cabang/Salesman
- Shipping Cost Management (In/Out)

- Drag-and-Drop Dashboard Widget Configurator

### FASE 3 — Enterprise & International Expansion
Fitur untuk skala Enterprise dan ekspansi lintas batas:
- Multi-Currency Engine (Invoice USD/EUR + Kurs Harian + Selisih Kurs / Forex Gain-Loss)
- Multi-Company / Intercompany Consolidation
- Advanced BI & Custom Report Builder
