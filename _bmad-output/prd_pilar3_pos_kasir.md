# PRD - Pilar 3: Aplikasi Kasir Desktop (POS)

## 1. Ringkasan Eksekutif
**Pilar 3** adalah "Ujung Tombak Toko" — aplikasi kasir yang digunakan langsung oleh kasir di lantai penjualan. Dibangun dengan arsitektur **Offline-First**: transaksi tetap berjalan 100% meskipun koneksi internet terputus. Sinkronisasi data dilakukan secara periodik (Pull master data dari ERP, Push transaksi ke ERP).

Aplikasi ini dirancang untuk kecepatan dan kesederhanaan — antarmuka kasir harus bisa dioperasikan dengan cepat, minimalis gangguan, dan tahan terhadap kondisi jaringan yang tidak stabil.

---

## 2. Target Pengguna (Personas)
1. **Kasir (Frontline Operator):** Pengguna utama. Fokus pada kecepatan transaksi, tidak perlu memahami sistem akuntansi di baliknya.
2. **Supervisor / Kepala Kasir:** Berwenang membuka/menutup sesi kasir, meng-override harga tertentu, melihat ringkasan penjualan shift, dan melakukan void transaksi.
3. **Teknisi / IT Toko:** Bertanggung jawab atas konfigurasi awal terminal, pengaturan printer, dan sinkronisasi manual jika diperlukan.

---

## 3. Arsitektur Sistem POS — Dua Lapis (API + Thin Client)

POS dibangun dalam **dua lapisan terpisah** dengan prinsip: *semua logika bisnis ada di API, UI hanya menampilkan dan meneruskan aksi pengguna.*

### Lapisan 1 — POS API (Logic Layer / Hub Lokal)
- **Peran:** Seluruh logika bisnis POS berjalan di sini — tidak ada satu pun kalkulasi di sisi UI.
- **Lokasi:** Berjalan sebagai *background service* di mesin server lokal toko (Mode Multi-Terminal) atau di mesin kasir yang sama (Mode Standalone).
- **Tech Stack:** .NET Web API — konsisten dengan Pilar 2 (ERP backend).
- **Expose:** REST API di port lokal, contoh `http://localhost:5100` atau `http://192.168.1.x:5100`.
- **Tanggung Jawab Penuh:**
  - Seluruh kalkulasi: harga, diskon, pajak, kembalian, poin
  - Manajemen Business Date, EOD, dan sesi kasir
  - Manajemen stok lokal (FIFO, Batch, Serial Number)
  - Sync Engine: Pull dari Cloud ERP & Push transaksi ke Cloud ERP
  - Manajemen outbox queue transaksi
  - Validasi PIN (Kasir & Supervisor)
  - Manajemen print job (kirim perintah cetak ke printer lokal)
  - Penyimpanan seluruh data ke SQLite/database lokal
- **Update Terpusat:** POS API memeriksa versi terbaru dari Cloud ERP saat terhubung internet. **Update cukup dilakukan sekali di satu mesin server** — semua terminal langsung menggunakan versi terbaru tanpa tindakan apapun di sisi terminal.

### Lapisan 2 — POS UI (Thin Client)
- **Peran:** Hanya merender antarmuka dan meneruskan aksi pengguna ke POS API. **Tidak menyimpan data. Tidak ada logika bisnis.**
- **Teknologi:** Aplikasi web (Vue.js / PWA) yang dibuka melalui browser, atau dibungkus ringan sebagai desktop app (Electron shell) jika diperlukan shortcut/kiosk mode.
- **Cara Akses:** Kasir membuka browser → arahkan ke URL POS API lokal. **Tidak perlu instalasi apapun** di setiap PC kasir.
- **Update UI:** Karena berbasis web, perubahan tampilan otomatis aktif setelah POS API diperbarui — tanpa remote, tanpa installer di setiap mesin.

### Mode Deployment

#### Mode A — Standalone (1 Mesin)
- POS API dan POS UI berjalan di mesin yang sama.
- API melayani di `localhost`; UI mengakses `http://localhost:5100`.
- Cocok untuk toko kecil dengan satu kasir atau antrean tunggal.
- Sinkronisasi ke Cloud ERP dilakukan oleh API secara periodik.

