# Architecture - Aktiva V2

## 1. Tujuan Arsitektur
Dokumen ini menjadi arsitektur induk Aktiva V2 untuk menyatukan keputusan teknis lintas 4 pilar:

1. **Pilar 1:** SaaS Portal, Tenant Control Panel, dan Super Admin Control Plane.
2. **Pilar 2:** Backoffice Web ERP.
3. **Pilar 3:** Aplikasi Kasir Desktop/POS.
4. **Pilar 4:** Aplikasi Mobile Warehouse.

Arsitektur ini mengutamakan sistem yang mudah dikembangkan bertahap, kuat untuk operasional retail, dan tidak terlalu mahal secara infrastruktur pada fase awal. Pendekatan utama adalah **.NET 10 Modular Monolith** untuk backend tenant, **database terisolasi per tenant**, dan aplikasi client yang jelas batas tanggung jawabnya.

---

## 2. Prinsip Arsitektur
- **Satu Tenant = Satu Database Operasional:** Data operasional tenant tidak bercampur secara fisik dengan tenant lain.
- **Control Plane Terpisah dari Tenant Data:** Data tenant, subscription, provisioning, billing, dan entitlement berada di Control Plane DB. Data transaksi retail berada di Tenant DB.
- **Modular Monolith Lebih Dulu:** Backend ERP dibagi per modul domain dalam satu deployable utama agar pengembangan dan deployment awal tetap sederhana.
- **ERP sebagai Source of Truth:** Master data, stok resmi, transaksi finansial, approval, audit, dan posting final berada di Web ERP/Tenant Backend.
- **POS Offline-First:** POS boleh bertransaksi saat internet putus dengan local state dan outbox queue, lalu melakukan sinkronisasi ke ERP.
- **Mobile Warehouse Online Data Capture:** Mobile Warehouse harus online untuk scan/validasi ke API ERP. Mobile tidak mem-posting stok final; hasil input masuk ke Web ERP untuk review.
- **Auditability by Default:** Aksi penting harus meninggalkan jejak audit: siapa, kapan, dari perangkat apa, sebelum/sesudah, dan alasan jika override.
- **Background Job untuk Proses Berat:** Report export, sync retry, provisioning, notifikasi, dan pekerjaan batch lain tidak memblokir request user.

---

## 3. Application Boundaries

### A. SaaS Portal & Control Plane
Terdiri dari aplikasi eksternal tenant dan aplikasi internal Aktiva:

- **Landing Page:** Akuisisi calon pelanggan, pricing, dan registrasi awal.
- **Tenant Control Panel:** Billing, subscription, invoice, domain, aplikasi aktif, cabang/kuota, support ticket.
- **Super Admin Control Plane:** Manajemen tenant global, plan, entitlement, provisioning, billing exception, support queue, audit internal.

Control Plane tidak menyimpan transaksi operasional tenant seperti invoice penjualan, stok, pembayaran kasir, atau ledger inventory.

### B. Web ERP
Web ERP adalah aplikasi utama tenant untuk:

- Master data.
- Purchase chain.
- Sales chain.
- Inventory/warehouse.
- Finance/treasury.
- Report center.
- Approval.
- RBAC dan data assignment.
- POS/mobile configuration.

Web ERP berjalan di atas Tenant Backend dan Tenant DB.

### C. POS Desktop
POS adalah aplikasi operasional kasir dengan local POS API dan thin UI:

- **POS API Lokal:** Menjalankan logic kasir, sesi, business date, local stock view, pembayaran, outbox, dan sync.
- **POS UI:** Flutter app thin client yang meneruskan aksi user ke POS API.

POS dapat berjalan dalam Mode Standalone atau Mode Server Lokal multi-terminal.

### D. Mobile Warehouse
Mobile Warehouse adalah aplikasi input lapangan untuk gudang:

- Scan item.
- Input Stock Opname.
- Melihat stok dan posisi barang.
- Receiving/transfer/picking pada fase lanjutan.

Mobile wajib bertanya ke API ERP saat scan dan tidak menjadi sumber posting stok final.

---

## 4. High-Level Runtime Topology

