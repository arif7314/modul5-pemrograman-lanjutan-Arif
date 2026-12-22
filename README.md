# Modul Praktikum 5: Tipe Data dan Casting

Project ini berisi contoh-contoh Python untuk mempelajari tipe data dan casting (mengubah nilai dari satu tipe data ke tipe data lain). Materi ditujukan untuk pemula dan setiap file dapat dijalankan secara terpisah.

## Materi yang dipelajari

- **Tipe data dasar**: `int` (bilangan bulat), `float` (bilangan desimal), `str` (teks), dan `bool` (benar atau salah).
- **Casting implisit**: Python mengubah tipe data secara otomatis, misalnya saat bilangan bulat dijumlahkan dengan bilangan desimal.
- **Casting eksplisit**: kita mengubah tipe data menggunakan fungsi seperti `int()`, `float()`, `str()`, dan `bool()`.
- **Konversi koleksi**: mengubah data menjadi `list`, `tuple`, `set`, atau `dict`.
- **Penanganan kesalahan**: menggunakan `try` dan `except` saat teks yang bukan angka tidak dapat dikonversi menjadi angka.
- **Latihan**: menerima input, menghitung luas persegi panjang, dan menyimpan data pengguna dalam dictionary.

## Daftar file

| File | Isi |
| --- | --- |
| `TipeData.py` | Contoh tipe data dasar: integer, float, string, dan boolean. |
| `CastingImplisit.py` | Contoh konversi tipe data otomatis oleh Python. |
| `CastingEksplisit.py` | Contoh mengubah teks angka menjadi integer. |
| `CastingInput.py` | Mengubah input pengguna dan menggabungkan teks dengan angka. |
| `CastingInt().py` | Contoh konversi ke integer menggunakan `int()`. |
| `CastingPloat().py` | Contoh konversi ke float menggunakan `float()`. |
| `CastingStr().py` | Contoh konversi ke string menggunakan `str()`. |
| `CastingBool().py` | Contoh konversi ke boolean menggunakan `bool()`. |
| `KonversiList().py` | Mengubah string menjadi list karakter. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set untuk menghilangkan duplikat. |
| `KonversiDict().py` | Mengubah pasangan data menjadi dictionary. |
| `ErrorHandeling.py` | Menangani kesalahan saat mengubah teks non-angka menjadi integer. |
| `LatihanCasting.py` | Menghitung luas persegi panjang dari input panjang dan lebar. |
| `LatihanCasting2.py` | Membaca data pengguna dan menyimpannya dalam dictionary. |

## Persiapan

Pastikan Python sudah terpasang. Tidak ada library tambahan yang diperlukan untuk menjalankan contoh-contoh dalam project ini.

## Cara menjalankan

Buka terminal di folder project, lalu jalankan file yang ingin dipelajari. Contohnya:

```powershell
python TipeData.py
```

Pada Windows, perintah berikut juga dapat digunakan:

```powershell
py TipeData.py
```

Ganti `TipeData.py` dengan nama file lain untuk mencoba contoh yang berbeda. File latihan akan meminta input melalui terminal. Saat diminta memasukkan angka desimal, gunakan titik, misalnya `3.5`.

## Catatan untuk pemula

- `input()` selalu memberikan hasil berupa teks. Gunakan `int()` atau `float()` sebelum melakukan perhitungan dengan input angka.
- Konversi seperti `int("abc")` akan menimbulkan `ValueError` karena `"abc"` bukan angka.
- `set` menghilangkan nilai duplikat dan tidak menjamin urutan elemen.
- Nama `CastingPloat().py` mengikuti nama file yang tersedia di modul; isi file tersebut mendemonstrasikan konversi ke `float`.
