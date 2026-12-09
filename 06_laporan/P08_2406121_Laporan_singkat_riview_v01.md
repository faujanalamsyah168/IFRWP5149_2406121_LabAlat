### 1. Deskripsi Kegiatan

Praktikum pertemuan kedelapan ini berfokus pada penyusunan **Class Diagram Desain**, yaitu menerjemahkan kebutuhan dan skenario dari pertemuan-pertemuan sebelumnya menjadi model desain berupa kelas-kelas beserta atribut, operasi, relasi, dan multiplisitasnya. Tugas utama praktikan adalah menurunkan kelas dari objek pada *sequence diagram* Pertemuan 7 dan dari *collaboration* pada model analisis, lalu memastikan setiap operasi yang dipanggil pada diagram interaksi benar-benar tersedia pada kompartemen kelas tujuannya.

### 2. Langkah Kerja

1. **Identifikasi Kandidat Kelas:** Mengambil objek pada *sequence diagram* P07 dan *collaboration* (LAB-CO01, LAB-CO02, SIA-CO01, SIA-CO02) sebagai kandidat kelas pada masing-masing ranah.
2. **Penentuan Atribut dan Operasi:** Menetapkan atribut data inti serta operasi yang dipanggil pada diagram interaksi, seperti `ajukan()`, `prosesKeputusan()`, `periksaKetersediaan()`, `periksaKondisi()`, `catatPengembalian()`, `inputNilai()`, dan `publikasikan()`.
3. **Penentuan Relasi dan Multiplisitas:** Menghubungkan kelas domain dengan asosiasi beserta multiplisitas yang diturunkan dari langkah skenario dan catatan keputusan desain.
4. **Pemodelan Enumerasi:** Menambahkan tipe enumerasi untuk status dan kondisi yang dipakai berulang, yaitu `StatusPeminjaman`, `KondisiPeralatan`, dan `StatusPublikasi`.
5. **Validasi Logbook & Artefak:** Memeriksa keterlacakan kelas terhadap sequence diagram P07, menyimpan berkas pada folder `04_model_analisis/P08` dengan nama resmi, serta memastikan penamaan berkas dan judul diagram konsisten.

### 3. Hasil Pekerjaan

Praktikan menyusun **Class Diagram** untuk ranah Laboratorium (**LAB**) dan Sistem Informasi Akademik (**SIA**) menggunakan draw.io:

* **Ranah Laboratorium (LAB):**
    * **Kelas `Peralatan`:** atribut `ketersediaan` dan `kondisi`; operasi `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, dan `periksaKondisi()`.
    * **Kelas `Peminjaman`:** atribut `nomorPengajuan` dan `status`; operasi `ajukan()` dan `prosesKeputusan()`; memuat aturan bahwa pengembalian hanya berlaku bila status `Dipinjam` dan berakhir `Selesai`.
    * **Kelas `Pengembalian`:** atribut `tanggalKembali` dan `kondisiSaatKembali`; operasi `catatPengembalian()`.
    * **Enumerasi `StatusPeminjaman`:** `Menunggu Keputusan`, `Disetujui`, `Ditolak`, `Dipinjam`, `Selesai`; dan **`KondisiPeralatan`:** `Baik`, `Rusak Ringan`, `Rusak Berat`.
    * **Relasi:** satu `Peminjaman` merujuk tepat satu `Peralatan` (1) dan satu `Peralatan` dapat dirujuk banyak `Peminjaman` (0..*); satu `Peminjaman` memiliki nol atau satu `Pengembalian` (0..1).
* **Ranah Sistem Informasi Akademik (SIA):**
    * **Kelas `Mahasiswa`** (`nim`, `nama`), **`MataKuliah`** (`kodeMK`, `namaMK`, `sks`), **`Semester`** (`kodeSemester`, `tahunAjaran`), dan **`NilaiMataKuliah`** (`nilaiAngka`, `statusPublikasi`) dengan operasi `periksaRentang()`, `inputNilai()`, dan `publikasikan()`.
    * **Enumerasi `StatusPublikasi`:** `Belum Terpublikasi`, `Terpublikasi`.
    * **Relasi:** satu `NilaiMataKuliah` dimiliki tepat satu `Mahasiswa`, berasal dari tepat satu `MataKuliah`, dan berada pada tepat satu `Semester` (1); masing-masing dapat memiliki banyak nilai (0..*).
    * **KHS** tidak dimodelkan sebagai kelas karena pada *sequence diagram* SIA-UC09 berupa pesan hasil kepada aktor.

### 4. Pembahasan

Penurunan kelas dari *sequence diagram* memastikan model desain tetap tertelusur ke skenario sumber. Operasi yang muncul sebagai label pesan pada P07 (misalnya `ajukan()`, `prosesKeputusan()`, `periksaKetersediaan()`, `periksaKondisi()`, `catatPengembalian()`, `inputNilai()`, dan `publikasikan()`) tersedia pada kompartemen operasi kelas tujuan, sehingga tidak ada pemanggilan operasi yang tidak terdefinisi.

Penentuan multiplisitas dilakukan berdasarkan bunyi langkah skenario dan dicatat sebagai keputusan desain yang dapat direvisi. Pada LAB dipilih satu `Peminjaman` merujuk satu `Peralatan`, dengan catatan bahwa bila satu pengajuan boleh memuat banyak peralatan maka multiplisitas berubah menjadi 1..* dan diperlukan kelas perantara seperti `DetailPeminjaman`. Enumerasi dipakai agar nilai status dan kondisi konsisten dengan istilah pada sequence diagram, sedangkan `KHS` tetap diperlakukan sebagai pesan hasil dan bukan kelas domain.

### 5. Kesimpulan

Berdasarkan kegiatan praktikum pertemuan kedelapan yang telah dilakukan, dapat disimpulkan bahwa:

1. Praktikan telah menyusun *Class Diagram* desain untuk ranah Laboratorium dan Sistem Informasi Akademik berdasarkan kebutuhan dan skenario sebelumnya.
2. Praktikan telah menetapkan atribut, operasi, relasi, multiplisitas, serta enumerasi status/kondisi secara konsisten dan tertelusur ke *sequence diagram* P07.
3. Seluruh berkas sumber `v01` tersimpan pada folder `04_model_analisis/P08` dengan nama, judul diagram, dan ID yang konsisten, serta memenuhi *checklist* evaluasi pertemuan.
