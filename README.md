# Commit 1 Reflection Notes

Luaran dari kode terakhir ini untuk setiap request yang masuk adalah:
```
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:149.0) Gecko/20100101 Firefox/149.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.9",
    "Accept-Encoding: gzip, deflate, br, zstd",
    "Sec-GPC: 1",
    "Connection: keep-alive",
    "Cookie: csrftoken=fj5MIgsbs9wvXgBZiE1C2qmQDLpooV0w",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: cross-site",
    "Sec-Fetch-User: ?1",
    "Priority: u=0, i",
]
```

Pada fungsi handle_connection, kita meminjamkan stream ke BufReader, sehingga variabel buf_reader dapat mengakses dan mengconsume isi dari stream tersebut. Kemudian kita mengakses stream melewati buf_reader, dimana untuk setiap baris yang dibaca, kita melakukan mapping menjadi String (kita perlu unwrap disini karena pembacaan data dapat gagal dan result berisi Ok atau Err), sehingga disini kita paksa untuk mendapatkan String dari result (kalau gagal, langsung exit). Hal ini kita lakukan selama barisan yang dibaca tidak kosong. Sehingga isi dari http_request adalah baris-baris yang dibaca dari stream, yang kemudian kita print ke console.


# Commit 2 Reflection Notes
![Commit 2 screen capture](/assets/images/commit2.png)

Ketika kita mengembalikan HTTP response, kita perlu memastikan bahwa formatnya benar. Format HTTP response terdiri dari status line, header, dan body. Status line harus diakhiri dengan CRLF (\r\n), header harus diakhiri dengan CRLF, dan body harus dipisahkan dari header dengan CRLF. Dalam kode kita, kita menggunakan format string untuk membuat response, dan kita memastikan bahwa setiap bagian diakhiri dengan CRLF. Intinya, HTTP response sebenarnya hanya berupa formatted string. Adapun beberapa field yang kita tambahkan merupakan headers. Contohnya Content-length memberitahu client berapa banyak data yang akan dikirimkan dalam body sehingga browser tahu kapan harus berhenti membaca, ada beberapa header lain (namun tidak digunakan disini) seperti content-type yang memberitahu client jenis data apa yang dikirimkan, dan connection yang memberitahu client apakah koneksi akan tetap terbuka atau ditutup setelah response dikirimkan. Dengan menambahkan header-header ini, kita memberikan informasi yang diperlukan kepada client untuk memproses response dengan benar.


# Commit 3 Reflection Notes
![Commit 3 screen capture](/assets/images/commit3.png)

Kita melakukan splitting untuk response dengan membaca request line pertama, dimana formatnya adalah "METHOD PATH HTTP_VERSION". Sehingga kita dapat melakukan pattern matching pada method dan path untuk menentukan response yang akan dikirimkan. Jika method adalah GET dan path adalah "/", maka kita mengembalikan response dengan status 200 OK dan body isi dari hello.html. Jika method adalah GET dan path bukan root, maka kita akan mengembalikan response berisi file 404.html. Splitting ini dapat dikembangkan untuk mendukung lebih banyak method (seperti POST, PUT, DELETE) dan path yang lebih kompleks (seperti /about, /contact, dll). Dengan melakukan splitting dan pattern matching, kita dapat dengan mudah menentukan response yang sesuai untuk setiap request yang masuk.

Refactoring diperlukan karena kode sebelumnya memiliki banyak duplikasi dalam pembuatan response. Dengan melakukan refactoring, kita dapat mengurangi duplikasi kode dan memudahkan pemeliharaan kode. Dalam refactoring ini, kita memanfaatkan properti if statement dalam rust, yang mana if statement ternyata dapat mengembalikan nilai. sehingga dapat berfungsi seperti ternary operator di bahasa lain. Dengan cara ini, kita dapat menentukan status line dan filename dalam satu blok if statement, sehingga mengurangi duplikasi kode dan membuat kode lebih bersih dan mudah dibaca.

# Commit 4 Reflection Notes

Dalam tahap ini, dimana kita menambahkan kondisi untuk sleep sebelum mengembalikan respons, maka ketika kita membuka 2 tab browser yang mengakses /sleep dan satunya lagi dibuka setelahnya, mengakses /, harus menunggu tab yang mengakses /sleep selesai terlebih dahulu sebelum tab yang mengakses / dapat menerima respons. Hal ini terjadi karena server kita saat ini hanya dapat menangani satu koneksi pada satu waktu (single-threaded). Ketika ada request yang masuk, server akan memprosesnya secara berurutan. Jadi, jika ada request yang membutuhkan waktu lama untuk diproses (seperti /sleep), maka request lain yang datang setelahnya harus menunggu sampai request sebelumnya selesai diproses. Ini adalah salah satu keterbatasan dari server single-threaded, dimana semua request harus diproses secara berurutan, sehingga dapat menyebabkan delay untuk request lain jika ada request yang memakan waktu lama.

# Commit 5 Reflection Notes

Dalam tahap ini, kita mengubah web server menjadi multi threaded dengan menggunakan thread pool. ThreadPool bekerja dengan menginisialisasi beberapa worker thread saat pool dibuat. Kemudian kita buat sebuah channel untuk mengirimkan pekerjaan (request) ke worker thread. Ketika ada request yang masuk, kita mengirimkan pekerjaan tersebut ke channel, dan setiap worker thread akan melakukan loop untuk mengambil pekerjaan dari channel dan memprosesnya. Dengan cara ini, kita dapat menangani multiple request secara bersamaan, karena setiap request akan diproses oleh worker thread yang berbeda.

# Commit Bonus Reflection Notes

Membuat fungsi build sebagai pengganti new cukup sederhana, sesuai dengan instruksi dari soal, ketika size=0, maka kita anggap error tersebut tidak recoverable (maka thread pool gagal dibuat). Sehingga kita dapat mengcopy isi dari fungsi new ke fungsi build, kemudian mengganti line assert size!=0 menjadi if statement, dimana jika size=0, kita akan mengembalikan Err dan mengwrap return type ketika berhasil dengan Ok(). Dengan cara ini, kita dapat menangani error dengan lebih baik, karena kita memberikan informasi yang jelas tentang apa yang salah (dengan PoolCreationError) dan memungkinkan caller untuk menangani error tersebut dengan cara yang sesuai.
