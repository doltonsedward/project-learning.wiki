Promise adalah salah satu cara kita melakukan operasi asynchronous di dalam Javascript. Banyak yang kesulitan dalam memahami cara kerja promise, Jadi pada artikel ini saya akan mencoba menjelaskannya dengan sesederhana mungkin

Promise merupakan topik yang cukup luas, jadi saya mungkin tidak akan membahas nya dengan begitu detail di artikel ini. Yang perlu kalian ketahui dan memang menjadi dasar dari yang diperlukan dalam promise yang akan saya bahas

Berikut yang akan saya bahas ke dalam topik promise ini
* Apa itu promise?
* Callback vs Promise
* `then` and `catch`

langsung saja tanpa berlama-lama.

## Apa itu promise?
Promise adalah fitur terbaru dari ES6. Jika kamu pernah menggunakan `.then` maka kamu sudah pernah menggunakan Promise yang mungkin secara tidak langsung. Promise memungkinkan kita melakukan dua keadaan, `fullfill` (di lakukan) dan `reject` (di tolak). dan akan ada alasan untuk setiap perlakuan yang kita buat itu
