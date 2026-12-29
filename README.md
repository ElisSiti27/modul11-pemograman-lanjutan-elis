# Modul 11 - Destructor pada Python

Repository ini berisi kumpulan contoh program Python untuk mempelajari **destructor** atau metode `__del__` dalam pemrograman berorientasi objek (OOP).

Materi ini dibuat untuk pemula yang ingin memahami cara menjalankan proses pembersihan atau penutupan sumber daya sebelum objek dihapus dari memori.

## Materi yang Dipelajari

Dalam folder ini terdapat contoh penggunaan destructor untuk:

- Menampilkan pesan ketika objek dibuat dan dihapus.
- Menutup koneksi database secara sederhana.
- Menutup file setelah proses penulisan selesai.
- Melihat perbedaan destructor pada objek yang ada di dalam dan di luar lingkup fungsi.
- Menyelesaikan latihan dan tugas penggunaan destructor.

## Struktur Folder

| Nama File | Penjelasan |
| --- | --- |
| `KonsepDestruktor.py` | Contoh dasar penggunaan konstruktor `__init__` dan destructor `__del__`. |
| `LatihanDestruktor.py` | Contoh penggunaan destructor untuk menutup koneksi database. |
| `DestruktorSkalaLingkup.py` | Contoh destructor pada objek yang dibuat di dalam fungsi. |
| `DestruktorSkalaLingkup2.py` | Contoh objek yang dibuat dalam fungsi tetapi dikembalikan dan tetap digunakan. |
| `StudiKasus.py` | Contoh membuka, menulis, dan menutup file menggunakan destructor. |
| `TugasDestruktor.py` | Tugas untuk membuat objek pengelola file. |
| `contoh.txt` | File hasil penulisan dari `StudiKasus.py`. |
| `output.txt` | File hasil penulisan dari `TugasDestruktor.py`. |

## Apa Itu Destructor?

Destructor adalah metode khusus dengan nama `__del__`. Destructor dijalankan saat objek tidak lagi digunakan atau dihapus dari memori.

Contoh dasar:

```python
class Contoh:
    def __init__(self, nama):
        self.nama = nama
        print(f"Objek {self.nama} telah dibuat.")

    def __del__(self):
        print(f"Objek {self.nama} telah dihapus.")


obj = Contoh("Objek1")
del obj
```

Pada contoh di atas:

- `__init__` dijalankan saat objek dibuat.
- `__del__` dijalankan saat objek dihapus menggunakan `del`.

## Cara Menjalankan

### 1. Pastikan Python sudah terpasang

Buka terminal atau Command Prompt, lalu periksa Python dengan perintah berikut:

```bash
python --version
```

Jika Python belum terpasang, instal Python terlebih dahulu dan pastikan opsi **Add Python to PATH** dipilih saat instalasi.

### 2. Masuk ke folder project

```bash
cd Modul11_Elis
```

### 3. Jalankan salah satu file

Contoh menjalankan file konsep destructor:

```bash
python KonsepDestruktor.py
```

Contoh menjalankan studi kasus file:

```bash
python StudiKasus.py
```

## Contoh Hasil Program

Untuk `KonsepDestruktor.py`, hasilnya dapat berupa:

```text
Objek Objek1 telah dibuat.
Objek Objek1 telah dihapus.
```

Untuk `StudiKasus.py`, data pada file `contoh.txt` akan ditulis, kemudian file ditutup secara otomatis oleh destructor.

## Catatan untuk Pemula

- Destructor tidak selalu dijalankan pada waktu yang sangat pasti karena Python menggunakan sistem pengelolaan memori otomatis.
- Untuk menutup file atau koneksi database secara aman, penggunaan `with` atau metode penutup seperti `close()` lebih direkomendasikan pada program nyata.
- Contoh pada repository ini dibuat sebagai bahan pembelajaran untuk memahami konsep destructor dengan cara sederhana.

## Tujuan Pembelajaran

Setelah mempelajari project ini, diharapkan dapat:

1. Memahami tujuan metode `__init__`.
2. Memahami cara kerja metode `__del__`.
3. Mengenal proses pembuatan dan penghapusan objek.
4. Memahami penggunaan destructor untuk menutup file.
5. Mengenal pengaruh lingkup fungsi terhadap umur objek.
