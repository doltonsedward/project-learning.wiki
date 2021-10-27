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
* _**Pending**_: Promise masih melakukan tugasnya dan kita belum tau jenis tanggapannya berupa apa, entah itu berhasil dilakukan atau gagal. Kita cukup tau bahwa kita sedang di janjikan nilai
* _**Fulfilled**_: Nilai yang dijanjikan telah berhasil di kirim
* _**Rejected**_: Nilai yang dijanjikan gagal di kirim dan kita menerima penjelasan kenapa bisa gagal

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

<br><br>

Lalu kita panggil ke konsol respon dari Promise yang sudah dibuat
```javascript
goHome(true)
    .then(console.log) // shorthand dari .then(results => console.log(results))
    .catch(console.log) // shorthand dari .then(error => console.log(error))

// output: Look, I'm at home right now
```

Output di atas akan menghasilkan nilai dari fungsi `resolve` yang kita buat karena terjadi pengecekan jika argumen dari goHome itu true maka jalankan fungsi `resolve`, tapi sebaliknya jika argumen dari goHome nya adalah false maka akan jalankan fungsi `reject`

Oke, saya anggap ini sudah sedikit menjelaskan maksud Promise. Untuk memperdalam pengetahuan tentang Promise, kita akan mencoba membuat suatu program dan tentu nya akan menggunakan constructor Promise 

<br><br>

<h2 id="guessing-game">Guessing Game</h2>
Dalam study case ini kita akan mencoba membuat program permainan tebak-tebak an. Dimana ada dua yang terlibat yaitu kita dan komputer. 

Kita akan menebak angka jika nilai nya sama dengan tebakan komputer maka kita akan mendapatkan 2 point, jika hampir sama akan mendapatkan 1 point, tapi jika tebakan nya jauh dari angka komputer maka tidak akan mendapat point 

Oke, konsepnya sudah jelas. Sekarang kita coba buat code untuk membuat program nya

<br><br>

Pertama kita membuat fungsi yang akan berisi logic dalam pengelolaan angka input dari user dan angka acak dari komputer
```javascript
const enterNumber = () => { }
```

<br><br>

Di dalam fungsi nya, kita kembalikan constructor Promise. Pada saat ini status nya adalah pending karena belum mengembalikan apa pun
```javascript
const enterNumber = () => {
    return new Promise((resolve, reject) => {
        
    })
}
```

<br><br>

Hal pertama yang kita perlu lakukan adalah membuat variabel untuk menyimpan angka dari input user dan angka acak untuk komputer. Dan pastikan juga angka untuk komputer tidak lebih dari 6
```javascript
const enterNumber = () => {
    return new Promise((resolve, reject) => {
        // untuk mendapatkan angka dari user
        const userNumber = Number(prompt('Enter a number (1-6): '))
        // untuk mendapatkan angka random dari 1 sampai 6
        const randomNumber = Math.floor(Math.random() * 6 + 1)
    })
}

```

<br><br>

Tadi kita menyimpan angka input dari user ke variabel userNumber, sekarang userNumber bisa saja berisi NaN jika input nya berupa string. Kita akan cegah dengan meminta user memberi input berupa angka dan jalankan `reject` dengan error tapi jika input dari user berisi angka maka jalankan `resolve`
```javascript
const enterNumber = () => {
    return new Promise((resolve, reject) => {
        const userNumber = Number(prompt('Enter a number (1-6): '))
        const randomNumber = Math.floor(Math.random() * 6 + 1)

        // validasi untuk cek apakah input user bukan angka
        if (!isNaN(userNumber)) {
            // code resolve here
        } else reject(new Error('Please input a number'))
    })
}
```

<br><br>

Hal selanjutnya yang ingin kita lakukan adalah memeriksa apakah `userNumber` sama dengan `randomNumber`, jika sama, kita akan memberi user 2 poin dan kita dapat menjalankan fungsi resolve dengan mengirimkan objek berupa { poin: 2, userNumber, randomNumber }. Perlu diperhatikan di sini kita ingin mengetahui nilai input dari user dan angka acak dari komputer, maka dari itu kita ikutkan ke dalam objek.
```javascript
const enterNumber = () => {
    return new Promise((resolve, reject) => {
        const userNumber = Number(prompt('Enter a number (1-6): '))
        const randomNumber = Math.floor(Math.random() * 6 + 1)

        if (!isNaN(userNumber) && userNumber < 7) { // pastikan nilai input kurang dari 7
            if (userNumber === randomNumber) {
                // jika input user sama dengan angka dari komputer maka akan mengembalikan point 2
                resolve({
                    points: 2,
                    userNumber,
                    randomNumber
                })
            } else if (userNumber === randomNumber+1 || userNumber === randomNumber-1) {
                // jika input user berbeda 1 angka dari komputer maka akan mengembalikan point 1
                resolve({
                    points: 1,
                    userNumber,
                    randomNumber
                })
            } else {
                // jika input user berbeda dari komputer maka akan mengembalikan point 0
                resolve({
                    points: 0,
                    userNumber,
                    randomNumber
                })
            }
        } else reject(new Error('Please input a number'))
    })
}
```

