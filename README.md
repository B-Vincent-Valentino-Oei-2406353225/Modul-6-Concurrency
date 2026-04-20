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
