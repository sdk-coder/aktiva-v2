# PRD - Pilar 1: Landing Page & Control Panel (SaaS Portal)

## 1. Ringkasan Eksekutif (Overview)
**Pilar 1** berfungsi sebagai pintu gerbang (*front-door*) ekosistem Aktiva V2. Sistem ini menangani proses akuisisi pelanggan (Landing Page), *onboarding* mandiri (Pendaftaran Toko & Alokasi Database), dan manajamen akun/pembayaran (Billing & Control Panel) yang berinteraksi langsung dengan **Master DB (Control Plane)**.

## 2. Target Pengguna (User Personas)
1.  **Pengunjung (Prospect):** Calon pengguna yang meninjau fitur/harga dan melakukan registrasi.
2.  **Tenant Owner & Staf Tagihan:** Pemilik bisnis yang sudah mendaftar. Membutuhkan akses kontrol terhadap tagihan, nama domain, limitasi kuota langganan, dan pembuatan/konfigurasi toko. (Bisa mendelegasikan akses penagihan ke staf Finance tanpa akses operasional gudang).
3.  **Super Admin (Internal Aktiva):** Tim *backend* yang mengelola global tenant, aktivasi/deaktivasi promo *trial*, pelacakan tiket pengaduan, dan penyesuaian regulasi limitasi layanan.

## 3. Fitur Utama & Aturan Bisnis (Business Rules)

### A. Landing Page & Pemasaran
- **Tech Stack:** Fleksibel menggunakan **Nuxt.js** atau murni **.NET 10 Razor Pages** untuk memastikan pemuatan yang instan dan visibilitas SEO maksimum (*Server-Side Rendering*).
- **Global Event Toggle:** Opsi promosi "Coba Gratis 14 Hari" (*Free Trial*) tidak statis. Super Admin memiliki saklar *(toggle)* untuk menyalakan atau mematikan periode uji coba 14 hari ini bergantung pada momentum (misal: dimatikan saat tidak ada *campaign*).

### B. Pembuatan Toko & Otomasi Infrastruktur (Identity Workflow)
- **Verifikasi Ekstra:** Sistem mewajibkan **Verifikasi Email** setelah pendaftaran untuk menekan pendaftaran bodong (bot/spam) ke database. Mendukung juga Single-Sign On (SSO) Google.
- **Resolusi Domain:**
  - Pengecekan otomatis ketersediaan **Subdomain** (misal: `toko.aktiva.com`).
  - Mendukung konfigurasi **Custom Domain** (misal: `erp.toko-saya.com`). Control Panel harus memiliki instruksi & validasi *CNAME/A Record* dari klien.
- **Auto-Provisioning Database Bersyarat:** 
  - *Database Tenant* otomatis dibuat / disiapkan sesuai kerangka migrasi ketika toko dibuat.
  - Pembatasan berjenjang spesifik berdasarkan langganan (Misal: Lite = 1 Cabang; Pro = 5 Cabang + Buka Modul Fitur Lanjutan).

### C. Control Panel Manajemen (Tenant Dashboard)
- **Modul Billing & Invoicing (Xendit / Midtrans):**
  - Pembuatan *Invoice* otomatis per siklus tagihan (Bulanan/Tahunan). Pembayaran terintegrasi via *Virtual Account*/QRIS.
  - **Log Aktivitas Billing (*Audit Trail*):** Pantauan aktivitas kapan pengguna mengubah paket, tanggal jatuh tempo, dan rekaman status (Menunggu Pembayaran, Lunas, Dibatalkan).
- **Delegasi Keuangan Lanjut:** Fasilitas *"Invite Team"* untuk mendaftarkan staf akuntan perusahaan ke Control Panel sehingga khusus dapat mengunduh faktur/membayar, tapi **tanpa** memiliki akses *login* ke ERP.
- **Support & Helpdesk:** Sistem pengajuan *(submit)* Tiket Laporan Kelalaian/Bug dari pemilik langsung kepada tim Aktiva.
- **Konfigurasi Web App (*White-label*):** Mengganti logo login ERP dengan mengunggah gambar logo perusahaan secara dinamis untuk memperkuat status Custom Domain.
- **Aturan Masa Tenggang (Grace Period):** Apabila siklus terlewat tidak langsung men-suspend operasional toko ritel. Hanya beralih pada modus *Masa Tenggang* (beberapa hari) agar antrean kasir tidak *stuck* mendadak. 

### D. Super Admin Control Panel (Internal Backend)
- **Tenant & Ticket Management:** Manajemen status Klien (Aktif, Masa Tenggang, Suspensi, Banned). Merespons daftar antrean "Support Tiket" jika ada kendala di lapangan.
- **Master Plan Management:** *CRUD* paket harga, penetapan Batas/Kuota Maksimal (kuota cabang, kuota alat kasir, kuota modul).

## 4. Requirement Non-Fungsional & Teknis Database
- **Database Control Plane (Tabel Master SaaS):** `Tenants`, `Subscriptions`, `Invoices`, `PricingPlans`, `FeatureLocks`, `PaymentsLog`, `SupportTickets`.
- **Integrasi Keamanan API:** Menggunakan OAuth2 / JWT yang diterbitkan dari domain Control Plane untuk divalidasi oleh Web ERP saat *login*..
