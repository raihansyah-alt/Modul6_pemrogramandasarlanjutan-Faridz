# Modul 6 - Pemrograman Dasar Lanjutan

Kumpulan program praktikum Python untuk mempelajari beberapa cara menyusun program melalui contoh menghitung luas segitiga dan menghitung gaji karyawan.

Materi ditujukan untuk pemula. Setiap file dapat dijalankan secara terpisah.

## Isi project

| File | Materi utama |
| --- | --- |
| `Prosedural.py` | Fungsi yang meminta input, menghitung luas segitiga, dan menampilkan hasil. |
| `Fungsional.py` | Memisahkan fungsi input dan perhitungan; menggunakan parameter serta `return`. |
| `OOP.py` | Dasar pemrograman berorientasi objek (OOP) melalui kelas `Segitiga`. |
| `ProgramManajemenKaryawan.py` | Kelas dan objek karyawan, atribut, metode, kondisi, serta bonus berdasarkan performa. |

## Persiapan

Pastikan Python sudah terpasang. Periksa melalui terminal:

```bash
python --version
```

Tidak ada paket tambahan yang diperlukan.

## Menjalankan program

Buka terminal di folder project, lalu jalankan salah satu file:

```bash
python Prosedural.py
python Fungsional.py
python OOP.py
python ProgramManajemenKaryawan.py
```

Program `Prosedural.py`, `Fungsional.py`, dan `ProgramManajemenKaryawan.py` meminta input melalui terminal. Masukkan nilai numerik untuk ukuran segitiga dan gaji. Untuk pertanyaan performa pada program karyawan, jawab `yes` atau `no`.

## Ringkasan konsep

### Fungsi dan parameter

Fungsi adalah kumpulan instruksi bernama yang bisa dipanggil. Parameter adalah nilai yang diterima fungsi untuk diproses. Contohnya, `hitung_luas(alas, tinggi)` menerima alas dan tinggi.

### `input`, tipe data, dan konversi

`input()` membaca masukan pengguna sebagai teks (`str`). `float()` mengubah teks menjadi angka yang dapat memiliki desimal, sedangkan `int()` mengubahnya menjadi bilangan bulat. Masukan yang bukan angka akan menyebabkan error; validasi input belum diterapkan di program ini.

### `print` dan `return`

`print()` menampilkan informasi ke terminal. `return` mengirimkan hasil dari fungsi agar dapat disimpan atau digunakan oleh bagian program lain. `Prosedural.py` langsung mencetak luas, sedangkan `Fungsional.py` mengembalikan hasil perhitungannya.

### Tuple dan unpacking

`input_alas_dan_tinggi()` di `Fungsional.py` mengembalikan dua nilai sebagai tuple. Baris `alas, tinggi = input_alas_dan_tinggi()` membagi nilai tersebut ke dua variabel; ini disebut unpacking.

### Kelas, objek, atribut, dan metode

Kelas adalah cetak biru untuk membuat objek. Objek adalah wujud yang dibuat dari kelas. Atribut menyimpan data objek, sedangkan metode adalah fungsi yang berada di dalam kelas.

Di `OOP.py`, kelas `Segitiga` menyimpan atribut `alas` dan `tinggi`, dan metode `get_luas()` menghitung luasnya. `__init__` mengatur data awal saat objek dibuat. Parameter `self` merujuk ke objek yang sedang digunakan.

Di `ProgramManajemenKaryawan.py`, `nama`, `jabatan`, dan `gaji` adalah atribut setiap objek karyawan. `bonus_tahunan` adalah atribut kelas yang nilainya digunakan bersama oleh kelas `Karyawan`.

### Kondisi dan boolean

`if` dan `else` memilih instruksi berdasarkan kondisi. Nilai boolean hanya memiliki dua kemungkinan: `True` atau `False`. Program karyawan memberi bonus jika `performa_baik` bernilai `True`.

`lower()` mengubah teks menjadi huruf kecil, sementara `==` membandingkan dua nilai. Karena itu, jawaban `YES` juga cocok dengan pemeriksaan `'yes'`. Jawaban dengan spasi tambahan, seperti `yes `, belum ditangani.

### F-string

F-string, seperti `f"Total Gaji: {gaji}"`, menyisipkan nilai variabel ke dalam teks yang ditampilkan.

## Catatan

- Rumus luas segitiga yang digunakan adalah `0.5 * alas * tinggi`.
- `Fungsional.py` juga langsung menghitung dan menampilkan contoh dengan alas `5` dan tinggi `10` sebelum meminta input.
- `OOP.py` menggunakan nilai contoh yang sudah ditentukan, sehingga tidak meminta input.
- Program-program ini adalah contoh praktikum dasar, bukan aplikasi dengan validasi input atau penyimpanan data.
