# Data Model / ERD Konseptual - Aktiva V2

## 1. Tujuan
Dokumen ini mendefinisikan data model konseptual Aktiva V2 sebagai jembatan dari PRD dan Architecture Master menuju desain database fisik, API contract, dan story implementasi.

Fokus dokumen ini:

- Entity utama lintas pilar.
- Ownership modul.
- Relasi antar entity.
- Status penting.
- Batas write/read antar modul.

Dokumen ini belum menjadi definisi final kolom fisik SQL Server. Detail tipe data, index, constraint fisik, dan migration akan diputuskan pada desain teknis per modul.

---

## 2. Database Boundary

### Control Plane DB
Menyimpan data SaaS/platform global:

- Tenant.
- Subscription.
- Billing.
- Provisioning.
- Domain.
- Application entitlement.
- Support.
- Super Admin.

Control Plane DB tidak menyimpan transaksi operasional tenant seperti stok, sales invoice, purchase invoice, pembayaran kasir, atau stock ledger.

### Tenant DB
Satu tenant memiliki satu database operasional sendiri. Tenant DB menyimpan:

- Organization.
- User/RBAC operasional.
- Master data.
- Purchase.
- Sales.
- Inventory.
- Finance.
- POS configuration/sync.
- Mobile Warehouse input.
- Report metadata.
- Audit tenant.

### POS Local DB
POS memiliki database lokal:

- Mode Standalone: SQLite.
- Mode Client-Server Lokal: SQL Server.

POS Local DB menyimpan transaksi kasir, sesi, local cache, outbox, dan status sync. ERP/Tenant DB tetap menjadi source of truth final.

---

## 3. Control Plane Entities

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `Tenant` | Control Plane | Identitas tenant SaaS | 1..n `TenantDomain`, 1..n `Subscription`, 1..n `TenantApplication` |
| `TenantDomain` | Control Plane | Subdomain/custom domain tenant | n..1 `Tenant` |
| `TenantDatabase` | Control Plane | Connection string dan schema status Tenant DB | 1..1 `Tenant` |
| `ApplicationCatalog` | Control Plane | Daftar aplikasi/platform module | 1..n `TenantApplication` |
| `TenantApplication` | Control Plane | Aplikasi yang aktif untuk tenant | n..1 `Tenant`, n..1 `ApplicationCatalog` |
| `PricingPlan` | Control Plane | Paket harga dan kuota | 1..n `Subscription` |
| `PlanEntitlement` | Control Plane | Limit/fitur per plan | n..1 `PricingPlan` |
| `Subscription` | Control Plane | Langganan tenant | n..1 `Tenant`, n..1 `PricingPlan`, 1..n `SubscriptionInvoice` |
| `SubscriptionInvoice` | Control Plane | Invoice billing SaaS | n..1 `Subscription`, 1..n `SubscriptionPayment` |
| `SubscriptionPayment` | Control Plane | Log pembayaran billing | n..1 `SubscriptionInvoice` |
| `ProvisioningJob` | Control Plane | Job pembuatan/migrasi tenant | n..1 `Tenant` |
| `TenantMigrationJob` | Control Plane | Status migration per tenant | n..1 `Tenant`, n..1 `TenantDatabase` |
| `SupportTicket` | Control Plane | Tiket support tenant | n..1 `Tenant` |
| `AdminUser` | Control Plane | User internal Aktiva | n..m `AdminRole` |
| `AdminRole` | Control Plane | Role internal Aktiva | n..m `AdminUser` |
| `AdminAuditLog` | Control Plane | Audit internal Control Plane | n..1 `AdminUser` |

### Control Plane Status Penting

| Entity | Status |
|---|---|
| `Tenant` | Trial, Active, GracePeriod, Suspended, Banned |
| `TenantDomain` | PendingVerification, Verified, Failed, Disabled |
| `TenantApplication` | Available, Trial, Active, Suspended, Disabled |
| `SubscriptionInvoice` | Draft, PendingPayment, Paid, Cancelled, Expired |
| `ProvisioningJob` | Pending, Running, Success, Failed, Retrying |
| `TenantMigrationJob` | Pending, Running, Success, Failed, Retrying |

---

