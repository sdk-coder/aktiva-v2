# PRD - Pilar 3: Aplikasi Kasir Desktop (POS)

## 1. Ringkasan Eksekutif
**Pilar 3** adalah "Ujung Tombak Toko" — aplikasi kasir yang digunakan langsung oleh kasir di lantai penjualan. Dibangun dengan prinsip **Offline-First**: transaksi tetap berjalan meskipun koneksi internet terputus. Sinkronisasi data menggunakan pendekatan **event-driven** saat online, dengan fallback manual / periodic entry ketika dibutuhkan.

Aplikasi ini dirancang untuk kecepatan dan kesederhanaan — antarmuka kasir harus bisa dioperasikan dengan cepat, minimalis gangguan, dan tahan terhadap kondisi jaringan yang tidak stabil.

---

## 2. Target Pengguna (Personas)
1. **Kasir (Frontline Operator):** Pengguna utama. Fokus pada kecepatan transaksi, tidak perlu memahami sistem akuntansi di baliknya.
2. **Supervisor / Kepala Kasir:** Berwenang membuka/menutup sesi kasir, meng-override harga tertentu, melihat ringkasan penjualan shift, dan melakukan void transaksi.
3. **Teknisi / IT Toko:** Bertanggung jawab atas konfigurasi awal terminal, pengaturan printer, dan sinkronisasi manual jika diperlukan.

---

## 3. Konsep Sistem POS — Dua Lapis (API + Thin Client)

POS dibangun dalam **dua lapisan terpisah** dengan prinsip: *semua logika bisnis ada di API, UI hanya menampilkan dan meneruskan aksi pengguna.*

### Lapisan 1 — POS API (Logic Layer / Hub Lokal)
- **Peran:** Seluruh logika bisnis POS berjalan di sini — tidak ada satu pun kalkulasi bisnis di sisi UI.
- **Lokasi:** Berjalan di mesin kasir yang sama (Mode Standalone) atau di server lokal toko (Mode Server Lokal).
- **Tanggung Jawab Penuh:**
  - Seluruh kalkulasi: harga, diskon, pajak, kembalian, poin
  - Manajemen Business Date, EOD, dan sesi kasir
  - Manajemen stok lokal (FIFO, Batch, Serial Number)
  - Sync Engine event-driven dengan fallback manual / periodic entry
  - Manajemen outbox queue transaksi
  - Validasi PIN (Kasir & Supervisor)
  - Manajemen print job (kirim perintah cetak ke printer lokal)
  - Penyimpanan data operasional lokal
- **Update Terpusat:** POS API memeriksa versi terbaru dari Cloud ERP saat terhubung internet. **Update cukup dilakukan sekali di satu mesin server** — semua terminal langsung menggunakan versi terbaru tanpa tindakan apapun di sisi terminal.

### Lapisan 2 — POS UI (Thin Client)
- **Peran:** Merender antarmuka kasir dan meneruskan aksi pengguna ke POS API. UI tidak menjalankan kalkulasi bisnis.
- **Teknologi:** Flutter App sebagai aplikasi kasir.
- **Penyimpanan Lokal UI:** Flutter App boleh menyimpan kebutuhan teknis UI seperti IP server, informasi terminal, konfigurasi koneksi, cache aplikasi, dan data pendukung mode kiosk. Seluruh data transaksi dan logika bisnis tetap berada di POS API.
- **Update UI:** Mekanisme update aplikasi dibahas lebih lanjut pada fase arsitektur.

### Mode Deployment

#### Mode A — Standalone (1 Mesin)
- POS API dan POS UI berjalan di mesin yang sama.
- Flutter App terhubung ke POS API pada mesin yang sama.
- Cocok untuk toko kecil dengan satu kasir atau antrean tunggal.
- Sinkronisasi ke Cloud ERP dilakukan saat koneksi tersedia, dengan fallback manual / periodic entry ketika dibutuhkan.

#### Mode B — Server Lokal (Multi-Terminal)
- POS API berjalan di satu mesin server lokal di jaringan toko.
- Semua terminal kasir terhubung ke server lokal tersebut melalui Flutter App.
- Data antar-kasir otomatis konsisten karena semua berbagi satu API yang sama.
- Server lokal menjadi satu-satunya hub sinkronisasi ke Cloud ERP.
- **Keunggulan Utama:** Update POS API di server lokal = semua terminal menggunakan logika bisnis yang sama.
- **Trade-off:** Jika jaringan lokal atau server lokal lumpuh, terminal kasir tidak dapat berjualan sampai koneksi ke server lokal pulih.

Pemilihan Mode dikonfigurasi satu kali oleh IT Toko saat instalasi; tidak bisa diubah saat sesi kasir aktif.