```text
Public Internet
  |
  +-- Landing Page
  +-- Tenant Control Panel  ---> Control Plane API ---> Control Plane DB
  +-- Super Admin Panel     ---> Control Plane API ---> Control Plane DB
  |
  +-- Tenant Domain/Subdomain
       |
       +-- Web ERP SPA/PWA -------> Tenant Backend API -------> Tenant DB
       |                                  |
       |                                  +-- Background Jobs
       |                                  +-- File Storage
       |                                  +-- Notification Channels
       |
       +-- Mobile Warehouse App ---> Tenant Backend API -------> Tenant DB
       |
       +-- POS Local API <------sync------ Tenant Backend API
              |
              +-- POS UI / Terminal
              +-- Local POS DB
```

---

## 5. Multi-Tenancy Architecture

### Control Plane DB
Control Plane DB menyimpan:

- Tenants.
- Tenant users untuk portal.
- Subscriptions dan invoices.
- Pricing plans.
- Applications dan entitlements.
- Provisioning jobs.
- Domain verifications.
- Support tickets.
- Admin users, roles, dan audit logs.

### Tenant Resolution
Tenant dapat diresolve melalui:

- Subdomain, contoh `client-a.aktiva.id`.
- Custom domain, contoh `erp.client-a.com`.
- Tenant context dari token untuk API internal tertentu.

Resolver membaca Control Plane DB untuk menemukan tenant dan connection string Tenant DB. Tenant resolver wajib berjalan sebelum request masuk ke modul domain tenant.

### Tenant DB
Setiap tenant memiliki database operasional sendiri:

- Master data.
- Transaksi purchase/sales.
- Inventory ledger.
- Finance ledger.
- POS terminal config.
- Mobile warehouse task/input.
- Audit trail tenant.

Tidak ada query lintas tenant langsung dari Tenant Backend tanpa melalui policy Control Plane/Super Admin yang eksplisit.

---

## 6. Backend Architecture

Backend tenant menggunakan **.NET 10** dengan pendekatan **Modular Monolith Behavior**: domain dipecah menjadi modul besar dengan boundary jelas, tetapi tetap berbagi database tenant, kontrak domain, audit, identity, dan aturan transaksi yang konsisten. Secara deployment, modul besar dapat dipisah menjadi beberapa API/service internal agar update modul tertentu tidak selalu mematikan seluruh backend.

Web client tidak memanggil semua modul API secara langsung. Web ERP mengakses satu **Tenant API Gateway/BFF** sebagai pintu masuk utama. Gateway meneruskan request ke API modul besar seperti Master, Purchase, Sales, Inventory, Finance, POS Integration, dan Mobile Warehouse.

```text
Web ERP / Mobile / POS Sync
  |
  +-- Tenant API Gateway / BFF
        |
        +-- Master API
        +-- Purchase API
        +-- Sales API
        +-- Inventory API
        +-- Finance API
        +-- POS Integration API
        +-- Mobile Warehouse API
        +-- Reporting / Worker API
```

Pola ini adalah **modular distributed monolith**, bukan microservices penuh pada fase awal. Modul boleh dipisah proses/deployable untuk mengurangi blast radius deployment, tetapi tidak membawa database sendiri-sendiri dan tidak mengorbankan konsistensi transaksi inti.

### Not Microservices Boundary
- Setiap modul API boleh memiliki deployable/process sendiri, tetapi tetap berada dalam satu model domain tenant yang sama.
- Semua modul tenant berbagi satu Tenant DB per tenant; tidak ada database per service pada fase awal.
- Cross-module consistency tetap dikontrol oleh backend, bukan dilepas sepenuhnya ke eventual consistency.
- Event digunakan untuk posting, retry, sinkronisasi, dan proses lanjutan; bukan alasan untuk menghilangkan ownership domain atau validasi transaksi.
- Jika suatu modul harus dipecah menjadi microservice penuh di masa depan, keputusan tersebut harus disertai pemisahan database, contract versioning, observability, dan operational ownership yang matang.

### Modul Awal
- **Identity & Access:** User, role, permission, branch/warehouse assignment.
- **Organization:** Company, branch, warehouse, location/bin, terminal.
- **Catalog:** Item, category, brand, barcode, unit, batch/serial requirement.
- **Business Partner:** Customer, supplier, customer-supplier dual role.
- **Pricing & Promo:** Pricelist, promo priority, member tier, discount rules.
- **Purchase:** PO, goods receipt, purchase invoice, AP.
- **Sales:** SQ, SO, DO, sales invoice, AR.
- **Inventory:** Stock ledger, stock balance, transfer, adjustment, opname, consignment.
- **Finance:** CoA, payment, settlement, tax, period locking, journal posting.
- **POS Integration:** Terminal config, sync endpoints, transaction push, conflict handling.
- **Mobile Warehouse:** Stock lookup, opname input, receiving input, review queue.
- **Reporting:** Report request, background export, download center.
- **Audit & Notification:** Audit trail, alarm, email/Telegram/WhatsApp dispatch.