## 4. Tenant Core & Organization

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `Company` | Organization | Entitas bisnis tenant | 1..n `Branch` |
| `Branch` | Organization | Cabang operasional | n..1 `Company`, 1..n `Warehouse`, 1..n `POSTerminal` |
| `Warehouse` | Organization | Gudang/lokasi stok utama | n..1 `Branch`, 1..n `WarehouseLocation` |
| `WarehouseLocation` | Organization | Rak/bin/lokasi opsional | n..1 `Warehouse` |
| `POSTerminal` | Organization/POS | Terminal kasir | n..1 `Branch`, n..1 `Warehouse` |
| `DocumentNumberingRule` | Organization | Format nomor dokumen | scoped by Branch/Warehouse/DocumentType |
| `DocumentTemplate` | Organization | Template cetak dokumen | scoped by Tenant/DocumentType |

### User, RBAC, Assignment

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `User` | Identity & Access | User operasional tenant | 1..n `UserRole`, 1..n `UserBranchAssignment` |
| `Role` | Identity & Access | Role operasional | 1..n `RolePermission` |
| `Permission` | Identity & Access | Permission granular | n..m `Role` melalui `RolePermission` |
| `UserRole` | Identity & Access | Mapping user-role | n..1 `User`, n..1 `Role` |
| `UserBranchAssignment` | Identity & Access | Batas akses cabang | n..1 `User`, n..1 `Branch` |
| `UserWarehouseAssignment` | Identity & Access | Batas akses gudang | n..1 `User`, n..1 `Warehouse` |
| `ApprovalDelegation` | Identity & Access | Delegasi approval sementara | approver -> delegatee |

---

## 5. Master Data

### Catalog / Item

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `ItemCategory` | Catalog | Kategori item | parent-child optional |
| `Brand` | Catalog | Brand item | 1..n `Item` |
| `UnitOfMeasure` | Catalog | Satuan | 1..n `ItemUnit` |
| `Item` | Catalog | Master barang/jasa/digital | n..1 `ItemCategory`, n..1 `Brand` |
| `ItemUnit` | Catalog | Satuan tambahan per item | n..1 `Item`, n..1 `UnitOfMeasure` |
| `ItemBarcode` | Catalog | Barcode/alias item | n..1 `Item` |
| `ItemWarehouseSetting` | Catalog/Inventory | Min/max/reorder per gudang | n..1 `Item`, n..1 `Warehouse` |
| `EmbalaseRule` | Catalog/Sales | Aturan embalase | references `Item`, `Branch`, channel |

### Item Flags Penting

| Field Konseptual | Makna |
|---|---|
| `ItemType` | Inventory, NonInventory, Service, Digital |
| `TrackingType` | None, Batch, Serial |
| `HasExpiryDate` | Wajib tanggal produksi/kedaluwarsa saat receiving |
| `IsConsignmentEligible` | Dapat dipakai untuk stok konsinyasi |

### Business Partner

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `BusinessPartner` | Business Partner | Customer/Supplier dalam satu master | 1..n address/contact/tax profile |
| `BusinessPartnerAddress` | Business Partner | Alamat partner | n..1 `BusinessPartner` |
| `BusinessPartnerContact` | Business Partner | Kontak partner | n..1 `BusinessPartner` |
| `CustomerProfile` | Business Partner/Sales | Data khusus customer | 1..1 `BusinessPartner` |
| `SupplierProfile` | Business Partner/Purchase | Data khusus supplier | 1..1 `BusinessPartner` |
| `CustomerWallet` | Finance | Saldo deposit customer | 1..1 `BusinessPartner` |

`BusinessPartner` memakai flag/role `IsCustomer` dan `IsSupplier`. Jika partner memiliki dua role, AR/AP dapat dinetting melalui Cross-Settlement.

### Sales Team

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `SalesPerson` | Sales | Master sales person/team | optional n..1 `User`, optional n..1 `BusinessPartner` |
| `SalesTarget` | Sales/Analytics | Target bulanan/tahunan | n..1 `SalesPerson` atau n..1 `Branch` |
| `CommissionRule` | Sales | Aturan komisi | n..1 `SalesPerson` atau global |
| `CommissionLedger` | Sales/Finance | Catatan komisi terakru | n..1 `SalesPerson`, references invoice/payment |

Constraint konseptual: `SalesTarget` unik per `ScopeType + ScopeId + PeriodType + PeriodStart`.

---

## 6. Pricing, Promo, Payment Setup

