# 22. Работа с сетью в стиле C# (`HttpClient`, `HTTPS`, `TcpListener`, `TcpClient`)

В Vira встроены нативные HTTP/HTTPS и TCP-классы в стиле `System.Net.Http` и `System.Net.Sockets`:
- Работает по **HTTP и HTTPS (`https://`)** через динамическую загрузку системного `libssl.so.3` (SNI поддерживается автоматически).
- Обычные программы без сети не зависят от OpenSSL и собираются за **~10–14 мс**.

---

## `HttpClient` и `HttpResponse` (например, OpenRouter API)

```csharp
HttpClient client = new HttpClient()
client.set_header("Authorization", "Bearer sk-or-v1-ТВОЙ_КЛЮЧ")
client.set_header("Content-Type", "application/json")

str payload = "{\"model\":\"openai/gpt-4o-mini\",\"messages\":[{\"role\":\"user\",\"content\":\"Привет!\"}]}"
HttpResponse res = client.post("https://openrouter.ai/api/v1/chat/completions", payload)

if (res.ok) {
    print(res.body)
} else {
    print($"Ошибка HTTP {res.status}: {res.body}")
}
```

### Методы `HttpClient` и поля `HttpResponse`
- `client.set_header(key, value)` / `client.add_header(key, value)`
- `client.get(url)` → `HttpResponse`
- `client.get_string(url)` → `str`
- `client.post(url, body)` / `client.post_json(url, json)` → `HttpResponse`
- `client.put(url, body)` / `client.delete(url)` → `HttpResponse`
- Поля `HttpResponse`: `.status` (`i32`), `.ok` (`bool`, 200..299), `.body` / `.content` (`str`), `.headers` (`str`).

---

## `TcpListener` и `TcpClient` (`System.Net.Sockets`)

```csharp
TcpListener srv = new TcpListener(8080)
srv.start()

while (true) {
    TcpClient cli = srv.accept()
    str req = cli.recv(4096)
    http_reply(cli, "<h1>Привет от Vira!</h1>")
    cli.close()
}
```

### Клиентское TCP-подключение
```csharp
TcpClient cli = new TcpClient("127.0.0.1", 8080)
cli.send("PING\n")
str reply = cli.recv(1024)
print(reply)
cli.close()
```

Также доступны быстрые глобальные шорткаты: `http_get(url)`, `http_post(url, body)`, `http_reply(fd, body)`, `tcp_listen(port)`, `tcp_accept(fd)`, `tcp_connect(host, port)`, `tcp_send(fd, msg)`, `tcp_recv(fd, max_bytes)`, `tcp_close(fd)`.