#### Mode B — Client-Server Lokal (Multi-Terminal)
- POS API berjalan di satu mesin server lokal *dedicated* di jaringan LAN toko.
- Semua terminal kasir cukup membuka browser → arahkan ke IP server lokal (contoh: `http://192.168.1.100:5100`).
- Data antar-kasir otomatis konsisten karena semua berbagi satu API yang sama.
- Server lokal menjadi satu-satunya hub sinkronisasi ke Cloud ERP.
- **Keunggulan Utama:** Update POS API di server lokal = semua terminal langsung ter-update tanpa perlu remote ke satu pun PC kasir.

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
  - **Guard — Sesi Masih Aktif (Mode Client-Server):** EOD diblokir jika masih ada sesi kasir yang terbuka di terminal manapun untuk Business Date tersebut. Supervisor melihat daftar terminal yang masih aktif sebelum EOD dapat dikonfirmasi.
- **Mode Toko 24 Jam (Configurable Business Day Cutoff):**
  - Untuk toko yang beroperasi 24 jam, sistem mendukung **Business Day Cutoff Time** yang dikonfigurasi per terminal/toko di Backoffice ERP.
  - *Contoh konfigurasi:* Cutoff = 06:00 → Hari bisnis berjalan dari 06:00 sampai 05:59 hari berikutnya.
  - Definisi boundary cutoff bersifat **inklusif ke kanan**: shift yang dibuka tepat pada detik cutoff (`>= cutoff_time`) masuk Business Date berikutnya. Ini mencegah ambiguitas pada boundary condition 05:59:59 vs 06:00:00.
  - Shift yang dibuka *sebelum* cutoff → Business Date = hari ini. Shift yang dibuka *pada atau setelah* cutoff → Business Date = hari berikutnya.
  - *Contoh:* Cutoff = 06:00, shift malam dibuka pukul 22:00 Jan 1 → Business Date = Jan 1. Shift pagi berikutnya dibuka pukul 06:00 Jan 2 → Business Date = Jan 2.
  - Untuk toko reguler (non-24-jam), cutoff default = 00:00 (tengah malam).
  - EOD untuk toko 24 jam dapat dikonfigurasi untuk berjalan **otomatis (Auto-EOD)** pada jam cutoff, atau tetap manual — dipilih per toko.
  - **Guard — Auto-EOD saat Sesi Aktif:** Jika Auto-EOD terpicu pada jam cutoff namun masih ada sesi kasir yang terbuka, Auto-EOD **ditunda** dan dicoba ulang setiap 5 menit. Supervisor menerima notifikasi untuk segera menutup sesi yang masih aktif.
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
- **Customer Deposit (Wallet):** Jika pelanggan terdaftar memiliki saldo deposit di sistem, kasir dapat menggunakannya sebagai metode pembayaran. **Guard — Saldo Kurang di Split-Tender:** Saldo wallet divalidasi sebelum keseluruhan split-tender dikonfirmasi. Jika saldo tidak mencukupi untuk porsi wallet yang diinput, sistem memblokir konfirmasi dan meminta kasir menyesuaikan nominal wallet atau mengganti dengan metode lain.

### D. Modul Pembayaran (Payment)
- **Multi-Metode Bayar (Split-Tender):** Satu transaksi dapat dibayar dengan kombinasi bebas:
  - **Tunai (Cash):** Sistem menghitung kembalian otomatis. Kasir input nominal yang diterima.
  - **Kartu Debit/Kredit (EDC):** Input nominal + nomor referensi EDC.
  - **QRIS / E-Wallet:** Tampilkan QR code dari printer/layar; konfirmasi pembayaran manual oleh kasir (tanpa integrasi payment gateway real-time di POS — konfirmasi dilakukan oleh kasir secara visual). **Guard — Konfirmasi QRIS Nominal Besar:** Untuk transaksi di atas nominal yang dikonfigurasi (contoh: Rp 500.000), konfirmasi QRIS manual memerlukan tambahan **PIN Supervisor** sebagai second-check, guna mencegah kasir mengkonfirmasi pembayaran yang sebenarnya belum terjadi.
  - **Customer Deposit/Wallet:** Auto-deduct dari saldo wallet pelanggan yang dipilih.
  - **Voucher/Kupon:** Input kode voucher; sistem memvalidasi dari database lokal dan memotong nilainya.