---

## 4. Fitur Utama & Modul (Business Requirements)

### A. Manajemen Sesi Kasir (Shift Management)
- **Buka Sesi (Open Shift):** Kasir harus membuka sesi sebelum bisa bertransaksi. Input modal awal (*Opening Cash*) wajib diisi dan tercatat. Hanya satu sesi aktif yang diizinkan per terminal pada satu waktu. Jika sesi sebelumnya tidak ditutup dengan benar (contoh: API crash), POS API mendeteksi *orphan session* dan meminta Supervisor menutupnya secara manual sebelum sesi baru dapat dibuka.
- **Tutup Sesi (Close Shift):** Kasir menghitung uang fisik di laci, sistem menampilkan ringkasan: Total Penjualan, Total Pembayaran per metode, Selisih (*Over/Short*). Laporan sesi tercetak otomatis.
  - **Guard — Transaksi Parkir Aktif:** Close Shift diblokir jika masih ada transaksi berstatus *Parked*. Sistem menampilkan daftar dan memaksa penyelesaian (selesaikan atau batalkan) semua transaksi parkir sebelum shift dapat ditutup.
  - **Guard — Outbox Belum Selesai:** Jika ada item di outbox berstatus *Error* atau masih *Sending*, Close Shift menampilkan peringatan keras. Supervisor harus mengakui dan memicu retry sebelum shift dapat ditutup.
- **Sesi Jamak (Multi-Shift):** Satu terminal bisa digunakan oleh kasir berbeda dalam shift bergilir tanpa harus restart aplikasi.
- **Tanggal Bisnis (Business Date) & Sesi Lintas Hari:**
  - Setiap sesi kasir memiliki **Business Date** yang ditetapkan saat sesi *dibuka* — bukan berdasarkan jam kalender saat transaksi terjadi. Seluruh transaksi dalam satu sesi menggunakan Business Date ini sebagai tanggal pencatatan.
  - *Contoh:* Kasir buka sesi pukul 23:00 tanggal 1, tutup pukul 02:00 tanggal 2 → semua transaksi dalam sesi tersebut tercatat sebagai **Tanggal 1**.
  - Business Date tidak dapat diubah oleh kasir. Override Business Date hanya bisa dilakukan oleh Supervisor dengan PIN + alasan wajib, dan tercatat di Audit Trail.
  - Saat Close Shift, layar konfirmasi menampilkan Business Date yang akan digunakan untuk laporan shift, sehingga Supervisor bisa memverifikasi sebelum menutup.
- **End of Day / Closing of Day (EOD):**
  - EOD adalah proses administratif terpisah dari Close Shift, dijalankan oleh Supervisor/Manager setelah seluruh shift hari itu selesai.
  - Setelah EOD dikonfirmasi, tidak ada transaksi baru yang dapat dicatat dengan Business Date tersebut. Shift berikutnya yang dibuka akan otomatis menggunakan Business Date baru (hari bisnis berikutnya).
  - EOD meng-trigger Push Sync ke ERP dan membentuk cut-off harian yang menjadi acuan laporan penjualan per hari.
  - EOD **tidak** sama dengan penutupan toko fisik — toko bisa tetap beroperasi (shift baru dengan Business Date baru) sebelum EOD selesai diproses.
  - **Guard — Sesi Masih Aktif (Mode Server Lokal):** EOD diblokir jika masih ada sesi kasir yang terbuka di terminal manapun untuk Business Date tersebut. Supervisor melihat daftar terminal yang masih aktif sebelum EOD dapat dikonfirmasi.
  - **Reminder EOD:** Sistem memberikan pengingat EOD kepada Supervisor/Manager jika hari bisnis belum ditutup sesuai jadwal operasional. EOD otomatis tidak disediakan; konfirmasi EOD tetap dilakukan manual oleh petugas berwenang.
- **Mode Toko 24 Jam (Configurable Business Day Cutoff):**
  - Untuk toko yang beroperasi 24 jam, sistem mendukung **Business Day Cutoff Time** yang dikonfigurasi per terminal/toko di Backoffice ERP.
  - *Contoh konfigurasi:* Cutoff = 06:00 → Hari bisnis berjalan dari 06:00 sampai 05:59 hari berikutnya.
  - Definisi boundary cutoff bersifat **inklusif ke kanan**: shift yang dibuka tepat pada detik cutoff (`>= cutoff_time`) masuk Business Date berikutnya. Ini mencegah ambiguitas pada boundary condition 05:59:59 vs 06:00:00.
  - Shift yang dibuka *sebelum* cutoff → Business Date = hari ini. Shift yang dibuka *pada atau setelah* cutoff → Business Date = hari berikutnya.
  - *Contoh:* Cutoff = 06:00, shift malam dibuka pukul 22:00 Jan 1 → Business Date = Jan 1. Shift pagi berikutnya dibuka pukul 06:00 Jan 2 → Business Date = Jan 2.
  - Untuk toko reguler (non-24-jam), cutoff default = 00:00 (tengah malam).