### Internal Communication
Internal communication menggunakan pendekatan **event-based**. Modul transaksi menerbitkan domain event ketika dokumen bisnis berubah status, lalu modul terkait seperti Inventory dan Finance memproses posting berdasarkan event tersebut.

Setiap transaksi bisnis yang membutuhkan efek lintas modul wajib memiliki status posting per domain, misalnya:

- `InventoryPostingStatus`: NotRequired, Pending, Complete, Failed, Partial.
- `FinancePostingStatus`: NotRequired, Pending, Complete, Failed, Partial.
- `OverallPostingStatus`: NotRequired, Pending, Complete, Failed, Partial.

Dengan pola ini, kegagalan posting Inventory tidak harus membuat seluruh transaksi bisnis diinput ulang. Admin atau sistem retry dapat melakukan **retry/reposting khusus Inventory**. Prinsip yang sama berlaku untuk Finance: posting jurnal yang gagal dapat di-retry secara terpisah tanpa mengulang dokumen sumber.

`OverallPostingStatus` dihitung dari status posting per domain agar user/admin dapat melihat kondisi dokumen secara jelas, misalnya Inventory sudah `Complete` tetapi Finance masih `Failed`. Dokumen dengan status partial wajib muncul di dashboard operasional/admin untuk tindakan lanjut.

Posting handler wajib idempotent: event yang sama boleh diproses ulang tanpa membuat stock ledger atau journal ganda. Setiap posting ledger/journal wajib memiliki reference unik seperti `SourceDocumentId + PostingType + PostingVersion` agar repost tidak membuat duplikasi. Setiap kegagalan menyimpan error reason, retry count, last retry time, dan status terakhir agar dapat dipantau dari dashboard operasional/admin.

Contoh event internal:

- `ItemCreated`
- `GoodsReceivedPendingReview`
- `GoodsReceiptPosted`
- `SalesInvoicePaid`
- `StockLedgerPosted`
- `StockOpnameSubmitted`
- `POSTransactionConfirmed`
- `PaymentSettled`

---

## 7. Frontend Architecture

### Web ERP
Web ERP menggunakan **Vue 3** sebagai SPA/PWA dan dapat memakai template frontend komersial yang sudah dibeli sebagai baseline UI.

Web ERP Pilar 2 menggunakan **Materialize by PIXINVENT** sebagai baseline UI. Framework pendukung mengikuti stack template: **Vuetify** untuk UI component, **Pinia** untuk state management, Vue Router/file-based routing convention dari template, **CASL** untuk client-side access control, serta `useApi`/`$api` berbasis **VueUse/ofetch** untuk API client. Seluruh permission tetap divalidasi ulang di backend; CASL hanya untuk UX dan route/navigation guard di frontend.

Struktur UI mengikuti domain modul:

- Master Data.
- Purchase.
- Sales.
- Warehouse.
- Finance.
- Report Center.
- Administration.
- POS & Payment Setup.

Frontend tidak menjalankan logic bisnis inti. Validasi UI boleh membantu user, tetapi keputusan final tetap di backend.

Web ERP hanya mengakses Tenant API Gateway/BFF sebagai API utama. Detail pemecahan API modul internal tidak diekspos langsung ke frontend agar routing, auth, versioning, dan kontrak UI tetap stabil.

### Tenant Control Panel dan Super Admin
Tenant Control Panel dan Super Admin harus aplikasi web terpisah dari Web ERP:

- Domain berbeda.
- Layout berbeda.
- Permission model berbeda.
- Audit trail berbeda.

Keduanya memakai Control Plane API, bukan Tenant Backend API, kecuali ada flow support yang secara eksplisit diberi izin.

---

## 8. Mobile dan POS Architecture

### POS
POS memiliki local backend sendiri:

- POS UI menggunakan **Flutter Desktop** sebagai thin client.
- POS API lokal menggunakan **.NET 10** dan menyimpan transaksi serta outbox.
- Mode Single/Standalone menggunakan **SQLite** sebagai database lokal.
- Mode Client-Server Lokal menggunakan **SQL Server** sebagai database server toko.
- POS tetap dapat bertransaksi saat internet putus.
- Nomor transaksi offline memakai nomor sementara unik per terminal.
- Sync ke ERP menggunakan outbox queue.

