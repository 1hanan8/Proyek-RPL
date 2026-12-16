# BengkelKu — Sistem Booking Servis Bengkel Motor Kecil

Repositori proyek mata kuliah **Rekayasa Perangkat Lunak (RPL 52338)**, Program Studi Ilmu Komputer, Universitas Pertamina.

## Deskripsi Proyek

**BengkelKu** adalah aplikasi berbasis web untuk membantu operasional bengkel motor kecil independen tanpa mewajibkan pelanggan mengunduh aplikasi tambahan. Lingkup fungsional pada SRS Versi 1.0 mencakup pemesanan jadwal servis mandiri dengan batas maksimal 2 antrean per jam, pendaftaran antrean datang langsung (*walk-in*) ke dalam antrean terpadu dengan prioritas servis ringan di atas perbaikan berat, pemantauan status pengerjaan servis, penetapan estimasi biaya awal secara manual oleh mekanik tanpa AI, pencatatan serta pencarian riwayat servis berbasis pelat nomor kendaraan, dan rekapitulasi harian bagi pemilik bengkel.

## Anggota Kelompok dan Peran

**Kelompok Servis Bengkel**

| No | Nama | NIM | Peran Utama |
| --- | --- | --- | --- |
| 1 | Hanan Dananir | 105225004 | Requirements Lead |
| 2 | Muhammad Fahry Rahman | 105225025 | Analis dan Penulis SRS |
| 3 | Kakashi Rizia Amru Taliban Tanjung | 105225022 | Validator dan AI Engineer |

## Struktur Repositori (Tahap Persiapan M4)

```text
.
├── README.md
└── docs/
    ├── SRS.md           # Spesifikasi Kebutuhan Perangkat Lunak (SRS) Versi 1.0
    ├── gambar/          # Diagram use case dan wireframe antarmuka
    ├── teknologi.md     # Pilihan tumpukan teknologi implementasi
    ├── log-prompt.md    # Catatan seluruh prompt dan respons penting AI
    └── asumsi-ai.md     # Daftar asumsi AI dan keterkaitannya dengan SRS