- **Laci Uang (Cash Drawer):** Laci terbuka otomatis saat ada transaksi tunai atau *Petty Cash* keluar. Setiap pembukaan laci tercatat di log.
- **Petty Cash In/Out:** Kasir (dengan izin Supervisor) dapat mencatat penerimaan/pengeluaran kas kecil di luar transaksi penjualan, dengan alasan wajib. Tercatat di laporan shift.

### B. Antarmuka Penjualan (Sales Screen)
- **Layar Transaksi Utama:** Tampilan dua panel — *Item Search / Numpad* di kiri, *Keranjang Transaksi* di kanan.
- **Pencarian Barang Cepat:**
  - *Scan Barcode* (USB/Bluetooth barcode scanner) — pencarian instan.
  - *Ketik kode item atau nama* — autocomplete dari database lokal.
  - *Tombol Favorit (Shortcut Item):* Grid tombol item yang sering dijual dikonfigurasi oleh Supervisor, dapat dikelompokkan per kategori.
- **Penambahan Item ke Keranjang:**
  - Klik/scan langsung masuk keranjang dengan qty 1.
  - Input qty manual melalui numpad.
  - Item Jasa/Digital: tidak memotong stok, langsung masuk tanpa perlu memilih batch.
  - Item Serial Number: kasir wajib memilih/scan S/N spesifik sebelum item bisa dilanjutkan ke pembayaran. **Guard — S/N Konflik Lintas Terminal:** Jika S/N yang dipilih ternyata sudah terjual oleh terminal lain dalam window offline, ERP menolak saat Push dan transaksi masuk status *Error*. Supervisor harus mengganti S/N (jika stok ada) atau membatalkan transaksi.
  - Item Batch + Expiry Date: sistem otomatis mengambil batch FIFO yang tersedia; jika ada batch yang hampir expired, sistem memberikan saran kepada kasir. **Guard — Semua Batch Expired:** Jika seluruh batch yang tersedia sudah melewati tanggal expired, item diblokir dari keranjang dan kasir menerima peringatan jelas. Penjualan item expired hanya dapat diizinkan dengan PIN Supervisor + alasan wajib.
- **Diskon Per-Item & Diskon Total:**
  - Diskon otomatis dari Pricelist/Promo yang aktif (Happy Hour, Member tier, Beli 1 Gratis 1) diterapkan tanpa aksi kasir.
  - Jika ada lebih dari satu promo yang berlaku, prioritas dan kombinasi promo mengikuti konfigurasi promo pada ERP.
  - Diskon manual (Ad-Hoc): kasir dapat input diskon tambahan per item atau di level total — memerlukan PIN Supervisor jika melampaui batas yang dikonfigurasi.
- **Catatan Transaksi:** Kasir dapat menambahkan catatan bebas per item atau per transaksi keseluruhan.
- **Hold Transaksi (Park):** Kasir dapat "parkir" transaksi yang belum selesai dan membuka transaksi baru (contoh: pelanggan perlu ambil dompet). Maksimum N transaksi parkir (configurable). Transaksi parkir ter-hold selama durasi yang dikonfigurasi, lalu otomatis dibatalkan jika tidak dilanjutkan.
  - **Guard — Slot Parkir Penuh:** Jika batas maksimum slot parkir tercapai, aksi Park diblokir. Sistem menampilkan daftar transaksi parkir aktif; Supervisor harus menyelesaikan minimal satu sebelum slot baru tersedia.
  - **Guard — Transaksi Parkir Expired saat Dilanjutkan:** Jika kasir mencoba melanjutkan transaksi parkir yang sudah auto-expired, sistem menampilkan notifikasi kadaluarsa dan mempertahankan daftar item (tanpa reservasi stok) agar kasir dapat membuat ulang transaksi baru dengan mudah.
