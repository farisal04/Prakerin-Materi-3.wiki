**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan memberikan cara export dan import database MySQL pada debian. Langsung saja kita masuk kedalam topik pembahasan.

**Export**

1. Login pada Debian.

2. Login super user sebagai root/user.

`Command : su/su nama_user`

3. Pastikan telah membuat Databases, Table, Field dan telah di isi data.

4. Pindah direktori ke /tmp.

`Command : cd /tmp`

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110815301-e7d6ab00-82bc-11eb-8337-2ae78efa8022.png)

5. Export Database ke dalam file yang akan diisi file tersebut berisi table,field serta data yang telah dibuat dalam database.

`Command : mysqldump nama_database > nama_file.txt`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110815307-e907d800-82bc-11eb-8c95-2e1cfa770a86.png)

6. Masuk kedalam file tersebut.

`Command : nano nama_file.txt`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110815310-e9a06e80-82bc-11eb-9381-80d30cd060c8.png)

**Import**

1. Login MySQL sebagai root/user.

`Command : mysql -u root/nama_user -p`
 
2. Buat database baru.

`Command : create database nama;` 

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110815312-ea390500-82bc-11eb-9991-d356517ad385.png)

3. Keluar dari MySQL.

4. Impor isi file yang berisi data dari database yang tadi di export ke database yang baru dibuat.

`Command : mysql -u root/user -p database_baru < file.txt`

![Screenshot_5](https://user-images.githubusercontent.com/75657872/110815313-ea390500-82bc-11eb-949a-baaa64a23f60.png)

5. Login ke MySQL.

6. Cek semua database pada user.

`Command : show databases;`

![Screenshot_6](https://user-images.githubusercontent.com/75657872/110817117-92030280-82be-11eb-9977-093458a6a765.png)

7. Akses database yang telah dibuat. 

`Command : use database;`

![Screenshot_7](https://user-images.githubusercontent.com/75657872/110817126-929b9900-82be-11eb-883a-cf70c190eb52.png)

8. Tampilkan semua table pada database.

`Command : show tables;`

![Screenshot_8](https://user-images.githubusercontent.com/75657872/110817128-93342f80-82be-11eb-8f9d-5fdade1da873.png)

9. Akses database baru yang tadi sudah di impor. 

![Screenshot_9](https://user-images.githubusercontent.com/75657872/110817130-93ccc600-82be-11eb-88cc-0119fc257757.png)

10. Cek semua table pada database.

![Screenshot_10](https://user-images.githubusercontent.com/75657872/110817135-94655c80-82be-11eb-8d3f-5342c5c84f54.png)

SEKIAN TERIMA KASIH
