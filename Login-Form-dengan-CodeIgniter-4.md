pada CodeIgniter 4 memiliki struktur yang agak berbeda dengan pendahulunya CodeIgniter 3 dimana menjalankan localhost menggunakan perintah **php spark serve** dan membuka halaman dengan **http://localhost:8080**, pembuatan form login pada CodeIgniter 4 merupakan tantangan baru bagi saya dalam membuat Authentication, login & logout

## **langkah Membuat Form Login Authentication pada CodeIgniter 4**

                       ![tekweb](https://user-images.githubusercontent.com/62318730/87064082-6f08e600-c239-11ea-8ab4-259db82a5a19.png)
* mendownload **CodeIgniter 4** pada web resminya yaitu [codeigniter.com](https://codeigniter.com/download)
* mendownload template, disini saya menggunakan tamplate dari **stisla**, yang saya download pada web [getstisla.com](https://getstisla.com/)
* unpack semua yang sudah di download tadi dan memindahkannya pada folder c/xampp/htdocs 
* untuk folder stisla di letakan pada  c/xampp/htdocs/login/public/tamplate(buat folder)
* selanjutnya membuat database dengan nama ci dan table user seperti berikut
![tekweb_pack1](https://user-images.githubusercontent.com/62318730/87062718-a080b200-c237-11ea-9256-9ed9d96b675a.png)
* selanjutnya masuk ke **Visual Studio Code**, pertama ubah/rename file **env menjadi .env** untuk mengkoneksikan pada database yang sudah di buat tadi
![tekweb_login](https://user-images.githubusercontent.com/62318730/87063340-6c59c100-c238-11ea-90f5-14ca9fe4a814.png)
* selanjutnya masih mengoneksikan db pada **App/config/database.php**
![tekweb_login1](https://user-images.githubusercontent.com/62318730/87063540-b478e380-c238-11ea-8def-08b12a61798a.png)
* setelah terkoneksi edit pada **App/config/router.php** untuk meroute ke halaman login 
![tekweb_login2](https://user-images.githubusercontent.com/62318730/87063721-eee28080-c238-11ea-866f-474e8f9fdcea.png)
* setelah semua konvigurasi koneksi db selesai, selanjutnya membuat **Model**
![tekweb_login3](https://user-images.githubusercontent.com/62318730/87063872-1df8f200-c239-11ea-80d5-761b291abf1d.png)
* buat **controler** untuk login
![tekweb_login4](https://user-images.githubusercontent.com/62318730/87063930-3a952a00-c239-11ea-8551-c6dd0a480445.png)