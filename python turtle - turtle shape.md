---  
date: 2026-12-27  
title: turtle shapes    
group: python turtle
sorts: 6  
terms: programing
owner: Nadiya Noviana Lestari  
description: untuk menggambar bentuk dengan perulangan dan fungsi  
---  

## General  

1. Gambar Kotak dengan Loop
Di bagian bab Turtle Gerak dan Putar, untuk menggambar kotak perlu menulis forward() dan left() masing-masing empat kali. Jika ingin mengulangi dua baris dapat menggunakan for loop. Untuk kotak loop akan dijalankan sebanyak 4 kali. Setiap kali, turtle menggambar satu sisi dan akan berbelok di sudut.  
2. Gambar Segitiga
Segitiga memiliki tiga sisi, jadi loop berjalan 3 kali. Untuk perputaran segitiga adalah 120 derajat, karena untuk kembali ke tempat awal turtle harus melakukan satu putaran penuh secara total, yaitu 360 derajat. Karena terdapat 3 sudut, jadi setiap putaran adalah 360 / 3 = 120 derajat.  
3. Bentuk Apapun dengan Sisi Yang Sama
Aturan yang digunakan akan sama untuk bentuk apapun dengan sisi yang sama. Di setiap sudut, turtle akan berbelok 360 dibagi dengan jumlah sisinya.
4. Bentuk dengan Fungsi
Memasukkan loop ke dalam sebuah fungsi, dan akan dapat menggambar sebuah bentuk dengan satu baris kode. Seperti membuat tiga bentuk berbeda dengan posisi awal yang sama, hasilnya mereka akan berbagi sisi bawah yang sama.
5. Gambar Lingkaran
Gunakan circle() untuk menggambar sebuah lingkaran. Angka yang di masukan adalah jari-jari, dalam ukuran piksel. Untuk cara kerjanya turtle akan menggambar lingkaran dengan berjalan di sepanjang tepinya, sambil berbelok ke kiri saat bergerak. Ini menjadi jawaban kenapa lingkaran berada di atas posisi awal, dan bukan mengelilinginya.
6. Bagian Dari Lingkaran
Caranya dengan menambahkan angka kedua untuk menggambar hanya sebagian lingkaran. Angka kedua akan menunjukkan berapa derajat lingkaran yang ingin digambar.

## Attribute  