- **Kembalian (Change):** Ditampilkan besar di layar kasir setelah pembayaran tunai dikonfirmasi.
- **Transaksi Kredit (Piutang):** Untuk pelanggan terdaftar dengan akses kredit yang sudah disetujui di ERP. POS memvalidasi sisa Credit Limit dari data lokal terakhir yang tersinkronisasi (bersifat *indikatif*). Transaksi kredit di POS memerlukan konfirmasi PIN Supervisor. **Guard — Credit Limit Stale:** Jika data lokal stale dan limit ternyata sudah habis di ERP, ERP menolak saat Push dan transaksi masuk status *Error*. Supervisor harus menghubungi pelanggan untuk penyelesaian (pembayaran tunai atau pembatalan).

### E. Struk & Cetak Dokumen
- **Struk Penjualan:** Format dikonfigurasi via Document Template Engine (dari Pilar 2 ERP). Mendukung:
  - Thermal printer (58mm & 80mm).
  - Print ulang struk terakhir (tombol *Reprint Last Receipt*).
  - Cetak ke PDF (untuk struk digital / WhatsApp).
- **Struk Digital:** Opsional kirim struk ke WhatsApp/Email pelanggan langsung dari POS.
- **Laporan Shift:** Dicetak saat Close Shift — ringkasan total per metode bayar, void count, penjualan bersih, selisih kas.

### F. Sinkronisasi Data (Real-Time Event-Driven Sync Engine)

Arsitektur sinkronisasi dirancang untuk akurasi data setinggi mungkin saat online, dengan degradasi *graceful* saat offline.

#### F.1 — Outbound: POS → Cloud ERP (Transaction Push, Near Real-time)
- Setiap transaksi yang selesai (struk tercetak) **langsung dimasukkan ke outbox queue lokal** dan segera di-Push ke Cloud ERP — tidak menunggu interval periodik.
- **Saat online:** Push terjadi dalam hitungan detik setelah transaksi selesai → stok di Cloud ERP diperbarui hampir instan.
- **Saat offline:** Transaksi tetap tersimpan di outbox queue lokal dan di-Push secara batch saat koneksi pulih.
- Status setiap item di outbox: *Queued → Sending → Confirmed* (ERP berhasil proses) atau *Error* (ERP tolak, butuh intervensi Supervisor).
- **Konflik Stok:** Jika ERP menolak transaksi karena stok tidak mencukupi (terjadi saat window offline atau transaksi bersamaan lintas terminal), transaksi berstatus *Error* dan Supervisor menerima notifikasi untuk resolusi manual (void di POS atau adjustment di ERP).
- **Guard — API Crash saat *Sending*:** Jika POS API crash/restart saat ada item outbox berstatus *Sending*, pada restart API memeriksa status setiap item tersebut ke ERP. Jika ERP sudah punya record → status diubah *Confirmed*. Jika tidak ada record di ERP → Push ulang menggunakan UUID transaksi yang sama (idempotent — ERP menolak duplikat berdasarkan UUID).
- **Guard — Outbox Queue Besar (Post-Offline):** Setelah koneksi pulih dari offline yang panjang, sistem menampilkan estimasi waktu drain di status bar UI. Push dilakukan secara berurutan dengan rate limit yang dapat dikonfigurasi agar tidak membebani ERP dengan burst request.
- **Guard — Error SLA Escalation:** Transaksi berstatus *Error* yang tidak diselesaikan dalam durasi yang dikonfigurasi (default: 4 jam) secara otomatis di-eskalasi ke dashboard Backoffice ERP sebagai alert dan tampil sebagai notifikasi di panel Supervisor POS.