- **Void Item / Void Transaksi:**
  - Void Item: menghapus satu baris item dari keranjang — memerlukan PIN Supervisor.
  - Void Transaksi (setelah cetak struk): membatalkan transaksi yang sudah selesai — memerlukan PIN Supervisor + alasan wajib. Jurnal reversal terbentuk dan stok dikembalikan.
  - Transaksi yang sudah di-push ke Cloud ERP dan ada dalam Periode Akuntansi terkunci tidak dapat di-void dari POS — harus melalui Backoffice ERP.
  - **Guard — Void setelah Partial Return:** Void Transaksi diblokir jika sebagian item dari transaksi tersebut sudah diretur sebelumnya. Sistem hanya mengizinkan void atas item yang belum diretur, atau mengarahkan Supervisor ke Backoffice ERP untuk penyelesaian menyeluruh.
  - **Guard — Period-Lock Real-Time:** Pengecekan Periode Akuntansi terkunci dilakukan secara *real-time query ke ERP* pada saat void diminta — tidak boleh mengandalkan data periode yang di-cache lokal, karena ERP bisa mengunci periode tanpa event notifikasi ke POS.

### C. Manajemen Pelanggan di POS
- **Pencarian Pelanggan:** Cari berdasarkan nama, nomor HP, atau kode member — dari database lokal yang sudah ter-sinkronisasi.
- **Member & Loyalty Points:**
  - Pengenalan member otomatis menerapkan harga tier (Silver/Platinum) dan poin yang terakumulasi.
  - Poin dapat ditukarkan (*redeem*) sebagai potongan harga di transaksi berjalan. Saldo poin di POS bersifat *indikatif* (data lokal mungkin stale). ERP memvalidasi saldo final saat transaksi di-Push. Jika saldo tidak mencukupi (sudah terpakai di terminal lain), ERP menolak dan transaksi masuk *Error*; Supervisor menentukan apakah poin dikurangi atau diganti metode pembayaran lain.
  - Informasi saldo poin ditampilkan di layar kasir saat member dipilih.
- **Pelanggan Walk-In (Tanpa Akun):** Transaksi tetap berjalan tanpa perlu memilih pelanggan (default: pelanggan umum/anonim).
- **Customer Deposit (Wallet):** Jika pelanggan terdaftar memiliki saldo deposit di sistem, kasir dapat menggunakannya sebagai metode pembayaran saat POS dapat memvalidasi saldo ke ERP. **Guard — Deposit Saat Offline:** Jika terminal tidak dapat memvalidasi saldo deposit ke ERP, metode deposit/wallet tidak dapat digunakan, kecuali pada skenario Server Lokal yang masih memiliki validasi saldo terpusat sesuai aturan arsitektur. **Guard — Saldo Kurang di Split-Tender:** Saldo wallet divalidasi sebelum keseluruhan split-tender dikonfirmasi. Jika saldo tidak mencukupi untuk porsi wallet yang diinput, sistem memblokir konfirmasi dan meminta kasir menyesuaikan nominal wallet atau mengganti dengan metode lain.

### D. Modul Pembayaran (Payment)
- **Multi-Metode Bayar (Split-Tender):** Satu transaksi dapat dibayar dengan kombinasi bebas:
  - **Tunai (Cash):** Sistem menghitung kembalian otomatis. Kasir input nominal yang diterima.
  - **Kartu Debit/Kredit (EDC):** Input nominal + nomor referensi EDC.
  - **QRIS / E-Wallet:** Tampilkan QR code dari printer/layar; konfirmasi pembayaran manual oleh kasir (tanpa integrasi payment gateway real-time di POS — konfirmasi dilakukan oleh kasir secara visual). Kasir wajib mengambil foto sebagai bukti pembayaran sebelum transaksi dikonfirmasi. **Guard — Konfirmasi QRIS Nominal Besar:** Untuk transaksi di atas nominal yang dikonfigurasi (contoh: Rp 500.000), konfirmasi QRIS manual memerlukan tambahan **PIN Supervisor** sebagai second-check.
  - **Customer Deposit/Wallet:** Auto-deduct dari saldo wallet pelanggan yang dipilih hanya jika validasi saldo ke ERP tersedia.
  - **Voucher/Kupon:** Input kode voucher; sistem memvalidasi dari database lokal dan memotong nilainya.
- **Kembalian (Change):** Ditampilkan besar di layar kasir setelah pembayaran tunai dikonfirmasi.
- **Transaksi Kredit (Piutang):** Untuk pelanggan terdaftar dengan akses kredit yang sudah disetujui di ERP. POS memvalidasi sisa Credit Limit dari data lokal terakhir yang tersinkronisasi (bersifat *indikatif*). Transaksi kredit di POS memerlukan konfirmasi PIN Supervisor. **Guard — Credit Limit Stale:** Jika data lokal stale dan limit ternyata sudah habis di ERP, ERP menolak saat Push dan transaksi masuk status *Error*. Supervisor harus menghubungi pelanggan untuk penyelesaian (pembayaran tunai atau pembatalan).

