# Simulasi kendali lift tiga lantai

## Tujuan simulasi

Simulasi Wokwi ini memperlihatkan cara Arduino memilih lantai tujuan dari tiga tombol. LED menunjukkan posisi lift, sedangkan motor servo menyimulasikan pintu. Waktu perjalanan diwakili oleh jeda dalam program.

## Teknologi yang Digunakan
- Arduino Uno  
- Simulator Wokwi  
- Motor servo  
- Tombol  
- LED  
- C/C++ untuk mikrokontroler  

## Cara Kerja Sistem
1. Pengguna menekan tombol lantai tujuan  
2. Sistem membaca masukan dan menentukan lantai tujuan  
3. Lift bergerak menuju lantai yang dipilih (waktu tempuh disimulasikan dengan jeda)  
4. LED menunjukkan posisi lantai saat ini  
5. Setelah sampai, pintu terbuka secara otomatis  
6. Pintu tertutup kembali setelah beberapa detik  

## Tampilan simulasi
![Simulasi lift](diagram.png)

## Tautan simulasi
https://wokwi.com/projects/460811787978523649

## Berkas simulasi

- [Program Arduino](main%20ino) disimpan dengan nama `main ino`.
- [Diagram rangkaian](diagram.png) menunjukkan sambungan komponen.

## Pengembangan Selanjutnya
- Menambahkan LCD untuk menampilkan status lantai  
- Implementasi sistem antrean  
- Penambahan buzzer sebagai notifikasi  
- Integrasi IoT menggunakan ESP32  

## Penulis
Aldy Putra Manurung  
Mahasiswa Teknik Elektro  

## Catatan
Proyek ini menunjukkan penerapan sistem kontrol, otomasi, dan pemrograman mikrokontroler dalam simulasi sistem lift sederhana.