### Pricing & Promo

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `PriceList` | Pricing & Promo | Header daftar harga | scoped by Branch/Channel/MemberTier |
| `PriceListItem` | Pricing & Promo | Harga per item | n..1 `PriceList`, n..1 `Item` |
| `PromoRule` | Pricing & Promo | Aturan promo | applies to item/category/branch/channel |
| `PromoCondition` | Pricing & Promo | Syarat promo | n..1 `PromoRule` |
| `PromoBenefit` | Pricing & Promo | Benefit promo | n..1 `PromoRule` |

Promo wajib memiliki priority, stackability, effective date, dan tie-break deterministic agar ERP dan POS menghitung harga sama.

### Payment Setup

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `PaymentMethod` | Finance | Cash, Transfer, EDC, QRIS, Wallet, Giro | 1..n `PaymentChannel` |
| `PaymentChannel` | Finance | Provider/channel per cabang | n..1 `PaymentMethod`, n..1 `Branch` |
| `PaymentChannelVersion` | Finance | Versi efektif MDR/surcharge | n..1 `PaymentChannel` |
| `BankAccount` | Finance | Rekening settlement | linked to CoA |
| `ClearingAccountMapping` | Finance | Mapping clearing account | linked to CoA/payment channel |

Transaksi pembayaran wajib menyimpan `PaymentChannelVersionId` agar settlement tetap konsisten meskipun setting berubah.

---

## 7. Inventory Core

### Stock Ledger & Balance

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `StockLedger` | Inventory | Catatan append-only perubahan stok resmi | references source document |
| `StockBalance` | Inventory | Saldo stok projected/current | by Item/Warehouse/Location/Batch/Status |
| `StockReservation` | Inventory | Reservasi stok untuk SO/assembly | references source document |
| `StockBatch` | Inventory | Batch/lot item | n..1 `Item` |
| `StockSerial` | Inventory | Serial number item | n..1 `Item`, optional n..1 `StockBatch` |
| `DailyStockSnapshot` | Inventory | Snapshot stok harian | by date/item/warehouse |

### Stock Status

| Status | Makna |
|---|---|
| Available | Stok siap dipakai/dijual |
| Reserved | Dialokasikan untuk dokumen tertentu |
| InTransit | Sedang transfer antar gudang |
| BadStock | Barang rusak/retur/karantina |
| PendingInspection | Menunggu inspeksi/RMA |
| Consignment | Stok titipan supplier |

### Posting Reference

Setiap posting inventory wajib idempotent dengan reference unik:

```text
SourceDocumentId + PostingType + PostingVersion
```

Ini mencegah repost membuat stock ledger ganda.

---

## 8. Purchase Data Model

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `PurchaseOrder` | Purchase | Dokumen PO | n..1 Supplier `BusinessPartner` |
| `PurchaseOrderLine` | Purchase | Baris PO | n..1 `PurchaseOrder`, n..1 `Item` |
| `GoodsReceipt` | Purchase/Inventory | Penerimaan barang supplier | optional n..1 `PurchaseOrder` |
| `GoodsReceiptLine` | Purchase/Inventory | Baris penerimaan | n..1 `GoodsReceipt`, n..1 `Item` |
| `GoodsReceiptBatchSerial` | Inventory | Batch/serial saat receiving | n..1 `GoodsReceiptLine` |
| `PurchaseInvoice` | Purchase/Finance | Faktur supplier/AP | optional references PO/GR |
| `PurchaseInvoiceLine` | Purchase/Finance | Baris invoice | n..1 `PurchaseInvoice` |
| `LandedCostAllocation` | Purchase/Inventory | Alokasi biaya masuk ke HPP | references GR/PI |

### Receiving Rules

- Receiving dari PO boleh partial.
- Over-receiving dari PO tidak ditolak otomatis; diberi warning dan masuk review admin.
- Direct receiving tanpa PO boleh dibuat, tanpa konsep over-receiving karena tidak ada qty pembanding.
- Barang rusak saat receiving masuk status BadStock/PendingInspection, bukan Available.

---