### E. Struk & Cetak Dokumen
- **Struk Penjualan:** Format dikonfigurasi via Document Template Engine (dari Pilar 2 ERP). Mendukung:
  - Thermal printer (58mm & 80mm).
  - Printer LX / dot-matrix untuk toko yang masih menggunakan kertas rangkap atau format struk/invoice berbasis continuous form ukuran A5, baik per lembar sobek maupun continuous.
  - Print ulang struk terakhir (tombol *Reprint Last Receipt*).
  - Cetak ke PDF (untuk struk digital / WhatsApp).
- **Struk Digital:** Opsional kirim struk ke WhatsApp/Email pelanggan langsung dari POS.
- **Laporan Shift:** Dicetak saat Close Shift — ringkasan total per metode bayar, void count, penjualan bersih, selisih kas.
- **Status Print Job:** Setiap proses cetak memiliki status yang jelas, minimal: menunggu cetak, berhasil, gagal, dan reprint. Kegagalan seperti printer offline, kertas habis, atau printer macet harus terlihat oleh kasir/Supervisor. Reprint wajib tercatat dengan waktu, pengguna, alasan, dan referensi transaksi.

### F. Sinkronisasi Data (Event-Driven + Fallback)

Sinkronisasi dirancang untuk akurasi data setinggi mungkin saat online, dengan fallback manual / periodic entry saat kondisi jaringan atau integrasi tidak ideal.

#### F.1 — Outbound: POS → Cloud ERP (Transaction Push, Near Real-time)
- Setiap transaksi yang selesai **langsung dimasukkan ke outbox queue lokal** dan dikirim ke Cloud ERP saat koneksi tersedia.
- **Saat online:** Push terjadi dalam hitungan detik setelah transaksi selesai → stok di Cloud ERP diperbarui hampir instan.
- **Saat offline:** Transaksi tetap tersimpan di outbox queue lokal dan di-Push secara batch saat koneksi pulih.
- Status setiap item di outbox: *Queued → Sending → Confirmed* (ERP berhasil proses) atau *Error* (ERP tolak, butuh intervensi Supervisor).
- **Konflik Stok:** Jika ERP menolak transaksi karena stok tidak mencukupi (terjadi saat window offline atau transaksi bersamaan lintas terminal), transaksi berstatus *Error* dan Supervisor menerima notifikasi untuk resolusi manual (void di POS atau adjustment di ERP).
- **Guard — Gangguan saat Pengiriman:** Jika terjadi gangguan sistem saat transaksi sedang dikirim, POS wajib dapat memastikan apakah transaksi sudah diterima ERP atau perlu dikirim ulang tanpa membuat duplikasi.
- **Guard — Outbox Queue Besar (Post-Offline):** Setelah koneksi pulih dari offline yang panjang, sistem menampilkan estimasi waktu drain di status bar UI. Pengiriman dilakukan bertahap agar tidak membebani ERP.
- **Guard — Error SLA Escalation:** Transaksi berstatus *Error* yang tidak diselesaikan dalam durasi yang dikonfigurasi (default: 4 jam) secara otomatis di-eskalasi ke dashboard Backoffice ERP sebagai alert dan tampil sebagai notifikasi di panel Supervisor POS.

#### F.2 — Inbound: Cloud ERP → POS (Event-Driven)
- Cloud ERP mengirim event setiap kali ada perubahan data yang relevan bagi POS.
- Saat event diterima, POS API memperbarui data lokal.
- Jika event tidak dapat diterima, sistem menyediakan fallback manual / periodic entry agar data penting dapat diperbarui kembali.

| Event | Dipicu Saat | Yang Diperbarui di POS Lokal |
|---|---|---|
| `stock.updated` | GR masuk, Stock Adjustment, Transfer, atau konfirmasi transaksi POS lain | Saldo stok per item |
| `pricelist.updated` | Perubahan harga atau rule diskon di ERP | Harga jual & aturan diskon |
| `promo.activated` / `deactivated` | Happy Hour, B1G1, promo dinyalakan/dimatikan | Rule promo aktif |
| `member.updated` | Perubahan data member, saldo poin, saldo deposit | Data member lokal |
| `terminal.config.updated` | Konfigurasi terminal diubah di ERP | Setting terminal |
| `transaction.confirmed` | ERP berhasil memproses Push dari POS | Status outbox → *Confirmed* |
| `transaction.rejected` | ERP menolak Push (stok conflict, validasi gagal) | Status outbox → *Error*, notif Supervisor |

