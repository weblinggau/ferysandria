# Renaldi-Portofolio

Portofolio Renaldi Saputra.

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