ERP tetap memvalidasi push POS dan mengembalikan status confirmed/error.

### Mobile Warehouse
Mobile Warehouse berbeda dari POS:

- Mobile Warehouse menggunakan **Flutter**.
- Tidak offline-first untuk transaksi.
- Scan dan lookup item/stok harus online ke Tenant Backend API.
- Draft lokal hanya untuk input kerja seperti Stock Opname atau Receiving.
- Submit mobile masuk ke Web ERP sebagai review queue.
- Stok resmi baru berubah setelah Admin/Supervisor memproses di Web ERP.

Fase 1 Mobile Warehouse hanya mencakup otentikasi, input Stock Opname, scan item, serta melihat jumlah dan posisi stok di gudang.

---

## 9. Database Strategy

### Database
- **Control Plane DB:** Satu database global untuk SaaS/platform.
- **Tenant DB:** Satu database per tenant.
- **POS Local DB:** Mode Single/Standalone menggunakan SQLite. Mode Client-Server Lokal menggunakan SQL Server.

Database utama menggunakan **SQL Server**. ORM backend menggunakan **Entity Framework Core** di atas .NET 10.

### Migration
Database migration menggunakan **EF Core Migration** sebagai mekanisme utama. Control Plane DB dan Tenant DB memiliki migration path terpisah.

Production migration dijalankan manual setelah lulus QA. Tenant DB dimigrate melalui migration runner/provisioning job yang menjalankan migration per tenant, mencatat status sukses/gagal di Control Plane, dan mendukung retry untuk tenant yang gagal.

Tenant baru selalu diprovisioning dengan schema versi terbaru. Untuk perubahan database berisiko tinggi, migration dapat menggunakan custom SQL yang direview sebelum dijalankan.

Setiap Tenant DB wajib memiliki schema version yang dapat dibaca oleh Tenant Backend. Aplikasi versi baru harus memiliki aturan kompatibilitas schema: jika Tenant DB belum mencapai versi minimum yang dibutuhkan modul tertentu, request tenant tersebut harus diblokir dengan status maintenance/migration required, bukan diproses dengan asumsi schema sudah terbaru.

### Data Ownership
Tabel dikelompokkan berdasarkan modul pemilik. Modul lain boleh membaca melalui query model/API internal, tetapi write harus melalui service modul pemilik.

### Audit Tables
Setiap Tenant DB memiliki audit log yang mencatat aksi user dan perubahan penting. Control Plane DB memiliki audit log terpisah untuk aksi internal Aktiva dan tenant portal.

---

## 10. Identity, RBAC, dan Data Assignment

### Identity
Ada dua konteks identity:

- **Control Plane Identity:** Untuk tenant portal dan super admin.
- **Tenant ERP Identity:** Untuk user operasional tenant di Web ERP, POS, dan Mobile Warehouse.

SSO dapat didukung, tetapi account linking harus eksplisit dan aman.

### RBAC
Permission minimal:

- View.
- Create.
- Edit.
- Void/Cancel.
- Delete.
- Export.
- Approve.

Permission juga dapat mengontrol elemen UI seperti tombol action.

### Data Assignment
Role saja tidak cukup. User juga harus dibatasi oleh assignment:

- Branch.
- Warehouse.
- Location/bin jika diperlukan.
- Terminal POS jika relevan.

Mobile Warehouse dan POS wajib menghormati assignment ini.

---

## 11. Inventory & Stock Ledger Architecture

Inventory menggunakan pola **stock ledger append-only** untuk transaksi resmi. Stock balance adalah hasil agregasi/proyeksi dari ledger.

### Stock Ledger
Setiap perubahan stok resmi menghasilkan entry ledger:

- Goods Receipt posted.
- Delivery Order posted.
- Transfer Out.
- Transfer In.
- Stock Adjustment.
- Stock Opname Adjustment.
- POS transaction confirmed.
- RMA resolution.

Ledger menyimpan minimal:

- Item.
- Warehouse.
- Location/bin.
- Batch/lot.
- Serial number.
- Qty in/out.
- Cost layer reference jika relevan.
- Source document.
- Business date/document date.
- Created by/system source.

### Stock Status
Stock tidak hanya available. Status minimal:

- Available.
- Reserved.
- In-Transit.
- Bad Stock.
- Pending Inspection.
- Consignment.

Mobile Warehouse input tidak langsung membuat ledger sampai direview dan diposting di Web ERP.

---

## 12. Purchase, Sales, dan Finance Posting

### Purchase
Rantai utama:

```text
Purchase Order -> Goods Receipt -> Purchase Invoice
```

Direct receiving/purchase dapat didukung, tetapi tetap harus menghasilkan dokumen audit yang jelas.

### Sales
Rantai utama:

```text
Sales Quotation -> Sales Order -> Pro Forma Invoice -> Delivery Order -> Sales Invoice
```

Cash & Carry Web dapat memakai Auto-DO sesuai aturan PRD.

### Finance
Posting finance menggunakan double-entry journal. Modul operasional memicu posting melalui Finance module, bukan membuat jurnal bebas dari UI.

Period locking berlaku untuk semua dokumen dan role. Transaksi yang datang terlambat dari POS/offline harus diarahkan ke workflow penyesuaian periode berjalan.

---

## 13. POS Sync Architecture

POS sync menggunakan pola outbox dari POS lokal ke Tenant Backend.

### Outbound POS ke ERP
- POS membuat transaksi lokal.
- Transaksi masuk outbox.
- Saat online, POS API menggunakan **Hangfire lokal** untuk mengirim/upload transaksi dari local POS ke Web ERP.
- ERP memvalidasi stok, periode, terminal, payment, dan data master.
- ERP mengembalikan confirmed atau error.
- Job upload POS harus aman di-retry dan memakai idempotency key agar transaksi tidak dobel saat koneksi putus/ulang.

### Inbound ERP ke POS
ERP mengirim update ke POS melalui **RabbitMQ** di server. POS Standalone atau Local Server POS menjalankan subscriber untuk menerima perubahan data yang relevan.

- Stock.
- Pricelist.
- Promo.
- Member.
- Terminal config.
- Payment method/channel.

POS tetap harus memiliki fallback periodic sync selain RabbitMQ subscriber agar data bisa dipulihkan jika pesan terlewat atau POS offline terlalu lama.

Setiap update ERP ke POS wajib memiliki `DataVersion` atau `EventSequence` monoton per tenant/cabang/domain data. POS menyimpan watermark terakhir yang berhasil diproses. Fallback periodic sync menggunakan watermark ini untuk mengambil delta yang terlewat dan melakukan rekonsiliasi jika subscriber RabbitMQ offline atau message tidak diterima.

### Idempotency
Setiap transaksi POS harus memiliki idempotency key yang stabil agar retry tidak membuat transaksi ganda.

---

## 14. Mobile Warehouse API Architecture

Mobile Warehouse memakai Tenant Backend API langsung.

Endpoint konseptual:

- Login/session.
- Warehouse assignment.
- Item scan/lookup.
- Stock quantity lookup.
- Stock location lookup.
- Stock opname task list.
- Stock opname draft submit.
- Receiving draft submit.
- Transfer input submit.
- Exception queue.

Fase 1 API difokuskan pada:

- Auth.
- Assignment.
- Item scan.
- Stock lookup.
- Location lookup.
- Stock opname input/submit for review.

---

## 15. Payment & Settlement Architecture

Payment channel dikonfigurasi di Web ERP dan disinkronkan ke POS.

Konsep utama:

- Payment Method.
- Payment Channel/Provider.
- Clearing account.
- Settlement bank account.
- MDR/admin fee.
- Surcharge rule.
- Effective config version.

Transaksi harus terikat pada versi konfigurasi payment saat transaksi terjadi agar settlement tetap konsisten walaupun setting berubah setelahnya.

---

## 16. File Storage

File storage digunakan untuk:

- Logo tenant.
- Document template asset.
- Lampiran transaksi.
- Bukti receiving.
- Bukti payment.
- Report export.
- Support ticket attachment.

File metadata disimpan di database tenant/control plane sesuai konteksnya. Untuk fase 1, file binary disimpan di **folder filesystem yang dikonfigurasi** pada server/volume tertentu. Path root storage harus berasal dari konfigurasi environment, bukan hardcode.

Walaupun fase 1 memakai folder lokal/volume, akses file tetap harus melalui abstraction service, misalnya `IFileStorageService`. Dengan begitu penyimpanan dapat ditingkatkan kemudian ke cloud storage, mounted volume, block storage, atau object storage tanpa mengubah domain logic.

