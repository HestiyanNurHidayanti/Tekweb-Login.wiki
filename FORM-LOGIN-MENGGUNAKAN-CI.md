1. Download aplikasi codeigniter sesuai kebutuhan windows. Jika sudah di download save folder di xampp-htdocs. Rename folder menjadi login-form
<img width="649" alt="codelnigter" src="https://user-images.githubusercontent.com/62326991/86985809-527a9880-c1bc-11ea-80b8-e7a208b173e5.png">

2. Download frame login, gunakan frame dari stisla. Simpan dan ekstrak folder pada xampp-htdocs, kemudian folder stisla copy ke folder login-form dibagian public-template.
<img width="636" alt="stisla" src="https://user-images.githubusercontent.com/62326991/86985865-763dde80-c1bc-11ea-93cf-1e2fdd3392b6.png">

3. Membuat database di SQL dengan email sebagai primarynya.
<img width="960" alt="database1" src="https://user-images.githubusercontent.com/62326991/86985908-8bb30880-c1bc-11ea-8b43-95114386ee5a.png">

4. Gunakan aplikasi Sublime Text sebagai aplikasi editor code. Buka file App.php dan sesuaikan dengan nama databasenya (line 26)
<img width="960" alt="1" src="https://user-images.githubusercontent.com/62326991/86986119-14ca3f80-c1bd-11ea-966e-19f0620e4b93.png">

5. Sesuaikan nama database seperti yg di sql pada file database.php
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62326991/86986212-565aea80-c1bd-11ea-9728-1aa67073bbbc.png">

6.  Pada folder Controller terdapat beberapa file : 
File Home.php
<img width="638" alt="home" src="https://user-images.githubusercontent.com/62326991/86986359-b2257380-c1bd-11ea-810a-43f860805e85.png">

7. Lalu file User.php
<img width="632" alt="user" src="https://user-images.githubusercontent.com/62326991/86986420-dd0fc780-c1bd-11ea-8040-264ba6668f45.png">

8. Kemudian di folder Models terdapat M_User.php
<img width="641" alt="muser" src="https://user-images.githubusercontent.com/62326991/86986538-219b6300-c1be-11ea-9b96-4c39e7d49c10.png">

9.  Folder Views dan beberapa file di dalamnya
<img width="135" alt="views" src="https://user-images.githubusercontent.com/62326991/86986665-62937780-c1be-11ea-8583-78a3f08368b6.png">

10. Login.php
![image](https://user-images.githubusercontent.com/62326991/86987748-fb2af700-c1c0-11ea-8971-768e824e4310.png)
![image](https://user-images.githubusercontent.com/62326991/86987803-172e9880-c1c1-11ea-8e11-d772cb4e1a0d.png)
![image](https://user-images.githubusercontent.com/62326991/86987838-27df0e80-c1c1-11ea-8729-b01cd9bdc3c5.png)

11. Register.php
![image](https://user-images.githubusercontent.com/62326991/86987878-3fb69280-c1c1-11ea-8fb3-eec25e686351.png)
![image](https://user-images.githubusercontent.com/62326991/86987895-4a712780-c1c1-11ea-9896-458ac488ddb1.png)
![image](https://user-images.githubusercontent.com/62326991/86987916-52c96280-c1c1-11ea-8bc1-14438a83385f.png)

12. Terdapat folder Templates di folder Views yang berisi beberapa file : 

*  Content.php
![image](https://user-images.githubusercontent.com/62326991/86988250-092d4780-c1c2-11ea-98e2-e183aa28f0da.png)

* Footer 
![image](https://user-images.githubusercontent.com/62326991/86988312-27934300-c1c2-11ea-9da9-f331d4078dae.png)

* Header.php
![image](https://user-images.githubusercontent.com/62326991/86988357-3da10380-c1c2-11ea-8b3f-ef2ceb786b7a.png)

* Wrapper.php
![image](https://user-images.githubusercontent.com/62326991/86988375-48f42f00-c1c2-11ea-922f-80be59451a7e.png)

13. Tampilan_Login.php
![image](https://user-images.githubusercontent.com/62326991/86988452-7345ec80-c1c2-11ea-9ec6-f03e378b94bc.png)

14. Koneksi.php
![image](https://user-images.githubusercontent.com/62326991/86988513-96709c00-c1c2-11ea-9ced-e8823c24250f.png)

15.  Tampilan localhost/login-form/
![image](https://user-images.githubusercontent.com/62326991/86988594-cc158500-c1c2-11ea-9d25-6e2d28e73c73.png)

16. Klik Public lalu akan muncul form login seperti ini
![image](https://user-images.githubusercontent.com/62326991/86988638-ea7b8080-c1c2-11ea-8854-7a557a999391.png)

17. Klik buat akun agar bisa login menggunakan akun baru
![image](https://user-images.githubusercontent.com/62326991/86988694-0e3ec680-c1c3-11ea-91ab-0950e8c17b2f.png)

18. Ketika registrasi berhasil akan muncul tampilan seperti ini
![image](https://user-images.githubusercontent.com/62326991/86988849-607fe780-c1c3-11ea-870c-a6f41e9bfd70.png)

19. Setelah registrasi berhasil, cek pada database SQL untuk mengetahui data yang masuk
![image](https://user-images.githubusercontent.com/62326991/86989017-b6ed2600-c1c3-11ea-9325-155f40c75de5.png)

20. Tampilan setelah login 
![image](https://user-images.githubusercontent.com/62326991/86989074-d7b57b80-c1c3-11ea-9341-71bc1401f6d6.png)

21. Jangan lupa Push setelah program berhasil
<img width="431" alt="git" src="https://user-images.githubusercontent.com/62326991/86989901-9b831a80-c1c5-11ea-9921-dfd50a27d779.png">

22. Cara push : 
git config --global user.name "HestiyanNurHidayanti"

git config --global user.email "hestiyan1800016146@webmail.uad.ac.id"

git init

git add .

git commit -m "form login-form"

git remote add origin https://github.com/HestiyanNurHidayanti/Form-Login-dengan-CI.git

git push origin master

done

# note : tidak ada screenshot saat push karena lupa