#### F.3 — Perilaku Saat Offline (Degradasi Graceful)
- POS berhenti menerima pembaruan dari Cloud ERP; outbox Push menumpuk di lokal.
- **POS tetap beroperasi penuh** menggunakan data lokal terakhir yang valid.
- Stok diperbarui lokal berdasarkan transaksi berjalan — bersifat *best-effort*: bisa tidak akurat jika terminal lain juga menjual item yang sama secara bersamaan saat offline.
- Status koneksi & timestamp data terakhir tampil permanen di status bar kasir.
- Saat koneksi pulih: outbox Push yang menumpuk langsung dikirim berurutan → ERP memproses → event `stock.updated` dikirim kembali ke semua terminal yang online.

#### F.4 — Nomor Transaksi
- **Saat online:** Nomor dokumen resmi (sesuai format Auto-Numbering ERP) dapat diterbitkan synchronous saat konfirmasi Push.
- **Saat offline:** POS menggunakan nomor sementara unik per terminal (contoh: `POS-JKT1-T3-20250417-0001`). Setelah Push dikonfirmasi, nomor resmi direkam di log lokal sebagai referensi audit.
- **Guard — Retur/Void dengan Nomor Sementara:** Retur atau void yang mereferensi nomor transaksi sementara (belum mendapat nomor ERP) tetap diizinkan secara lokal. Saat sinkronisasi berhasil, ERP menghubungkan nomor sementara tersebut dengan nomor resmi untuk kebutuhan audit.

### G. Konfigurasi Terminal & Pengaturan
- **First-Run Setup Wizard (Saat Pertama Kali Dibuka):**
  Saat Flutter app pertama kali dibuka, user diarahkan ke wizard konfigurasi:
  > *"Bagaimana konfigurasi kasir di toko Anda?"*
  - **○ Standalone** — Satu kasir, satu mesin. Setup dilakukan di PC tersebut, termasuk konfigurasi dasar data lokal, informasi terminal, dan printer yang digunakan.
  - **○ Server Lokal** — Beberapa kasir berbagi satu POS API di server lokal. Konfigurasi database, cabang, dan pengaturan pusat dilakukan di API server. Masing-masing PC kasir menyimpan informasi terminal, koneksi ke server lokal, dan pengaturan printer yang relevan.
  Pilihan ini menentukan ke mana Flutter App terhubung dan cara terminal didaftarkan.
  - **Guard — Server Lokal Tidak Terjangkau:** Untuk pilihan Server Lokal, wizard menguji konektivitas ke server sebelum wizard dapat diselesaikan. Jika tidak dapat dijangkau, wizard menampilkan error jelas dan meminta user retry atau beralih ke mode Standalone.
  - **Guard — Re-Run Wizard saat Sesi Aktif:** Setup Wizard tidak dapat dijalankan ulang (reset konfigurasi) jika ada sesi kasir yang masih aktif di terminal manapun. Sistem memblokir dan meminta Close Shift + EOD diselesaikan terlebih dahulu.
- **Pendaftaran Terminal:** Setiap terminal kasir didaftarkan di Backoffice ERP (Master Terminal POS) dengan kode terminal unik. Aktivasi dapat dilakukan dengan scan QR code dari ERP atau input manual kode aktivasi.
- **Deployment & Update Terpusat (Zero-Touch Terminal Update):**
  - Seluruh pembaruan logika bisnis dilakukan di **POS API server** saja — tidak perlu remote, tidak perlu instalasi ulang di setiap PC kasir.
  - POS API memeriksa versi terbaru dari Cloud ERP saat terhubung internet. *Auto-Update* dapat dikonfigurasi berjalan otomatis di luar jam operasional (contoh: pukul 03:00), atau dipicu manual oleh IT Toko dari panel remote.
  - Setelah POS API berhasil diperbarui, semua terminal Flutter otomatis menggunakan versi terbaru saat restart — tanpa tindakan apapun di sisi terminal.
  - Jika update gagal, POS API otomatis rollback ke versi sebelumnya sehingga operasional toko tidak terganggu.
  - **Guard — Update saat Sesi Aktif:** Auto-Update diblokir jika ada sesi kasir yang masih terbuka di terminal manapun. Update dijadwalkan ulang ke window non-operasional berikutnya secara otomatis. Jika IT memaksa update manual (override), sistem menampilkan daftar sesi aktif dan meminta konfirmasi eksplisit bahwa sesi akan diinterupsi sebelum API direstart.
- **Printer Setup:** Konfigurasi printer thermal dan printer LX/dot-matrix mendukung kebutuhan Standalone maupun Server Lokal. Detail koneksi printer dan routing print job dibahas pada fase arsitektur.
- **Tampilan Pelanggan (Customer Display):** Dukungan layar kedua (second display / monitor) yang menampilkan item yang ditambahkan, total, dan animasi setelah pembayaran — opsional.
- **Mode Kiosk:** Mengunci Flutter app agar tidak bisa berpindah keluar tanpa PIN Admin.
- **Backup & Restore Lokal:** Mode Standalone wajib memiliki fitur backup dan restore data lokal. Jika proses restore gagal, sistem meminta konfirmasi apakah pengguna ingin membentuk database baru dengan nama berbeda tanpa mengganti database lama.

