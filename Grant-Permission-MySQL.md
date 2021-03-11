**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan membahas tentang Grant Permission pada MySQL. Grant merupakan command/perintah yang digunakan untuk memberi/menambahkan hak akses pada user untuk melakukan konfigurasi pada database di MySQL.

Dalam permission MySQL ada beberapa jenis tipe permission, yaitu :

ALL PRIVILEGES = memberi pengguna MySQL suatu akses penuh (create,select,delete,dll)

CREATE = memberi pengguna MySQL hak akses untuk membuat database ataupun table.

DROP = memberi pengguna MySQL hak akses untuk menghapus database ataupun table.

DELETE = memberi pengguna MySQL hak akses untuk menghapus baris/data pada table.

INSERT = memberi pengguna MySQL hak akses untuk menyisipkan/menginput data pada table.

SELECT = memberi pengguna MySQL hak akses untuk menampilkan seluruh isi dari database dan table.

UPDATE = memberi pengguna MySQL hak akses untuk memperbarui data pada table.

GRANT OPTION = memberi pengguna MySQL hak akses untuk memberikan izin atau menghapus privilese pengguna lainnya.

***

1. Login ke MySQL menggunakan user root.

`Command : mysql -u root -p`

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110808952-0f2a7980-82b7-11eb-8c49-87ab63cf8183.png)

2. Gunakan database MySQL.

`Command : use database`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110808956-105ba680-82b7-11eb-9039-28441a55dd3e.png)

3. Buat user baru. 

`Command : create user 'newuser'@'localhost' identified by 'password';`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110808958-10f43d00-82b7-11eb-8b74-7cc554e4b304.png)

4. Beri akses pada user yang telah dibuat.

`Command : grant tipe_permission on * . * to 'newuser'@'localhost';`

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110808962-10f43d00-82b7-11eb-842a-354f78542b2f.png)

5. Setelah itu pastikan untuk memuat ulang semua privilege.

`Command : flush privileges;`

![Screenshot_5](https://user-images.githubusercontent.com/75657872/110808963-118cd380-82b7-11eb-83a9-2c026943f7d0.png)

6. Keluar dari user root dan Login menggunakan user yang telah dibuat.

`Command : quit` | `mysql -u user -p`

![Screenshot_6](https://user-images.githubusercontent.com/75657872/110810309-42b9d380-82b8-11eb-8739-15fb80851ee5.png)

7. Buat database baru.

`Command : Create database nama;`

![Screenshot_7](https://user-images.githubusercontent.com/75657872/110810315-43eb0080-82b8-11eb-865d-e7f100fb8958.png)

8. Gunakan database yang telah dibuat.

`Command : use database`

![Screenshot_8](https://user-images.githubusercontent.com/75657872/110810318-43eb0080-82b8-11eb-9524-df0a46f61120.png)

9. Buat table dan field, jangan lupa masukkan rumusnya.

![Screenshot_9](https://user-images.githubusercontent.com/75657872/110810319-44839700-82b8-11eb-84a4-9077b5907b7f.png)

10. Input data ke field pada table, kemudian tampilkan isi table tersebut.

![Screenshot_10](https://user-images.githubusercontent.com/75657872/110810321-45b4c400-82b8-11eb-8ca5-086cdd459f36.png)


SEKIAN TERIMA KASIH