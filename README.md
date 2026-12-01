# Prioritas Pemulihan Layanan Digital Kampus

Notebook ini membandingkan model fuzzy Mamdani dan Sugeno untuk menentukan prioritas pemulihan delapan insiden kampus.

* Nama : Rizky Wahyudi
* NIM : 4233250024
* Kelas : PSIK 23 A

## Menjalankan

1. Buka `tugas_fuzzy_prioritas.ipynb` di VS Code dan pilih kernel dari `venv`.
2. Jika dependensi belum tersedia, jalankan `python -m pip install -r requirements.txt`.
3. Pilih **Run All** dan jalankan sel dari atas ke bawah.

Hasil skor diekspor ke `hasil_prioritas.csv`. Sel terakhir membuat lima grafik PNG di folder `outputs/`.

## Fungsi setiap sel kode

1. Mengimpor pustaka dan mengatur tampilan.
2. Menyusun data delapan insiden.
3. Mendefinisikan fungsi keanggotaan, parameter, dan domain.
4. Menggambar fungsi keanggotaan serta memeriksa jumlah keanggotaannya.
5. Menyusun 19 aturan fuzzy.
6. Mendefinisikan fuzzifikasi dan inferensi Mamdani/Sugeno.
7. Menghitung skor awal, peringkat, jejak aturan, dan mengekspor CSV.
8. Menguji cakupan aturan pada domain masukan.
9. Menguji konflik aturan dan menggambar agregasi Mamdani.
10. Menghitung manual Insiden A, memvalidasi hasil, dan menggambar proses Mamdani.
11. Menyiapkan mesin inferensi batch untuk eksperimen.
12. Membandingkan peringkat, menggambar skor, dan menampilkan jejak aturan.
13. Mencari pembalikan keputusan dan perubahan minimum dalam bentuk tabel.
14. Menggambar perubahan skor Insiden D terhadap Insiden H.
15. Menguji monotonisitas terhadap kenaikan `x2`.
16. Menguji dampak ketidakpastian pengukuran pada dua insiden teratas.
17. Membandingkan peringkat berdasarkan persentase dan jumlah pengguna terdampak.
18. Memeriksa titik balik dan nilai pada grafik pembalikan.
19. Membuat dan menyimpan grafik ke folder `outputs/`.

## Ringkasan hasil

Insiden H menjadi prioritas pertama pada kedua model. Mamdani memberi skor 79,55 kepada H dan 78,69 kepada D; Sugeno memberi skor 82,00 kepada H dan 77,50 kepada F. H diprioritaskan meskipun jumlah penggunanya kecil karena persentase dampak dan transaksi gagal tinggi, waktu tersisa hanya 15 menit, serta tidak tersedia jalur alternatif.

## Visualisasi

### Fungsi Keanggotaan
![Fungsi keanggotaan masukan dan keluaran](outputs/fungsi_keanggotaan.png)

### Audit Konflik Mamdani
![Agregasi Mamdani pada kasus konflik](outputs/audit_konflik_mamdani.png)

### Validasi Manual Insiden A
![Kurva implikasi dan agregasi untuk Insiden A](outputs/validasi_manual_insiden_A.png)

### Peringkat Delapan Insiden
![Perbandingan skor Mamdani dan Sugeno](outputs/peringkat_8_insiden.png)

### Pembalikan Keputusan D vs H
![Perubahan skor saat x2 Insiden D diubah](outputs/pembalikan_keputusan_D_vs_H.png)