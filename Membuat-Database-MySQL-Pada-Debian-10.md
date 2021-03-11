**Bismillahirrahmanirrahim**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan memberikan sebuah tutorial tentang bagaimana cara membuat database pada debian 10. Langsung saja kita masuk ke topik pembahasan.


***

1. Update repository terlebih dahulu sebelum melakukan konfigurasi.

`Command : apt-get update`

2. Install MySQL pada debian.

`Command : apt-get install default-mysql-server`

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110794749-a63c0500-82a8-11eb-8b53-7e9474e89b2d.png)

3. Install mysql secure untuk mengamankan settingan default mysql.

`Command : mysql_secure_installation`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110794751-a76d3200-82a8-11eb-8cbb-a63354ae5c56.png)

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110794752-a805c880-82a8-11eb-82f9-5a8b5cd01459.png)

4. Login ke mysql menggunakan user root. Lalu buat Database yang mau digunakan.

`Command : mysql -u root -p` | `create database nama;`

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110794756-a89e5f00-82a8-11eb-800c-ddc3e374cdc7.png)

5. Gunakan database yang tadi dibuat.

`Command : use database`

![Screenshot_5](https://user-images.githubusercontent.com/75657872/110794758-a89e5f00-82a8-11eb-9db8-b9c511594330.png)

6. Buat tabel dan field dan jangan lupa masukkan rumusnya.

`Rumus : - tabel [Create table nama (]` | `field [nama tipedata(values range) NOT NULL/NULL ;]`

![Screenshot_6](https://user-images.githubusercontent.com/75657872/110796294-61b16900-82aa-11eb-88b9-5ecf6be69e10.png)

7. Masukkan data ke field pada tabel yang telah dibuat. Kemudian cek isi tabelnya.

`Command : insert into table (field1,field2,field3,.....)` | `values (data1,data2,data3,......); | select * from table;`

![Screenshot_8](https://user-images.githubusercontent.com/75657872/110796302-637b2c80-82aa-11eb-895f-48b69916b419.png)

![Screenshot_9](https://user-images.githubusercontent.com/75657872/110796306-637b2c80-82aa-11eb-8965-5bb662823601.png)

8. Menghapus salah satu field dengan karakteristik.

`Command : delete from table where field='data';`

![Screenshot_10](https://user-images.githubusercontent.com/75657872/110796309-6413c300-82aa-11eb-9728-33c8c9c2b7c2.png)

9. Menambahkan field pada tabel.

`Command : alter table namatable` | `add namafield tipedata(value range);`

![Screenshot_11](https://user-images.githubusercontent.com/75657872/110796311-6413c300-82aa-11eb-8d2e-f291321824a1.png)

10. Update data pada tabel.

`Command : update namatable` | `set field='data';`

![Screenshot_12](https://user-images.githubusercontent.com/75657872/110796315-64ac5980-82aa-11eb-984b-74523257ba50.png)
