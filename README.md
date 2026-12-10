# Fery Sandria

Portofolio Fery Sandria.

## Menjalankan secara lokal

Jalankan server web lokal dari folder proyek agar halaman dapat mengambil
`data.json` dan aset di folder `media`:

```powershell
py -m http.server 8000
```

Jika perintah `py` tidak tersedia, gunakan `python -m http.server 8000`.
Kemudian buka:

- Portofolio: <http://localhost:8000/>
- Admin: <http://localhost:8000/admin.html>

Jangan membuka halaman langsung sebagai `file://`; browser akan memblokir
pemuatan `data.json`.

Admin membutuhkan token GitHub dengan izin `Contents: Read and write` untuk
menyimpan perubahan dan mengunggah media ke repositori. Tanpa token tersebut,
halaman admin tidak dapat memublikasikan perubahan.

Setelah masuk admin, gunakan **Kelola konten** untuk mengatur tampil/sembunyi
segmen dan item, mengubah judul, serta menambah, mengedit, atau menghapus karya,
perjalanan, layanan, tools, dan logo. Perubahan baru tampil di situs setelah
memilih **Simpan & publish**.

Saat menambah atau mengedit karya, kategori juga dapat ditambah, diubah, atau
dihapus langsung dari form. Kategori yang disembunyikan di panel admin tidak
muncul sebagai filter publik atau pilihan kategori karya baru.

Pada **Grup tools**, admin dapat menambah, mengedit, menghapus, dan
menampilkan/menyembunyikan tiap tool dalam grup. Ikon atau logo tool dapat
diunggah langsung dari editor grup.

Di menu **Kelola konten**, segmen showreel dapat disembunyikan atau ditampilkan
kembali serta videonya dapat diunggah (MP4/WebM, maksimal 20 MB). Upload OG
image, logo header, dan favicon tersedia di **Metadata & header website**.

Di menu **Metadata & header website**, admin juga dapat mengubah judul dan
deskripsi halaman, metadata Open Graph untuk pratinjau berbagi, teks atau gambar
logo di header, serta href tombol WhatsApp di menu atas. Untuk gambar, gunakan
URL atau path aset yang dapat diakses situs. Href tombol WhatsApp header dapat
diatur tersendiri; jika dikosongkan, tombol memakai nomor WhatsApp di profil.
