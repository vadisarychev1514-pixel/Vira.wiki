# 2. Установка, CLI и проекты `vira.proj`

## Установка компилятора `ct`

Скачай дистрибутив из ветки `CE` или Releases и запусти:

```bash
./install.sh            # пользовательская установка в ~/.local/bin и ~/.local/share/ct (без sudo)
sudo ./install.sh --system   # системная установка в /usr/local
```

Скрипт также автоматически установит расширение **VS Code** (`~/.vscode/extensions/ct-lang-conc`) с подсветкой `.va` / `.lang`, подсказками слов и проверкой ошибок на лету. Для удаления используй `./uninstall.sh`.

---

## Команды CLI (в стиле `dotnet`)

| Команда | Описание |
|---|---|
| `vira new console [dir]` | Создать проект (`vira.proj` + `main.va` + `.gitignore`) |
| `vira new class <Name>` | Создать шаблон класса `<Name>.va` |
| `vira new <file.va>` | Создать одиночный файл |
| `vira build [file\|proj] [flags]` | Собрать проект или файл (ищет `vira.proj` / `lang.proj` / `main.va`) |
| `vira run [file\|proj] [flags]` | Собрать и сразу выполнить |
| `vira test [file]` | Запустить тесты |
| `vira check <file.va>` | Быстрая проверка синтаксиса и переменных |
| `vira clean` | Удалить `bin/`, `*.ll`, `*.o`, `*.out` |
| `vira words` | Показать все ключевые слова, типы и встроенные функции |
| `vira zen` | Вывести *The Zen of Vira* |
| `vira --version` / `--help` | Версия и справка |

### Флаги сборки
- `-o <path>` / `--out <path>` — задать путь к выходному файлу.
- `--fast` / `--release` / `-c Release` — максимальная оптимизация (`LLVM default<O3>`).
- `--debug` / `-c Debug` — без оптимизаций (`-O0`).
- `--emit-ll` — сохранить сгенерированный LLVM IR (`.ll`).
- `--emit-obj` — собрать только объектный файл (`.o`).
- `--target <triple>` — кросс-компиляция (`aarch64-linux-gnu`, `x86_64-pc-windows-gnu`, `aarch64-apple-darwin`).

---

## Пример проекта `vira.proj`

```ini
name=myapp
entry=main.va
out=bin/myapp
fast=0
```

Когда в папке есть `vira.proj`, достаточно просто писать `vira build`, `vira run` или `vira clean` без указания имени файла.

---

## Задания к главе
1. Установи `ct` через `./install.sh` и проверь `vira --version` и `vira zen`.
2. Создай проект `vira new console hello_app`, перейди в папку `hello_app` и запусти `vira run`.
3. Собери `main.va` с сохранением LLVM IR (`vira build main.va --emit-ll`) и посмотри на сгенерированный `main.ll`, затем очисти папку командой `vira clean`.
