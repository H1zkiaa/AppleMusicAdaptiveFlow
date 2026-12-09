# Apple Music Adaptive Flow

Prototype interaktif (single-file HTML) yang mensimulasikan fitur **Adaptive Flow** pada aplikasi Apple Music: antrean lagu yang menyesuaikan diri secara otomatis berdasarkan perilaku dan preferensi pendengar selama satu sesi.

🔗 **Live demo:** https://USERNAME.github.io/AppleMusicAdaptiveFlow/

> Buka di browser desktop atau HP. Tampilan dirancang dalam frame ala iPhone (393 × 852).

## Fitur Utama

- **Adaptive queue**: antrean dibuat ulang berdasarkan energi, tempo, mood, dan genre lagu yang sedang diputar.
- **Shape My Flow**: panel kontrol manual dengan slider *Familiar ↔ Discovery*, *Chill ↔ Energetic*, *Mainstream ↔ Indie*, dan *Same Genre ↔ Explore*.
- **Flow Feedback**: saat lagu di-skip lebih awal, muncul chip alasan (mis. "Don't like this song") yang langsung memengaruhi rekomendasi berikutnya.
- **Why this song?**: penjelasan kenapa sebuah lagu direkomendasikan, plus tombol *More like this* / *Less like this*.
- **Use Listening History**: toggle untuk memakai atau mengabaikan riwayat dengarkan.
- **Player & Queue view**: mini player, now playing, scrubber, dan daftar antrean seperti Apple Music.

## Cara Menjalankan

Tidak perlu instalasi. Cukup buka `index.html` di browser, atau kunjungi link live demo di atas.

```bash
git clone https://github.com/USERNAME/AppleMusicAdaptiveFlow.git
cd AppleMusicAdaptiveFlow
# lalu buka index.html di browser
```

## Teknologi

- HTML, CSS, dan JavaScript vanilla (tanpa framework dan tanpa dependensi eksternal)
- Katalog lagu berupa data dummy di dalam file; tidak ada audio asli dan tidak ada koneksi ke Apple Music

## Catatan

Ini adalah **prototype untuk keperluan akademik/demonstrasi**. Bukan produk resmi dan tidak berafiliasi dengan Apple Inc. Nama, judul lagu, dan artis hanya dipakai sebagai contoh data.

## Pembuat

Hizkia Mahendrajaya
Bisnis Digital, Fakultas Ekonomi dan Bisnis, Universitas Padjadjaran