Struktur folder minimal harus memisahkan konteks tenant dan jenis file, misalnya:

```text
{storage_root}/
  control-plane/
  tenants/
    {tenant_id}/
      attachments/
      reports/
      templates/
      logos/
```

Database hanya menyimpan metadata dan storage key/path relatif. API tidak boleh mengekspos absolute server path ke client.

---

## 17. Background Jobs

Background job menggunakan **Hangfire**.

Hangfire digunakan di dua area:

1. **POS API Lokal:** Mengirim/upload transaksi dari local POS ke Web ERP, menjalankan retry upload, dan mengelola status outbox.
2. **Tenant Backend/Web ERP:** Memproses pekerjaan internal seperti posting inventory, posting finance, report export, notification dispatch, reconciliation, snapshot, dan job administratif lain.

Background job digunakan untuk:

- Tenant provisioning.
- Database migration.
- Report export.
- Notification dispatch.
- POS sync retry/escalation.
- Payment webhook reconciliation.
- Domain revalidation.
- Cleanup file/report expired.
- Daily stock snapshot.
- Posting inventory.
- Posting finance.

Job harus idempotent dan menyimpan status proses agar aman di-retry.

Untuk distribusi update dari ERP ke POS seperti perubahan harga, promo, stok, member, terminal config, dan payment method/channel, sistem menggunakan **RabbitMQ** di server dengan subscriber di POS Standalone atau Local Server POS.

---

## 18. Observability dan Audit

Minimal observability:

- Application logs per service/app.
- Request correlation id.
- Job execution log.
- Sync error log.
- Payment webhook log.
- Audit trail user action.

Audit trail tenant dan Control Plane dipisahkan.

---

## 19. Deployment Strategy

### Fase Awal
Deployment awal menggunakan **Docker Compose**. Setiap aplikasi/service utama berjalan sebagai container, dengan konfigurasi environment per deployment.

- Control Plane API + DB.
- Tenant Backend API.
- Web ERP SPA/PWA.
- Tenant Control Panel.
- Super Admin Panel.
- Background worker.
- SQL Server.
- File storage.

POS API berjalan di lingkungan toko. Mobile Warehouse adalah client app yang memakai Tenant Backend API.

Pada fase awal, database SQL Server dapat dijalankan terpisah dari container aplikasi sesuai kebutuhan operasional dan backup. File storage menggunakan mounted folder/volume yang dikonfigurasi.

Deployment production minimal wajib mencakup:

- Reverse proxy di depan web/API.
- TLS/HTTPS untuk seluruh akses publik.
- Environment secret/configuration dipisahkan dari source code.
- Backup terjadwal untuk Control Plane DB, Tenant DB, POS server database, dan file storage volume.
- Volume persistence untuk SQL Server, RabbitMQ, Hangfire storage, dan file storage.
- Health check untuk API, worker, RabbitMQ, database, dan storage path.
- Log retention dasar untuk audit troubleshooting.

### Scaling
Scaling awal difokuskan pada:

- Tenant Backend horizontal scale.
- Background worker terpisah.
- SQL Server per tenant.
- Cache untuk lookup yang aman.

Karena database tenant terpisah, tenant besar dapat dipindahkan ke server database sendiri tanpa migrasi data lintas tenant.

---

## 20. MVP Architecture Scope

### Pilar 1 MVP
- Tenant registration.
- Tenant provisioning.
- Basic subscription/plan.
- Domain/subdomain.
- Super Admin tenant management.

### Pilar 2 MVP
- Auth/RBAC/data assignment.
- Branch/warehouse.
- Item master.
- Business partner.
- Purchase basic.
- Sales basic.
- Inventory ledger.
- Stock opname.
- Payment basic.
- Audit trail.

### Pilar 3 MVP
- Standalone POS.
- Shift/business date/EOD.
- Sales screen.
- Cash/EDC/QRIS manual.
- Outbox sync.
- Temporary transaction number.
- Terminal activation.

### Pilar 4 MVP
- Mobile auth.
- Warehouse assignment.
- Scan item.
- Stock quantity/location lookup.
- Stock opname input.
- Submit opname result to Web ERP for review.

---

## 21. Open Architecture Decisions
Keputusan berikut perlu dikunci pada tahap desain teknis berikutnya:

### Keputusan yang Sudah Dikunci

