# Modul 5 — Tipe Data dan Casting Python

Project ini berisi contoh dan latihan Python dasar tentang tipe data, konversi tipe data (*casting*), konversi struktur data, serta penanganan kesalahan saat mengubah nilai.

## Tujuan Pembelajaran

Setelah mempelajari file-file dalam folder ini, diharapkan dapat:

- Mengenali tipe data `int`, `float`, `str`, dan `bool`.
- Memahami perbedaan casting eksplisit dan implisit.
- Mengubah masukan pengguna menjadi tipe data yang sesuai.
- Mengonversi nilai menjadi `list`, `tuple`, `set`, atau `dict`.
- Memahami dan menangani `ValueError` dengan `try` dan `except`.

## Persiapan

- Python 3 terpasang.
- Editor kode, misalnya Visual Studio Code.
- Tidak diperlukan package tambahan; contoh menggunakan fitur bawaan Python.

## Cara Menjalankan

Buka terminal di folder project, lalu jalankan satu file dengan perintah:

```bash
python TipeData.py
```

Setiap file adalah contoh mandiri. Untuk file lain, ganti `TipeData.py` dengan nama file yang ingin dipelajari. Nama file yang mengandung tanda kurung dapat dijalankan dengan tanda kutip, misalnya:

```bash
python "CastingInt().py"
```

Beberapa program meminta masukan melalui terminal. Untuk angka desimal, gunakan titik, misalnya `3.5`.

## Daftar Materi

### Tipe data dan casting

| File | Materi |
|---|---|
| `TipeData.py` | Contoh variabel bertipe integer, float, string, dan boolean. |
| `CastingEksplisit.py` | Mengubah string angka menjadi integer dengan `int()`. |
| `CastingImplisit.py` | Konversi otomatis integer ke float saat operasi aritmetika. |
| `CastingInt().py` | Mengubah string angka menjadi integer dengan `int()`. |
| `CastingPloat().py` | Mengubah string angka desimal menjadi float dengan `float()`. |
| `CastingStr().py` | Mengubah integer menjadi string dengan `str()`. |
| `CastingBool().py` | Mengubah nilai menjadi boolean dengan `bool()`. |
| `CastingInput.py` | Mengubah masukan pengguna menjadi integer dan menampilkan hasilnya. |

### Konversi struktur data

| File | Materi |
|---|---|
| `KonversiList().py` | Mengubah string menjadi list berisi karakter-karakternya. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set untuk menghilangkan nilai duplikat. |
| `KonversiDict().py` | Membuat dictionary dari pasangan kunci dan nilai. |

### Latihan dan penanganan kesalahan

| File | Materi |
|---|---|
| `LatihanCasting.py` | Menerima panjang dan lebar, mengubahnya menjadi float, lalu menghitung luas persegi panjang. |
| `LatihanCasting2.py` | Menerima data pengguna, mengubah usia dan berat badan, lalu menyimpannya dalam dictionary. |
| `ErrorHandeling.py` | Menangani kegagalan konversi integer menggunakan `try` dan `except ValueError`. |

## Konsep Penting

- `input()` selalu menghasilkan data bertipe string. Gunakan `int()` atau `float()` jika masukan akan dipakai sebagai angka.
- Casting seperti `int("abc")` gagal karena teks tersebut bukan representasi integer yang valid. Kesalahan ini bernama `ValueError`.
- `int()` membuang bagian desimal, bukan membulatkannya. Contohnya, `int(3.9)` menghasilkan `3`.
- `set` tidak menyimpan duplikat dan tidak menjamin urutan elemen.
- `tuple` mirip list, tetapi elemennya tidak dapat diubah setelah tuple dibuat.
- Gunakan `str()` atau *f-string* saat ingin menyisipkan nilai ke dalam teks.

## Catatan

Nama `CastingPloat().py` tampaknya salah ketik dari “CastingFloat”, dan `ErrorHandeling.py` tampaknya salah ketik dari “ErrorHandling”. Nama file dipertahankan agar sesuai dengan kode yang tersedia.