## 9. Sales Data Model

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `SalesQuotation` | Sales | Penawaran | n..1 Customer `BusinessPartner` |
| `SalesQuotationLine` | Sales | Baris SQ | n..1 `SalesQuotation`, n..1 `Item` |
| `SalesOrder` | Sales | Pesanan resmi | n..1 Customer, optional n..1 `SalesPerson` |
| `SalesOrderLine` | Sales | Baris SO | n..1 `SalesOrder`, n..1 `Item` |
| `ProFormaInvoice` | Sales/Finance | Tagihan DP | n..1 `SalesOrder` |
| `DeliveryOrder` | Sales/Inventory | Dokumen pengiriman | n..1 `SalesOrder` |
| `DeliveryOrderLine` | Sales/Inventory | Baris DO | n..1 `DeliveryOrder` |
| `SalesInvoice` | Sales/Finance | Invoice pelanggan/AR | references SO/DO/customer |
| `SalesInvoiceLine` | Sales/Finance | Baris SI | n..1 `SalesInvoice` |
| `CreditDebitNote` | Sales/Finance | Koreksi invoice | n..1 `SalesInvoice` |

### Sales Posting Status

Dokumen yang memicu efek inventory/finance menyimpan:

- `InventoryPostingStatus`.
- `FinancePostingStatus`.
- `OverallPostingStatus`.

Contoh: `SalesInvoice` cash & carry auto-DO dapat memiliki inventory complete tetapi finance failed; dokumen harus muncul sebagai partial untuk repost finance.

---

## 10. Transfer, Opname, Adjustment, RMA

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `TransferRequest` | Inventory | Permintaan transfer | from/to warehouse |
| `TransferOut` | Inventory | Pengiriman keluar | n..1 `TransferRequest` |
| `TransferIn` | Inventory | Penerimaan transfer | n..1 `TransferOut` |
| `StockAdjustment` | Inventory/Finance | Koreksi stok | references reason/approval |
| `StockAdjustmentLine` | Inventory | Baris koreksi | n..1 `StockAdjustment`, n..1 `Item` |
| `StockOpnameSession` | Inventory | Sesi opname | n..1 `Warehouse` |
| `StockOpnameAssignment` | Inventory | Pembagian area/user | n..1 `StockOpnameSession` |
| `StockOpnameCount` | Inventory/Mobile | Hasil hitung fisik | n..1 session/assignment/item |
| `StockOpnameVariance` | Inventory | Selisih hasil opname | generated from count vs baseline |
| `RmaCase` | Inventory/Purchase/Sales | Retur menggantung/pending resolution | references source document |
| `RmaResolution` | Inventory/Finance | Keputusan akhir RMA | n..1 `RmaCase` |

### Opname Rules

- `StockOpnameSession` memiliki baseline/snapshot awal.
- Mobile input tidak langsung posting stok.
- Variance direview di ERP sebelum menjadi `StockAdjustment`.

### Transfer Rules

- Transfer Out memindahkan stok ke InTransit.
- Transfer In memindahkan dari InTransit ke tujuan.
- Partial transfer receipt didukung; sisa tetap InTransit sampai diterima, dibatalkan, atau diselesaikan melalui investigasi.

---

## 11. Finance Data Model

### Accounting

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `ChartOfAccount` | Finance | CoA tenant | parent-child optional |
| `JournalEntry` | Finance | Header jurnal | references source document |
| `JournalEntryLine` | Finance | Debit/kredit | n..1 `JournalEntry`, n..1 `ChartOfAccount` |
| `PostingProfile` | Finance | Mapping transaksi ke CoA | by document/event type |
| `AccountingPeriod` | Finance | Periode akuntansi | tenant/year/month |

### Payment & Settlement

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `Payment` | Finance | Pembayaran AP/AR | references partner/document |
| `PaymentLine` | Finance | Alokasi payment ke invoice | n..1 `Payment` |
| `PaymentTender` | Finance | Split tender/source dana | n..1 `Payment`, n..1 `PaymentMethod/ChannelVersion` |
| `SettlementBatch` | Finance | Settlement channel/bank | 1..n payment tender |
| `BankMutation` | Finance | Mutasi bank import/manual | n..1 `BankAccount` |
| `BankReconciliationMatch` | Finance | Matching clearing vs bank | references mutation/payment |
| `CrossSettlement` | Finance | Netting AR/AP partner | references AP/AR documents |
| `CustomerWalletTransaction` | Finance | Mutasi wallet/deposit | n..1 `CustomerWallet` |

### Tax

| Entity | Owner | Fungsi |
|---|---|---|
| `TaxProfile` | Finance | Setup pajak tenant/item/partner |
| `TaxRateTimeline` | Finance | Tarif pajak date-effective |
| `DocumentTaxLine` | Finance | Pajak hasil kalkulasi dokumen |