1. **Repository Strategy:** Aktiva V2 menggunakan **monorepo modular** pada fase awal untuk mempercepat koordinasi lintas pilar, menjaga konsistensi kontrak API/shared model, dan memudahkan refactor besar selama produk masih berkembang. Multirepo dapat dipertimbangkan ulang ketika modul sudah stabil dan tim/release cycle mulai terpisah jelas.
2. **Pilar 2 Frontend Framework:** Web ERP menggunakan **Vue 3** dengan template **Materialize by PIXINVENT** sebagai baseline UI. Framework pendukung mengikuti stack template: Vuetify untuk UI component, Pinia untuk state management, Vue Router/file-based routing convention dari template, CASL untuk client-side access control, serta `useApi`/`$api` berbasis VueUse/ofetch untuk API client. Seluruh permission tetap divalidasi ulang di backend; CASL hanya untuk UX dan route/navigation guard di frontend.
3. **Backend Platform:** Backend menggunakan **.NET 10**.
4. **ORM dan Database:** Backend menggunakan **Entity Framework Core** dengan **SQL Server** sebagai database utama.
5. **Tenant Backend Shape:** Backend tenant memakai pola **Tenant API Gateway/BFF + API modul besar** untuk Master, Purchase, Sales, Inventory, Finance, POS Integration, Mobile Warehouse, dan Reporting. Behavior tetap modular-monolith: satu Tenant DB, boundary domain kuat, dan bukan microservices penuh pada fase awal.
6. **Mobile App Technology:** Mobile Warehouse menggunakan **Flutter**.
7. **POS Technology:** POS menggunakan **Flutter Desktop** untuk UI, **.NET 10 API** untuk POS API lokal, **SQLite** untuk Mode Single/Standalone, serta **SQL Server** untuk Mode Client-Server Lokal.
8. **Internal Message/Event Mechanism:** Backend menggunakan mekanisme **event-based** untuk efek lintas modul. Transaksi bisnis menyimpan status posting per domain seperti `InventoryPostingStatus` dan `FinancePostingStatus` dengan nilai NotRequired, Pending, Complete, Failed, atau Partial. Posting Inventory dan Finance harus idempotent serta dapat di-retry/repost secara terpisah tanpa mengulang dokumen sumber.
9. **File Storage Fase 1:** File binary disimpan di folder filesystem/volume yang dikonfigurasi. Akses file tetap melalui abstraction service agar penyimpanan dapat dipindah ke cloud storage, mounted volume, block storage, atau object storage pada fase berikutnya tanpa mengubah domain logic.
10. **Background Job Runner:** Sistem menggunakan **Hangfire**. Hangfire di POS API lokal menangani upload transaksi dari local POS ke Web ERP dan retry outbox. Hangfire di Tenant Backend/Web ERP menangani proses internal seperti posting inventory, posting finance, report export, notification, reconciliation, dan job administratif lain.
11. **ERP-to-POS Update Messaging:** Update dari ERP ke POS seperti harga, promo, stok, member, terminal config, dan payment method/channel menggunakan **RabbitMQ** di server dengan subscriber di POS Standalone atau Local Server POS. POS tetap memiliki fallback periodic sync.
12. **Hosting Model Awal:** Deployment awal menggunakan **Docker Compose** untuk menjalankan aplikasi/service utama sebagai container. SQL Server dan file storage dapat ditempatkan pada server/volume yang dikonfigurasi sesuai kebutuhan operasional.
13. **CI/CD Fase Awal:** CI/CD dilakukan **manual** setelah aplikasi lulus QA. Build, deployment, migration, dan restart service dilakukan secara terkendali oleh tim sampai proses release cukup matang untuk diautomasi.
14. **Database Migration Strategy:** Database migration menggunakan **EF Core Migration** sebagai mekanisme utama. Control Plane DB dan Tenant DB memiliki migration path terpisah. Production migration dijalankan manual setelah lulus QA. Tenant DB dimigrate melalui migration runner/provisioning job yang menjalankan migration per tenant, mencatat status sukses/gagal di Control Plane, dan mendukung retry untuk tenant yang gagal. Tenant baru selalu diprovisioning dengan schema versi terbaru. Untuk perubahan database berisiko tinggi, migration dapat menggunakan custom SQL yang direview sebelum dijalankan.

### Keputusan yang Masih Terbuka

Tidak ada open architecture decision yang tersisa pada tahap ini.
