![tekweb](https://user-images.githubusercontent.com/62318730/87064204-93fd5900-c239-11ea-86d4-2a585fa91192.png)
pada CodeIgniter 4 memiliki struktur yang agak berbeda dengan pendahulunya CodeIgniter 3 dimana menjalankan localhost menggunakan perintah **php spark serve** dan membuka halaman dengan **http://localhost:8080**, pembuatan form login pada CodeIgniter 4 merupakan tantangan baru bagi saya dalam membuat Authentication, login & logout

## **langkah Membuat Form Login Authentication pada CodeIgniter 4**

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
* buat **Controllers** untuk login
![tekweb_login4](https://user-images.githubusercontent.com/62318730/87063930-3a952a00-c239-11ea-8551-c6dd0a480445.png)
* untuk **controler home** di ubah sedikit dengan menglink ke **"v_masuk"**
![tekweb_login5](https://user-images.githubusercontent.com/62318730/87064518-0c641a00-c23a-11ea-8c65-cb11fe931a36.png)
* selanjutnya membuat tampilan dengan tamplate tadi pada **App/view/v_login.php** dan beberapa tamplate yang di arahkan ke source folder tamplate
![tekweb_login6](https://user-images.githubusercontent.com/62318730/87064855-78df1900-c23a-11ea-9e2d-1fac1ac29cb2.png)
* selanjutnya membuat tampilan masuk atau home dengan tamplate tadi pada **App/view/v_masuk.php** dan beberapa tamplate yang di arahkan ke source folder tamplate
![tekweb_login7](https://user-images.githubusercontent.com/62318730/87064992-a62bc700-c23a-11ea-84fb-e627768fbcde.png)

## **Hasil Form Login CodeIgniter 4 dengn Tamplate Stisla**
* Tampilan login
![tekweb_output](https://user-images.githubusercontent.com/62318730/87065200-ef7c1680-c23a-11ea-82ee-8d631eb4c9fd.png)

* Tampilan gagal login
![tekweb_output1](https://user-images.githubusercontent.com/62318730/87065201-f014ad00-c23a-11ea-85d2-2b4f7d02dfa1.png)

* Tampilan setelah Login
![tekweb_output2](https://user-images.githubusercontent.com/62318730/87065189-ed19bc80-c23a-11ea-9a56-da56d5ba1c14.png)

* Tampilan Logout pada dropdown profil
![tekweb_output3](https://user-images.githubusercontent.com/62318730/87065196-eee38000-c23a-11ea-8cbc-3df624cc2073.png)