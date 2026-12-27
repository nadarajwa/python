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
Contoh code dalam materi turtle shapes di W3Schools  

1. Gambar kotak dengan loop: Menggambar kotak dengan for loop  

   import turtle  

   t = turtle.Turtle()  
   for i in range(4):  
     t.forward(100)  
     t.left(90)  

   turtle.done()    

2. Gambar segitiga: Menggambar sebuah segitiga

   import turtle

   t = turtle.Turtle()  
   for i in range(3):  
   t.forward(100)  
   t.left(120)  

   turtle.done()

3. Bentuk apapuun dengan sisi yang sama: Menggambar bentuk dengan 5 sisi

   import turtle

   t = turtle.Turtle()  
   sides = 5

   for i in range(sides):  
   t.forward(80)  
   t.left(360 / sides)

   turtle.done()

4. Bentuk dengan fungsi: Menggambar tiga bentuk dengan fungsi

   import turtle

   t = turtle.Turtle()

   def polygon(sides, size):  
     For i in range(sides):  
     t.forward(size)  
     t.left(360 / sides)

   polygon(3, 80)  
   polygon(4, 80)  
   polygon(5, 80)

   turtle.done()

5. Gambar lingkaran: Menggambar sebuah lingkaran dengan jari-jari 50

   import turtle

   t = turtle.Turtle()  
   t.circle(50)

   turtle. done()

6. Bagian dari lingkaran: Menggambar setengah lingkaran

   import turtle

   t = turtle.Turtle()  
   t.circle(50, 180)

   turtle.done()

## Example  

### code snipet 1  
- 
### code snipet 2  
### code snipet 3  
### code snipet 4  
### code snipet 5  

## Security and Privacy  

## Technical Summary  

## Spesifications  

## Compability  

## Reference  

1. Python Turtle Shapes. (t.t.). W3Schools. Diambil 27 Desember 2026, dari https://www.w3schools.com/python/python_turtle_shapes.asp  
   
