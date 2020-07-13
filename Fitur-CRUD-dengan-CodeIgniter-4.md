![tekweb_crud - Copy](https://user-images.githubusercontent.com/62318730/87264628-b23db000-c4ea-11ea-8921-86fd88bedddf.png)
CodeIgniter 4 memiliki struktur yang agak berbeda dan memerlukan pembuatan controller atau modul harus secara manual karena CodeIgniter 4 masih tergolong baru, sehingga pembuatan tiap controller atau modul dikerjakan tanpa otomatis seperti controller atau modul pada CodeIgniter 3 yang sudah otomatis membuat code awal/basic dari struktur aplikasi

## **langkah Membuat Fitur CRUD pada CodeIgniter 4**

* membuat modul agar dapat memanggil, menambah,mengubah dan menampilkan data pada database, pada **modul/UserModel.php**(membuat file baru)
![tekweb_crudcode1](https://user-images.githubusercontent.com/62318730/87264912-7b1bce80-c4eb-11ea-9cca-a59cb81a8be3.png)
* membuat Controllers untuk fitur CRUD yang menggubungkan Module dengan View, pada **Controllers/user.php**(membuat file baru)
![tekweb_crudcode](https://user-images.githubusercontent.com/62318730/87265123-1f057a00-c4ec-11ea-8eb8-74eef7cb6958.png)
* membuat view untuk tampilan tambah data, pada **view/v_tambahdata.php**(membuat file baru)
![tekweb_crudcode3](https://user-images.githubusercontent.com/62318730/87265228-760b4f00-c4ec-11ea-8d23-8644cf3f5e0b.png)
* membuat view untuk tampilan edit data, pada **view/v_edit.php**(membuat file baru)
![tekweb_crudcode4](https://user-images.githubusercontent.com/62318730/87265265-90ddc380-c4ec-11ea-9de0-7bc9ba2c720b.png)
* menambahkan Foreach pada tabel di view tampilan home , pada **view/v_masuk.php**
![tekweb_crudcode2](https://user-images.githubusercontent.com/62318730/87265390-ee721000-c4ec-11ea-8b22-e7d7d9d70c7e.png)

## **Hasil Fitur CRUD CodeIgniter 4 dengn Tamplate Stisla**
* tampilan tabel pada home
![tekweb_crud](https://user-images.githubusercontent.com/62318730/87265482-1d888180-c4ed-11ea-8578-0ce1b9f6a5e7.png)

* tampilan tambah data
![tekweb_crud1](https://user-images.githubusercontent.com/62318730/87265576-53c60100-c4ed-11ea-90bc-77e5650f2c09.png)

* tampilan edit data
![tekweb_crud2](https://user-images.githubusercontent.com/62318730/87265531-385af600-c4ed-11ea-814e-af6b2c6e4f1b.png)

* tampilan hapus data
![tekweb_crud3](https://user-images.githubusercontent.com/62318730/87265614-6dffdf00-c4ed-11ea-857e-002221608813.png)

