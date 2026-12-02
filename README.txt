Portofolio Isma Elan Maulani, S.T.
==================================

Isi:
- index.html  : seluruh halaman (HTML + CSS + JavaScript, tanpa framework)
- foto.jpg    : foto profil
- cert/       : gambar sertifikat
- award/      : gambar penghargaan
- logo/       : logo kampus

Cara pakai:
1. Ekstrak zip ini.
2. Buka index.html di browser untuk melihat langsung, atau
3. Upload seluruh isi folder ke hosting statis (Vercel, Netlify, GitHub Pages, cPanel).
   Pastikan index.html dan folder cert/, award/, logo/ berada di folder yang sama.

Mengubah data:
Buka index.html dengan editor teks, cari bagian:
- CONFIG  : email, WhatsApp, ResearchGate, Google Scholar, LinkedIn
- PUBS    : daftar publikasi
- CERTS   : daftar sertifikat
- AWARDS  : daftar penghargaan & Hall of Fame
- EXP     : pengalaman kerja

Catatan:
- Email tujuan formulir: ismaproject043@gmail.com (CONFIG.email).
  Tanpa pengaturan lain, tombol "Kirim Pesan" membuka aplikasi email / Gmail pengunjung.
- Agar pesan LANGSUNG masuk ke email tanpa membuka aplikasi (setelah di-hosting sendiri):
  1. Daftar gratis di https://formspree.io dengan email ismaproject043@gmail.com
  2. Buat form baru, salin URL-nya (contoh: https://formspree.io/f/abcd1234)
  3. Tempel di index.html pada CONFIG.formEndpoint:'https://formspree.io/f/abcd1234'
- Font dimuat dari Google Fonts, jadi perlu koneksi internet.

SEO / Sitemap:
- sitemap.xml, robots.txt dan vercel.json sudah disertakan.
- Halaman yang diindeks: / (Home), /about, /portfolio, /services, /contact.
  Masing-masing punya judul & deskripsi Google sendiri dan langsung membuka bagiannya.
- PENTING: semua alamat memakai https://ismaelan.vercel.app sebagai contoh.
  Jika domain Anda berbeda, ganti teks "https://ismaelan.vercel.app" di:
  index.html (2 tempat di <head> + const SITE), sitemap.xml, robots.txt.
- Setelah online: daftarkan di Google Search Console, lalu kirim sitemap.xml.
