WEBSITE INVESTKUY - SIAP UNGGAH (VERCEL)
=========================================

Isi folder:
  index.html          Beranda
  alat/index.html     Halaman Finkuy Check (25 kalkulator + unduh PDF), alamatnya /alat
  vercel.json         Pengaturan Vercel (alamat rapi tanpa .html, cache gambar)
  logo.png            Logo InvestKuy
  founder.jpg         Foto Founder (Ardho Zuhri Falah)
  cofounder1.jpg      Foto Ahmad Faris Mu'tashim
  cofounder2.jpg      Foto Febrian Eka Putri
  cofounder3.jpg      Foto Amanda Dwi Putri
  cofounder4.jpg      Foto Farhan Lubis
  cofounder5.jpg      Foto M. Zidane Saputra Zus
  icon.png            Ikon tab browser (favicon)
  og.png              Gambar pratinjau saat link dibagikan

Cara deploy ke Vercel (paling mudah, tanpa Git):
  1. Masuk / daftar gratis di vercel.com.
  2. Buka vercel.com/drop.
  3. Seret folder "investkuy-website" (atau file investkuy-website.zip) ke halaman itu.
  4. Isi nama proyek, misalnya "investkuy", lalu klik Deploy.
  5. Website langsung aktif di https://investkuy.vercel.app (atau nama lain jika sudah dipakai).

Memperbarui website:
  Buka proyeknya di dashboard Vercel, lalu seret folder versi baru ke proyek itu.

Domain sendiri (opsional): Project > Settings > Domains, lalu ikuti petunjuk DNS.

Setelah alamat final diketahui (contoh: https://investkuy.vercel.app):
  Ganti baris og:image di index.html dari
    <meta property="og:image" content="og.png">
  menjadi alamat lengkap, misalnya
    <meta property="og:image" content="https://investkuy.vercel.app/og.png">
  supaya gambar pratinjau muncul di WhatsApp dan media sosial.

Catatan:
  - Huruf memakai Google Fonts dan pembuat PDF memakai jsPDF dari cdnjs, jadi website butuh internet.
  - Tanpa login, Vercel Drop hanya membuat website sementara yang akan kedaluwarsa.
    Login dulu (atau klik "Claim Project") supaya website tetap aktif.
