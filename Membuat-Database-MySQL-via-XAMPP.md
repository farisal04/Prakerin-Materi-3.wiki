**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan memberikan sebuah tutorial membuat database MySQL dengan Xampp. Sebelum masuk ke topik utama, saya akan memberitahukan apa itu MySQL. *MySQL* adalah sebuah database management system (manajemen basis data) menggunakan perintah dasar *SQL* (Structured Query Language) yang cukup terkenal. *SQL* sendiri merupakan suatu bahasa yang dipakai di dalam pengambilan data pada relational database atau database yang terstruktur. Jadi MySQL adalah database management system yang menggunakan bahasa SQL sebagai bahasa penghubung antara perangkat lunak aplikasi dengan database server.

Langsung saja kita masuk ke topik utama.


***
1. Buka XAMPP Control Panel, klik Start pada MySQL.

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110785338-6e7b9000-829d-11eb-9286-2228ca51e019.png)

2. Jalankan cmd dan pindah ke direktori MySQL.

`Command : cd /xampp/mysql/bin`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110785342-6f142680-829d-11eb-8e19-beba682f7c12.png)

3. Masuk ke MySQL sebagai root/user.

`Command : mysql -u root -p`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110785327-6cb1cc80-829d-11eb-9c52-c53edacf3fc4.png)

4. Buat database baru.

`Command : Create database nama`

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110785333-6de2f980-829d-11eb-987a-d2c70ac90400.png)

5. Gunakan database yang telah dibuat.

`Command : use database`

![Screenshot_5](https://user-images.githubusercontent.com/75657872/110785335-6e7b9000-829d-11eb-86da-b4f3c0f028e3.png)

6. Buat table beserta fieldnya.

`Rumus : - tabel [Create table nama (]`
         `- field [nama tipedata(values range) NOT NULL/NULL ;]`

![Screenshot_6](https://user-images.githubusercontent.com/75657872/110786665-fb731900-829e-11eb-97d3-5588f29901e7.png)

7. Masukkan data field pada table.

`Command : insert into tabel (field 1,field 2,field 3,.....)`
          `values(data 1,data 2,data 3,....);`

![Screenshot_7](https://user-images.githubusercontent.com/75657872/110786666-fc0baf80-829e-11eb-9e8d-c933e58de293.png)

8. Lihat isi table.

`Command : select * from table;`

![Screenshot_8](https://user-images.githubusercontent.com/75657872/110786669-fc0baf80-829e-11eb-8895-becf01fb674f.png)

9. Tambahkan field baru pada table.

`Command : alter table nama `
          `add nama tipedata(value range);`

![Screenshot_9](https://user-images.githubusercontent.com/75657872/110786654-f910bf00-829e-11eb-876e-8f629adfab21.png)

10. Hapus data field menggunakan karakteristik.

Command : delete from table where field='data'

![Screenshot_11](https://user-images.githubusercontent.com/75657872/110786659-fada8280-829e-11eb-8e72-3120f0437b4b.png)

11. Update data pada field.

`Command : Update table `
          `set field='data';`

![Screenshot_12](https://user-images.githubusercontent.com/75657872/110786663-fada8280-829e-11eb-8e5d-db2068ef57b1.png)


Sekian dari saya, semoga bermanfaat.


