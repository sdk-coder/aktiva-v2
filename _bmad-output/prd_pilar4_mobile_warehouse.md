# PRD - Pilar 4: Aplikasi Mobile Warehouse

## 1. Ringkasan Eksekutif
**Pilar 4** adalah aplikasi mobile untuk staf Gudang agar pekerjaan fisik di lapangan dapat dieksekusi langsung dari perangkat genggam. Fokus utama aplikasi ini adalah mempercepat proses *receiving*, *stock opname*, perpindahan stok, dan aktivitas picking/packing tanpa memaksa staf kembali ke komputer Backoffice.

Aplikasi ini dirancang sebagai alat pendataan operasional stok, bukan mesin transaksi. Seluruh dokumen sumber, approval, perubahan stok resmi, pricing, accounting, dan konfigurasi tetap berasal dari Web ERP Pilar 2, sementara Mobile Warehouse menjadi antarmuka input lapangan yang ringan dan cepat melalui scan barcode/kamera. Aplikasi ini ada karena pekerjaan gudang terjadi di rak, area receiving, dan lokasi fisik barang yang tidak praktis dikerjakan dari laptop.

---

## 2. Target Pengguna (Personas)
1. **Staf Gudang:** Pengguna utama. Melakukan penerimaan barang, scan item, hitung stok fisik, picking, packing, dan mutasi stok.
2. **Supervisor Gudang:** Mengawasi hasil scan, memvalidasi selisih besar, menyetujui koreksi tertentu, dan memantau pekerjaan tim gudang.
3. **Admin Inventory / Backoffice:** Menyiapkan dokumen sumber di ERP seperti PO, Transfer Request, Stock Opname Session, Picking List, dan meninjau hasil eksekusi mobile.
4. **Manager Cabang / Area:** Melihat ringkasan progress pekerjaan gudang dan anomali stok yang perlu perhatian.

---

## 3. Prinsip Produk & Batasan Scope
- **Mobile sebagai Data Capture Layer:** Mobile Warehouse hanya membantu input dan pendataan pekerjaan gudang. Perubahan stok resmi tetap terjadi melalui review/konfirmasi di Web ERP.
- **Non-Sales:** Aplikasi tidak membuat Sales Order, Sales Invoice, pembayaran, harga jual, promo, atau transaksi kasir.
- **Scan-First Online Experience:** Alur utama mengutamakan scan barcode, QR code, serial number, batch/lot, dan input kuantitas cepat. Saat scan, aplikasi wajib bertanya ke API Web ERP untuk validasi produk, status item, dan informasi stok terkait.
- **Warehouse Assignment:** User hanya dapat melihat dan mengeksekusi pekerjaan untuk Cabang/Gudang yang diberikan oleh RBAC dan Data Assignment di Web ERP.
- **Online Required untuk Validasi:** Mobile Warehouse harus online untuk pencarian/scan produk dan validasi stok ke API Web ERP. Draft lokal hanya boleh dipakai sebagai penampung input sementara untuk pekerjaan seperti Stock Opname atau Receiving, dan tidak boleh memengaruhi stok sampai dikirim ke Web ERP serta direview/diterima oleh Admin.

---

## 4. Fitur Utama & Modul (Business Requirements)

### A. Login, Device, dan Akses Gudang
- **Login User ERP:** Mobile menggunakan akun dan permission yang sama dengan Web ERP. Hak akses mengikuti role, Cabang, dan Gudang yang sudah dikonfigurasi.
- **Warehouse Context:** Setelah login, user memilih atau otomatis diarahkan ke Gudang yang menjadi assignment-nya. User multi-gudang dapat berpindah konteks sesuai izin.
- **Device Registration:** Perangkat mobile dapat didaftarkan sebagai perangkat kerja gudang untuk kebutuhan audit, keamanan, dan pembatasan akses.
- **Audit Trail:** Setiap aksi penting seperti scan, submit receiving, koreksi qty, konfirmasi opname, dan cancel task tercatat dengan User, perangkat, waktu, Gudang, dan dokumen sumber.

