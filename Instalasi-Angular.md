#1.  Langkah - Langkah Instalasi Angular 

1. Sebelum meninstal Angular pastika anda harus sudah mengistal Node.Js dan Npm terlebih dahulu
2. Setelah itu buka Command Prompt anda 
3. Tuliskan perintah _**npm install -g @angular/cli**_ kemudian klik enter. Tunggu Hingga proses instalasasi selesai sebelum instalasi selesai maka anda akan di beri pertanyaan maka kita hanya perlu menjawabnya dengan _**" y "**_ kemudian instalasi akan selesai. 

![SS1](https://user-images.githubusercontent.com/62318507/77311877-87f59600-6d33-11ea-8e8a-32929d43e759.PNG)
                                                      Gambar 1

4. untuk melihat apakah Angular tersebut sudah benar benar terinstal atau tidak maka kita hanya perlu menuliskan perintah _**ng --version**_ maka akan muncul seperti Gambar 2 di bawah.

![SS2](https://user-images.githubusercontent.com/62318507/77311915-9ba0fc80-6d33-11ea-9766-00fa4c438435.PNG)
                                                       Gambar 2
# 2. Langkah Membuat Aplikasi Baru Menggunakan Angular 

1. Buka Command Prompt 
2. Setelah itu tuliskan perintah _**ng new (namafolder)**_ setelah itu enter setelah itu maka kita akan diberikan pertanyaan apakah kita akan         kita hanya perlu menjawab nya dengan " y " kemudian setelah itu kita di suruh memilih file apa yang akan kita gunakan apakah css,scss dan lain. Setelah itu barulah kita hanya perlu menunggu folder tersebut selesai di buat. 

![SS3](https://user-images.githubusercontent.com/62318507/77317367-a6f92580-6d3d-11ea-9648-e73a8b4334cf.PNG)
Gambar 3

# 3. Membuat File Baru 

1. Setelah membuat sebuah folder baru maka langkah selanjutnya yaitu menuliskan perintah _**cd (namafolder)**_ setelah itu tuliskan _**ng serve**_ 

![SS4](https://user-images.githubusercontent.com/62318507/77317403-b6786e80-6d3d-11ea-912c-1f5ecd80728a.PNG)

Gambar 4

2. Setelah itu kita buka folder ynag sudah anda buat tadi di localhost anda setelah itu buka folder src kemudian buka  folder app dan buka semua file di text editor 

![SS5](https://user-images.githubusercontent.com/62318507/77319156-eaa15e80-6d40-11ea-8988-daeff02461d8.PNG)

Gambar 5

3. Setelah itu buat halaman baru sesuai perintah seperti Gambar 6 di bawah kemudian save denggan format html

![SS6](https://user-images.githubusercontent.com/62318507/77319203-f9881100-6d40-11ea-8d07-64d0f109dec5.PNG)

Gambar 6

4. Setelah itu pada file app.component.ts ubah tamplateURLnya menjadi nama file yang sebelumnya kita buat untuk lebih jelas dapat dilihat pada Gambar 7

![SS7](https://user-images.githubusercontent.com/62318507/77319236-099ff080-6d41-11ea-8556-021a37aa4c3b.PNG)

Gambar 7

# 4. Cara Mengupluad Project ke GitHub

1. Pastikan anda sudah daftar pada GitHub setelah itu buatlah repositor baru dengan mengkil " + " pada pojok kanan atas kemudian pilih New Repository 
2. Setelah membuat Repository,pergi ke tempat file yang akan anda upluad ke github 
3. Klik kanan pada proyek anda kemudian pilih Git Bash
4. dikarenakan saya memakai bash, maka upload nya menggunakan sebuah command. Berikut dibawah ini beberapa perintah untuk 
   mengupload file. Pertama kita mengisi username dan email terlebih dahulu, karena awal setelah instalasi belum 
   tersambung ke akun GitHub anda. Setelah itu tidak perlu harus mengisi username dan email lagi. Ketik untuk username 
   kemudian enter  _**$ git config –global user.name “username_anda“**_
5. Untuk email dan enter _**$git config –global user.email “email_anda“**_
6. Kemudian kita mengisi git init untuk menginisialisi file. Jika anda mengaktifkan show hidden items, setelah anda init, 
   maka muncul file hidden .git. Setelah itu enter_** $ git init**_
7. Selanjutnya menambahkan beberapa file kedalam file hidden .git dan enter _**$ git add ***_
8. Menambahkan commit dan enter _**$ git commit -m “nama_commit“**_
9. Memberikan alamat repositori anda sebagai alamat tujuan untuk penguploadan. Bisa diambil lewat repositori anda dengan 
   mengambil alamat URL nya.
10. Setelah anda copy urlnya, ketik lagi pada nama_repo kemudian enter **_$ git remote add origin “nama_repo“_**
11. Kemudian pull file yang ingin diupload dengan mengetikkan seperti dibawah ini dan enter _**$ git pull origin master**_