### H. Laporan Lokal (On-Device Reports)
- Laporan berikut tersedia langsung di POS tanpa perlu koneksi:
  - **Ringkasan Penjualan Hari Ini** (per item, per kasir, per metode bayar) — dikelompokkan berdasarkan Business Date, bukan kalender.
  - **Riwayat Transaksi Shift Berjalan** — dapat di-drill-down ke detail per transaksi.
  - **Status Antrian Sync** — daftar transaksi Pending/Error yang belum berhasil di-Push.
  - **Log Buka/Tutup Laci** — untuk keperluan audit kas fisik.

### I. Retur & Refund di POS (Cash & Carry Return)
- **Retur Berdasarkan Struk (Return with Receipt):**
  - Kasir mencari transaksi original melalui: scan barcode struk (jika struk memiliki QR/barcode), input manual nomor transaksi, atau cari berdasarkan tanggal + nama pelanggan dari riwayat lokal.
  - **Guard — Pencarian via Nomor Sementara:** Pencarian menggunakan nomor sementara POS (belum dikonfirmasi ERP) tetap didukung melalui riwayat transaksi lokal.
  - Sistem menampilkan detail item transaksi original. Kasir memilih item mana yang dikembalikan dan jumlahnya (*full return* atau *partial return*).
  - **Guard — Qty Melebihi Sisa:** Sistem melacak `returned_qty` per baris item. Validasi wajib: `qty_retur_baru ≤ (qty_original − qty_sudah_diretur)`. Jika dilanggar, sistem memblokir dan menampilkan sisa qty yang masih dapat diretur.
  - Sistem menghitung nilai refund mengikuti **harga dan tarif pajak dari transaksi original** *(RMA Tax Legacy)* — bukan harga/tarif saat ini.
- **Metode Refund yang Didukung:**
  - **(1) Refund Tunai (Cash):** Uang dikembalikan dari laci kasir. **Default untuk Cash & Carry.** Laci terbuka otomatis. Nilai refund masuk sebagai pengeluaran kas di laporan shift.
  - **(2) Kredit ke Customer Wallet:** Nilai refund dikreditkan ke saldo Customer Wallet pelanggan terdaftar. Sinkronisasi ke ERP saat Push berikutnya. **Guard — Wallet Retur Pending:** Saldo wallet hasil retur ditandai *Pending* di data lokal hingga ERP mengkonfirmasi Push via event `transaction.confirmed`. Saldo *Pending* **tidak dapat digunakan** untuk transaksi lain sebelum konfirmasi ERP diterima.
  - **(3) Tukar Barang (Exchange):** Barang retur diganti barang lain. Jika nilai barang baru lebih tinggi, pelanggan membayar selisih. Jika lebih rendah, selisih di-refund tunai atau ke Wallet. **Guard — Stok Exchange Stale:** Stok barang pengganti bersifat indikatif. Jika ERP menolak saat Push karena stok habis, transaksi masuk *Error*; Supervisor menawarkan barang pengganti alternatif atau refund tunai kepada pelanggan.
- **Aturan & Constraint Retur:**
  - Retur hanya dapat dilakukan berdasarkan receipt/transaksi original yang ditemukan di riwayat POS. Retur tanpa receipt tidak didukung.
  - Untuk pelanggan umum/walk-in, kasir tetap harus mengambil transaksi dari receipt yang tersedia atau riwayat transaksi yang dapat dicocokkan.
  - Semua retur memerlukan **PIN Supervisor** tanpa terkecuali.
  - Total nilai retur tidak boleh melebihi nilai transaksi original.
  - Retur transaksi dari shift yang sudah di-EOD tetap dapat diproses; dicatat dengan Business Date shift berjalan (bukan Business Date transaksi original).
  - Retur transaksi yang sudah masuk Periode Akuntansi terkunci di ERP: retur tetap diproses di POS dan masuk antrian Push; ERP yang menangani posting jurnal ke periode yang benar.
  - Setiap retur menghasilkan **Struk Retur** yang dicetak — dapat juga dikirim secara digital.
- **Status Stok Barang Retur:**
  - Barang yang dikembalikan fisik **tidak langsung masuk kembali ke stok aktif POS**. Status barang retur = *Returned — Pending Inspection* dalam antrian Push ke ERP.
  - ERP (Backoffice, Pilar 2) yang memutuskan apakah barang layak masuk stok kembali atau diproses sebagai Stock Adjustment Waste — melalui alur RMA Pending Resolution.
  - Stok lokal di POS tidak berubah akibat retur hingga event `stock.updated` diterima dari ERP setelah resolusi.