### B. Receiving Mobile (Penerimaan Barang dari Supplier)
- **Receiving Supplier Terpisah dari Transfer Gudang:** Penerimaan barang dari supplier dibedakan dari penerimaan transfer antar gudang. Receiving supplier dapat dimulai dari Purchase Order atau dibuat sebagai receiving langsung tanpa PO sesuai kebutuhan operasional.
- **Scan Item & Validasi Qty:** User scan barcode item, memasukkan qty diterima, dan sistem membandingkan dengan qty yang diharapkan.
- **Batch/Lot, Serial Number & Expiry Date:** Item yang wajib batch/serial mengikuti konfigurasi Master Item. Jika item memiliki `Has Expiry Date`, tanggal produksi dan tanggal kedaluwarsa wajib diisi sebelum penerimaan dapat disubmit.
- **Receiving Langsung Tanpa PO:** Mobile dapat membantu input receiving langsung tanpa PO. Karena tidak ada qty pembanding dari PO, proses ini tidak memiliki batasan over-receiving, tetapi hasil input tetap masuk ke Web ERP untuk review Admin sebelum stok resmi berubah.
- **Partial Receiving dari PO:** Sistem mendukung penerimaan sebagian dari PO. Sisa qty tetap terbuka di dokumen sumber sesuai aturan ERP.
- **Over-Receiving dari PO:** Jika receiving dimulai dari PO dan qty diterima melebihi qty PO, mobile menampilkan notifikasi/peringatan over-receiving. Input tidak ditolak; data tetap dapat disimpan sebagai transaksi receiving draft dan wajib direview oleh Admin di Web ERP sebelum berdampak ke stok resmi.
- **Foto/Lampiran Bukti:** User dapat melampirkan foto surat jalan, kondisi barang rusak, label kemasan, atau bukti penerimaan lain.
- **Barang Rusak Saat Terima:** Qty rusak dapat dicatat terpisah sebagai *Bad Stock*. Barang bad stock tidak masuk stok tersedia; secara konfigurasi dapat diarahkan ke gudang/lokasi khusus seperti Gudang Retur atau Gudang Bad Stock untuk review lanjutan di ERP.

### C. Stock Opname Mobile
- **Sesi Opname dari ERP:** Stock Opname Session dibuat di Web ERP, lalu muncul di mobile sesuai Gudang dan area yang ditugaskan.
- **Scan & Count:** User melakukan scan item/barcode/rak, memasukkan jumlah fisik, dan dapat menandai batch kedaluwarsa/rusak.
- **Blind Count Mode:** ERP dapat mengaktifkan mode hitung buta, sehingga staf tidak melihat qty sistem saat melakukan perhitungan fisik.
- **Multiple Counter:** Satu sesi opname dapat dibagi ke beberapa staf berdasarkan area/rak/kategori. Sistem mencegah area yang sama dihitung ganda tanpa izin Supervisor.
- **Variance Review:** Selisih stok ditampilkan untuk Supervisor/Admin Inventory di ERP sebelum diposting sebagai Stock Adjustment.
- **Resume Draft:** Hasil hitung yang belum selesai dapat disimpan sebagai draft dan dilanjutkan sebelum sesi ditutup.

### D. Mutasi, Putaway, dan Lokasi Stok
- **Transfer Gudang Terpisah dari Receiving Supplier:** Mobile mendukung input pengiriman dan penerimaan transfer antar Gudang/Cabang berdasarkan dokumen transfer yang dibuat di ERP. Proses ini tidak dicampur dengan receiving barang dari supplier.
- **Putaway:** Setelah receiving, staf dapat diarahkan untuk meletakkan barang ke lokasi/rak/bin tertentu jika tenant menggunakan manajemen lokasi.
- **Location/Bin Support:** Sistem mendukung scan lokasi/rak/bin secara opsional. Jika tenant belum memakai bin location, proses tetap berjalan di level Gudang.
- **In-Transit Visibility:** Barang yang sudah Transfer Out tetapi belum Transfer In berada dalam status *In-Transit* dan tidak tersedia untuk dijual/dipakai.
- **Partial Transfer Receipt:** Penerimaan transfer sebagian harus tercatat jelas; sisa barang tetap berstatus *In-Transit* sampai diterima, dibatalkan, atau diselesaikan melalui proses investigasi.

