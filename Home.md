# Добро пожаловать в Vira (`.va`) & LANG CONC (`.lang`) Wiki!

**Vira (`.va`)** и **LANG CONC (`.lang`)** — это быстрый компилируемый язык программирования системного и прикладного уровня с **100% self-hosted компилятором** (`langc.lang`) и встроенным бэкендом **LLVM 19 + LLD**.

- **Сборка без зависимостей:** не нужны `clang`, `gcc` или `python` — весь компилятор и линкер в одном бинарнике [`vira`](https://github.com/vadisarychev1514-pixel/C-Extra-Language/tree/CE).
- **Скорость компиляции (честно):** hello — cached ≈ 1–2 мс; программа на 3005 строк — cold 0,76 с, cached 1–3 мс, `check` ≈ 0,39 с (глава 21).
- **Производительность:** нативные ELF-бинарники (x86_64 / AArch64) с AVX2/FMA, Bump Arena и мемоизацией в `--fast`; бенчмарк `bench20` (19 аспектов, вывод совпадает с C++ 19/19) — глава 21.
- **Удобство:** `Result<T, E>` / `?`, дженерики (`Box<T>`, `List<T>`, `Dict<K, V>`), `module`/`pub`, f-строки `$"..."`, `match` с `when`, `defer`, LSP и `vira fmt`.

---

## Быстрая навигация по учебнику (28 глав + задачи)

1. [[История языка и философия|01-History-and-Philosophy]]
2. [[Установка, CLI и проекты vira.proj|02-Installation-and-CLI]]
3. [[Первая программа, ввод/вывод и f-строки|03-Hello-World-and-IO]]
4. [[Типы данных и переменные|04-Types-and-Variables]]
5. [[Операторы и ветвления (if, switch, match)|05-Operators-and-Control-Flow]]
6. [[Циклы и foreach|06-Loops-and-Foreach]]
7. [[Функции, рекурсия, ref/out/in/params|07-Functions-and-Parameters]]
8. [[Массивы, строки и словари|08-Arrays-Strings-Dicts]]
9. [[Указатели, память, scope и unsafe|09-Pointers-and-Memory]]
10. [[Структуры, enum и union|10-Structs-Enums-Unions]]
11. [[ООП: классы, конструкторы и наследование|11-OOP-Classes-and-Inheritance]]
12. [[Интерфейсы, records, свойства init и with|12-Interfaces-Records-Properties]]
13. [[Перегрузка операторов и пользовательские литералы|13-Operators-and-Literals]]
14. [[Делегаты, события, лямбды и Nullable|14-Delegates-Events-Nullable]]
15. [[LINQ, extension-методы и кортежи|15-LINQ-Extensions-Tuples]]
16. [[Исключения и checked/unchecked|16-Exceptions-and-Checked]]
17. [[Асинхронность, потоки (Thread) и lock|17-Async-Threads-Sync]]
18. [[Метапрограммирование, рефлексия и препроцессор|18-Metaprogramming-and-Preprocessor]]
19. [[Длинная арифметика (bi) и decimal|19-BigInt-and-Decimal]]
20. [[Сборник практических задач|20-Practice-Projects-and-Tasks]]
21. [[Архитектура компилятора и бенчмарки vs C++|21-Compiler-Architecture]]
22. [[Работа с сетью: HTTP и TCP|22-Networking-HTTP-TCP]]
23. [[Деструктуризация, Pattern Matching, Срезы, Модули и Defer|23-Modern-Syntax-Destructuring-Modules-Defer]]
24. [[Дженерики, Result<T, E>, std/, vira.proj и Турбо-оптимизации|24-Generics-Result-Stdlib-and-Performance]]
25. [[Беззнаковые целые, extern "C", where-констрейнты, Raw-строки и ADT|25-Unsigned-FFI-Constraints-RawStrings-ADT]]
26. [[Стандартная прелюдия и импортируемые модули std/|26-Std-Modules-and-Prelude]]
27. [[Коды ошибок VA, ограничения и инструменты (LSP, book, ноутбук)|27-Error-Codes-Limits-Tooling]]
28. [[Справочник: прелюдия (1864 функции) и встроенные функции|28-Prelude-Reference]]