### Finance Posting Reference

Setiap journal posting wajib idempotent dengan reference unik:

```text
SourceDocumentId + PostingType + PostingVersion
```

---

## 12. POS Integration Data Model

### ERP/Tenant DB

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `POSTerminal` | POS/Organization | Master terminal POS | n..1 Branch/Warehouse |
| `POSTerminalActivation` | POS | Token aktivasi/pairing | n..1 `POSTerminal` |
| `POSConfigVersion` | POS | Versi config terminal | n..1 `POSTerminal` |
| `POSDataEvent` | POS Integration | Event update ERP ke POS | by tenant/branch/domain sequence |
| `POSTransactionInbox` | POS Integration | Transaksi POS yang diterima ERP | idempotency key |
| `POSSynchronizationLog` | POS Integration | Log sync POS | n..1 terminal |

`POSDataEvent` memiliki `DataVersion` atau `EventSequence` monoton per tenant/cabang/domain data. POS menyimpan watermark terakhir.

### POS Local DB

| Entity | Fungsi |
|---|---|
| `LocalTerminalConfig` | Config terminal aktif |
| `LocalShift` | Sesi kasir |
| `LocalTransaction` | Transaksi POS lokal |
| `LocalTransactionLine` | Baris transaksi |
| `LocalPaymentTender` | Pembayaran split-tender |
| `LocalOutbox` | Queue upload transaksi ke ERP |
| `LocalDataWatermark` | Watermark update ERP ke POS |
| `LocalStockCache` | Cache stok POS |
| `LocalPricePromoCache` | Cache harga/promo |

---

## 13. Mobile Warehouse Data Model

| Entity | Owner | Fungsi | Relasi Utama |
|---|---|---|---|
| `MobileDevice` | Mobile Warehouse | Device mobile gudang | optional n..1 user/warehouse |
| `MobileWorkDraft` | Mobile Warehouse | Draft input lokal/server-side | by user/device/task type |
| `MobileStockOpnameInput` | Mobile Warehouse/Inventory | Input count dari mobile | n..1 `StockOpnameSession` |
| `MobileReceivingInput` | Mobile Warehouse/Purchase | Input receiving fase 2 | optional PO/direct |
| `MobileException` | Mobile Warehouse | Unknown barcode/selisih/exception | references task/item |

Fase 1 Mobile Warehouse hanya membutuhkan:

- Auth/assignment.
- Scan item online.
- Stock lookup.
- Location lookup.
- Input Stock Opname.
- Submit opname result ke Web ERP untuk review.

Mobile Warehouse tidak membuat stock ledger langsung.

---

## 14. Event, Posting, dan Retry Data Model

| Entity | Owner | Fungsi |
|---|---|---|
| `DomainEventOutbox` | Platform/Tenant Backend | Event yang diterbitkan modul |
| `DomainEventHandlerLog` | Platform/Tenant Backend | Status handler per event/subscriber |
| `PostingJob` | Inventory/Finance | Job posting inventory/finance |
| `PostingAttempt` | Inventory/Finance | Riwayat attempt/retry |

### Status Posting

| Status | Makna |
|---|---|
| NotRequired | Domain tidak perlu posting |
| Pending | Menunggu posting |
| Complete | Posting selesai |
| Failed | Posting gagal total |
| Partial | Sebagian efek berhasil, perlu tindakan |

Entity transaksi besar seperti `GoodsReceipt`, `PurchaseInvoice`, `DeliveryOrder`, `SalesInvoice`, `Payment`, dan `StockAdjustment` dapat menyimpan posting status sesuai kebutuhan.

---

## 15. Audit, Attachment, Report

| Entity | Owner | Fungsi |
|---|---|---|
| `AuditLog` | Audit | Audit aksi user/system |
| `EntityChangeLog` | Audit | Before/after per entity penting |
| `FileObject` | File Storage | Metadata file upload |
| `DocumentAttachment` | Shared | Attachment ke dokumen bisnis |
| `ReportRequest` | Reporting | Request generate report |
| `ReportFile` | Reporting/File | File hasil report |
| `Notification` | Notification | Notifikasi in-app |
| `NotificationDispatchLog` | Notification | Log email/Telegram/WhatsApp |

