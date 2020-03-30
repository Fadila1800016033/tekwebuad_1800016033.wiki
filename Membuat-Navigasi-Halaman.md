# Langkah - Langkah membuat Navigasi Halaman 
   Karena pada pertemuan sebelumya kita sudah membuat halam baru maka pada pertemuan kali ini kita hanya akan membuat Navigasi halaman dari masing masing list yang sudah kita buat.
1. Langkah Pertama kita akan membuat folder yang nantinya akan menjadi tempat halaman navigasi kita untuk membuat folder 
   tersebut ada 2 cara yang dapat kita lakukan yaitu dengan menggunakan Command Prompt atau secara manual. Namun yang saya 
   gunakan saat ini yaitu menggunakan Command Prompt,jika menggunakan Command Prompt kita hanya perlu menulis perintah 
   sebagai berikut : 

   **_"ng generate componet namafolder/namafolderuntukhalaman --module=tempat kita akan menyimpan folder tersebut 
   entryComponent=true"_**

     ![9](https://user-images.githubusercontent.com/62318507/77910869-0ca75d80-72ba-11ea-9544-825eafb70ef8.PNG)

   Gambar 1

   Namun jika kita terdapat erros seperti pada Gambar diatas kita hanya perlu menuliskan perintah sebagai berikut : 

   **_"ng generate component namafolder/namafolderuntukhalaman"_** 

   Maka jika Succes akan muncul tampila seperti Gambar 2 dibahawah ini.

   ![1](https://user-images.githubusercontent.com/62318507/77910134-ce5d6e80-72b8-11ea-96ca-47d1e8612a2a.PNG)
   
   Gambar 2

2. Setelah itu kita bisa membuka folder tersebut sesuai dengan tempat yang sudah kita pilih untuk menyimpan folder 
   tersebut karena saya menyimpannya pada Folder tekweb1800016033 -> src -> app -> maka folder tersebut ada di folder app 
   tersebut.


    ![7](https://user-images.githubusercontent.com/62318507/77910332-2e541500-72b9-11ea-9113-753784f52e7f.PNG)

    Gambar 3

3. setelah itu maka di dalam folder tersebut akan terdapat 4 file yaitu : 

   a. praktikum1.component.css (Berfungsi untuk mengedit atau mengubah tampilan agar lebih menarik)

   b. praktikum1.component.html (Berfungsi untuk mengedit isi dari halaman tersebut)

   c. praktikum1.component.spec.ts

   d. praktikum1.component.ts

   ![8](https://user-images.githubusercontent.com/62318507/77910415-488df300-72b9-11ea-8e73-24f942bfdd8a.PNG)

   Gambar 4

4. Setelah itu agar tampilan tersebut dapat diakses di halaman web kita perlu melakukan routing,yaitu dengan menambahkan 
   import, path dan component pada file app-routing.module.ts pada folder app routing yang kita bambahkan yaitu : 

   _**a. "import { Praktikum1Component } from './pages/praktikum1/praktikum1.component';"**_

   **_b. {
		path:'praktikum1',
		component:Praktikum1Component
	},_**

   untuk lebih jelas dapat di lihat pada gambar 5

   ![5](https://user-images.githubusercontent.com/62318507/77910537-7a06be80-72b9-11ea-8f26-e8f97dbc1fb3.PNG)
 
   Gambar 5

5. Setelah itu kita hanya perlu menambahkan routing link pada file halaman-utama.html agar ketika kita mengkliknya maka 
   akan muncul halaman baru. untuk leih jelas dapat dilihat pada gambar 6 di bawah

   ![3](https://user-images.githubusercontent.com/62318507/77910625-a1f62200-72b9-11ea-8125-46114f5278eb.PNG)
  
   Gambar 6

6. Jika sudah maka kita hanya perlu melihat hasilnya dengan cara memebuka alamat _**"localhost:4200**_ kemudian klik list 
   praktikum 1 jika sudah succes maka akan muncul halaman baru untuk lebih jelas dapat dilihat pada gambar 6

   ![6](https://user-images.githubusercontent.com/62318507/77910656-b20e0180-72b9-11ea-8332-b93695146a28.PNG)

   Gambar 7

7. Karena pada tampilan halaman utama terdapat 10 list Praktikum maka lakukan langkah yang sama untu membuat halaman 
   navigasi untuk list yang lain.

# Cara Memupload file yang baru dibuat ke gitHub menggunakan GitBash 

 