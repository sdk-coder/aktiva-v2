# PRD - Pilar 1: Landing Page, Tenant Control Panel & Super Admin Control Plane

## 1. Ringkasan Eksekutif (Overview)
**Pilar 1** berfungsi sebagai pintu gerbang (*front-door*) sekaligus pusat kendali platform SaaS Aktiva V2. Sistem ini menangani proses akuisisi pelanggan (Landing Page), *onboarding* mandiri (Pendaftaran Tenant & Alokasi Database), manajemen akun/pembayaran (Tenant Control Panel), serta operasional internal platform (Super Admin Control Plane).

Tenant Control Panel dan Super Admin Control Plane dirancang sebagai **dua aplikasi web terpisah** dengan domain, deployment, tampilan, dan permission yang berbeda, namun tetap memakai infrastruktur **Master DB / Control Plane DB** yang sama.

## 2. Target Pengguna (User Personas)
1.  **Pengunjung (Prospect):** Calon pengguna yang meninjau fitur/harga dan melakukan registrasi.
2.  **Tenant Owner & Staf Tagihan:** Pemilik bisnis yang sudah mendaftar. Membutuhkan akses kontrol terhadap tagihan, nama domain, limitasi kuota langganan, dan pembuatan/konfigurasi toko. (Bisa mendelegasikan akses penagihan ke staf Finance tanpa akses operasional gudang).
3.  **Super Admin (Internal Aktiva):** Tim *backend* yang mengelola global tenant, aktivasi/deaktivasi promo *trial*, pelacakan tiket pengaduan, dan penyesuaian regulasi limitasi layanan.

## 3. Fitur Utama & Aturan Bisnis (Business Rules)

### A. Pemisahan Aplikasi Control Plane
- **Tenant Control Panel:** Aplikasi eksternal untuk tenant owner dan staf billing. Fokus pada onboarding, subscription, invoice, domain, cabang, aktivasi aplikasi, dan support ticket milik tenant sendiri.
- **Super Admin Control Plane:** Aplikasi internal Aktiva. Fokus pada operasi lintas tenant, pengaturan aplikasi/platform, pricing plan, entitlement, provisioning, billing exception, support queue, dan audit operasional.
- **Shared Control Plane DB:** Kedua aplikasi membaca/menulis ke database Control Plane yang sama, tetapi melalui API/service layer dengan policy otorisasi berbeda.
- **Separation Boundary:** Super Admin dan tenant user tidak boleh berbagi layout, menu, session policy, atau permission model yang sama. Admin internal wajib menggunakan role internal dan audit trail terpisah.

### B. Landing Page & Pemasaran
- **Tech Stack:** Fleksibel menggunakan **Nuxt.js** atau murni **.NET 10 Razor Pages** untuk memastikan pemuatan yang instan dan visibilitas SEO maksimum (*Server-Side Rendering*).
- **Global Event Toggle:** Opsi promosi "Coba Gratis 14 Hari" (*Free Trial*) tidak statis. Super Admin memiliki saklar *(toggle)* untuk menyalakan atau mematikan periode uji coba 14 hari ini bergantung pada momentum (misal: dimatikan saat tidak ada *campaign*).

### C. Pembuatan Tenant & Otomasi Infrastruktur (Identity Workflow)
- **Verifikasi Ekstra:** Sistem mewajibkan **Verifikasi Email** setelah pendaftaran untuk menekan pendaftaran bodong (bot/spam) ke database. Mendukung juga Single-Sign On (SSO) Google.
- **Resolusi Domain:**
  - Pengecekan otomatis ketersediaan **Subdomain** (misal: `toko.aktiva.com`).
  - Mendukung konfigurasi **Custom Domain** (misal: `erp.toko-saya.com`). Control Panel harus memiliki instruksi & validasi *CNAME/A Record* dari klien.
- **Auto-Provisioning Database Bersyarat:** 
  - *Database Tenant* otomatis dibuat / disiapkan sesuai kerangka migrasi ketika toko dibuat.
  - Pembatasan berjenjang spesifik berdasarkan langganan (Misal: Lite = 1 Cabang; Pro = 5 Cabang + Buka Modul Fitur Lanjutan).

