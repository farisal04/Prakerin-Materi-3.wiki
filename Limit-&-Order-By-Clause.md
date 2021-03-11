**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kali ini saya akan menjelaskan tentang LIMIT dan ORDEY BY clause. Sebelum kita masuk ke pembahasan utama lebih baik kita mengetahui terlebih dahulu apa itu LIMIT dan ORDEY BY clause. *LIMIT clause* digunakan untuk menampilkan isi data pada field berdasarkan urutan/posisi. *ORDER BY clause* digunakan untuk mengurutkan isi data pada field dari kecil-besar ataupun sebaliknya.

Langsung saja kita menuju ke pembahasan utama.

***

_**Limit Clause**_

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110811592-6893a800-82b9-11eb-8c81-1b0006f74628.png)

1. Menampilkan isi data 2 teratas/pertama pada table.

`Command = select * from nama_table` | `LIMIT 2;`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110811602-69c4d500-82b9-11eb-9ce8-2f895c2096ad.png)

_**Order By Clause**_

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110811592-6893a800-82b9-11eb-8c81-1b0006f74628.png)

1. Mengurutkan isi data pada field berdasarkan nama yang abjad awalnya dari A-Z.

`Command = select * from nama_table` | `ORDER BY nama_field;`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110811605-6a5d6b80-82b9-11eb-99b7-106a76948678.png)

2. Mengurutkan isi data dari yang besar-kecil.

`Command = select * from nama_table` | `ORDER BY nama_field DESC;`

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110811607-6a5d6b80-82b9-11eb-831e-e8e88c0ebefa.png)


SEKIAN TERIMAKASIH