# Character Checker v2.8

Character Checker adalah script MonetLoader untuk SA-MP Android
yang digunakan untuk mendeteksi dan menampilkan informasi karakter
yang sedang digunakan oleh pemain.

## Fitur

- Menampilkan Skin ID SA-MP
- Menampilkan nama model karakter
- Menampilkan nickname pemain
- Menampilkan Player ID
- Menampilkan waktu detection
- Database Skin ID 0-311
- Perubahan karakter ditangkap secara internal
- Data pada menu tidak berubah secara otomatis
- Data terbaru ditampilkan setelah tombol `Play Detection` ditekan
- Menu dibuka menggunakan command `/mcc`
- Menggunakan MonetLoader

## Cara Menggunakan

1. Masukkan file `.lua` ke folder `monetloader`.
2. Jalankan SA-MP Android dengan MonetLoader.
3. Masuk ke server.
4. Ketik:

`/mcc`

5. Buka menu Character Checker.
6. Tekan tombol `Play Detection`.
7. Informasi karakter terbaru akan ditampilkan.

## Cara Kerja Detection

Character Checker menggunakan dua data terpisah.

### Latest Data

Data karakter terbaru yang diterima dari server
disimpan secara internal dan tidak langsung ditampilkan
pada menu.

### Display Data

Data yang ditampilkan pada menu hanya diperbarui ketika
pengguna menekan tombol `Play Detection`.

Dengan sistem ini, perubahan karakter yang terjadi secara
otomatis tidak langsung mengubah informasi yang sedang
ditampilkan.

## Database Skin

Database model karakter menggunakan referensi dari
dokumentasi open.mp:

https://open.mp/id/docs/scripting/resources/skins

Terima kasih kepada open.mp atas dokumentasi database skin
yang digunakan sebagai referensi dalam project ini.

## Open Source

Project ini bersifat open source.

Kamu diperbolehkan:

- Menggunakan script
- Mempelajari source code
- Memodifikasi script
- Membuat versi modifikasi
- Membagikan kembali script

Dengan ketentuan bahwa credit dan copyright asli tetap
dipertahankan sesuai dengan LICENSE.

Jika membuat versi modifikasi, kamu boleh menambahkan
nama kamu sebagai contributor atau modifier tanpa
menghapus credit pembuat asli.

## Credit

**Original Author:** Akbar

**Co-Author:** Nova

**Database Reference:** open.mp

**Loader:** MonetLoader

## License

Project ini menggunakan MIT License.

Lihat file `LICENSE` untuk ketentuan lengkap.
