[srs_bengkelku_versi_1_0.md](https://github.com/user-attachments/files/36473386/srs_bengkelku_versi_1_0.md)
# SPESIFIKASI KEBUTUHAN PERANGKAT LUNAK (SOFTWARE REQUIREMENTS SPECIFICATION)

**BengkelKu**  
**Sistem Booking Servis Bengkel Motor Kecil**  
Mata Kuliah Rekayasa Perangkat Lunak  
Program Studi Ilmu Komputer, Universitas Pertamina, 2026

## Identitas Dokumen

| Atribut | Keterangan |
| --- | --- |
| **Nama Sistem** | BengkelKu (Sistem Booking Servis Bengkel Motor Kecil) |
| **Kelompok** | Kelompok Servis Bengkel |
| **Anggota dan Peran** | 1. Hanan Dananir (105225004) - Requirements Lead<br>2. Muhammad Fahry Rahman (105225025) - Analis dan Penulis SRS<br>3. Kakashi Rizia Amru Taliban Tanjung (105225022) - Validator dan AI Engineer |
| **Versi** | 1.0 |
| **Tanggal** | 2 Desember 2026 |

---

## Bab 1 Pendahuluan

### 1.1 Tujuan Dokumen

Dokumen Spesifikasi Kebutuhan Perangkat Lunak (SRS) ini menjabarkan seluruh kebutuhan fungsional, kebutuhan non-fungsional, batasan operasional, skenario interaksi pengguna, serta spesifikasi antarmuka eksternal untuk sistem berbasis web BengkelKu (Sistem Booking Servis Bengkel Motor Kecil). Dokumen ini disusun sebagai acuan resmi bagi dosen pengampu mata kuliah Rekayasa Perangkat Lunak untuk mengevaluasi kelengkapan spesifikasi pada Milestone 3, bagi tim pengembang Kelompok Servis Bengkel sebagai pedoman perancangan serta validasi, dan bagi asisten pemrograman berbasis AI (*AI coding assistant*) yang akan membantu proses implementasi perangkat lunak pada tahap Milestone 4.

### 1.2 Lingkup Sistem

**Termasuk:** Pemesanan jadwal kedatangan servis secara mandiri melalui situs web dengan pembatasan kuota maksimal 2 antrean per jam, pemantauan status pengerjaan servis (Menunggu, Sedang Dikerjakan, Selesai), pendaftaran antrean pelanggan datang langsung (*walk-in*) oleh pemilik bengkel ke dalam antrean terpadu, pengurutan prioritas pengerjaan servis ringan di atas perbaikan berat, penetapan dan penayangan estimasi biaya awal berdasarkan pengamatan mekanik atau daftar tarif standar bengkel (tanpa modul AI), pencatatan serta pencarian riwayat perbaikan dan penggantian suku cadang berbasis pelat nomor kendaraan, serta rekapitulasi harian jumlah kendaraan selesai dan perkiraan pendapatan kotor bagi pemilik bengkel.

**Tidak Termasuk:** Manajemen pendataan stok serta pengingat pengadaan ulang suku cadang (dicatat berprioritas *Won't* pada UR-09 untuk rilis lanjutan), integrasi gerbang pembayaran daring (*payment gateway*) atau pemrosesan transaksi pembayaran digital, modul estimasi biaya berbasis kecerdasan buatan (AI), layanan antar-jemput kendaraan, program voucher lintas platform, pengelolaan multi-bengkel atau cabang, serta aplikasi seluler *native* yang harus diunduh melalui Google Play Store maupun Apple App Store.

### 1.3 Glosarium

| Istilah | Arti dalam Dokumen Ini |
| --- | --- |
| **Antrean Terpadu** | Daftar urutan pengerjaan servis harian bengkel yang menggabungkan kendaraan dari reservasi daring dan pelanggan datang langsung (*walk-in*) dengan aturan prioritas yang sama. |
| **Estimasi Biaya Awal** | Perkiraan nominal biaya servis sebelum pembongkaran penuh yang ditetapkan oleh mekanik berdasarkan pengamatan awal atau daftar tarif standar bengkel, terdiri atas Biaya Pasti untuk kerusakan ringan dan Batas Harga Tertinggi untuk perbaikan rumit, tanpa modul kecerdasan buatan (AI). |
| **Pelanggan Datang Langsung (*Walk-In*)** | Pelanggan yang membawa sepeda motor secara langsung ke lokasi bengkel tanpa melakukan pemesanan jadwal daring terlebih dahulu. |
| **Perbaikan Berat** | Kategori layanan perbaikan kerusakan rumit, seperti gangguan perkabelan, dengan perkiraan durasi pengerjaan hingga 5 jam. |
| **Servis Ringan** | Kategori layanan perawatan rutin atau perbaikan kecil, seperti ganti oli, isi angin, atau pengencangan baut, dengan perkiraan durasi pengerjaan sekitar 30 menit yang diprioritaskan di atas perbaikan berat. |
| **Slot Jam Kedatangan** | Rentang waktu kedatangan servis berdurasi satu jam pada tanggal operasional bengkel dengan batas kapasitas ideal maksimal 2 antrean kendaraan. |
| **Status Pengerjaan Servis** | Tahapan kondisi penanganan kendaraan di bengkel yang terdiri atas tiga status berurutan, yaitu Menunggu, Sedang Dikerjakan, dan Selesai. |
| **Tarif Standar Bengkel** | Patokan tarif jasa baku yang ditetapkan oleh bengkel untuk pekerjaan ringan tertentu, antara lain pengisian angin Rp0 (gratis) dan pengencangan baut Rp10.000. |

### 1.4 Referensi

1. Kelompok Servis Bengkel, *Perencanaan Elisitasi (Milestone 1) — Sistem Booking Servis Bengkel Motor Kecil*, Mata Kuliah RPL, 2026.
2. Kelompok Servis Bengkel, *Laporan Elisitasi Revisi (Milestone 2) — Sistem Booking Servis Bengkel Motor Kecil*, Mata Kuliah RPL, 2026.
3. Kelompok Servis Bengkel, *Rekap Jawaban Wawancara Pemilik Bengkel (4 November 2026) dan Rekap Hasil Kuesioner Pelanggan*, Mata Kuliah RPL, 2026.
4. Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP).
5. Undang-Undang Republik Indonesia Nomor 8 Tahun 1999 tentang Perlindungan Konsumen.
6. ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering*.

---

## Bab 2 Deskripsi Umum

### 2.1 Latar Belakang Masalah

Operasional bengkel motor kecil independen saat ini masih berlangsung secara konvensional melalui kedatangan langsung pelanggan ke lokasi, pengaturan janji temu tidak terstruktur lewat pesan WhatsApp, serta pencatatan riwayat servis pada buku fisik yang hanya dilakukan apabila pelanggan meminta dan terbatas pada pergantian oli. Berdasarkan wawancara langsung dengan pemilik bengkel yang merangkap sebagai mekanik aktif pada 4 November 2026, bengkel hanya memiliki 2 mekanik aktif. Pada hari Senin hingga Jumat rata-rata kendaraan yang ditangani berjumlah 7–8 motor per hari, namun pada akhir pekan (Sabtu dan Minggu) terjadi lonjakan antrean hingga lebih dari 15 motor per hari. Padahal kapasitas kerja ideal agar mekanik tidak kewalahan adalah maksimal 2 antrean per jam, dengan aturan prioritas mendahulukan servis ringan (sekitar 30 menit) di atas perbaikan berat yang durasinya mencapai 5 jam. Ketika bengkel ramai, keterbatasan 2 orang pegawai juga menyebabkan mekanik kesulitan mencari suku cadang, terutama saat suku cadang habis atau belum dilakukan pengadaan ulang.

Dari sudut pandang pelanggan, hasil kuesioner daring pada Laporan Elisitasi M2 terhadap 18 responden pelanggan aktif bengkel motor konvensional menunjukkan bahwa mayoritas responden menghabiskan waktu 15 hingga lebih dari 60 menit hanya untuk menunggu antrean servis. Kendala terbesar yang dirasakan pelanggan adalah waktu antrean yang tidak pasti serta ketidaktahuan mengenai perkiraan biaya sebelum motor mulai dibongkar. Selain itu, pelanggan beberapa kali lupa riwayat perbaikan maupun jenis oli dan suku cadang yang pernah diganti, sehingga mekanik terpaksa melakukan pengecekan ulang yang menambah durasi pengerjaan.

Hasil kuesioner M2 turut memperlihatkan tingkat antusiasme pelanggan sebesar 78,9% terhadap fitur pemesanan jadwal (*booking*) dan estimasi biaya awal, serta 57,9% responden lebih menyukai sistem yang diakses langsung melalui situs web tanpa perlu mengunduh aplikasi tambahan. Dibandingkan aplikasi bengkel resmi berskala besar seperti My Mitsubishi Motors ID yang mewajibkan pengunduhan aplikasi khusus dan pendaftaran kendaraan yang kompleks, BengkelKu dirancang khusus untuk kebutuhan bengkel motor kecil melalui situs web responsif yang ringan. Sistem menggabungkan antrean daring dan datang langsung, menyediakan estimasi biaya awal berdasarkan pengamatan mekanik atau tarif standar bengkel tanpa AI, mengarsipkan riwayat servis secara digital, serta menyediakan antarmuka pembaruan status yang ringkas bagi mekanik.

### 2.2 Pemangku Kepentingan dan Karakteristik Pengguna

| Pemangku Kepentingan | Kepentingan Utama | Karakteristik (Kemampuan, Perangkat, Waktu Pakai) | Jenis Aktor |
| --- | --- | --- | --- |
| **Pelanggan Bengkel** | Memilih jadwal kedatangan mandiri, memantau status servis, memperoleh estimasi biaya awal sebelum motor dibongkar, dan melihat riwayat perbaikan motor. | Pengguna sepeda motor matic maupun kopling; terbiasa memakai peramban situs web pada ponsel tanpa ingin mengunduh aplikasi khusus (57,9% responden M2); mengakses sistem sebelum berangkat dan selama menunggu servis. | Manusia |
| **Mekanik Bengkel** | Mengetahui urutan prioritas servis (ringan didahulukan) beserta jenis motor dan pelat nomor, melihat riwayat servis kendaraan, mengisi estimasi biaya awal, dan memperbarui status pengerjaan. | Berjumlah 2 orang aktif di bengkel; fokus pada pekerjaan fisik dengan tangan yang sering kotor oleh oli atau gemuk; mengoperasikan peramban pada perangkat bengkel di area kerja sehingga memerlukan tombol besar dan alur ringkas. | Manusia |
| **Pemilik Bengkel (merangkap Mekanik Aktif)** | Mengendalikan kepadatan antrean akhir pekan, mendaftarkan antrean pelanggan datang langsung (*walk-in*), menjaga arsip servis tetap tercatat rapi, serta memantau rekapitulasi motor selesai dan perkiraan pendapatan kotor harian. | Pemilik bengkel motor kecil independen yang turut mengerjakan servis di lapangan; memakai peramban web pada ponsel, tablet, atau komputer kasir bengkel di sela-sela penerimaan pelanggan serta pada akhir jam operasional. | Manusia |

### 2.3 Batasan

- Sistem harus berjalan pada peramban situs web standar di ponsel maupun komputer tanpa mewajibkan pengunduhan aplikasi tambahan (mengacu pada UR-07).
- Ruang lingkup operasional dibatasi hanya untuk satu bengkel motor kecil independen tanpa dukungan pengelolaan multi-cabang.
- Sistem tidak menyediakan gerbang pembayaran daring (*payment gateway*) maupun transaksi pembayaran digital; seluruh pembayaran jasa dan suku cadang dilakukan secara langsung di lokasi bengkel.
- Penetapan estimasi biaya awal sepenuhnya berasal dari pengamatan awal mekanik atau daftar tarif standar bengkel tanpa menggunakan modul kecerdasan buatan (AI).
- Pengumpulan dan penyimpanan data pribadi pelanggan (nama, nomor kontak, dan pelat nomor kendaraan) wajib mematuhi UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi melalui persetujuan kebijakan privasi.
- Tampilan estimasi biaya awal wajib menyertakan pernyataan penafian (*disclaimer*) harga sesuai UU No. 8 Tahun 1999 tentang Perlindungan Konsumen.
- Fitur pengelolaan stok dan pengingat pengadaan ulang suku cadang (UR-09) ditetapkan berprioritas *Won't* dan tidak dibangun pada versi 1.0 guna menjaga ketepatan waktu pengembangan tahap M4.

### 2.4 Asumsi dan Ketergantungan

- Pemilik bengkel dan mekanik memiliki perangkat berlayar (ponsel pintar, tablet, atau komputer kasir) yang terhubung dengan koneksi internet aktif sepanjang jam operasional bengkel.
- Pelanggan memiliki perangkat dengan peramban web serta koneksi internet untuk mengakses halaman pemesanan jadwal, pemantauan status, dan riwayat servis.
- Pemilik bengkel menyediakan ketentuan jam operasional harian serta daftar patokan tarif jasa standar bengkel (seperti isi angin Rp0 dan pengencangan baut Rp10.000) sebelum sistem dioperasikan.
- Informasi estimasi biaya awal baru tampil di halaman pelanggan setelah mekanik melakukan pengamatan awal terhadap keluhan atau kondisi kendaraan dan menginputkannya ke dalam sistem.
- Pelaksanaan operasional sistem bergantung pada layanan server dan basis data web berbiaya rendah atau gratis (*free-tier*) tanpa ketergantungan pada layanan API pihak ketiga berbayar.

---

## Bab 3 Kebutuhan Fungsional

### 3.1 Daftar Kebutuhan Fungsional

| ID | Pernyataan | Prioritas | Sumber | Alasan | Use Case | AC |
| --- | --- | --- | --- | --- | --- | --- |
| **FR-01** | Ketika pelanggan memilih tanggal servis pada halaman pemesanan jadwal, sistem harus menampilkan daftar slot jam kedatangan beserta sisa kuota dari batas maksimal 2 antrean per jam. | Must | UR-01 | Pelanggan memerlukan kepastian ketersediaan jadwal sebelum berangkat ke bengkel agar tidak membuang waktu antre 15 hingga lebih dari 60 menit. | UC-01 | AC-01.1 |
| **FR-02** | Ketika pelanggan mengisi nama, nomor kontak, jenis motor, pelat nomor, keluhan awal, mencentang persetujuan kebijakan privasi, lalu mengirim formulir pada slot jam yang masih memiliki kuota kurang dari 2 antrean, sistem harus menyimpan reservasi dengan status awal Menunggu dan menampilkan kode antrean kepada pelanggan. | Must | UR-01 | Menyediakan pemesanan jadwal mandiri untuk mencegah penumpukan antrean khususnya pada akhir pekan (lebih dari 15 motor per hari). | UC-01 | AC-02.1, AC-02.2 |
| **FR-03** | Jika slot jam kedatangan yang dipilih pelanggan telah terisi 2 antrean, maka sistem harus menolak pemesanan pada slot tersebut dan menampilkan pemberitahuan bahwa kuota slot penuh. | Must | UR-01 | Menjaga beban kerja 2 mekanik aktif pada kapasitas ideal maksimal 2 antrean per jam agar mekanik tidak kewalahan. | UC-01 | AC-03.1 |
| **FR-04** | Ketika pelanggan memasukkan kode antrean atau pelat nomor kendaraan pada halaman pemantauan servis, sistem harus menampilkan status pengerjaan saat ini (Menunggu, Sedang Dikerjakan, atau Selesai) beserta informasi jadwal kedatangan dan kategori prioritas servis. | Must | UR-02 | Pelanggan mengetahui perkembangan pengerjaan kendaraan tanpa harus berulang kali bertanya kepada mekanik yang sedang bekerja. | UC-02 | AC-04.1, AC-04.2 |
| **FR-05** | Ketika pemilik bengkel mengisi data pelanggan datang langsung (nama, nomor kontak, jenis motor, pelat nomor, keluhan awal, dan kategori kerusakan ringan atau berat) lalu menekan tombol simpan, sistem harus memasukkan kendaraan tersebut ke dalam antrean terpadu bengkel dengan status awal Menunggu. | Must | UR-03 | Menyatukan pencatatan pelanggan datang langsung dengan reservasi daring agar seluruh antrean bengkel tercatat terpusat dan teratur. | UC-03 | AC-05.1, AC-05.2 |
| **FR-06** | Ketika mekanik memilih suatu antrean kendaraan lalu memasukkan nominal estimasi biaya awal berdasarkan pengamatan awal atau daftar tarif standar bengkel beserta jenis estimasi (Biaya Pasti untuk kerusakan ringan atau Batas Harga Tertinggi untuk perbaikan rumit) dan menyimpannya, sistem harus merekam data estimasi tersebut pada catatan antrean kendaraan. | Must | UR-04 | Mencerminkan aturan penetapan harga bengkel secara transparan tanpa modul kecerdasan buatan (AI), baik untuk tarif baku ringan maupun batas atas perbaikan rumit seperti perkabelan. | UC-04 | AC-06.1, AC-06.2, AC-06.3 |
| **FR-07** | Ketika estimasi biaya awal suatu antrean kendaraan telah tersimpan oleh mekanik, sistem harus menampilkan nominal estimasi, jenis estimasi, rincian pengamatan awal, serta pernyataan penafian harga sesuai UU No. 8 Tahun 1999 pada halaman pemantauan servis pelanggan. | Must | UR-04 | Pelanggan mempersiapkan anggaran perbaikan sebelum motor dibongkar serta memperoleh transparansi harga sesuai ketentuan perlindungan konsumen. | UC-02, UC-04 | AC-07.1 |
| **FR-08** | Selama terdapat lebih dari satu kendaraan pada daftar antrean aktif di halaman kerja mekanik, sistem harus mengurutkan kendaraan berkategori servis ringan (perkiraan 30 menit) di atas kendaraan berkategori perbaikan berat (perkiraan hingga 5 jam) baik untuk pelanggan reservasi daring maupun datang langsung. | Must | UR-02, UR-03 | Menerapkan aturan operasional bengkel yang memperlakukan pelanggan daring dan datang langsung secara setara dengan mendahulukan servis ringan. | UC-05 | AC-08.1 |
| **FR-09** | Ketika mekanik menekan tombol pembaruan status pada kartu antrean, sistem harus mengubah status pengerjaan kendaraan secara berurutan dari Menunggu menjadi Sedang Dikerjakan dan dari Sedang Dikerjakan menjadi Selesai, lalu menyinkronkan perubahan status tersebut ke halaman pemantauan pelanggan. | Must | UR-02 | Memastikan status pengerjaan yang dipantau pelanggan selalu sesuai dengan kondisi pengerjaan aktual di lapangan. | UC-05 | AC-09.1, AC-09.2 |
| **FR-10** | Ketika mekanik menandai servis suatu kendaraan menjadi Selesai dengan menginput rincian tindakan perbaikan, suku cadang yang diganti, dan biaya akhir, sistem harus menyimpan catatan tersebut ke dalam arsip riwayat servis berdasarkan pelat nomor kendaraan. | Must | UR-05 | Menggantikan pencatatan buku fisik yang hanya mencatat pergantian oli atas permintaan pelanggan dan rentan hilang. | UC-05, UC-06 | AC-10.1, AC-10.2 |
| **FR-11** | Ketika pelanggan atau mekanik memasukkan pelat nomor kendaraan pada halaman riwayat servis, sistem harus menampilkan daftar catatan servis sebelumnya secara kronologis dari tanggal paling akhir ke paling awal yang memuat tanggal servis, tindakan perbaikan, suku cadang yang diganti, dan biaya akhir. | Must | UR-05 | Membantu pelanggan mengingat jadwal perawatan berkala serta menghindarkan mekanik dari pemeriksaan ulang yang memakan waktu. | UC-06 | AC-11.1, AC-11.2 |
| **FR-12** | Ketika pemilik bengkel memilih suatu tanggal operasional pada halaman rekapitulasi harian, sistem harus menampilkan jumlah total kendaraan berstatus Selesai, rincian biaya akhir per kendaraan, serta total perkiraan pendapatan kotor pada tanggal tersebut. | Should | UR-06 | Memfasilitasi pemilik bengkel mengevaluasi perputaran usaha dan pendapatan kotor harian tanpa penghitungan manual dari nota kertas. | UC-07 | AC-12.1, AC-12.2 |
| **FR-13** | Bila modul manajemen inventaris diaktifkan pada rilis pengembangan lanjutan, sistem harus mencatat jumlah persediaan suku cadang bengkel serta menampilkan notifikasi pengingat pengadaan ulang ketika jumlah stok mencapai batas minimum yang ditetapkan pemilik bengkel. | Won't | UR-09 | Mencatat kendala pencarian dan kekosongan suku cadang saat bengkel ramai agar ketertelusuran kebutuhan terjaga tanpa mengaburkan fokus rilis awal pada manajemen antrean. | (Di luar rilis 1.0) | AC-13.1 |

### 3.2 Acceptance Criteria

| ID | Diberikan (Keadaan Awal) | Ketika (Pemicu) | Maka (Hasil yang Bisa Diamati) |
| --- | --- | --- | --- |
| **AC-01.1** | Pada tanggal Sabtu, 5 Desember 2026, slot pukul 08.00 sudah memiliki 1 reservasi dari batas maksimal 2 antrean dan slot pukul 10.00 memiliki 0 reservasi. | Pelanggan membuka halaman pemesanan jadwal dan memilih tanggal 5 Desember 2026. | Sistem menampilkan slot pukul 08.00 dengan sisa kuota 1 (1/2) dan slot pukul 10.00 dengan sisa kuota 2 (0/2) dalam keadaan aktif untuk dipilih. |
| **AC-02.1** | Slot pukul 08.00 tanggal 5 Desember 2026 memiliki 1 antrean terdaftar; pelanggan mengisi nama, nomor kontak, jenis Motor Matic, pelat nomor B 1234 XYZ, keluhan kencangkan baut, dan mencentang persetujuan kebijakan privasi. | Pelanggan menekan tombol Kirim Pemesanan Jadwal. | Sistem menyimpan jadwal reservasi dengan status awal Menunggu, mengubah kuota terisi slot pukul 08.00 menjadi 2/2, dan menampilkan kode antrean BK-0512-02. |
| **AC-02.2** | Pelanggan membuka formulir pemesanan jadwal namun mengosongkan pelat nomor atau belum mencentang persetujuan kebijakan privasi. | Pelanggan menekan tombol Kirim Pemesanan Jadwal. | Sistem menolak pengiriman formulir, tidak menerbitkan kode antrean, dan menampilkan pesan peringatan bahwa kolom wajib serta persetujuan privasi harus dilengkapi. |
| **AC-03.1** | Slot pukul 09.00 tanggal 5 Desember 2026 sudah terisi 2 antrean kendaraan. | Pelanggan mencoba memilih slot pukul 09.00 untuk melakukan pemesanan baru. | Sistem menonaktifkan atau menolak pilihan slot pukul 09.00 dan menampilkan pesan bahwa kuota slot penuh serta mengarahkan pelanggan memilih slot jam lain. |
| **AC-04.1** | Kendaraan Motor Matic berpelat nomor B 1234 XYZ dengan kode antrean BK-0512-02 tercatat pada sistem dengan status Sedang Dikerjakan dan prioritas Servis Ringan. | Pelanggan memasukkan kode antrean BK-0512-02 atau pelat nomor B 1234 XYZ pada halaman pemantauan servis lalu menekan tombol Cari. | Sistem menampilkan identitas kendaraan, jadwal pukul 08.00, kategori Servis Ringan, dan indikator status aktif pada tahap Sedang Dikerjakan. |
| **AC-04.2** | Kode antrean BK-9999-99 tidak terdaftar di dalam sistem. | Pelanggan memasukkan kode BK-9999-99 pada halaman pemantauan servis lalu menekan tombol Cari. | Sistem menampilkan pesan bahwa data antrean tidak ditemukan tanpa menampilkan data kendaraan milik pelanggan lain. |
| **AC-05.1** | Pemilik bengkel telah masuk ke akun terautentikasi dan mengisi data pelanggan datang langsung: Motor Matic B 9012 DEF, keluhan kencangkan baut, kategori Servis Ringan. | Pemilik bengkel menekan tombol Tambahkan ke Antrean Terpadu. | Sistem menerbitkan kode antrean baru, menyimpan kendaraan dengan status Menunggu, dan langsung menampilkannya pada daftar antrean panel mekanik. |
| **AC-05.2** | Pemilik bengkel mengisi formulir pelanggan datang langsung tetapi mengosongkan jenis motor atau pelat nomor. | Pemilik bengkel menekan tombol Tambahkan ke Antrean Terpadu. | Sistem menolak penyimpanan data antrean dan menampilkan pesan peringatan bahwa jenis motor serta pelat nomor wajib diisi. |
| **AC-06.1** | Antrean kendaraan B 1234 XYZ (keluhan kencangkan baut) berstatus Menunggu pada panel mekanik. | Mekanik membuka formulir estimasi biaya, memilih jenis estimasi Biaya Pasti, memasukkan nominal Rp10.000 sesuai tarif standar bengkel, dan menekan Simpan. | Sistem menyimpan estimasi Rp10.000 berlabel Biaya Pasti pada catatan antrean B 1234 XYZ. |
| **AC-06.2** | Antrean kendaraan Motor Kopling B 5678 ABC (keluhan perbaikan perkabelan) berstatus Menunggu pada panel mekanik. | Mekanik membuka formulir estimasi biaya, memilih jenis estimasi Batas Harga Tertinggi, memasukkan nominal Rp250.000, dan menekan Simpan. | Sistem menyimpan estimasi Rp250.000 berlabel Batas Harga Tertinggi pada catatan antrean B 5678 ABC. |
| **AC-06.3** | Mekanik membuka formulir estimasi biaya pada antrean B 1234 XYZ. | Mekanik memasukkan nilai negatif (-5000) atau karakter huruf pada kolom nominal lalu menekan Simpan. | Sistem menolak penyimpanan dan menampilkan pesan kesalahan bahwa nominal estimasi harus berupa angka bernilai 0 atau lebih. |
| **AC-07.1** | Estimasi biaya awal sebesar Rp10.000 dengan jenis Biaya Pasti dan rincian pengencangan baut telah tersimpan untuk B 1234 XYZ. | Pelanggan membuka halaman pemantauan servis untuk kendaraan B 1234 XYZ. | Layar menampilkan nominal Rp10.000, label Biaya Pasti, rincian pengamatan awal, serta teks penafian harga sesuai UU No. 8 Tahun 1999. |
| **AC-08.1** | Pada daftar antrean aktif pukul 08.15 terdapat dua motor berstatus Menunggu: B 5678 ABC (Perbaikan Berat, masuk pukul 08.00) dan B 9012 DEF (Servis Ringan, datang langsung pukul 08.10). | Mekanik membuka halaman daftar antrean aktif. | Sistem menampilkan B 9012 DEF (Servis Ringan) pada urutan lebih atas dibandingkan B 5678 ABC (Perbaikan Berat). |
| **AC-09.1** | Kendaraan B 1234 XYZ berada pada status Menunggu di panel mekanik. | Mekanik menekan tombol Mulai Kerjakan pada kartu antrean B 1234 XYZ. | Status kendaraan berubah menjadi Sedang Dikerjakan di panel mekanik sekaligus tampil sebagai Sedang Dikerjakan pada halaman pemantauan pelanggan. |
| **AC-09.2** | Kendaraan B 1234 XYZ berada pada status Sedang Dikerjakan di panel mekanik. | Mekanik menekan tombol Tandai Selesai lalu melengkapi rincian tindakan perbaikan dan biaya akhir Rp10.000. | Status kendaraan berubah menjadi Selesai di panel mekanik maupun halaman pemantauan pelanggan dan dikeluarkan dari antrean aktif. |
| **AC-10.1** | Kendaraan B 1234 XYZ sedang diselesaikan oleh mekanik dari status Sedang Dikerjakan. | Mekanik mengisi tindakan Ganti oli mesin, suku cadang Oli mesin 0,8L, dan biaya akhir Rp65.000 lalu mengonfirmasi selesai. | Sistem menyimpan catatan servis tersebut secara permanen pada arsip riwayat kendaraan B 1234 XYZ. |
| **AC-10.2** | Mekanik menekan tombol Tandai Selesai pada antrean B 1234 XYZ namun mengosongkan kolom rincian tindakan perbaikan. | Mekanik menekan tombol konfirmasi penyelesaian servis. | Sistem menolak perubahan status ke Selesai dan menampilkan peringatan bahwa rincian tindakan perbaikan wajib diisi. |
| **AC-11.1** | Kendaraan B 1234 XYZ memiliki dua catatan servis selesai: tanggal 2 Oktober 2026 (Ganti oli mesin, Rp65.000) dan 5 Desember 2026 (Pengencangan baut, Rp10.000). | Pelanggan atau mekanik memasukkan pelat nomor B 1234 XYZ pada halaman riwayat servis dan menekan Cari. | Sistem menampilkan catatan tanggal 5 Desember 2026 di urutan pertama dan tanggal 2 Oktober 2026 di urutan kedua lengkap dengan tindakan, suku cadang, dan biaya akhir. |
| **AC-11.2** | Pelat nomor B 0000 ZZZ belum pernah menyelesaikan servis di bengkel. | Pelanggan atau mekanik mencari pelat nomor B 0000 ZZZ pada halaman riwayat servis. | Sistem menampilkan informasi bahwa belum terdapat riwayat servis tersimpan untuk pelat nomor tersebut. |
| **AC-12.1** | Pada tanggal 5 Desember 2026 terdapat 3 kendaraan berstatus Selesai dengan biaya akhir masing-masing Rp0 (isi angin), Rp10.000 (pengencangan baut), dan Rp65.000 (ganti oli), serta 1 kendaraan masih berstatus Menunggu. | Pemilik bengkel membuka halaman rekapitulasi harian dan memilih tanggal 5 Desember 2026. | Sistem menampilkan total kendaraan selesai sebanyak 3 Motor, daftar rincian 3 kendaraan tersebut, dan total perkiraan pendapatan kotor sebesar Rp75.000. |
| **AC-12.2** | Pada tanggal 1 Desember 2026 tidak terdapat kendaraan berstatus Selesai. | Pemilik bengkel memilih tanggal 1 Desember 2026 pada halaman rekapitulasi harian. | Sistem menampilkan jumlah kendaraan selesai 0 Motor, total perkiraan pendapatan kotor Rp0, dan keterangan belum ada transaksi servis selesai. |
| **AC-13.1** | (Cakupan rilis lanjutan / *Won't*) Modul inventaris aktif dan batas minimum stok oli mesin 0,8L ditetapkan sebanyak 3 botol. | Jumlah stok oli mesin 0,8L berkurang hingga mencapai 3 botol. | Sistem menampilkan notifikasi pengingat pengadaan ulang suku cadang pada halaman pemilik bengkel. |

### 3.3 Diagram Use Case

Diagram use case (Gambar 3.1 Diagram Use Case Sistem BengkelKu): lihat `docs/gambar/usecase.png`

*Catatan: Panah segitiga kosong dari Pemilik Bengkel ke Mekanik menunjukkan pewarisan peran (Pemilik Bengkel merangkap mekanik aktif).*

### 3.4 Skenario Use Case

#### UC-01: Memesan jadwal servis

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Memesan jadwal servis |
| **No. Use Case** | UC-01 |
| **Aktor** | Pelanggan |
| **Tujuan** | Memilih slot jam kedatangan servis secara mandiri guna memperoleh kepastian jadwal di bengkel. |
| **Deskripsi** | Pelanggan memilih tanggal serta slot jam yang masih tersedia (maksimal 2 antrean per jam), mengisi data kendaraan dan keluhan awal, menyetujui kebijakan privasi, lalu menerima kode antrean. |
| **Kondisi Awal** | Pelanggan membuka situs web BengkelKu melalui peramban pada perangkat yang terhubung ke internet. |
| **Trigger** | Pelanggan memilih menu Pesan Jadwal Servis pada halaman utama BengkelKu. |
| **Kebutuhan Terkait** | FR-01, FR-02, FR-03 |

**Skenario Normal 1: "Pemesanan jadwal servis berhasil"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan memilih tanggal servis yang diinginkan. | 2. Sistem menampilkan daftar slot jam kedatangan beserta sisa kuota per jam (maksimal 2 antrean). |
| 3. Pelanggan memilih salah satu slot jam yang masih tersedia kuota. | 4. Sistem menampilkan formulir isian data pelanggan dan kendaraan. |
| 5. Pelanggan mengisi nama, nomor kontak, jenis motor, pelat nomor, keluhan awal, mencentang persetujuan kebijakan privasi, lalu menekan tombol Kirim Pemesanan Jadwal. | 6. Sistem memvalidasi kelengkapan data dan ketersediaan kuota slot, menyimpan reservasi dengan status awal Menunggu, mengurangi sisa kuota slot jam, serta menampilkan kode antrean kepada pelanggan. |

*Kondisi Akhir Skenario Normal 1:* Jadwal reservasi pelanggan tersimpan pada daftar antrean bengkel dengan status Menunggu dan pelanggan menerima kode antrean.

**Skenario Tidak Normal 1: "Kuota slot jam sudah penuh"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan memilih tanggal servis dan mencoba memilih slot jam yang sudah berisi 2 antrean. | 2. Sistem menolak pemilihan slot jam tersebut dan menampilkan pemberitahuan bahwa kuota slot penuh. |
| 3. Pelanggan memilih slot jam lain yang masih memiliki kuota tersedia. | 4. Sistem membuka formulir pemesanan untuk slot jam pengganti tersebut. |

*Kondisi Akhir Skenario Tidak Normal 1:* Tidak terjadi pemesanan melebihi kapasitas maksimal 2 antrean per jam pada slot yang sudah penuh.

**Skenario Tidak Normal 2: "Data wajib tidak lengkap atau kebijakan privasi belum disetujui"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan menekan tombol Kirim Pemesanan Jadwal sementara pelat nomor kosong atau kotak persetujuan kebijakan privasi belum dicentang. | 2. Sistem menolak pengiriman formulir dan menyoroti kolom wajib serta kotak persetujuan privasi yang harus dilengkapi. |

*Kondisi Akhir Skenario Tidak Normal 2:* Data reservasi tidak disimpan dan tidak ada kode antrean yang diterbitkan.

---

#### UC-02: Memantau status servis

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Memantau status servis |
| **No. Use Case** | UC-02 |
| **Aktor** | Pelanggan |
| **Tujuan** | Mengetahui tahapan pengerjaan motor saat ini serta melihat estimasi biaya awal sebelum kendaraan dibongkar. |
| **Deskripsi** | Pelanggan mencari data antrean menggunakan kode antrean atau pelat nomor untuk melihat status pengerjaan (Menunggu, Sedang Dikerjakan, Selesai) dan estimasi biaya awal dari mekanik. |
| **Kondisi Awal** | Kendaraan pelanggan telah terdaftar di dalam sistem, baik melalui pemesanan daring (UC-01) maupun pendaftaran datang langsung (UC-03). |
| **Trigger** | Pelanggan membuka halaman Pantau Servis di situs web BengkelKu. |
| **Kebutuhan Terkait** | FR-04, FR-07 |

**Skenario Normal 1: "Pemantauan status dan estimasi biaya berhasil"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan memasukkan kode antrean atau pelat nomor kendaraan pada kolom pencarian lalu menekan tombol Cari. | 2. Sistem mencari data servis yang sesuai dan menampilkan jenis motor, jadwal kedatangan, prioritas pengerjaan, serta indikator status aktif (Menunggu, Sedang Dikerjakan, atau Selesai). |
| 3. Pelanggan membaca rincian estimasi biaya awal pada bagian bawah layar. | 4. Sistem menampilkan nominal estimasi biaya, jenis estimasi (Biaya Pasti atau Batas Harga Tertinggi), rincian pengamatan awal mekanik, serta pernyataan penafian harga sesuai UU No. 8 Tahun 1999. |

*Kondisi Akhir Skenario Normal 1:* Pelanggan mengetahui perkembangan status pengerjaan motor serta perkiraan anggaran biaya perbaikan secara transparan.

**Skenario Alternatif 1: "Estimasi biaya awal belum diinput oleh mekanik"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan mencari antrean kendaraan yang baru terdaftar sebelum mekanik melakukan pengamatan awal. | 2. Sistem tetap menampilkan status Menunggu beserta keterangan bahwa estimasi biaya awal masih menunggu pengamatan mekanik di bengkel. |

*Kondisi Akhir Skenario Alternatif 1:* Pelanggan tetap melihat status antrean dan memahami bahwa estimasi biaya akan tampil setelah pemeriksaan awal mekanik.

**Skenario Tidak Normal 1: "Kode antrean atau pelat nomor tidak ditemukan"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pelanggan memasukkan kode antrean atau pelat nomor yang salah atau tidak terdaftar lalu menekan tombol Cari. | 2. Sistem menampilkan pesan bahwa data antrean tidak ditemukan dan meminta pelanggan memeriksa kembali masukan. |

*Kondisi Akhir Skenario Tidak Normal 1:* Tidak ada informasi antrean yang ditampilkan dan layar siap menerima pencarian ulang.

---

#### UC-03: Mendaftarkan antrean datang langsung

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Mendaftarkan antrean datang langsung |
| **No. Use Case** | UC-03 |
| **Aktor** | Pemilik Bengkel |
| **Tujuan** | Memasukkan kendaraan pelanggan yang datang langsung tanpa reservasi daring ke dalam daftar antrean terpadu bengkel. |
| **Deskripsi** | Pemilik bengkel menginput identitas pelanggan datang langsung, data kendaraan, keluhan awal, serta kategori kerusakan agar seluruh antrean tercatat rapi pada sistem. |
| **Kondisi Awal** | Pemilik bengkel telah masuk (*login*) ke akun pengelola bengkel. |
| **Trigger** | Pelanggan datang langsung ke bengkel tanpa reservasi daring dan pemilik bengkel membuka halaman Input Antrean Langsung. |
| **Kebutuhan Terkait** | FR-05 |

**Skenario Normal 1: "Pendaftaran pelanggan datang langsung berhasil"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pemilik bengkel membuka formulir Input Antrean Langsung. | 2. Sistem menampilkan formulir isian data pelanggan, kendaraan, keluhan awal, dan pilihan kategori kerusakan (Servis Ringan atau Perbaikan Berat). |
| 3. Pemilik bengkel mengisi nama pelanggan, nomor kontak, jenis motor, pelat nomor, keluhan awal, memilih kategori kerusakan, lalu menekan tombol Tambahkan ke Antrean Terpadu. | 4. Sistem memvalidasi masukan, menyimpan kendaraan dengan status Menunggu, menerbitkan kode antrean, dan menempatkan kendaraan tersebut ke daftar antrean mekanik sesuai urutan prioritas. |

*Kondisi Akhir Skenario Normal 1:* Kendaraan pelanggan datang langsung tercatat di antrean terpadu bengkel dan langsung tampil pada panel kerja mekanik.

**Skenario Tidak Normal 1: "Data kendaraan tidak lengkap"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pemilik bengkel menekan tombol Tambahkan ke Antrean Terpadu sementara kolom jenis motor atau pelat nomor masih kosong. | 2. Sistem menolak penyimpanan data dan menampilkan peringatan bahwa jenis motor serta pelat nomor wajib dilengkapi. |

*Kondisi Akhir Skenario Tidak Normal 1:* Antrean baru tidak ditambahkan hingga seluruh kolom wajib dilengkapi.

---

#### UC-04: Menetapkan estimasi biaya awal

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Menetapkan estimasi biaya awal |
| **No. Use Case** | UC-04 |
| **Aktor** | Mekanik (termasuk Pemilik Bengkel yang merangkap mekanik aktif) |
| **Tujuan** | Mencatat perkiraan biaya servis berdasarkan pengamatan awal atau daftar tarif standar bengkel sebelum perbaikan penuh dilakukan. |
| **Deskripsi** | Mekanik memilih kendaraan dari antrean aktif, menentukan jenis estimasi (Biaya Pasti untuk kerusakan ringan atau Batas Harga Tertinggi untuk kerusakan rumit), lalu memasukkan nominal estimasi secara manual tanpa AI. |
| **Kondisi Awal** | Mekanik telah masuk ke akun panel bengkel dan kendaraan yang bersangkutan telah tercatat di daftar antrean aktif. |
| **Trigger** | Mekanik selesai melakukan pengamatan awal terhadap kendaraan pelanggan dan menekan tombol Isi Estimasi pada kartu antrean. |
| **Kebutuhan Terkait** | FR-06, FR-07 |

**Skenario Normal 1: "Penetapan estimasi biaya pasti untuk kerusakan ringan"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Mekanik menekan tombol Isi Estimasi pada kartu antrean kendaraan. | 2. Sistem menampilkan formulir penetapan estimasi biaya awal. |
| 3. Mekanik memilih jenis estimasi Biaya Pasti, memasukkan nominal berdasarkan tarif standar bengkel (misalnya Rp10.000 untuk pengencangan baut atau Rp0 untuk isi angin), menuliskan rincian pengamatan awal, lalu menekan Simpan. | 4. Sistem memvalidasi nominal, menyimpan estimasi biaya pada data antrean kendaraan, dan menampilkannya pada halaman pemantauan pelanggan beserta penafian harga. |

*Kondisi Akhir Skenario Normal 1:* Estimasi biaya pasti tersimpan di sistem dan terlihat oleh pelanggan pada halaman pemantauan servis.

**Skenario Alternatif 1: "Penetapan estimasi batas harga tertinggi untuk kerusakan rumit"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Mekanik mendapati kerusakan rumit (misalnya gangguan perkabelan) sehingga memilih jenis estimasi Batas Harga Tertinggi pada formulir estimasi. | 2. Sistem menandai jenis estimasi sebagai Batas Harga Tertinggi. |
| 3. Mekanik memasukkan nominal batas atas perkiraan biaya beserta rincian kemungkinan kerusakan lalu menekan Simpan. | 4. Sistem menyimpan estimasi batas harga tertinggi dan menampilkannya pada halaman pemantauan pelanggan. |

*Kondisi Akhir Skenario Alternatif 1:* Estimasi batas harga tertinggi tersimpan dan membantu pelanggan mempersiapkan batas anggaran maksimal.

**Skenario Tidak Normal 1: "Masukan nominal estimasi tidak valid"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Mekanik memasukkan nilai negatif atau teks bukan angka pada kolom nominal estimasi lalu menekan Simpan. | 2. Sistem menolak penyimpanan dan menampilkan pesan bahwa nominal harus berupa angka bernilai 0 atau lebih. |

*Kondisi Akhir Skenario Tidak Normal 1:* Data estimasi biaya tidak diperbarui hingga mekanik memasukkan angka valid.

---

#### UC-05: Memperbarui status dan urutan servis

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Memperbarui status dan urutan servis |
| **No. Use Case** | UC-05 |
| **Aktor** | Mekanik (termasuk Pemilik Bengkel yang merangkap mekanik aktif) |
| **Tujuan** | Mengetahui urutan prioritas kendaraan yang harus dikerjakan serta memperbarui status servis dengan cepat melalui tombol besar. |
| **Deskripsi** | Mekanik melihat daftar antrean terurut (servis ringan di atas perbaikan berat) dengan informasi jenis motor dan pelat nomor, lalu memperbarui status pengerjaan dari Menunggu ke Sedang Dikerjakan hingga Selesai. |
| **Kondisi Awal** | Mekanik telah masuk ke akun panel bengkel dan terdapat minimal satu kendaraan pada antrean aktif. |
| **Trigger** | Mekanik membuka halaman Panel Mekanik untuk memulai atau menyelesaikan pengerjaan motor. |
| **Kebutuhan Terkait** | FR-08, FR-09, FR-10 |

**Skenario Normal 1: "Memulai dan menyelesaikan pengerjaan servis"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Mekanik membuka Panel Mekanik. | 2. Sistem menampilkan daftar antrean aktif yang diurutkan dengan kendaraan berkategori Servis Ringan di atas Perbaikan Berat, memuat pelat nomor dan jenis motor. |
| 3. Mekanik menekan tombol besar Mulai Kerjakan pada kartu kendaraan berstatus Menunggu. | 4. Sistem mengubah status kendaraan menjadi Sedang Dikerjakan dan menyinkronkannya ke halaman pemantauan pelanggan. |
| 5. Setelah perbaikan rampung, mekanik menekan tombol besar Tandai Selesai pada kartu kendaraan tersebut. | 6. Sistem menampilkan formulir penyelesaian servis untuk mencatat tindakan perbaikan, suku cadang yang diganti, dan biaya akhir. |
| 7. Mekanik melengkapi rincian tindakan perbaikan, suku cadang (bila ada), dan biaya akhir lalu menekan Konfirmasi Selesai. | 8. Sistem mengubah status kendaraan menjadi Selesai, menyinkronkan ke halaman pelanggan, menyimpan catatan ke arsip riwayat servis kendaraan, dan mengeluarkan kartu dari antrean aktif. |

*Kondisi Akhir Skenario Normal 1:* Status servis kendaraan menjadi Selesai, arsip riwayat servis tersimpan berdasarkan pelat nomor, dan data masuk ke perhitungan rekapitulasi harian.

**Skenario Tidak Normal 1: "Rincian tindakan perbaikan dikosongkan saat menyelesaikan servis"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Mekanik menekan tombol Konfirmasi Selesai tanpa mengisi kolom rincian tindakan perbaikan atau biaya akhir. | 2. Sistem menolak penyelesaian servis dan menampilkan pesan bahwa rincian tindakan perbaikan serta biaya akhir wajib diisi agar riwayat servis tercatat lengkap. |

*Kondisi Akhir Skenario Tidak Normal 1:* Status kendaraan tetap Sedang Dikerjakan hingga mekanik melengkapi data penyelesaian servis.

---

#### UC-06: Melihat riwayat servis kendaraan

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Melihat riwayat servis kendaraan |
| **No. Use Case** | UC-06 |
| **Aktor** | Pelanggan, Mekanik (termasuk Pemilik Bengkel) |
| **Tujuan** | Memeriksa kembali catatan perbaikan serta penggantian suku cadang sebelumnya berdasarkan pelat nomor kendaraan. |
| **Deskripsi** | Pelanggan atau mekanik mencari kendaraan menggunakan pelat nomor untuk menampilkan arsip kronologis riwayat servis dan penggantian suku cadang. |
| **Kondisi Awal** | Aktor telah membuka halaman Riwayat Kendaraan di situs web BengkelKu. |
| **Trigger** | Pelanggan ingin memeriksa jadwal perawatan terakhirnya atau mekanik hendak memeriksa riwayat motor sebelum membongkar mesin. |
| **Kebutuhan Terkait** | FR-10, FR-11 |

**Skenario Normal 1: "Pencarian riwayat servis berhasil"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Aktor memasukkan pelat nomor kendaraan pada kolom pencarian lalu menekan tombol Cari (atau mekanik menekan tombol Lihat Riwayat langsung dari kartu antrean). | 2. Sistem menelusuri arsip servis kendaraan sesuai pelat nomor tersebut. |
| 3. Aktor meninjau daftar catatan perbaikan yang ditampilkan. | 4. Sistem menampilkan riwayat servis secara kronologis dari tanggal paling akhir ke paling awal, mencakup tanggal servis, tindakan perbaikan, suku cadang yang diganti, dan biaya akhir. |

*Kondisi Akhir Skenario Normal 1:* Pelanggan mengetahui perawatan terakhir motornya dan mekanik memperoleh informasi kondisi historis kendaraan tanpa perlu pemeriksaan ulang menyeluruh.

**Skenario Tidak Normal 1: "Belum ada riwayat servis untuk pelat nomor yang dicari"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Aktor memasukkan pelat nomor kendaraan yang belum pernah menyelesaikan servis di BengkelKu lalu menekan Cari. | 2. Sistem menampilkan pesan bahwa belum terdapat riwayat servis tersimpan untuk pelat nomor tersebut. |

*Kondisi Akhir Skenario Tidak Normal 1:* Sistem menampilkan daftar kosong beserta pesan informatif tanpa memunculkan kesalahan aplikasi.

---

#### UC-07: Melihat rekapitulasi harian bengkel

| Atribut | Keterangan |
| --- | --- |
| **Nama Use Case** | Melihat rekapitulasi harian bengkel |
| **No. Use Case** | UC-07 |
| **Aktor** | Pemilik Bengkel |
| **Tujuan** | Memantau jumlah kendaraan yang selesai diperbaiki serta perkiraan pendapatan kotor harian bengkel tanpa pencatatan kertas. |
| **Deskripsi** | Pemilik bengkel memilih tanggal operasional pada halaman rekapitulasi untuk melihat total motor selesai, rincian pekerjaan, dan total perkiraan pendapatan kotor harian. |
| **Kondisi Awal** | Pemilik bengkel telah masuk ke akun terautentikasi dengan peran Pemilik Bengkel. |
| **Trigger** | Pemilik bengkel membuka menu Rekapitulasi Harian untuk mengevaluasi kinerja usaha harian. |
| **Kebutuhan Terkait** | FR-12 |

**Skenario Normal 1: "Penayangan rekapitulasi harian berhasil"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pemilik bengkel membuka halaman Rekapitulasi Harian. | 2. Sistem menampilkan ringkasan tanggal hari berjalan secara bawaan beserta pemilih tanggal. |
| 3. Pemilik bengkel memilih tanggal operasional yang ingin ditinjau lalu menekan tombol Tampil. | 4. Sistem menghitung seluruh kendaraan berstatus Selesai pada tanggal tersebut lalu menampilkan total jumlah motor selesai, total perkiraan pendapatan kotor, dan tabel rincian pelat nomor, tindakan, serta biaya akhir. |

*Kondisi Akhir Skenario Normal 1:* Pemilik bengkel memperoleh laporan ringkas jumlah servis selesai dan perkiraan pendapatan kotor pada tanggal yang dipilih.

**Skenario Alternatif 1: "Tidak ada kendaraan selesai pada tanggal yang dipilih"**

| Aktor | Sistem/Software |
| --- | --- |
| 1. Pemilik bengkel memilih tanggal operasional yang belum atau tidak memiliki transaksi servis selesai lalu menekan Tampil. | 2. Sistem menampilkan angka 0 Motor pada total kendaraan selesai, Rp0 pada perkiraan pendapatan kotor, serta keterangan belum ada servis selesai pada tanggal tersebut. |

*Kondisi Akhir Skenario Alternatif 1:* Rekapitulasi nol ditampilkan secara rapi tanpa kesalahan sistem.

---

## Bab 4 Kebutuhan Non-Fungsional

### 4.1 Daftar Kebutuhan Non-Fungsional

| ID | Kategori | Pernyataan Terukur | Prioritas | Sumber | AC |
| --- | --- | --- | --- | --- | --- |
| **NFR-01** | Portabilitas | Sistem harus beroperasi secara penuh pada peramban situs web standar di perangkat seluler maupun komputer desktop tanpa mewajibkan pengguna mengunduh atau memasang aplikasi tambahan dari toko aplikasi. | Must | UR-07 | AC-N01.1 |
| **NFR-02** | Kemudahan | Halaman panel mekanik harus menampilkan jenis motor dan pelat nomor kendaraan pada setiap kartu antrean serta menyediakan tombol pembaruan status selebar kartu yang berpindah status dalam 1 ketukan tanpa navigasi menu bertingkat. | Must | UR-08 | AC-N02.1 |
| **NFR-03** | Keamanan | Sistem harus membatasi akses halaman pendaftaran antrean datang langsung, pengisian estimasi biaya awal, pembaruan status servis, dan rekapitulasi harian hanya kepada pengguna terautentikasi dengan peran Pemilik Bengkel atau Mekanik. | Must | UR-03, UR-06 | AC-N03.1, AC-N03.2 |
| **NFR-04** | Keamanan | Sebelum menyimpan data pribadi pelanggan berupa nama, nomor kontak, dan pelat nomor kendaraan, sistem harus mewajibkan pelanggan mencentang persetujuan kebijakan privasi sesuai UU No. 27 Tahun 2022. | Must | UR-01 | AC-N04.1 |
| **NFR-05** | Keandalan | Sistem harus menegakkan batas kapasitas maksimal 2 antrean reservasi daring per slot jam dan menyimpan minimal 15 entri antrean kendaraan dalam satu hari operasional akhir pekan tanpa duplikasi kode antrean maupun bentrok jadwal. | Must | UR-01, UR-03 | AC-N05.1 |

### 4.2 Acceptance Criteria Kebutuhan Non-Fungsional

| ID | Diberikan (Keadaan Awal) | Ketika (Pemicu) | Maka (Hasil yang Bisa Diamati) |
| --- | --- | --- | --- |
| **AC-N01.1** | Perangkat ponsel Android/iOS dan komputer desktop yang memiliki peramban web standar tanpa aplikasi BengkelKu terpasang. | Pengguna membuka tautan situs web BengkelKu lalu menjalankan alur pemesanan jadwal, pemantauan status, dan pencarian riwayat servis. | Seluruh halaman terbuka penuh di peramban seluler maupun desktop tanpa menampilkan perintah pengunduhan aplikasi dari toko aplikasi. |
| **AC-N02.1** | Mekanik mengakses Panel Mekanik dengan minimal 2 antrean kendaraan aktif. | Mekanik membaca kartu antrean lalu menyentuh tombol pembaruan status (Mulai Kerjakan atau Tandai Selesai) satu kali. | Setiap kartu menampilkan pelat nomor dan jenis motor secara langsung, tombol pembaruan status tampil selebar kartu, dan perpindahan status tereksekusi dalam 1 ketukan tanpa membuka menu bertingkat. |
| **AC-N03.1** | Pengguna pengunjung (belum masuk sebagai Pemilik Bengkel atau Mekanik) mengetahui tautan halaman Input Walk-In, Panel Mekanik, atau Rekapitulasi Harian. | Pengunjung mengakses tautan halaman pengelola tersebut secara langsung di peramban. | Sistem menolak akses, tidak menampilkan data operasional internal, dan mengarahkan pengunjung ke halaman autentikasi masuk pengelola. |
| **AC-N03.2** | Pengguna masuk menggunakan akun terautentikasi berperan Mekanik (bukan Pemilik Bengkel). | Mekanik mencoba membuka halaman Rekapitulasi Harian pendapatan bengkel. | Sistem membatasi akses halaman Rekapitulasi Harian hanya untuk peran Pemilik Bengkel dan menampilkan keterangan akses ditolak. |
| **AC-N04.1** | Pelanggan berada pada halaman pemesanan jadwal servis dan telah mengisi nama, nomor kontak, serta pelat nomor tanpa mencentang kotak persetujuan kebijakan privasi. | Pelanggan menekan tombol Kirim Pemesanan Jadwal. | Sistem tidak menyimpan data pribadi pelanggan ke penyimpanan sistem dan menampilkan peringatan wajib menyetujui kebijakan privasi sesuai UU No. 27 Tahun 2022. |
| **AC-N05.1** | Simulasi beban akhir pekan (Sabtu/Minggu) dengan 16 kendaraan yang terdiri atas reservasi daring pada 8 slot jam (masing-masing maksimal 2 antrean) serta tambahan pelanggan datang langsung. | Seluruh 16 entri antrean dimasukkan ke dalam sistem pada tanggal operasional yang sama. | Sistem menerima 16 entri antrean tanpa duplikasi kode antrean, menolak reservasi daring ke-3 pada slot jam mana pun yang sudah berisi 2 antrean, dan tidak menimbulkan bentrok jadwal. |

---

## Bab 5 Antarmuka Eksternal

### 5.1 Antarmuka Pengguna (Wireframe)

| Layar | Use Case | Isi Utama |
| --- | --- | --- |
| **Layar 1: Pemesanan Jadwal Servis** | UC-01 | Pemilih tanggal servis, daftar tombol slot jam kedatangan dengan indikator kuota (maksimal 2 antrean per jam dan penanda Penuh), formulir nama, nomor kontak, jenis motor, pelat nomor, keluhan awal, kotak centang persetujuan kebijakan privasi (UU PDP No. 27 Tahun 2022), tombol Kirim Pemesanan Jadwal, dan kotak notifikasi kode antrean. |
| **Layar 2: Pemantauan Status dan Estimasi Biaya** | UC-02 | Kolom pencarian kode antrean atau pelat nomor beserta tombol Cari, ringkasan identitas motor dan jadwal, indikator tiga tahap status (Menunggu, Sedang Dikerjakan, Selesai), kotak estimasi biaya awal (nominal, jenis estimasi Biaya Pasti atau Batas Harga Tertinggi, rincian pengamatan mekanik, dan penafian harga sesuai UU No. 8 Tahun 1999), serta tombol pintasan Lihat Riwayat Servis. |
| **Layar 3: Panel Antrean Mekanik** | UC-04, UC-05 | Daftar kartu antrean aktif terurut prioritas (Servis Ringan di atas Perbaikan Berat), setiap kartu menonjolkan pelat nomor dan jenis motor, kategori kerusakan, keluhan awal, estimasi biaya, tombol aksi utama berukuran selebar kartu (Mulai Kerjakan / Tandai Selesai), serta tombol Isi Estimasi dan Lihat Riwayat. |
| **Layar 4: Input Antrean Datang Langsung (*Walk-In*)** | UC-03 | Formulir pendaftaran pelanggan datang langsung (nama, nomor kontak, jenis motor, pelat nomor, keluhan awal), pilihan kategori kerusakan (Servis Ringan atau Perbaikan Berat), tombol Tambahkan ke Antrean Terpadu, serta catatan informasi kesetaraan prioritas antrean. |
| **Layar 5: Riwayat Servis Kendaraan** | UC-06 | Kolom pencarian pelat nomor kendaraan beserta tombol Cari, tajuk identitas jenis motor dan pelat nomor, serta daftar kartu riwayat servis kronologis berisi tanggal servis, tindakan perbaikan, suku cadang yang diganti, dan biaya akhir. |
| **Layar 6: Rekapitulasi Harian Pemilik Bengkel** | UC-07 | Pemilih tanggal operasional beserta tombol Tampil, dua kotak ringkasan angka (Total Motor Selesai dan Perkiraan Laba Kotor), tabel rincian kendaraan selesai (pelat nomor, jenis/tindakan, biaya akhir), serta catatan batas rilis versi 1.0 terkait manajemen stok (UR-09). |

- Gambar 5.1 Wireframe Layar 1 (Pemesanan Jadwal), Layar 2 (Pantau Status & Biaya), dan Layar 3 (Panel Mekanik): lihat `docs/gambar/wireframe-1-3.png`
- Gambar 5.2 Wireframe Layar 4 (Input Walk-In), Layar 5 (Riwayat Servis), dan Layar 6 (Rekapitulasi Harian): lihat `docs/gambar/wireframe-4-6.png`

### 5.2 Sistem Lain yang Terhubung

| Sistem | Arah | Data yang Dipertukarkan |
| --- | --- | --- |
| Tidak ada | — | Sistem BengkelKu beroperasi secara mandiri tanpa pertukaran data dengan gerbang pembayaran, layanan AI eksternal, maupun sistem pihak ketiga lainnya pada rilis versi 1.0. |

---

## Bab 6 Lampiran

### 6.1 Ringkasan Elisitasi

| Teknik | Narasumber | Tanggal | Temuan Utama | Bukti (Artefak) |
| --- | --- | --- | --- | --- |
| **Wawancara langsung** | Pemilik Bengkel (merangkap mekanik aktif) | 4 November 2026 | Bengkel memiliki 2 mekanik aktif; beban Senin–Jumat 7–8 motor/hari dan Sabtu–Minggu lebih dari 15 motor/hari; kapasitas ideal maksimal 2 antrean per jam; servis ringan (~30 menit) diprioritaskan di atas perbaikan berat (hingga 5 jam); tarif standar isi angin Rp0 dan pengencangan baut Rp10.000; estimasi pasti untuk kerusakan ringan dan batas harga tertinggi untuk perbaikan rumit; informasi utama bagi mekanik adalah jenis motor dan pelat nomor dengan antarmuka sederhana; riwayat sebelumnya dicatat manual hanya bila diminta; saat ramai mekanik kesulitan mencari suku cadang dan terhambat bila stok habis. | Rekap wawancara: rekap<br>Rekaman wawancara: audio<br>Gambar: dokumentasi |
| **Kuesioner daring (Google Form)** | Pelanggan aktif bengkel motor konvensional (18 responden acuan final Laporan M2) | 4–5 November 2026 | Mayoritas responden menunggu 15 hingga lebih dari 60 menit saat datang langsung; kendala terbesar adalah waktu antrean tidak pasti dan ketidaktahuan estimasi biaya sebelum motor dibongkar; 78,9% antusias terhadap fitur *booking* dan estimasi biaya awal; 57,9% memilih akses melalui situs web tanpa mengunduh aplikasi tambahan. | Form: link<br>Spreadsheet: link |

### 6.2 Matriks Ketertelusuran

| Kebutuhan Pengguna (M2) | Kebutuhan Sistem | Use Case | Acceptance Criteria | Hasil Uji (Diisi di M4) |
| --- | --- | --- | --- | --- |
| **UR-01 (REQ-01)** Pelanggan memilih jam kedatangan servis secara mandiri untuk kepastian jadwal | FR-01, FR-02, FR-03, NFR-04, NFR-05 | UC-01 | AC-01.1, AC-02.1, AC-02.2, AC-03.1, AC-N04.1, AC-N05.1 | |
| **UR-02 (REQ-02)** Pelanggan memantau status servis (Menunggu, Sedang Dikerjakan, Selesai) | FR-04, FR-08, FR-09 | UC-02, UC-05 | AC-04.1, AC-04.2, AC-08.1, AC-09.1, AC-09.2 | |
| **UR-03 (REQ-03)** Pemilik bengkel mendaftarkan antrean pelanggan datang langsung secara manual | FR-05, FR-08, NFR-03, NFR-05 | UC-03, UC-05 | AC-05.1, AC-05.2, AC-08.1, AC-N03.1, AC-N05.1 | |
| **UR-04 (REQ-04)** Pelanggan memperoleh perkiraan biaya awal berdasarkan pengamatan mekanik tanpa AI | FR-06, FR-07 | UC-02, UC-04 | AC-06.1, AC-06.2, AC-06.3, AC-07.1 | |
| **UR-05 (REQ-05)** Pelanggan dan mekanik melihat kembali riwayat perbaikan serta penggantian suku cadang | FR-10, FR-11 | UC-05, UC-06 | AC-10.1, AC-10.2, AC-11.1, AC-11.2 | |
| **UR-06 (REQ-06)** Pemilik bengkel melihat rekapitulasi harian jumlah motor selesai dan pendapatan kotor | FR-12, NFR-03 | UC-07 | AC-12.1, AC-12.2, AC-N03.1, AC-N03.2 | |
| **UR-07 (REQ-07)** Pelanggan mengakses sistem melalui situs web tanpa mengunduh aplikasi tambahan | NFR-01 | UC-01, UC-02, UC-06 | AC-N01.1 | |
| **UR-08 (REQ-08)** Mekanik menggunakan tampilan pembaruan status sederhana dengan tombol navigasi besar | NFR-02 | UC-05 | AC-N02.1 | |
| **UR-09 (REQ-09)** Pemilik bengkel mengelola pendataan stok serta pengingat pengadaan ulang suku cadang (*Won't*) | FR-13 (*Won't*) | — (Di luar rilis 1.0) | AC-13.1 (Rilis lanjutan) | |

### 6.3 Riwayat Revisi

| Versi | Tanggal | Perubahan | Alasan atau Temuan Penyebab | Oleh |
| --- | --- | --- | --- | --- |
| 1.0 | 2 Desember 2026 | Versi pertama dokumen SRS lengkap untuk Milestone 3 | — | Kelompok Servis Bengkel |

### 6.4 Pernyataan Penggunaan AI

Dalam penyusunan dokumen Spesifikasi Kebutuhan Perangkat Lunak (SRS) ini, Kelompok Servis Bengkel memanfaatkan alat bantu kecerdasan buatan Gemini untuk merapikan struktur templat SRS, menyelaraskan gaya bahasa Indonesia formal, memeriksa kepatuhan pernyataan kebutuhan fungsional terhadap pola kalimat EARS dan daftar periksa anti-ambiguitas, menyusun matriks ketertelusuran dari artefak M2 ke M3, serta menghasilkan ilustrasi monokrom diagram *use case* (Bab 3.3) dan sketsa *wireframe* antarmuka (Bab 5.1). Seluruh data operasional bengkel, angka hasil kuesioner pelanggan, hasil wawancara pemilik bengkel, daftar kebutuhan pengguna (UR-01 sampai UR-09), serta keputusan batasan sistem sepenuhnya berasal dari kegiatan elisitasi nyata kelompok pada Milestone 1 dan Milestone 2 tanpa adanya pengubahan atau pengarang data oleh AI.