<br><br>

Oke, sekarang mari kita coba buatkan fungsi baru untuk menanyakan ke user apakah dia ingin lanjut atau tidak
```javascript
const continueGame = () => 
    new Promise(resolve => confirm('Continue playing?') ? resolve(true) : resolve(false))
```

<br>

> ### Notes
> Perhatikan kode kita diatas, kita menggunakan Promise tapi tidak mengembalikan `reject`. Tenang saja itu tidak akan menjadi masalah

<br><br>

Sekarang kita buat fungsi untuk menampung dan menjalankan semua nilai kembalian dari fungsi di atas 
```javascript
const handleGuess = () => {
    let strResult = ''

    enterNumber()
        .then(result => {
            const { point, userNumber, randomNumber } = result
            if (point === 2) strResult += `Congratulation your guess is right you got 2 point`
            else if (point === 1) strResult += `Congratulation your guess is almost right you got 1 point`
            else strResult += `Wow, it's a shame you failed.`

            strResult += '\n\n'
            strResult += `Your number is ${userNumber}\n`
            strResult += `Our number is ${randomNumber}\n`
            strResult += `You got ${point}`
            alert(strResult)

            continueGame()
                .then(isContinue => isContinue ? handleGuess() : alert(`Oke, thank you. good bye`))
        })
        .catch(alert)
}

handleGuess()
```

<br>

Di atas kita membuat fungsi `handleGuess` yang akan mengembalikan Promise
1. Jika Promise `resolved`, kita akan mengembalikan alert yang berisi pesan. bahkan kita akan menanyakan ulang apakah user ingin lanjut dengan fungsi `continueGame`
2. Jika Promise `rejected`, kita akan mengembalikan alert

<br>

Program kita sudah selesai. Sekarang apa? 
Dari kode diatas kita bisa lihat bagaimana sulitnya untuk dibaca. Seperti nya akan lebih baik jika kita refactor dengan menggunakan syntax `async/await`
```javascript
const handleGuess = async () => {
    let strResult = ''
    try {
        const result = await enterNumber()
        
        const { point, userNumber, randomNumber } = result
        if (point === 2) strResult += `Congratulation your guess is right you got 2 point`
        else if (point === 1) strResult += `Congratulation your guess is almost right you got 1 point`
        else strResult += `Wow, it's a shame you failed.`
    
        strResult += '\n\n'
        strResult += `Your number is ${userNumber}\n`
        strResult += `Our number is ${randomNumber}\n`
        strResult += `You got ${point}`
        alert(strResult)
    
        const isContinue = await continueGame()
        
        isContinue ? handleGuess() : alert(`Oke, thank you. good bye`)
    } catch (error) {
        alert(error)
    }
}
```

Seperti yang kamu lihat, kita membuat fungsi nya sekarang secara `asynchronous`, dengan menaruh syntax `async` pada fungsi handleGuess sebelum kurung kurawal.
1. Daripada menggunakan metode `then`, kita bisa mendapatkan hasil dari Promise dengan `await`
2. Daripada menggunakan metode `catch`, kita menggunakan syntax `try catch`

"Bukannya kode dengan metode then lebih sedikit ya?", Benar sekali jika kalian berpikir seperti itu. Tapi bayangkan jika program kalian harus mengandalkan argument yang berupa `callback` dari `then`, bakal terjadi callback hell lagi.

Alasan kenapa kita menggunakan async/await agar bisa menyimpan hasil dari `resolve` pada Promise sebelumnya ke dalam variabel dari pada harus nested pada metode `then`.

<br>

> ### Notes
> Kita tidak sedang membandingkan method `then` dengan syntax `async/await`, tapi hanya memberikan contoh cara penggunaan nya. `async/await` bukanlah yang terbaik menurut saya, semua nya bisa di gunakan. Hanya gunakan dengan bijak dan ketahui kapan perlu memakai `then` kapan memakai `async/await`

<br><br>

Panjang juga ya artikel nya. Mungkin kalian sempat bertanya tanya apa itu callback, apa itu asynchronous. Di artikel lain kita akan mencoba membahas kedua nya

<br>

Jadi sekian saja dulu, terima kasih yang sudah membaca sampai habis. 