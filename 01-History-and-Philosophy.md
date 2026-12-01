# 1. История языка и философия (The Zen of C EXTRA)

## От LANG CONC к C EXTRA (`.ce`)

Язык создавался с простой, но амбициозной целью: **соединить скорость нативного C/LLVM, удобство C# и выразительность Python в одном полностью автономном компиляторе**.

### Основные этапы эволюции
1. **LANG CONC v1.0:** первые прототипы синтаксиса с упором на явное управление памятью (`stack` / `heap` / `scope` RAII), упакованные структуры (`struct` vs `raw struct`) и быстрый однопроходный кодогенератор в LLVM IR.
2. **Самохостинг (100% self-hosted):** компилятор `langc.lang` научился компилировать сам себя в объектный файл и линковаться со встроенными **LLVM 19 + LLD**, полностью отказавшись от внешнего `clang`, `gcc` и Python.
3. **Паритет с C# (50 фич, 54 автотеста):** в язык пришли классы, интерфейсы, конструкторы/деструкторы, исключения `try`/`catch`, `async`/`await`, `yield`, `Thread`, `lock`, `record` + `with`, LINQ, extension-методы, `delegate`/`event`, nullable `T?`, `object`/`any`, `implicit`/`explicit operator` и пользовательские литералы.
4. **C EXTRA (`.ce`) и CLI `ct`:** появление удобного CLI в стиле `dotnet` (`ct new console`, `ct build`, `ct run`, `ct clean`), ленивого подключения рантаймов (**сборка за 10–12 мс**), f-строк (`f"..."`, `$"..."`) и расширения VS Code с проверкой ошибок на лету.

---

## Дзен языка (`ct zen`)

```text
The Zen of C EXTRA (CT):

Нативная скорость лучше интерпретатора.
Явная память лучше скрытых пауз сборщика мусора.
Простота синтаксиса C# и Python лучше церемоний C++.
Один автономный бинарник лучше зоопарка зависимостей.
10 мс на сборку лучше минут ожидания.
Стек и scope лучше утечек.
Типы спасают от багов, но dyn и object всегда под рукой.
Не бойтесь unsafe и указателей, когда нужна полная власть над железом.
Ошибки должны ловиться на этапе проверки, а не в продакшене.
Компилятор, написанный на самом себе — лучшая проверка языка.
```

---

## Пасхалки компилятора

Если написать в коде на `.ce` или `.lang`:
- `import slow` → `don't even dream — C EXTRA compiles in 10 ms and runs native!`
- `import future` → `leave it for Python — C EXTRA is the future now!`
- `import gc` → `no stop-the-world pauses here — C EXTRA uses stack, scope & RAII!`
- `import hyprland` → `tiling at 144Hz? C EXTRA compiles in 10ms — smooth enough!`
- `import pep8` → `no 79-char limit or whitespace police here — use braces {} and enjoy life!`