### E. Picking & Packing (Opsional)
- **Picking List dari ERP:** Picking dilakukan berdasarkan dokumen sumber seperti Sales Order, Delivery Order, Transfer Request, atau fulfillment task yang dibuat di ERP.
- **Scan-to-Pick:** User scan item, serial/batch, dan qty. Sistem memvalidasi barang yang diambil sesuai picking list.
- **Substitution Policy:** Penggantian item/batch hanya boleh dilakukan jika aturan ERP mengizinkan dan tercatat di audit trail.
- **Packing Check:** Setelah picking, user dapat melakukan packing verification dengan scan ulang item sebelum paket dianggap siap kirim.
- **Short Pick Handling:** Jika stok fisik tidak cukup, user dapat menandai short pick dengan alasan. Penyelesaian lanjut dilakukan di ERP.

### F. Barcode, Kamera, dan Label
- **Barcode Scanner & Kamera:** Aplikasi mendukung scan melalui kamera perangkat dan scanner eksternal Bluetooth bila tersedia.
- **Multi-Identifier Item:** Satu item dapat dikenali melalui SKU, barcode supplier, barcode internal, serial number, atau QR label gudang.
- **Label Print Request:** Mobile dapat meminta cetak label barcode/QR melalui printer yang dikonfigurasi di ERP atau workstation gudang.
- **Unknown Barcode Handling:** Jika barcode tidak dikenali, user dapat mengirim laporan ke Admin Inventory untuk mapping barcode di ERP, tetapi tidak boleh membuat item master baru dari mobile.

### G. Sinkronisasi & Koneksi
- **Data dari ERP:** Mobile menerima master item, barcode, batch/serial requirement, dokumen kerja, assignment Gudang, dan konfigurasi opname/picking dari Web ERP.
- **Online Saat Scan:** Pencarian produk, validasi barcode, dan pengecekan stok saat scan dilakukan ke API Web ERP. Jika koneksi tidak tersedia, user tidak dapat melakukan validasi scan baru.
- **Draft Lokal untuk Input Lapangan:** Mobile boleh menyimpan draft lokal untuk Stock Opname dan Receiving agar pekerjaan lapangan dapat di-hold sebelum dikirim. Draft ini hanya berisi input kerja dan tidak mengubah stok resmi.
- **Submit ke Web untuk Review:** Setelah pekerjaan selesai, draft dikirim ke Web ERP sebagai bahan review Admin/Supervisor. Stok resmi baru berubah setelah Admin menyetujui atau memproses hasil input tersebut di Web ERP.
- **Conflict Handling:** Jika data ERP berubah saat user sedang bekerja, sistem memberi notifikasi dan meminta refresh/rekonsiliasi sebelum draft dapat dikirim untuk review.
- **Status Sync Jelas:** User selalu melihat apakah task masih draft lokal, sedang dikirim, menunggu review Admin, diterima, ditolak, atau perlu koreksi.

### H. Dashboard Operasional Gudang
- **Task List:** User melihat daftar pekerjaan yang relevan: Receiving Pending, Opname Active, Transfer Pending, Picking List, dan Packing Pending.
- **Progress Tracking:** Supervisor melihat progress per sesi, per staf, per area/rak, dan jumlah item yang sudah/belum diproses.
- **Exception Queue:** Anomali seperti over-receiving, barang rusak, selisih opname besar, unknown barcode, dan short pick masuk antrean review.
- **Basic On-Device Summary:** Mobile menampilkan ringkasan pekerjaan harian user, bukan laporan akuntansi atau laporan manajemen penuh.

