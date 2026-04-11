# Smart Elevator Control System (3 Lantai)

## Overview
Proyek ini merupakan simulasi sistem lift 3 lantai berbasis Arduino yang dibuat menggunakan Wokwi. Sistem dirancang untuk mensimulasikan cara kerja lift pada dunia nyata, termasuk pemilihan lantai, pergerakan lift, serta pintu otomatis.

## Tujuan
- Memahami konsep sistem kontrol pada lift  
- Mengimplementasikan logika embedded system menggunakan Arduino  
- Mensimulasikan sistem otomasi sederhana  
- Menjadi prototipe dasar sistem elevator modern  

## Fitur
- Pemilihan lantai menggunakan push button (3 lantai)  
- Indikator posisi lantai menggunakan LED  
- Pintu otomatis menggunakan motor servo  
- Simulasi pergerakan lift antar lantai  
- Sistem logika kontrol berbasis program  

## Teknologi yang Digunakan
- Arduino Uno  
- Wokwi Simulator  
- Motor Servo  
- Push Button  
- LED  
- Embedded C/C++  

## Cara Kerja Sistem
1. Pengguna menekan tombol lantai tujuan  
2. Sistem membaca input dan menentukan lantai tujuan  
3. Lift bergerak menuju lantai yang dipilih (simulasi delay)  
4. LED menunjukkan posisi lantai saat ini  
5. Setelah sampai, pintu terbuka secara otomatis  
6. Pintu tertutup kembali setelah beberapa detik  

## Preview Proyek
![Elevator Simulation](simulation.png)

## Link Simulasi
https://wokwi.com/projects/460811787978523649

## Struktur Proyek
smart-elevator-arduino/
- code.ino
- diagram.png
- README.md


## Pengembangan Selanjutnya
- Menambahkan LCD untuk menampilkan status lantai  
- Implementasi sistem antrian (queue)  
- Penambahan buzzer sebagai notifikasi  
- Integrasi IoT menggunakan ESP32  

## Penulis
Aldy Putra Manurung  
Mahasiswa Teknik Elektro  

## Catatan
Proyek ini menunjukkan penerapan sistem kontrol, otomasi, dan pemrograman mikrokontroler dalam simulasi sistem lift sederhana.