**BISMILLAHIRRAHMANIRRAHIM**

Assalamu'alaikum Wr.Wb.

Pada kali ini saya akan menjelaskan tentang command wildcard pada MySQL. Wildcard digunakan untuk menggantikan satu atau lebih karakter. 

Karakter Wildcard ada 2 yaitu :

% (Percent) = Digunakan untuk mencari/mencocokan 1 atau lebih karakter pada data di field.

_ (Underscore) = Digunakan untuk mencari/mencocokan 1 karakter pada data di field.

Berikut adalah penjelasan dari kedua karakter Wildcard : 

**% (Percent)**

1. `Select * from nama_table` | `where field LIKE 'XXX%';`. -> Mencari isi data yang 3 karakter depan nya memiliki nilai XXX.

![Screenshot_1](https://user-images.githubusercontent.com/75657872/110805977-36cc1280-82b4-11eb-8645-2e260d47faed.png)

2. `Select * from nama_table` | `where field LIKE '%XXX';` -> Mencari isi data yang 3 karakter paling belakang nya memiliki nilai XXX.

![Screenshot_2](https://user-images.githubusercontent.com/75657872/110805987-37fd3f80-82b4-11eb-926c-3da2a9403dd6.png)

3. `Select * from nama_table` | `where field LIKE '%XXX%';` -> Mencari isi data yang memiliki nilai XXX disemua posisi.

![Screenshot_3](https://user-images.githubusercontent.com/75657872/110805990-3895d600-82b4-11eb-9050-cbe7138159f4.png)

**_ (Underscore)**

1. `Select * from nama_table` | `where field LIKE 'XXX____';` -> Mencari isi data yang memiliki total 7 karakter dimana karakter 1 - 3 memiliki nilai XXX.

![Screenshot_4](https://user-images.githubusercontent.com/75657872/110805994-392e6c80-82b4-11eb-9775-f9e34ae36205.png)

2. `Select * from nama_table` | `where field LIKE '____XXX';` -> Mencari isi data yang memiliki total 7 karakter dimana karakter 5 - 7 memiliki nilai XXX.

![Screenshot_5](https://user-images.githubusercontent.com/75657872/110805998-392e6c80-82b4-11eb-82c4-79ab91b2304d.png)

Sekian dari saya, semoga bermanfaat
