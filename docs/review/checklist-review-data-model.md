# Checklist Sederhana Review Data Model Aktiva V2

Dokumen ini dipakai sebagai bahan review cepat untuk file data model/ERD, terutama `_bmad-output/data_model_aktiva_v2.md`.

## Cara pakai
- Baca per modul atau per flow bisnis.
- Tandai setiap poin dengan: `[ ] Belum dicek`, `[x] OK`, atau `[!] Perlu pertanyaan lanjutan`.
- Fokus review pada kebenaran model bisnis, bukan detail teknis SQL.

---

## 1. Scope dan boundary data
- [ ] Apakah data sudah dipisahkan jelas antara **Control Plane DB**, **Tenant DB**, dan **POS Local DB**?
- [ ] Apakah ada data operasional tenant yang seharusnya tidak masuk ke Control Plane?
- [ ] Apakah source of truth tiap domain sudah jelas?
- [ ] Apakah data lokal POS hanya cache/transaksi sementara, bukan sumber kebenaran final?

## 2. Entity utama sudah lengkap
- [ ] Apakah entity penting untuk Organization, Catalog, Purchase, Sales, Inventory, Finance, POS, dan Mobile sudah ada?
- [ ] Apakah ada entity bisnis penting yang masih belum dimodelkan?
- [ ] Apakah entity yang ada memang relevan untuk fase implementasi saat ini?

## 3. Relasi dan mapping antar entity
- [ ] Apakah relasi utama antar entity sudah tergambar jelas?
- [ ] Apakah cardinality sudah masuk akal? (1:1, 1:N, N:M)
- [ ] Apakah relasi mandatory vs optional sudah sesuai bisnis?
- [ ] Apakah mapping penting seperti **Company -> Branch -> Warehouse -> WarehouseLocation** sudah benar?
- [ ] Apakah perlu entity mapping khusus untuk relasi yang lebih kompleks?

## 4. Ownership modul
- [ ] Apakah setiap entity punya owner modul yang jelas?
- [ ] Apakah write ownership sudah konsisten dengan domain? (contoh: Inventory menulis stock ledger, Finance menulis journal)
- [ ] Apakah modul lain hanya membaca lewat query/API/read model, bukan menulis langsung ke domain lain?

## 5. Flow dokumen bisnis
- [ ] Apakah alur **Purchase** sudah lengkap? (PO -> GR -> PI)
- [ ] Apakah alur **Sales** sudah lengkap? (SQ -> SO -> DO -> SI)
- [ ] Apakah alur **Transfer** sudah lengkap? (Request -> Out -> In)
- [ ] Apakah alur **Opname** sudah lengkap? (Session -> Count -> Variance -> Adjustment)
- [ ] Apakah retur, koreksi, reversal, atau exception sudah terwakili?

## 6. Status bisnis penting
- [ ] Apakah entity yang kritikal punya status yang cukup jelas?
- [ ] Apakah status inventory sudah mencakup kondisi operasional penting? (Available, Reserved, InTransit, BadStock, dll)
- [ ] Apakah status posting sudah mendukung kasus Pending, Complete, Failed, dan Partial?
- [ ] Apakah status tidak terlalu ambigu atau tumpang tindih?

## 7. Source of truth, saldo, dan derived data
- [ ] Apakah perbedaan data transaksi utama vs data turunan sudah jelas?
- [ ] Apakah `StockLedger` diposisikan sebagai catatan resmi perubahan stok?
- [ ] Apakah `StockBalance`, snapshot, cache, dan projection dibedakan dari ledger/transaksi utama?
- [ ] Apakah tidak ada dua entity yang berpotensi menjadi sumber angka yang bentrok?

## 8. Audit, posting, retry, dan idempotency
- [ ] Apakah perubahan penting bisa diaudit?
- [ ] Apakah sudah ada konsep `AuditLog` / `EntityChangeLog`?
- [ ] Apakah posting inventory dan finance aman dari double-posting?
- [ ] Apakah mekanisme retry/repost sudah dipikirkan?
- [ ] Apakah reference idempotency sudah cukup jelas? (mis. `SourceDocumentId + PostingType + PostingVersion`)

## 9. POS dan Mobile Warehouse
- [ ] Apakah model integrasi POS sudah jelas antara ERP/Tenant DB vs POS Local DB?
- [ ] Apakah mekanisme sync, inbox/outbox, watermark, dan config version sudah cukup?
- [ ] Apakah Mobile Warehouse hanya input/review dan tidak langsung posting stock ledger?
- [ ] Apakah exception seperti unknown barcode, selisih hitung, dan receiving issue sudah terwadahi?

## 10. Finance dan settlement
- [ ] Apakah struktur CoA, jurnal, payment, tender, settlement, dan reconciliation sudah cukup?
- [ ] Apakah hubungan AP/AR dengan purchase/sales document sudah jelas?
- [ ] Apakah kebutuhan pajak sudah dipikirkan di level data model?
- [ ] Apakah perubahan setting payment channel dari waktu ke waktu sudah terakomodasi?

## 11. Kesiapan reporting dan operasional
- [ ] Apakah model sudah mendukung kebutuhan reporting utama?
- [ ] Apakah report dibedakan dari transaksi inti?
- [ ] Apakah metadata file, attachment, dan notification sudah cukup untuk kebutuhan awal?
- [ ] Apakah ada area yang berpotensi berat secara volume data dan perlu dipikirkan sejak awal?

## 12. Pertanyaan review yang wajib diajukan
- [ ] Entity mana yang menjadi **master data**, mana yang menjadi **transaksi**, mana yang hanya **log/cache/projection**?
- [ ] Di mana lokasi **source of truth** untuk stok, pembayaran, dan invoice?
- [ ] Dokumen mana saja yang bisa **partial**, **retry**, atau **repost**?
- [ ] Proses mana yang butuh **approval** atau **review manual**?
- [ ] Apakah ada flow bisnis nyata di lapangan yang belum tercermin di model?

---

## Ringkasan fokus review
Jika waktu review terbatas, prioritaskan 7 hal ini:
1. Boundary data benar atau tidak.
2. Ownership write jelas atau tidak.
3. Relasi dan cardinality realistis atau tidak.
4. Flow dokumen bisnis lengkap atau tidak.
5. Status penting cukup atau tidak.
6. Source of truth jelas atau tidak.
7. Audit / retry / idempotency sudah dipikirkan atau belum.

---

## Catatan reviewer
- Area yang sudah jelas:
- Area yang perlu dikonfirmasi:
- Area yang berisiko saat implementasi:
- Saran revisi data model:
