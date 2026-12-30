# Railway Manager Indonesia

Simulasi pengelolaan stasiun dan perjalanan kereta di Pulau Jawa. Versi 60 dirancang untuk layar HP mendatar.

![Stasiun Poris dalam mode landscape](poris.jpg)

## Mainkan

Buka `index.html` di browser yang mendukung WebGL. Putar HP ke posisi mendatar dan pilih **Bikin Karier Baru** atau **Impor Karier** untuk memuat berkas simpanan V58, V59, atau V60.

Gunakan **Susuri rel** untuk mengikuti jalur antarstasiun dan **Naik KA 3D** untuk mengikuti perjalanan. Pilih kamera **Peron** saat kereta berhenti atau **Sorot** untuk pergantian sudut otomatis. Pengaturan grafis Lite dan HD ada di menu **Kamera**.

Karier tersimpan di browser. Ekspor karier sebelum berpindah browser atau perangkat.

## Pengembangan

HTML, CSS, JavaScript, dan aset game sudah tergabung dalam `index.html`. Tidak perlu instalasi dependensi. Untuk menguji dengan server lokal, jalankan `python3 -m http.server 8000` dari direktori proyek lalu buka http://localhost:8000.
