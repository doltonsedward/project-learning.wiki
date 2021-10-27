<h1>"I promise i'll go home tonight"</h1>

Dari judul diatas kita secara sengaja berjanji akan melakukan sesuatu, disaat janji itu dibuat disitulah proses `pending` terjadi. Orang yang kita janjikan menunggu respon dari kita apakah berhasil dilakukan (`fulfilled`) atau gagal dilakukan (`rejected`).

Promise adalah salah satu cara kita melakukan operasi asynchronous di dalam Javascript. Banyak yang kesulitan dalam memahami cara kerja promise, Jadi pada artikel ini saya akan mencoba menjelaskannya dengan sesederhana mungkin

Promise merupakan topik yang cukup luas, jadi saya mungkin tidak akan membahas nya dengan begitu detail di artikel ini. Yang perlu kalian ketahui dan memang menjadi dasar dari yang diperlukan dalam promise yang akan saya bahas

Berikut yang akan saya bahas ke dalam topik promise ini
* <a href="#what-is-promise">Apa itu promise?</a>
* <a href="#callback-vs-promise">Callback vs Promise</a>
* <a href="#make-promise">Membuat Promise</a>
* `then` and `catch`
* <a href="#guessing-game">Guessing Game</a>

langsung saja tanpa berlama-lama.

<br>
<h2 id="what-is-promise">Apa itu promise?</h2>

Promise adalah fitur terbaru dari ES6. Jika kamu pernah menggunakan `.then` maka kamu sudah pernah menggunakan Promise yang mungkin secara tidak langsung. Promise adalah objek yang mengembalikan beberapa jenis nilai yang akan tiba di titik mana pun di masa mendatang. Selama proses, Promise akan mulai dalam `pending` state, yang memberi tahu kita bahwa itu belum selesai dan pada akhirnya akan mengembalikan nilai. Nilai yang dikembalikan ini dapat berada dalam state `resolved` (berhasil) atau state `rejected` (gagal), setelah digunakan.

Sangatlah penting untuk memahami 3 keadaan utama saat menggunakan Promise
* Pending: Promise masih melakukan tugasnya dan kita belum tau jenis tanggapannya berupa apa, entah itu berhasil dilakukan atau gagal. Kita cukup tau bahwa kita sedang di janjikan nilai
* Fulfilled: Nilai yang dijanjikan telah berhasil di kirim
* Rejected: Nilai yang dijanjikan gagal di kirim dan kita menerima penjelasan kenapa bisa gagal

<br>
<h2 id="callback-vs-promise">Callback vs Promise</h2>
Promise umumnya digunakan sebagai alternative callback. Salah satu tantangan di callback adalah callback hell. Disebut neraka ketika ada callback didalam callback didalam callback lagi dan di dalam callback lagi. 

<br>
<br>
<p align="center"><img src="https://i.ibb.co/qk18WyJ/callback-hell.png" alt="callback-hell" border="0"></p>
<br>

Problemnya adalah kode akan sulit dibaca dan akan sulit juga untuk melakukan debugging atau mencari permasalahan dalam kode. 
Disaat seperti ini maka promise menjadi solusi.
Sebelum mendalami promise sebaiknya pahamilah terlebih dahulu konsep <a href="https://www.w3schools.com/js/js_callback.asp">Callback</a>. Promise bukanlah pengganti callback, Karena promise akan selalu berjalan secara asynchronous sedangkan callback bisa digunakan untuk synchronous maupun asynchronous. Benefit utama dari promise adalah membuat code lebih `readable` dan manajemen error (debugging) yang lebih baik.
Beberapa hal penting perbedaan _callback_ dan _promise_ adalah :
* Callback adalah function sedangkan promise adalah object.
* Callback di kirim melalui parameter, sedangkan promise mengembalikan object
* Callback digunakan untuk menghandle succes dan failure,sedangkan promise tidak
* Callback dapat digunakan untuk beberapa event sekaligus, sedangkan promise hanya untuk satu event

<br>
<h2 id="make-promise">Membuat Promise</h2>
Untuk membuat promise cukup dengan memanggil constructor nya

```javascript
const promise = new Promise()
console.log(value => console.log(value))
```

Kode di atas akan menghasilkan _{ `<pending>` }_, sesuai dengan yang kita bahas di <a href="#what-is-promise">atas</a> tadi. 
Pending terjadi karena kode nya sudah berjalan dan menunggu jawaban apakah `fulfilled` atau `rejected`

<br><br>

> ### Notes
> Kalian akan sering melihat kode yang saya buat kedalam bahasa inggris. Kenapa demikian? ini hanya pembiasaan diri saja agar kode mudah di baca semua orang dan sangat di sarankan menulis code kalian ke dalam bahasa inggris. 

> Ada waktu tertentu kapan kita menggunakan bahasa kita sendiri untuk client (yang menggunakan proyek kita) yang kita harapkan satu negara dengan kita

<br><br>

Lalu bagaimana mengatur state _fulfilled_ dan _rejected_ ?
Untuk state ini gunakan salah satu listener, resolve() atau reject()

```javascript
const promise = new Promise((resolve, reject) => {
    // resolve('Succeed')
    // reject('Promise canceled')
})
```

Untuk menggunakan promise diatas, gunakan method _then_ dan _catch_
```javascript
promise
    .then(result => console.log(result)
    .catch(error => console.log(error)
```

Mari kita mulai dengan contoh sederhana, 

```javascript
const goHome = (isTrue) => {
  return new Promise((resolve, reject) => {
    if (isTrue) {
      resolve("Look, I'm at home right now");
    } else {
      reject("There are obstacles during the trip");
    }
  })
}
```

<br>

Lalu kita panggil ke konsol respon dari Promise yang sudah dibuat

```javascript
goHome(true)
    .then(console.log) // shorthand dari .then(results => console.log(results))
    .catch(console.log) // shorthand dari .then(error => console.log(error))

// output: Look, I'm at home right now
```

Output di atas akan menghasilkan nilai dari fungsi `resolve` yang kita buat karena terjadi pengecekan jika argumen dari goHome itu true maka jalankan fungsi `resolve`, tapi sebaliknya jika argumen dari goHome nya adalah false maka akan jalankan fungsi `reject`

Oke, saya anggap ini sudah lumayan menjelaskan maksud promise. Mari kita coba study case yang sedikit berbobot

<h2 id="guessing-game">Guessing Game</h2>
Dalam study case ini kita akan mencoba membuat program permainan tebak-tebak an. Dimana ada dua yang terlibat yaitu kita dan komputer. 

Kita akan menebak angka jika nilai nya sama dengan tebakan komputer maka kita akan mendapatkan 2 point, jika hampir sama akan mendapatkan 1 point, tapi jika tebakan nya jauh dari angka komputer maka tidak akan mendapat point 

Oke, konsepnya sudah jelas. Sekarang kita coba buat list untuk proses nya
1. Fungsi untuk input angka
    * Cek apakah input user dan nilai random dari komputer itu sama, jika iya berikan point 2
    * Cek apakah input user hampir mendekati nilai random dari komputer, jika iya berikan point 1
    * Jika kedua diatas tidak ada yang sesuai, maka berikan point 0