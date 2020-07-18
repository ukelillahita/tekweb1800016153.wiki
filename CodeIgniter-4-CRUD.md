## uke lillahita / tekweb labjut B / 1800016153

1. Buat database dan pada tabel kita isikan seperti ini
![Screenshot (116)](https://user-images.githubusercontent.com/62324907/87852085-38ae2380-c929-11ea-8502-caf9ab796652.png)
2. konekan aplikasi kita dengan database yg sudah kita buat dengan cara masuk ke config/database.php lalu kita ubah menjadi seperti ini
![Screenshot (117)](https://user-images.githubusercontent.com/62324907/87852086-3946ba00-c929-11ea-9e00-e76857c2450e.png)
3. selanjutnya kita buat model usernya di App/Models dan isikan codingan dibawah
![Screenshot (118)](https://user-images.githubusercontent.com/62324907/87852089-3a77e700-c929-11ea-8536-0787600913f7.png)
![image](https://user-images.githubusercontent.com/62324907/87852377-ad825d00-c92b-11ea-9613-d854baa023c4.png)
4. buat controller login.php dan isikan codenya seperti ini
![Screenshot (119)](https://user-images.githubusercontent.com/62324907/87852090-3b107d80-c929-11ea-983c-73bbafe1619c.png)
5. buat juga controller user dan isikan codingannya
![Screenshot (120)](https://user-images.githubusercontent.com/62324907/87852091-3ba91400-c929-11ea-96db-a95e06396258.png)
![Screenshot (121)](https://user-images.githubusercontent.com/62324907/87852092-3c41aa80-c929-11ea-9775-5745be12784c.png)
6. buat view untuk halaman login lalu kita save dengan nama user_form.php
![Screenshot (122)](https://user-images.githubusercontent.com/62324907/87852093-3c41aa80-c929-11ea-953e-fefc63bdd068.png)
7. buat user_view.php lalu kita save difolder view dan isikan code dibawah ini
![Screenshot (123)](https://user-images.githubusercontent.com/62324907/87852095-3d72d780-c929-11ea-81d2-f19bcd1fa261.png)
![Screenshot (124)](https://user-images.githubusercontent.com/62324907/87852096-3d72d780-c929-11ea-8608-cf53585b2b22.png)
![Screenshot (125)](https://user-images.githubusercontent.com/62324907/87852097-3f3c9b00-c929-11ea-916d-a6659697b4de.png)
![Screenshot (126)](https://user-images.githubusercontent.com/62324907/87852072-31871580-c929-11ea-9301-b100752ed80e.png)
8. buat juga user_edit.php
![Screenshot (127)](https://user-images.githubusercontent.com/62324907/87852074-33e96f80-c929-11ea-975b-6e4310d091c5.png)
9. lalu kita jalankan aplikasi yg sudah kita buat dengan perintah _php spark serve_
![Screenshot (128)](https://user-images.githubusercontent.com/62324907/87852075-351a9c80-c929-11ea-973d-9f39ff644777.png)

***

Hasilnya : 
* Halaman login
![Screenshot (129)](https://user-images.githubusercontent.com/62324907/87852076-35b33300-c929-11ea-9c29-06fe80ad55a3.png)
* Modal tambah data
![Screenshot (130)](https://user-images.githubusercontent.com/62324907/87852077-364bc980-c929-11ea-91a1-938e33ec145b.png)
* halaman utama setelah data ditambahkan
![Screenshot (131)](https://user-images.githubusercontent.com/62324907/87852079-364bc980-c929-11ea-8abe-b49b6d54ae9b.png)
* halaman edit data
![Screenshot (132)](https://user-images.githubusercontent.com/62324907/87852080-36e46000-c929-11ea-8e84-a732bba45a40.png)
* halaman utama setelah data diedit
![Screenshot (133)](https://user-images.githubusercontent.com/62324907/87852081-377cf680-c929-11ea-89f3-7105ec4ab693.png)
* alert hapus data
![Screenshot (134)](https://user-images.githubusercontent.com/62324907/87852083-38158d00-c929-11ea-82f6-561bf89bec45.png)
* halaman utama setelah salah satu data dihapus
![Screenshot (135)](https://user-images.githubusercontent.com/62324907/87852084-38158d00-c929-11ea-8089-d3abdd056575.png)
