# Antrian Photobooth

- Pengunjung: `/` (daftar) lalu otomatis pindah ke `/antrian.html` (kode, orang di depan, estimasi ±menit, hitung mundur 2 menit)
- Admin: `/admin.html` (panggil, konfirmasi, lewati, selesai, pengaturan)

## Deploy ke Netlify
1. Upload folder ini ke GitHub (atau pakai `netlify deploy --prod` dari Netlify CLI).
   Drag & drop folder biasa TIDAK cukup karena Function butuh install paket.
2. Netlify > Site configuration > Environment variables > tambah `ADMIN_PASSWORD` = password pilihanmu.
3. Deploy ulang. Data antrian tersimpan otomatis di Netlify Blobs (tanpa database tambahan).
4. Buat QR dari alamat situs untuk ditempel di lokasi photobooth.
