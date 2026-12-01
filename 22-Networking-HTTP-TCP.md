# 22. Работа с сетью (`http_get`, `http_post`, `tcp_listen`)

В Vira работа с сетью встроена прямо в язык (через нативные POSIX-сокеты и `libc` без внешних библиотек) — синтаксис проще, чем в Python `requests`, а скорость — нативного C++/LLVM.

---

## HTTP-клиент в одну строку (`http_get`, `http_post`)

```csharp
# GET-запрос (заголовки отрезаются автоматически, возвращается чистое тело ответа)
str html = http_get("http://example.com/")
print(html)

# POST-запрос
str resp = http_post("http://127.0.0.1:8080/api", "{\"hello\":\"vira\"}")
print(resp)
```

---

## Свой HTTP / TCP-сервер за 4 строки

```csharp
i32 srv = tcp_listen(8080)
while (true) {
    i32 cli = tcp_accept(srv)
    str req = tcp_recv(cli, 4096)
    http_reply(cli, "<h1>Привет от Vira!</h1>")
    tcp_close(cli)
}
```

### Все сетевые функции
- `http_get(url)` (или `http_get(host, port, path)`) → `str`
- `http_post(url, body)` → `str`
- `http_reply(client_fd, body)` — отправляет `HTTP/1.1 200 OK` с `Content-Length`
- `tcp_listen(port)` → `server_fd`
- `tcp_accept(server_fd)` → `client_fd`
- `tcp_connect(host, port)` → `fd`
- `tcp_send(fd, msg)` / `tcp_recv(fd, max_bytes)` / `tcp_close(fd)`
