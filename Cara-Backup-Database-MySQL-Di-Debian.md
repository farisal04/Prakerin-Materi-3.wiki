**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan menjelaskan tentang Cara Backup database MySQL menggunakan Debian. Langsung saja kita menuju ke topik pembahasan utama
 
langkah-langkah nya sebagai berikut :

1. Login pada debian.

2. Login super user sebagai root/user.

`Command : su/su user`

3. Login ke MySQL sebagai root/user.

`Command : mysql -u root/user -p`

4. Akses database yang ingin di backup.

`Command = use database`

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110819021-5f5a0980-82c0-11eb-80c1-f89f3f77915a.png)

5. Backup database kedalam file baru pada direktori.

`Command = select * from nama_table` | `into outfile '/lokasi_direktori/file.txt;`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110819025-5ff2a000-82c0-11eb-8c4c-18459b112218.png)

6. Keluar dari MySQL. Lalu cek isi direktori yang dijadikan tempat file backup

`Command = ls -lah`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110819028-608b3680-82c0-11eb-8983-9eff2c9fac57.png)

7. Masuk kedalam file yang telah dibackup.

Command = nano file.txt

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110819032-6123cd00-82c0-11eb-9b60-245683e5655f.png)