#### F.2 — Inbound: Cloud ERP → POS (Event-Driven, Tanpa Polling)
- Cloud ERP mempublikasikan **event** ke Message Queue server setiap kali ada perubahan data yang relevan bagi POS.
- POS API berjalan sebagai **consumer** yang berlangganan (*subscribe*) ke event-event tersebut secara persisten.
- Saat event diterima, POS API langsung memperbarui data lokal (SQLite) — tanpa polling, tanpa Pull periodik.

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
- Consumer berhenti menerima event; outbox Push menumpuk di lokal.
- **POS tetap beroperasi penuh** menggunakan data lokal terakhir yang valid.
- Stok diperbarui lokal berdasarkan transaksi berjalan — bersifat *best-effort*: bisa tidak akurat jika terminal lain juga menjual item yang sama secara bersamaan saat offline.
- Status koneksi & timestamp data terakhir tampil permanen di status bar kasir.
- Saat koneksi pulih: outbox Push yang menumpuk langsung dikirim berurutan → ERP memproses → event `stock.updated` dikirim kembali ke semua terminal yang online.

#### F.4 — Nomor Transaksi
- **Saat online:** Nomor dokumen resmi (sesuai format Auto-Numbering ERP) dapat diterbitkan synchronous saat konfirmasi Push.
- **Saat offline:** POS menggunakan nomor sementara unik per terminal (contoh: `POS-JKT1-T3-20250417-0001`). Setelah Push dikonfirmasi, nomor resmi direkam di log lokal sebagai referensi audit.
- **Guard — Retur/Void dengan Nomor Sementara:** Retur atau void yang mereferensi nomor transaksi sementara (belum mendapat nomor ERP) tetap diizinkan secara lokal — POS API mencari transaksi berdasarkan UUID internal di SQLite. Saat Push ke ERP, ERP melakukan mapping nomor sementara ke nomor resmi berdasarkan UUID dalam audit log.

### G. Konfigurasi Terminal & Pengaturan
- **First-Run Setup Wizard (Saat Pertama Kali Dibuka):**
  Saat Flutter app pertama kali dibuka, user diarahkan ke wizard konfigurasi:
  > *"Bagaimana konfigurasi kasir di toko Anda?"*
  - **○ Kasir Tunggal** — Satu kasir, satu mesin. POS API berjalan di mesin yang sama (*Managed Process Mode*). Tidak perlu konfigurasi jaringan.
  - **○ Beberapa Kasir Independen** — Masing-masing kasir punya API sendiri. *(Peringatan: stok tidak sinkron antar kasir saat offline bersamaan. Cocok untuk stok berlimpah atau kasir yang tidak saling berbagi antrean.)*
  - **○ Beberapa Kasir Terhubung (Client-Server)** — Semua kasir berbagi satu POS API di server lokal. Input IP Server: `[____________]`. Stok real-time, antrean bersama, EOD terpusat.
  Pilihan ini menentukan ke mana Flutter app terhubung (`localhost` atau IP jaringan) dan apakah POS API di-spawn secara lokal atau tidak.
  - **Guard — Koneksi IP Tidak Terjangkau:** Untuk pilihan Client-Server, wizard menguji konektivitas ke IP:port yang diinput sebelum wizard dapat diselesaikan. Jika tidak dapat dijangkau, wizard menampilkan error jelas dan meminta user retry atau beralih ke mode lain.
  - **Guard — Re-Run Wizard saat Sesi Aktif:** Setup Wizard tidak dapat dijalankan ulang (reset konfigurasi) jika ada sesi kasir yang masih aktif di terminal manapun. Sistem memblokir dan meminta Close Shift + EOD diselesaikan terlebih dahulu.
- **Pendaftaran Terminal:** Setiap terminal kasir didaftarkan di Backoffice ERP (Master Terminal POS) dengan kode terminal unik. Konfigurasi initial dilakukan dengan scan QR code dari ERP atau input manual kode aktivasi — dikerjakan sekali oleh IT Toko di mesin POS API, bukan di setiap PC kasir.
- **Deployment & Update Terpusat (Zero-Touch Terminal Update):**
  - Seluruh pembaruan logika bisnis dilakukan di **POS API server** saja — tidak perlu remote, tidak perlu instalasi ulang di setiap PC kasir.
  - POS API memeriksa versi terbaru dari Cloud ERP saat terhubung internet. *Auto-Update* dapat dikonfigurasi berjalan otomatis di luar jam operasional (contoh: pukul 03:00), atau dipicu manual oleh IT Toko dari panel remote.
  - Setelah POS API berhasil diperbarui, semua terminal Flutter otomatis menggunakan versi terbaru saat restart — tanpa tindakan apapun di sisi terminal.
  - Jika update gagal, POS API otomatis rollback ke versi sebelumnya sehingga operasional toko tidak terganggu.
  - **Guard — Update saat Sesi Aktif:** Auto-Update diblokir jika ada sesi kasir yang masih terbuka di terminal manapun. Update dijadwalkan ulang ke window non-operasional berikutnya secara otomatis. Jika IT memaksa update manual (override), sistem menampilkan daftar sesi aktif dan meminta konfirmasi eksplisit bahwa sesi akan diinterupsi sebelum API direstart.
