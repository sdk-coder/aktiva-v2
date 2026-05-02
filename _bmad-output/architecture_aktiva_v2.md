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

Backend tenant menggunakan **.NET 10 Modular Monolith**. Satu deployable backend dapat berisi beberapa modul domain dengan boundary yang jelas.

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
Modul dapat memanggil service/domain API internal, tetapi database write harus tetap melalui aggregate/service pemilik domain. Untuk event penting, backend menggunakan domain event internal.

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
Web ERP menggunakan Vue.js SPA/PWA.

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

- POS API lokal menyimpan transaksi dan outbox.
- POS UI adalah thin client.
- POS tetap dapat bertransaksi saat internet putus.
- Nomor transaksi offline memakai nomor sementara unik per terminal.
- Sync ke ERP menggunakan outbox queue.

ERP tetap memvalidasi push POS dan mengembalikan status confirmed/error.

### Mobile Warehouse
Mobile Warehouse berbeda dari POS:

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
- **POS Local DB:** Database lokal per POS API/server toko.

Database utama menggunakan SQL Server.

### Migration
Migration Tenant DB harus idempotent dan dapat dijalankan oleh provisioning job. Setiap Tenant DB menyimpan schema version agar upgrade dapat dilacak.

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
- Saat online, POS push ke ERP.
- ERP memvalidasi stok, periode, terminal, payment, dan data master.
- ERP mengembalikan confirmed atau error.

### Inbound ERP ke POS
ERP mengirim atau menyediakan update untuk:

- Stock.
- Pricelist.
- Promo.
- Member.
- Terminal config.
- Payment method/channel.

POS harus memiliki fallback periodic sync selain event-driven update.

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

File metadata disimpan di database tenant/control plane sesuai konteksnya. File binary disimpan di object storage atau storage service yang dapat diganti tanpa mengubah domain logic.

---

## 17. Background Jobs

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

Job harus idempotent dan menyimpan status proses agar aman di-retry.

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
Deployment awal dapat memakai:

- Control Plane API + DB.
- Tenant Backend API.
- Web ERP SPA/PWA.
- Tenant Control Panel.
- Super Admin Panel.
- Background worker.
- SQL Server.
- File storage.

POS API berjalan di lingkungan toko. Mobile Warehouse adalah client app yang memakai Tenant Backend API.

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

1. Struktur repository: monorepo atau multi-repo.
2. Framework detail untuk Vue UI dan mobile app.
3. ORM dan migration strategy final.
4. Message/event mechanism internal.
5. Object storage provider.
6. Background job runner.
7. POS local database engine.
8. Mobile app technology final.
9. Hosting model awal.
10. CI/CD dan environment strategy.

