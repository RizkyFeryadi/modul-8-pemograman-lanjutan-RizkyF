# Modul 8: Enkapsulasi pada Python

Folder ini berisi contoh dan latihan tentang **enkapsulasi** dalam pemrograman berorientasi objek (OOP) menggunakan Python.

## Apa itu enkapsulasi?

Enkapsulasi adalah cara mengatur akses ke data di dalam sebuah class. Tujuannya agar data tidak diubah sembarangan dan perubahan dapat diperiksa terlebih dahulu.

Contohnya, saldo rekening sebaiknya tidak bisa diubah menjadi angka negatif. Class dapat menyimpan saldo sebagai atribut internal, lalu menyediakan method atau property yang memeriksa setiap perubahan.

## Konsep yang dipelajari

Python menggunakan tanda garis bawah sebagai penanda tingkat akses:

| Bentuk atribut | Makna sederhana |
| --- | --- |
| `nama` | **Public** — dapat digunakan langsung dari luar class. |
| `_nama` | **Protected** — masih dapat diakses, tetapi tanda `_` memberi isyarat agar atribut tidak diubah langsung. |
| `__nama` | **Private** — Python mengubah nama internalnya (*name mangling*) supaya tidak mudah diakses langsung. Ini bukan perlindungan keamanan mutlak. |

Modul ini juga mengenalkan:

- **Property** (`@property`) untuk membaca atribut melalui nama yang terlihat seperti atribut biasa.
- **Setter** (`@nama.setter`) untuk mengubah atribut sambil memeriksa nilai baru.
- **Validasi** untuk menolak data yang tidak sesuai aturan.
- **Pewarisan** (*inheritance*) dan **override** pada contoh mahasiswa.

## Isi folder

| File | Isi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut public dan protected serta akses melalui method. |
| `AccessModifiers.py` | Contoh public, protected, private, dan method untuk membaca data private. |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah serta contoh *name mangling*. |
| `PropertyDecorators.py` | Property nilai mahasiswa dengan setter yang memvalidasi rentang 0–100. |
| `LatihanAccessModifiers.py` | Studi kasus rekening bank dengan operasi deposit dan withdraw. |
| `StudiKasusEnkapsulasi.py` | Contoh nomor telepon dengan validasi 12 digit angka. |
| `TugasAccessModifiers.py` | Contoh `Student` dan `GraduateStudent`, termasuk pewarisan dan override method. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```bash
python KonsepEnkapsulasi.py
```

Ganti nama file untuk mencoba contoh lain. File `StudiKasusEnkapsulasi.py` dan `TugasAccessModifiers.py` meminta input lewat terminal.

Jika perintah `python` tidak dikenali di Windows, coba:

```powershell
py KonsepEnkapsulasi.py
```

Tidak ada paket tambahan yang perlu dipasang untuk contoh-contoh pada modul ini.

## Urutan belajar yang disarankan

1. Mulai dari `KonsepEnkapsulasi.py` untuk memahami public dan protected.
2. Baca `AccessModifiers.py` dan `SingleDoubleUnderscore.py` untuk memahami private dan *name mangling*.
3. Pelajari getter, setter, dan validasi melalui `PropertyDecorators.py`.
4. Lihat penerapan enkapsulasi pada data nomor telepon di `StudiKasusEnkapsulasi.py`.
5. Coba rekening bank interaktif di `LatihanAccessModifiers.py`, lalu pelajari pewarisan di `TugasAccessModifiers.py`.

## Catatan untuk pemula

- Protected (`_atribut`) tetap bisa diakses dari luar class di Python. Tanda garis bawah adalah konvensi agar kita tahu bahwa atribut tersebut sebaiknya diperlakukan sebagai bagian internal class.
- Private (`__atribut`) juga bukan mekanisme keamanan. Python hanya mengubah nama internalnya; contoh *name mangling* sengaja memperlihatkan hal ini.
- Validasi pada setter berjalan ketika nilai diubah melalui property. Pada beberapa contoh, nilai awal yang diberikan saat membuat objek langsung disimpan oleh constructor, sehingga belum tentu diperiksa oleh setter.
- Program rekening bank memakai input interaktif. Masukkan angka untuk saldo dan jumlah transaksi; input yang bukan angka dapat menyebabkan error.