### D. Tenant Control Panel (Tenant Dashboard)
- **Modul Billing & Invoicing (Xendit / Midtrans):**
  - Pembuatan *Invoice* otomatis per siklus tagihan (Bulanan/Tahunan). Pembayaran terintegrasi via *Virtual Account*/QRIS.
  - **Log Aktivitas Billing (*Audit Trail*):** Pantauan aktivitas kapan pengguna mengubah paket, tanggal jatuh tempo, dan rekaman status (Menunggu Pembayaran, Lunas, Dibatalkan).
- **Delegasi Keuangan Lanjut:** Fasilitas *"Invite Team"* untuk mendaftarkan staf akuntan perusahaan ke Control Panel sehingga khusus dapat mengunduh faktur/membayar, tapi **tanpa** memiliki akses *login* ke ERP.
- **Manajemen Aplikasi Tenant:** Tenant owner dapat melihat aplikasi yang aktif, aplikasi yang tersedia untuk diaktifkan, status trial, limit kuota, serta add-on yang melekat pada tenant.
- **Support & Helpdesk:** Sistem pengajuan *(submit)* Tiket Laporan Kelalaian/Bug dari pemilik langsung kepada tim Aktiva.
- **Konfigurasi Web App (*White-label*):** Mengganti logo login ERP dengan mengunggah gambar logo perusahaan secara dinamis untuk memperkuat status Custom Domain.
- **Aturan Masa Tenggang (Grace Period):** Apabila siklus terlewat tidak langsung men-suspend operasional toko ritel. Hanya beralih pada modus *Masa Tenggang* (beberapa hari) agar antrean kasir tidak *stuck* mendadak. 

### E. Super Admin Control Plane (Internal Backend)
- **Tenant & Ticket Management:** Manajemen status Klien (Aktif, Masa Tenggang, Suspensi, Banned). Merespons daftar antrean "Support Tiket" jika ada kendala di lapangan.
- **Master Plan Management:** *CRUD* paket harga, penetapan Batas/Kuota Maksimal (kuota cabang, kuota alat kasir, kuota modul).
- **Application Catalog Management:** Mengelola daftar aplikasi yang tersedia di platform Aktiva, termasuk status aktif, trial, add-on, dependensi integrasi, dan entitlement default.
- **Tenant Application Activation:** Mengaktifkan/nonaktifkan aplikasi tertentu untuk tenant tertentu, termasuk limit per aplikasi dan status provisioning masing-masing.
- **Provisioning & Tenant Operations Monitor:** Memantau status pembuatan database tenant, migrasi awal, konfigurasi subdomain/custom domain, kegagalan provisioning, dan proses retry manual yang aman.
- **Billing Exception & Manual Override:** Mengelola pengecualian operasional seperti perpanjangan masa tenggang, koreksi status pembayaran, voucher/promo khusus, dan penyesuaian paket dengan alasan yang wajib tercatat.
- **Internal Audit Trail:** Semua aksi Super Admin yang berdampak pada tenant, paket, pembayaran, limit, domain, atau suspensi harus tersimpan dalam log audit internal.
- **Batas Akses Data Tenant:** Super Admin tidak otomatis memiliki akses bebas ke data transaksi tenant. Jika diperlukan untuk support, akses harus berbasis izin, tercatat, dan memiliki alasan operasional yang jelas.

## 4. Requirement Non-Fungsional & Teknis Database
- **Database Control Plane (Tabel Master SaaS):** `Tenants`, `TenantUsers`, `Applications`, `TenantApplications`, `Subscriptions`, `SubscriptionItems`, `Invoices`, `PricingPlans`, `AppEntitlements`, `FeatureLocks`, `PaymentsLog`, `SupportTickets`, `AdminUsers`, `AdminRoles`, `AdminAuditLogs`, `ProvisioningJobs`, `DomainVerifications`.
- **Integrasi Keamanan API:** Menggunakan OAuth2 / JWT yang diterbitkan dari domain Control Plane untuk divalidasi oleh Web ERP saat *login*..
- **Pemisahan Aplikasi:** Tenant Control Panel dan Super Admin Control Plane harus dapat di-deploy sebagai aplikasi web terpisah, idealnya pada domain berbeda seperti `portal.aktiva.id` dan `admin.aktiva.id`.
- **Shared Infrastructure, Isolated Access:** Walaupun memakai Control Plane DB yang sama, akses data harus selalu melalui policy otorisasi yang membedakan tenant user dan admin internal.
