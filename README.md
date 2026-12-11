# LATIHAN PERTEMUAN 11–12
## A. Konsep

### 1. Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto` pada tombol card?

Class `h-100` berfungsi untuk membuat semua card memiliki tinggi yang sama dalam satu baris, sehingga tampilannya lebih rapi dan sejajar.

Sedangkan `mt-auto` berfungsi memberikan jarak otomatis di bagian atas tombol agar tombol berada di bagian bawah card, meskipun isi teks setiap card memiliki panjang yang berbeda.

### 2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.

Empat cara menutup modal Bootstrap adalah:

1. Menekan tombol Close atau Batal yang menggunakan atribut `data-bs-dismiss="modal"`.
2. Menekan tombol Escape pada keyboard.
3. Mengklik area luar modal atau backdrop.
4. Menggunakan JavaScript dengan perintah `bootstrap.Modal.getInstance(modal).hide()`.

Dua opsi untuk mencegah modal tertutup secara tidak sengaja adalah:

- `data-bs-backdrop="static"` untuk mencegah modal tertutup ketika area luar modal diklik.
- `data-bs-keyboard="false"` untuk mencegah modal tertutup menggunakan tombol Escape.

### 3. Jelaskan manfaat `event.relatedTarget` pada event `show.bs.modal`.

`event.relatedTarget` berfungsi untuk mengambil informasi dari tombol yang digunakan untuk membuka modal.

Dengan menggunakan atribut `data-*`, informasi seperti NIM dan nama mahasiswa dapat dikirim ke dalam modal secara otomatis.

Dengan demikian, satu modal dapat digunakan untuk menampilkan detail beberapa mahasiswa yang berbeda tanpa harus membuat modal baru untuk setiap mahasiswa.

### 4. Apa perbedaan perilaku `offcanvas` dan `offcanvas-lg` di layar 375 px dan 1280 px?

Pada layar 375 px, keduanya berfungsi sebagai panel samping yang tersembunyi dan dapat dibuka menggunakan tombol Menu.

Pada layar 1280 px:

- `offcanvas` tetap berfungsi sebagai panel geser yang dapat dibuka dan ditutup.
- `offcanvas-lg` berubah menjadi tampilan sidebar biasa karena lebar layar sudah mencapai breakpoint 992 px.

Jadi, `offcanvas-lg` lebih cocok digunakan untuk membuat sidebar responsif pada dashboard.

### 5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?

Sidebar sebaiknya hanya berisi navigasi agar pengguna lebih mudah berpindah dari satu halaman ke halaman lainnya.

Menu seperti Dashboard, Mahasiswa, dan Nilai dapat ditempatkan di sidebar. Sementara itu, statistik, tabel, pencarian, dan informasi lainnya sebaiknya ditempatkan di area konten utama.

Dengan pembagian tersebut, tampilan dashboard menjadi lebih terstruktur, rapi, dan mudah digunakan.

### 6. Apa perbedaan event `input` dan `change` pada kotak pencarian?

Event `input` akan berjalan setiap kali pengguna mengetik, menghapus, atau mengubah isi kotak pencarian.

Sedangkan event `change` biasanya berjalan setelah pengguna selesai mengubah nilai input, misalnya ketika keluar dari kolom pencarian.

Untuk membuat fitur pencarian secara langsung atau real-time, event `input` lebih tepat digunakan karena hasil pencarian dapat berubah setiap kali pengguna mengetik.

### 7. Kapan memakai toast, alert, dan modal? Berikan contoh SIAKAD untuk masing-masing.

Ketiga komponen tersebut memiliki fungsi yang berbeda:

1. **Toast**

   Digunakan untuk menampilkan pemberitahuan singkat yang dapat menghilang secara otomatis.

   Contoh: Menampilkan pesan "Data mahasiswa berhasil ditambahkan" setelah pengguna menyimpan data mahasiswa.

2. **Alert**

   Digunakan untuk memberikan informasi penting atau peringatan yang perlu diperhatikan pengguna.

   Contoh: Menampilkan pesan kesalahan ketika NIM yang dimasukkan sudah terdaftar.

3. **Modal**

   Digunakan untuk menampilkan formulir, informasi, atau meminta konfirmasi sebelum pengguna melakukan tindakan tertentu.

   Contoh: Menampilkan konfirmasi sebelum menghapus data mahasiswa.

---

**Kesimpulan**

Materi pertemuan 11–12 membahas penggunaan Card, Modal, Sidebar Offcanvas, Tabel, Pencarian Real-time, Alert, dan Toast pada dashboard SIAKAD Mini.

Dengan memahami materi tersebut, halaman dashboard dapat dibuat lebih terstruktur, responsif, dan memiliki fitur interaktif yang memudahkan pengguna.
