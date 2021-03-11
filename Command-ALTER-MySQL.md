**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kesempatan kali ini saya akan menjelaskan command ***ALTER*** pada mysql. ALTER digunakan untuk menambah, menghapus, atau mengubah kolom dalam tabel yang sudah ada. ALTER juga digunakan untuk menambah dan menghapus berbagai batasan pada tabel yang sudah ada.

Langsung saja kita masuk kedalam topik pembahasan.


***

1. Menambahkan field pada table.

`Command : alter table nama_table add` | `nama_field tipedata(value range) NOT NULL/NULL;`

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110803722-11d6a000-82b2-11eb-8777-5291b27016e7.png)

2. Mengubah nama field pada table.

`Command : alter table nama_table change nama_field nama_field_baru tipedata(value);`

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110803733-13a06380-82b2-11eb-8058-b3df0ebcbb3b.png)

3. Mengganti tipe data pada field.

`Command : alter table nama_table modify nama_field tipedata_baru(value);`

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110803738-1438fa00-82b2-11eb-8b99-e1ce5889b644.png)

4. Menghapus Field pada table.

`Command : alter table nama_table drop nama_field;`

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110807568-c1f9d800-82b5-11eb-9607-f4525ba4a166.png)

Sekian Dan Terima Kasih