- **Printer Setup:** Konfigurasi printer thermal (USB/Network/Bluetooth) dilakukan di sisi POS API server — printer tidak perlu terhubung ke masing-masing terminal kasir. API yang mengelola print job dan mengirimkan ke printer yang tepat.
- **Tampilan Pelanggan (Customer Display):** Dukungan layar kedua (second display / monitor) yang menampilkan item yang ditambahkan, total, dan animasi setelah pembayaran — opsional.
- **Mode Kiosk:** Mengunci Flutter app agar tidak bisa berpindah keluar tanpa PIN Admin.
- **Backup Lokal Otomatis:** POS API melakukan backup database SQLite lokal secara otomatis setiap hari ke folder yang dikonfigurasi (local path atau NAS).

### H. Laporan Lokal (On-Device Reports)
- Laporan berikut tersedia langsung di POS tanpa perlu koneksi:
  - **Ringkasan Penjualan Hari Ini** (per item, per kasir, per metode bayar) — dikelompokkan berdasarkan Business Date, bukan kalender.
  - **Riwayat Transaksi Shift Berjalan** — dapat di-drill-down ke detail per transaksi.
  - **Status Antrian Sync** — daftar transaksi Pending/Error yang belum berhasil di-Push.
  - **Log Buka/Tutup Laci** — untuk keperluan audit kas fisik.

### I. Retur & Refund di POS (Cash & Carry Return)
- **Retur Berdasarkan Struk (Return with Receipt):**
  - Kasir mencari transaksi original melalui: scan barcode struk (jika struk memiliki QR/barcode), input manual nomor transaksi, atau cari berdasarkan tanggal + nama pelanggan dari riwayat lokal.
  - **Guard — Pencarian via Nomor Sementara:** Pencarian menggunakan nomor sementara POS (belum dikonfirmasi ERP) tetap didukung — POS API mencari berdasarkan UUID transaksi di SQLite lokal.
  - Sistem menampilkan detail item transaksi original. Kasir memilih item mana yang dikembalikan dan jumlahnya (*full return* atau *partial return*).
  - **Guard — Qty Melebihi Sisa:** Sistem melacak `returned_qty` per baris item. Validasi wajib: `qty_retur_baru ≤ (qty_original − qty_sudah_diretur)`. Jika dilanggar, sistem memblokir dan menampilkan sisa qty yang masih dapat diretur.
  - Sistem menghitung nilai refund mengikuti **harga dan tarif pajak dari transaksi original** *(RMA Tax Legacy)* — bukan harga/tarif saat ini.
- **Retur Tanpa Struk (Return without Receipt):**
  - Memerlukan **PIN Supervisor** wajib.
  - Kasir memilih item dari daftar master item lokal, input qty dan harga return secara manual.
  - Harga refund divalidasi — tidak boleh melebihi harga jual normal item tersebut di pricelist aktif.
  - Supervisor wajib mengisi alasan retur; tercatat di Audit Trail.
