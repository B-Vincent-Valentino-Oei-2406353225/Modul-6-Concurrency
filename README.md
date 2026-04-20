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

