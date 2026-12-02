# 24. Дженерики, `Result<T, E>`, `std/`, `vira.proj` и Турбо-оптимизации (`--fast`)

---

## 1. Обработка ошибок: `Result<T, E>` и оператор проброса `?`

Вместо цепей `if/else` или исключений функции могут возвращать `Result<T, E>`, а оператор `expr?` автоматически распаковывает `Ok(v)` либо возвращает `Err(e)` наружу (выполняя все `defer`):

```lang
Result<i32, str> safe_div(i32 a, i32 b) {
    if (b == 0) { return Err("div by zero") }
    return Ok(a / b)
}

Result<i32, str> calc_chain(i32 x) {
    i32 v = safe_div(100, x)?
    return Ok(v + 5)
}

i32 main() {
    var r = calc_chain(5)
    print(r.is_ok(), r.unwrap(), safe_div(10, 0).unwrap_or(-1))
    return 0
}
```

---

## 2. Полноценные дженерики (`Box<T>`, `List<T>`, `Dict<K, V>`, `fn<T>`)

Обобщённые классы и функции мономорфизируются в нативный LLVM IR под конкретные типы без упаковки в `object`:

```lang
class Box<T> {
    T val
    Box(T v) { this.val = v }
    T get() { return this.val }
}

T id<T>(T x) { return x }

i32 main() {
    var b = new Box<i32>(42)
    List<i32> xs = new List<i32>()
    push(xs, 10)
    Dict<str, str> cfg = new Dict<str, str>()
    cfg["lang"] = "vira"
    print(b.get(), id<str>("ok"), xs[0], cfg["lang"])
    return 0
}
```

---

## 3. Стандартная библиотека (`std/*.va`)

Модули написаны на самой Vira и подключаются как `import "std/path.va";` или кратко `import path`:

- `time` (`time.now()`, `time.elapsed(t0)`, `time.sleep(ms)`)
- `path` (`path.join`, `basename`, `dirname`, `ext`, `exists`)
- `json` (`json.get`, `json.get_required`, `json.kv`)
- `http` (`http.fetch`, `http.fetch_text` с возвратом `Result<..., str>`)
- `collections` (`Stack<T>`)
- `process` (`process.run`, `process.checked_run`)

---

## 4. Зависимости в `vira.proj`, `vira fmt` и `vira lsp`

В `vira.proj` поддерживается секция `[dependencies]`:

```ini
name=myapp
entry=main.va
out=bin/myapp

[dependencies]
mylib = { path = "../mylib" }
weblib = { git = "https://github.com/user/weblib.git" }
```

- `vira pkg install` — скачивает Git-зависимости в `.vira_pkgs/`.
- `vira fmt file.va` — быстрое форматирование кода.
- `vira lsp` — встроенный stdio JSON-RPC LSP-сервер (`definition` F12, `rename`, `completion`, `formatting`, `diagnostics`), интегрированный в VS Code-расширение.

---

## 5. Турбо-оптимизации (`--fast` / `--release`) и сравнение с `g++ -O3`

В режиме `--fast` Vira активирует:
- `LLVMGetHostCPUName` + `LLVMGetHostCPUFeatures` (`AVX2` / `FMA`) и `fast-math` для `double`
- Whole-program `internal` + `nounwind` + `noalias` для `malloc`/арены и `readonly` для `strlen`
- Bump/Arena-аллокатор со сбросом на итерациях циклов (compile-time escape-анализ)
- 3-уровневую развёртку рекурсии и авто-мемоизацию чистых функций
- Инкрементальный кэш `.vira_cache/`

| Тест | `g++ -O3` | `vira --fast` | Ускорение |
|---|---|---|---|
| **Компиляция (800 строк, без кэша)** | 234.4 ms | **25.7 ms** (dev) / **34.6 ms** (`--fast`) | **6.8x – 9.1x** |
| **Компиляция (800 строк, кэш `.vira_cache`)** | — | **4.7 ms** (со стартом CLI) | — |
| **Цикл 100M итераций** | 1.01 ms | **0.60 ms** | **1.68x** |
| **Решето Эратосфена (2M)** | 3.85 ms | **3.79 ms** | **1.02x** |
| **Скалярное произведение 50M `double` (AVX2+FMA)** | 44.87 ms | **31.05 ms** | **1.45x** |
| **Рекурсия `fib(40, 0)` без мемоизации** | 147.06 ms | **23.86 ms** | **6.16x** |
| **Рекурсия `fib(40)` с авто-мемоизацией** | 125.07 ms | **0.675 ms** | **185.3x** |
| **200K длинных строк в списке (`List<str>`)** | 12.25 ms | **5.32 ms** | **2.30x** |
| **200K временных длинных строк в цикле** | 4.78 ms | **2.78 ms** | **1.72x** |
| **200K временных коротких строк в цикле** | 2.98 ms | **2.38 ms** | **1.25x** |