- **Metode Refund yang Didukung:**
  - **(1) Refund Tunai (Cash):** Uang dikembalikan dari laci kasir. **Default untuk Cash & Carry.** Laci terbuka otomatis. Nilai refund masuk sebagai pengeluaran kas di laporan shift.
  - **(2) Kredit ke Customer Wallet:** Nilai refund dikreditkan ke saldo Customer Wallet pelanggan terdaftar. Sinkronisasi ke ERP saat Push berikutnya. **Guard — Wallet Retur Pending:** Saldo wallet hasil retur ditandai *Pending* di data lokal hingga ERP mengkonfirmasi Push via event `transaction.confirmed`. Saldo *Pending* **tidak dapat digunakan** untuk transaksi lain sebelum konfirmasi ERP diterima.
  - **(3) Tukar Barang (Exchange):** Barang retur diganti barang lain. Jika nilai barang baru lebih tinggi, pelanggan membayar selisih. Jika lebih rendah, selisih di-refund tunai atau ke Wallet. **Guard — Stok Exchange Stale:** Stok barang pengganti bersifat indikatif. Jika ERP menolak saat Push karena stok habis, transaksi masuk *Error*; Supervisor menawarkan barang pengganti alternatif atau refund tunai kepada pelanggan.
- **Aturan & Constraint Retur:**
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
3. **Pajak:** Perhitungan PPN & PPh mengikuti konfigurasi Tax Engine dari ERP. POS API tidak memiliki konfigurasi pajak sendiri.
4. **Pricelist & Promo:** Diperbarui secara event-driven — efektif di POS dalam detik setelah perubahan disimpan di ERP (saat online). Saat offline, POS menggunakan rule terakhir yang diterima.
5. **Offline Grace Period:** POS API dapat beroperasi tanpa koneksi ke Cloud ERP selama maksimum durasi yang dikonfigurasi (default: 24 jam). Setelah melampaui batas ini, POS API menampilkan peringatan keras ke UI dan memblokir transaksi baru hingga sync berhasil.
6. **UI adalah Stateless Thin Client (Flutter):** POS UI tidak menyimpan data apapun secara lokal. Jika Flutter app ditutup di tengah transaksi, state transaksi tetap aman di POS API.
7. **Single Source of Truth:** Seluruh state (stok lokal, antrian transaksi, sesi kasir, Business Date) ada di POS API — bukan di UI. Multi-Standalone independent di-manage masing-masing oleh API-nya sendiri; Client-Server berbagi satu API.

---

## 6. Roadmap Eksekusi (Development Phases)

### FASE 1 — Core POS (Transaksi Dasar Berjalan)
Fondasi agar kasir bisa bertransaksi penuh:
- Mode Standalone (SQLite)
- Buka/Tutup Sesi + Business Date + EOD
- Mode Toko 24 Jam (Configurable Business Day Cutoff)
- Layar Transaksi: Scan Barcode, Keranjang, Qty Edit
- Item Favorit / Shortcut Grid
- Pembayaran: Tunai, EDC, QRIS (konfirmasi manual), Customer Deposit
- Diskon otomatis dari Pricelist (Happy Hour, Member Tier, B1G1)
- Diskon Ad-Hoc dengan PIN Supervisor
- Void Item & Void Transaksi dengan PIN Supervisor
- Hold / Park Transaksi
- **Retur & Refund di POS** (dengan/tanpa struk, partial return, exchange, refund tunai)
- Cetak Struk Thermal (58mm & 80mm) + Struk Retur
- Sync Engine: Pull Master Data + Push Transaksi (periodik & manual)
- Penanganan transaksi offline + Nomor Transaksi sementara
- Registrasi Terminal via kode aktivasi dari ERP
- Member Search + Loyalty Point Redeem
- Item Serial Number wajib pilih S/N sebelum checkout

### FASE 2 — Advanced POS & Peripheral
- Mode Client-Server Lokal (multi-kasir dalam LAN)
- Customer Display (second monitor)
- Struk Digital (kirim ke WhatsApp/Email)
- Voucher/Kupon
- Transaksi Kredit dari POS (dengan PIN Supervisor)
- Laporan on-device yang lebih lengkap
- Mode Kiosk
- Backup lokal otomatis

### FASE 3 — Integrasi & Smart Features
- Integrasi Payment Gateway real-time (QRIS otomatis konfirmasi via API)
- AI Item Suggestion (rekomendasi upsell berdasarkan histori kasir)
- Computer Vision / AI OCR untuk scan item tanpa barcode
- Omnichannel: tampilkan pesanan online (marketplace) sebagai antrean di kasir
