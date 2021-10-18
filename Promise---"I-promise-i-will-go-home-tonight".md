Dari judul diatas kita secara sengaja berjanji akan melakukan sesuatu, disaat janji itu dibuat disitulah proses `pending` terjadi. Orang yang kita janjikan menunggu respon dari kita apakah berhasil dilakukan (`resolved`) atau gagal dilakukan (`rejected`).

Promise adalah salah satu cara kita melakukan operasi asynchronous di dalam Javascript. Banyak yang kesulitan dalam memahami cara kerja promise, Jadi pada artikel ini saya akan mencoba menjelaskannya dengan sesederhana mungkin

Promise merupakan topik yang cukup luas, jadi saya mungkin tidak akan membahas nya dengan begitu detail di artikel ini. Yang perlu kalian ketahui dan memang menjadi dasar dari yang diperlukan dalam promise yang akan saya bahas

Berikut yang akan saya bahas ke dalam topik promise ini
* Apa itu promise?
* Callback vs Promise
* Let's create a Promise
* `then` and `catch`

langsung saja tanpa berlama-lama.

## Apa itu promise?
Promise adalah fitur terbaru dari ES6. Jika kamu pernah menggunakan `.then` maka kamu sudah pernah menggunakan Promise yang mungkin secara tidak langsung. Promise adalah objek yang mengembalikan beberapa jenis nilai yang akan tiba di titik mana pun di masa mendatang. Selama proses, Promise akan mulai dalam status `pending`, yang memberi tahu kita bahwa itu belum selesai dan pada akhirnya akan mengembalikan nilai. Nilai yang dikembalikan ini dapat berada dalam status `resolved` (berhasil) atau status `rejected` (gagal), setelah digunakan.

Sangatlah penting untuk memahami 3 keadaan utama saat menggunakan Promise
* Pending: Promise masih melakukan tugasnya dan kita belum tau jenis tanggapannya berupa apa, entah itu berhasil dilakukan atau gagal. Kita cukup tau bahwa kita sedang di janjikan nilai
* Resolved: Nilai yang dijanjikan telah berhasil di kirim
* Rejected: Nilai yang dijanjikan gagal di kirim dan kita menerima penjelasan kenapa bisa gagal

## Callback vs Promise
Promise umumnya digunakan sebagai alternative callback. Salah satu tantangan di callback adalah callback hell. Disebut neraka ketika ada callback didalam callback didalam callback lagi dan di dalam callback lagi. 

<br>
<p align="center"><img src="https://i.ibb.co/qk18WyJ/callback-hell.png" alt="callback-hell" border="0"></p>
<br>

Problemnya adalah kode akan sulit dibaca dan akan sulit juga untuk melakukan debugging atau mencari permasalahan dalam kode. 
Disaat seperti ini maka promise menjadi solusi.
Sebelum mendalami promise sebaiknya pahamilah terlebih dahulu konsep callback. Promise bukanlah pengganti callback, Karena promise akan selalu berjalan secara asynchronous sedangkan callback bisa digunakan untuk synchronous maupun asynchronous. Benefit utama dari promise adalah membuat code lebih `readable` dan manajemen error (debugging) yang lebih baik.
Beberapa hal penting perbedaan callback dan promise adalah :
* Callback adalah function sedangkan promise adalah object.
* Callback di kirim melalui parameter, sedangkan promise mengembalikan object
* Callback digunakan untuk menghandle succes dan failure,sedangkan promise tidak
* Callback dapat digunakan untuk beberapa event sekaligus, sedangkan promise hanya untuk satu event


