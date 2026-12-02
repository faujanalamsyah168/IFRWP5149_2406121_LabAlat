### 1. Deskripsi Kegiatan

Praktikum pertemuan ketujuh ini berfokus pada penyusunan **Sequence Diagram** berdasarkan skenario *use case* dan kandidat *class* yang telah disusun sebelumnya. Tugas utama praktikan adalah memodelkan interaksi objek secara berurutan dari atas ke bawah menggunakan kakas VS Code dan draw.io, dengan memperhatikan penamaan objek dan aktor yang konsisten, pemanggilan *method* yang sesuai dengan kandidat *class*, penggunaan fragmen interaksi (`ref`, `alt`, `opt`), pesan balasan, *activation bar*, serta penyajian keluaran seperti bukti pengajuan dan KHS sebagai pesan hasil kepada aktor.

### 2. Langkah Kerja

1. **Penentuan Sumber & Ruang Lingkup:** Mengacu pada urutan langkah skenario *use case* (pertemuan sebelumnya) dan daftar objek dari kandidat *class* pertemuan ke-7, dengan asumsi hak akses sesuai dan autentikasi berada di luar latihan.


2. **Penyusunan Lifeline & Aktor:** Menempatkan aktor dan objek (lengkap dengan tanda titik dua pada nama objek, misalnya `:Sistem Peminjaman`, `:Peminjaman`, `:Peralatan`, `:Pengembalian`, `:Sistem Hasil Studi`, dan `:Nilai Mata Kuliah`) beserta *activation bar* yang sesuai.


3. **Pemodelan Alur Pesan & Kondisi:** Menyusun pesan secara berurutan sesuai nomor langkah skenario, membedakan pesan panggilan/*method* dengan pesan balasan putus-putus (mata panah terbuka), serta menyertakan status atau data secara eksplisit.


4. **Penerapan Fragmen Interaksi:**
* Menggunakan fragmen `ref` untuk relasi *include* (seperti `LAB-UC04` pada `LAB-UC03` dan `LAB-UC12` pada `LAB-UC11`).


* Menggunakan fragmen `alt` dengan *guard* dalam kurung siku untuk percabangan kondisi (seperti ketersediaan peralatan, kelengkapan isian, status peminjaman, keputusan petugas, rentang nilai, dan status publikasi semester).


* Menggunakan fragmen `opt` beserta *condition* dan *extension point* untuk relasi *extend* (seperti cetak bukti pengajuan `LAB-UC05` pada `LAB-UC03`).




5. **Validasi Logbook & Artefak:** Memeriksa kesesuaian diagram terhadap *checklist* logbook P07, menyimpan berkas pada folder `04_model_analisis/P07` dengan penamaan resmi, serta menyiapkan ekspor PNG dan catatan logbook.



### 3. Hasil Pekerjaan

Praktikan menyusun diagram *Sequence* untuk ranah Sistem Laboratorium (**LAB**) dan Sistem Informasi Akademik (**SIA**) menggunakan draw.io:

* **Ranah Laboratorium (LAB):**
* **LAB-UC03 (Ajukan Peminjaman):** Memodelkan interaksi aktor `Peminjam` dengan `:Sistem Peminjaman`, `:Peminjaman`, dan `:Peralatan`, memuat fragmen `ref` untuk `Periksa Ketersediaan (LAB-UC04)`, percabangan `alt` (ketersediaan peralatan dan kelengkapan isian), pencatatan pengajuan berstatus `Menunggu Keputusan`, serta fragmen `opt` untuk cetak bukti pengajuan (`extend LAB-UC05`) dengan *extension point* `Bukti pengajuan tersedia`.


* **LAB-UC11 (Catat Pengembalian Peralatan):** Memodelkan interaksi `Petugas Laboratorium` dengan `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, dan `:Peralatan`, mencakup `ref` untuk `Periksa Kondisi Peralatan (LAB-UC12)`, `alt` status peminjaman `Dipinjam` vs bukan `Dipinjam`, `alt` kondisi peralatan (`Baik` vs `Rusak Ringan` atau `Rusak Berat` tanpa denda), serta pembaruan status peminjaman menjadi `Selesai`.


* **Proses Keputusan Peminjaman:** Memodelkan alur pengambilan pengajuan berstatus `Menunggu Keputusan`, pemeriksaan status terkini, percabangan keputusan (`Disetujui` atau `Ditolak`), dan pembaruan status terbaru pada `:Peminjaman` (terdapat dua tab diagram dengan judul/ID `LAB-UC06` dan tab bernama `LAB-UC07` yang perlu diseragamkan).




* **Ranah Sistem Informasi Akademik (SIA):** Memodelkan alur terhubung mulai dari input nilai oleh `Dosen` (`SIA-UC08`, status `belum terpublikasi` dengan validasi rentang nilai), pengesahan dan publikasi oleh `Admin Akademik` (`terpublikasi` beserta pemberitahuan), hingga akses KHS oleh `Mahasiswa` (`SIA-UC09`), dengan KHS dimodelkan sebagai pesan hasil dan bukan *lifeline*.



### 4. Pembahasan

Penerjemahan skenario tekstual ke dalam *Sequence Diagram* menuntut ketepatan urutan kronologis dari atas ke bawah agar setiap cabang alternatif dan validasi berada tepat pada titik terjadinya. Penggunaan fragmen `ref`, `alt`, dan `opt` membantu menjaga diagram tetap ringkas sekaligus memperjelas aturan bisnis serta status objek (seperti `Menunggu Keputusan`, `Disetujui`, `Ditolak`, `Dipinjam`, `Selesai`, `belum terpublikasi`, dan `terpublikasi`).

Selain itu, penempatan keluaran seperti nomor pengajuan, bukti pengajuan, dan KHS sebagai pesan balasan/hasil (bukan *lifeline* terpisah) menjaga fokus model interaksi pada objek domain dan sistem. Dari hasil pemeriksaan berkas draf `v01`, masih terdapat beberapa hal yang perlu dirapikan saat finalisasi: melengkapi bagian `Collaboration`, `Pemeriksaan`, dan `Riwayat revisi` pada metadata, menyeragamkan nama/ID tab diagram pada berkas proses keputusan peminjaman agar konsisten (`LAB-UC06`), serta memastikan gaya mata panah/pesan balasan seragam sesuai kaidah UML.

### 5. Kesimpulan

Berdasarkan kegiatan praktikum pertemuan ketujuh yang telah dilakukan, dapat disimpulkan bahwa:

1. Praktikan telah menyusun *Sequence Diagram* untuk alur utama Sistem Laboratorium dan Sistem Informasi Akademik berdasarkan urutan langkah skenario dan kandidat *class*.


2. Praktikan telah menerapkan struktur interaksi objek, *activation bar*, status eksplisit, serta fragmen `ref`, `alt`, dan `opt` sesuai kaidah pemodelan interaksi dan *checklist* logbook P07.


3. Berkas draf `v01` sudah memiliki kerangka yang jelas, namun masih memerlukan perapian metadata, konsistensi penamaan tab diagram, serta ekspor PNG dan kelengkapan logbook akhir sebelum dikumpulkan.



Apakah ingin sekalian saya rapikan bagian metadata (`Pemeriksaan` dan `Riwayat revisi`) atau cek detail konsistensi salah satu diagramnya sebelum diekspor?