File binary fase 1 disimpan di folder/volume terkonfigurasi. Database hanya menyimpan metadata dan relative storage key/path.

---

## 16. Module Ownership Matrix

| Modul | Owns Write | Boleh Read |
|---|---|---|
| Control Plane | Tenant, subscription, provisioning, domain | Status tenant/migration |
| Identity & Access | User, role, permission, assignment | Semua modul untuk auth context |
| Organization | Company, branch, warehouse, location, terminal | Semua modul |
| Catalog | Item, barcode, category, brand, UOM | Purchase, Sales, Inventory, POS, Mobile |
| Business Partner | Customer/supplier master | Purchase, Sales, Finance |
| Pricing & Promo | Pricelist, promo | Sales, POS |
| Purchase | PO, PI, purchase workflow | Inventory, Finance |
| Sales | SQ, SO, DO, SI workflow | Inventory, Finance, POS |
| Inventory | Stock ledger, balance, transfer, adjustment, opname | Sales, Purchase, POS, Mobile, Report |
| Finance | CoA, journal, payment, settlement, tax, period | Purchase, Sales, Report |
| POS Integration | POS config, sync, inbox/outbox | Sales, Inventory, Finance |
| Mobile Warehouse | Mobile input/draft/exception | Inventory, Purchase |
| Reporting | Report request/file | Semua modul read model |
| Audit | Audit logs/change logs | Admin/reporting |

Rule utama: modul lain boleh membaca data lewat query/API/read model, tetapi write harus melalui service pemilik domain.

---

## 17. ERD Ringkas

```text
ControlPlane:
Tenant
  -> TenantDomain
  -> TenantDatabase
  -> Subscription -> SubscriptionInvoice -> SubscriptionPayment
  -> TenantApplication -> ApplicationCatalog
  -> ProvisioningJob
  -> TenantMigrationJob

TenantCore:
Company -> Branch -> Warehouse -> WarehouseLocation
User -> UserRole -> Role -> RolePermission -> Permission
User -> UserBranchAssignment / UserWarehouseAssignment

Catalog:
ItemCategory -> Item -> ItemBarcode
Brand -> Item
Item -> ItemWarehouseSetting -> Warehouse

Partner:
BusinessPartner -> CustomerProfile
BusinessPartner -> SupplierProfile
BusinessPartner -> CustomerWallet

Purchase:
BusinessPartner(Supplier) -> PurchaseOrder -> PurchaseOrderLine
PurchaseOrder -> GoodsReceipt -> GoodsReceiptLine -> GoodsReceiptBatchSerial
GoodsReceipt/PurchaseOrder -> PurchaseInvoice -> PurchaseInvoiceLine

Sales:
BusinessPartner(Customer) -> SalesQuotation -> SalesOrder -> DeliveryOrder -> SalesInvoice
SalesPerson -> SalesOrder / SalesInvoice
SalesInvoice -> CreditDebitNote

Inventory:
Item + Warehouse + Location + Batch/Serial -> StockBalance
SourceDocument -> StockLedger
StockOpnameSession -> StockOpnameAssignment -> StockOpnameCount -> StockOpnameVariance -> StockAdjustment
TransferRequest -> TransferOut -> TransferIn
RmaCase -> RmaResolution

Finance:
ChartOfAccount -> JournalEntry -> JournalEntryLine
BusinessPartner -> Payment -> PaymentLine / PaymentTender
PaymentChannel -> PaymentChannelVersion
BankAccount -> BankMutation -> BankReconciliationMatch
CustomerWallet -> CustomerWalletTransaction

POS:
POSTerminal -> POSTerminalActivation
POSTerminal -> POSConfigVersion
POSTransactionInbox
POSDataEvent -> LocalDataWatermark

Mobile:
MobileDevice -> MobileWorkDraft
StockOpnameSession -> MobileStockOpnameInput
MobileReceivingInput -> GoodsReceipt review queue
```

---

## 18. Next Decisions
Detail berikut perlu diputuskan pada desain teknis modul:

1. Naming convention final tabel dan kolom.
2. Tipe primary key: GUID/ULID/bigint sequence.
3. Soft delete policy per entity.
4. Audit strategy detail untuk before/after values.
5. Index utama untuk stock ledger, document lookup, dan sync.
6. Partition/archival strategy untuk audit, POS inbox, dan stock ledger jangka panjang.
7. Detail read model/reporting projection.

