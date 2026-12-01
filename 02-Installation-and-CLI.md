# 2. Установка, CLI и проекты `ct.proj`

## Установка компилятора `ct`

Скачай дистрибутив из ветки `CE` или Releases и запусти:

```bash
./install.sh            # пользовательская установка в ~/.local/bin и ~/.local/share/ct (без sudo)
sudo ./install.sh --system   # системная установка в /usr/local
```

Скрипт также автоматически установит расширение **VS Code** (`~/.vscode/extensions/ct-lang-conc`) с подсветкой `.ce` / `.lang`, подсказками слов и проверкой ошибок на лету. Для удаления используй `./uninstall.sh`.

---

## Команды CLI (в стиле `dotnet`)

| Команда | Описание |
|---|---|
| `ct new console [dir]` | Создать проект (`ct.proj` + `main.ce` + `.gitignore`) |
| `ct new class <Name>` | Создать шаблон класса `<Name>.ce` |
| `ct new <file.ce>` | Создать одиночный файл |
| `ct build [file\|proj] [flags]` | Собрать проект или файл (ищет `ct.proj` / `lang.proj` / `main.ce`) |
| `ct run [file\|proj] [flags]` | Собрать и сразу выполнить |
| `ct test [file]` | Запустить тесты |
| `ct check <file.ce>` | Быстрая проверка синтаксиса и переменных |
| `ct clean` | Удалить `bin/`, `*.ll`, `*.o`, `*.out` |
| `ct words` | Показать все ключевые слова, типы и встроенные функции |
| `ct zen` | Вывести *The Zen of C EXTRA* |
| `ct --version` / `--help` | Версия и справка |

### Флаги сборки
- `-o <path>` / `--out <path>` — задать путь к выходному файлу.
- `--fast` / `--release` / `-c Release` — максимальная оптимизация (`LLVM default<O3>`).
- `--debug` / `-c Debug` — без оптимизаций (`-O0`).
- `--emit-ll` — сохранить сгенерированный LLVM IR (`.ll`).
- `--emit-obj` — собрать только объектный файл (`.o`).
- `--target <triple>` — кросс-компиляция (`aarch64-linux-gnu`, `x86_64-pc-windows-gnu`, `aarch64-apple-darwin`).

---

## Пример проекта `ct.proj`

```ini
name=myapp
entry=main.ce
out=bin/myapp
fast=0
```

Когда в папке есть `ct.proj`, достаточно просто писать `ct build`, `ct run` или `ct clean` без указания имени файла.

---

## Задания к главе
1. Установи `ct` через `./install.sh` и проверь `ct --version` и `ct zen`.
2. Создай проект `ct new console hello_app`, перейди в папку `hello_app` и запусти `ct run`.
3. Собери `main.ce` с сохранением LLVM IR (`ct build main.ce --emit-ll`) и посмотри на сгенерированный `main.ll`, затем очисти папку командой `ct clean`.