---

## 5. Aturan Bisnis & Constraint Penting

1. **Transaksi POS = Cash & Carry:** Semua transaksi POS secara default adalah *Cash & Carry* (Auto-DO di-bypass). Tidak ada Sales Order atau Delivery Order manual dari POS.
2. **Akurasi Stok — Online vs Offline:**
   - **Saat online:** Stok diperbarui secara event-driven dalam hitungan detik setelah transaksi dari terminal manapun dikonfirmasi di Cloud ERP. Akurasi sangat tinggi; window divergensi hanya beberapa detik.
   - **Saat offline:** POS menggunakan data stok terakhir dan mengurangi berdasarkan transaksi lokal berjalan — bersifat *best-effort*. Bisa tidak akurat jika terminal lain juga menjual item yang sama secara bersamaan saat offline. Ini adalah trade-off yang diterima demi kemampuan operasional offline penuh.
3. **Pajak:** Pajak untuk transaksi POS dihitung di POS API berdasarkan aturan pajak yang berasal dari ERP. Ruang lingkup POS difokuskan pada barang; skenario pajak jasa yang lebih kompleks ditangani di ERP.
4. **Pricelist & Promo:** Diperbarui secara event-driven saat online. Saat offline, POS menggunakan rule terakhir yang diterima. Prioritas promo mengikuti konfigurasi ERP.
5. **Offline Tanpa Batas Operasional Tetap:** Kasir harus tetap dapat bertransaksi meskipun koneksi internet mati lama karena force majeure. Sistem boleh menampilkan peringatan keras, status offline, dan rekomendasi tindakan infrastruktur, tetapi tidak boleh memutus transaksi penjualan hanya karena internet belum pulih.
6. **Flutter App Thin Client:** Flutter App tidak menjalankan logika bisnis, tetapi boleh menyimpan konfigurasi UI/terminal seperti IP server, informasi terminal, cache aplikasi, dan kebutuhan mode kiosk.
7. **Single Source of Truth:** Seluruh state bisnis (stok lokal, antrian transaksi, sesi kasir, Business Date) ada di POS API — bukan di Flutter App. Pada Mode Server Lokal, semua terminal berbagi satu API. Jika jaringan lokal/server lokal lumpuh, terminal tidak dapat berjualan sampai koneksi ke server lokal pulih.

---

## 6. Roadmap Eksekusi (Development Phases)

### FASE 1 — Core POS (Transaksi Dasar Berjalan)
Fondasi agar kasir bisa bertransaksi penuh:
- Mode Standalone
- Buka/Tutup Sesi + Business Date + EOD
- Mode Toko 24 Jam (Configurable Business Day Cutoff)
- Layar Transaksi: Scan Barcode, Keranjang, Qty Edit
- Item Favorit / Shortcut Grid
- Pembayaran: Tunai, EDC, QRIS (konfirmasi manual + foto proof), Customer Deposit saat validasi tersedia
- Diskon otomatis dari Pricelist (Happy Hour, Member Tier, B1G1)
- Diskon Ad-Hoc dengan PIN Supervisor
- Void Item & Void Transaksi dengan PIN Supervisor
- Hold / Park Transaksi
- **Retur & Refund di POS** (berdasarkan receipt/transaksi original, partial return, exchange, refund tunai)
- Cetak Struk Thermal (58mm & 80mm) dan printer LX/dot-matrix + Struk Retur
- Sync Engine event-driven + fallback manual / periodic entry
- Penanganan transaksi offline + Nomor Transaksi sementara
- Registrasi Terminal via kode aktivasi dari ERP
- Member Search + Loyalty Point Redeem
- Item Serial Number wajib pilih S/N sebelum checkout

### FASE 2 — Advanced POS & Peripheral
- Mode Server Lokal (multi-kasir dalam LAN)
- Customer Display (second monitor)
- Struk Digital (kirim ke WhatsApp/Email)
- Voucher/Kupon
- Transaksi Kredit dari POS (dengan PIN Supervisor)
- Laporan on-device yang lebih lengkap
- Mode Kiosk
- Backup & restore lokal untuk Mode Standalone

### FASE 3 — Integrasi & Smart Features
- Integrasi Payment Gateway real-time (QRIS otomatis konfirmasi via API)
- AI Item Suggestion (rekomendasi upsell berdasarkan histori kasir)
- Computer Vision / AI OCR untuk scan item tanpa barcode
- Omnichannel: tampilkan pesanan online (marketplace) sebagai antrean di kasir
