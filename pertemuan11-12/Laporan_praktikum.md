## Wildan Wahid Muttaqin

# Laporan Audit - PharmaTrace

## Inventaris fungsi tulis
| Fungsi | Boleh dipanggil | Pengaman | Hasil uji |
| --- | --- | --- | --- |
| `tambahBatchObat` | hanya `admin` | `onlyAdmin` + validasi nama, jumlah > 0, lokasi, & kedaluwarsa | revert untuk bukan-admin & input tidak valid (Aman) |
| `updateLogistik` | `pemilik` batch saat ini | `batchValid`, `onlyPemilik`, `belumKedaluwarsa`, lokasi ≠ kosong, kode status < 6 | revert untuk bukan-pemilik; **Temuan T2** |
| `transferKepemilikan` | `pemilik` batch saat ini | `batchValid`, `onlyPemilik`, `belumKedaluwarsa`, penerima ≠ `address(0)` & ≠ pengirim, nama penerima ≠ kosong | revert untuk bukan-pemilik; rantai kepemilikan tercatat |

## Temuan

### T1 - Kontrol akses & validasi input pada `tambahBatchObat` (Info / Sudah Aman)
- **Bukti:** Test `"AMAN: bukan-admin DITOLAK tambahBatchObat & input kosong/nol ditolak"` hijau — pemanggilan oleh `bukanPemilik` revert dengan `"Akses ditolak: Hanya admin/produsen yang diizinkan!"`, dan input `""` / `0` revert dengan `"Nama produk tidak boleh kosong!"`. `totalBatch` tetap `1`.
- **Rekomendasi:** Pertahankan modifier `onlyAdmin` dan seluruh `require` validasi input yang sudah ada.
- **Status:** Sudah diperbaiki (aman sejak implementasi awal).

### T2 - Status bisa dilompati bebas di `updateLogistik` (Sedang)
- **Bukti:** Test `"TEMUAN: pemilik bisa melompati status Diproduksi -> DiterimaApotek"` hijau — `updateLogistik(1, "Apotek Sehat", 2)` berhasil, status `Diproduksi` (0) langsung melompat ke `DiterimaApotek` (2) tanpa melewati `DalamPengiriman` (1), bahkan dapat langsung diubah ke `Dibuang` (5).
- **Rekomendasi:** Pada `updateLogistik`, tambahkan validasi alur transisi status (misalnya mewajibkan `Diproduksi` -> `DalamPengiriman` -> `DiterimaApotek`, serta membatasi agar status terminal seperti `Dibuang` tidak dapat diubah kembali).
- **Status:** Ditunda / Perlu diperbaiki (tergantung aturan fleksibilitas distribusi obat).

### T3 - Reentrancy: tidak berlaku (Info, bukan temuan)
- **Bukti:** Tidak ditemukan pemanggilan `.transfer(`, `.call(`, maupun kata kunci `payable` di dalam `PharmaTrace.sol` (fungsi `transferKepemilikan` hanya memperbarui state internal dan memancarkan event, bukan pemanggilan kontrak luar); kontrak tidak menyimpan Ether.
- **Rekomendasi:** Tidak perlu `ReentrancyGuard` selama tidak ada fungsi yang berinteraksi dengan kontrak eksternal atau menangani dana; pasang guard jika nanti ditambahkan fitur transaksi/pembayaran.
- **Status:** Tidak perlu diperbaiki.