---

## 5. Aturan Bisnis & Constraint Penting
1. **ERP tetap Source of Truth:** Mobile tidak menjadi sumber master data. Item, warehouse, bin, user, permission, dokumen, dan aturan validasi berasal dari Web ERP.
2. **Mobile Tidak Mem-posting Stok Langsung:** Draft atau submit dari mobile tidak boleh langsung mengubah stok resmi. Semua hasil input mobile harus masuk ke Web ERP untuk review/konfirmasi Admin terlebih dahulu.
3. **Serial/Batch Wajib Taat Master Item:** Item serial/batch tidak boleh diproses sebagai item biasa. Validasi ini berlaku untuk receiving, transfer, opname, picking, dan retur inspeksi.
4. **Expiry Date Wajib Saat Receiving:** Jika item mengaktifkan `Has Expiry Date`, receiving diblokir sampai tanggal produksi/kedaluwarsa diisi.
5. **Tidak Ada Transaksi Resmi di Mobile Warehouse:** Mobile tidak membuat invoice, payment, jurnal manual, pricing, promo, settlement, maupun posting stok final. Mobile hanya membantu pendataan barang dan input lapangan untuk transaksi/dokumen yang diproses di Web ERP.
6. **Assignment Gudang Membatasi Data:** User tidak boleh melihat atau memproses task Gudang di luar assignment-nya.
7. **Selisih Fisik Tidak Langsung Posting:** Variance dari stock opname harus direview dan diposting melalui mekanisme Stock Adjustment di ERP.
8. **Audit Trail Wajib untuk Koreksi:** Koreksi qty, override over-receiving, short pick, dan pembatalan task wajib mencatat alasan dan user yang bertanggung jawab.

---

## 6. Roadmap Eksekusi (Development Phases)

### FASE 1 — Core Mobile Warehouse
Fondasi paling sederhana agar mobile sudah berguna di area gudang:
- Otentikasi user ERP + Warehouse Assignment
- Input Stock Opname berdasarkan sesi yang dibuat di Web ERP
- Scan barcode/kamera untuk identifikasi Item
- Input hasil hitung fisik item saat Stock Opname
- Melihat jumlah stok per Item di Gudang sesuai assignment user
- Melihat posisi/lokasi stok di Gudang jika tenant menggunakan lokasi/rak/bin
- Draft lokal Stock Opname sebelum dikirim ke Web ERP
- Submit hasil Stock Opname ke Web ERP untuk review Admin
- Audit Trail dasar untuk login, scan, input count, dan submit opname

### FASE 2 — Receiving, Transfer, dan Exception Handling
Fitur lanjutan untuk input penerimaan dan mutasi barang:
- Receiving supplier berdasarkan PO
- Receiving supplier langsung tanpa PO
- Input qty, batch/lot, serial number, dan expiry date saat receiving
- Partial Receiving dan catatan barang rusak sebagai Bad Stock
- Notifikasi over-receiving dari PO dan review Admin di Web ERP
- Transfer Out/In mobile
- Partial Transfer Receipt dan status In-Transit
- Putaway ke lokasi/rak/bin
- Location/Bin scanning
- Exception Queue untuk over-receiving, unknown barcode, dan selisih opname
- Supervisor review mobile untuk koreksi sederhana
- Label print request

### FASE 3 — Picking, Packing, dan Advanced Warehouse
Fitur fulfillment dan gudang lanjutan:
- Picking List dari SO/DO/Transfer Request
- Scan-to-Pick dengan validasi batch/serial
- Packing verification
- Short Pick Handling
- Multi-counter opname per area/rak
- Lampiran foto untuk receiving/opname/exception
- Integrasi scanner Bluetooth/industrial handheld lebih lengkap
- Optimasi rute picking dan rekomendasi lokasi barang
