# Simulasi kendali lift tiga lantai

## Gambaran umum
Proyek ini merupakan simulasi sistem lift 3 lantai berbasis Arduino yang dibuat menggunakan Wokwi. Sistem dirancang untuk mensimulasikan cara kerja lift pada dunia nyata, termasuk pemilihan lantai, pergerakan lift, serta pintu otomatis.

## Tujuan
- Memahami konsep sistem kontrol pada lift  
- Mengimplementasikan logika sistem tertanam menggunakan Arduino  
- Mensimulasikan sistem otomasi sederhana  
- Menjadi prototipe dasar sistem lift modern  

## Fitur
- Pemilihan lantai menggunakan tombol (3 lantai)  
- Indikator posisi lantai menggunakan LED  
- Pintu otomatis menggunakan motor servo  
- Simulasi pergerakan lift antarlantai  
- Sistem logika kontrol berbasis program  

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
![Simulasi lift](simulation.png)

## Tautan simulasi
https://wokwi.com/projects/460811787978523649

## Struktur Proyek
smart-elevator-arduino/
- code.ino
- diagram.png
- README.md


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
