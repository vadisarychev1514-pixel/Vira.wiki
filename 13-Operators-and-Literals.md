# 13. Перегрузка операторов, индексаторы и пользовательские литералы

## Перегрузка операторов и индексаторы `this[...]`

```csharp
class Vec2 {
    i32 x;
    i32 y;
    Vec2(i32 x, i32 y) { this.x = x; this.y = y; }

    Vec2 operator+(Vec2 a, Vec2 b) {
        return new Vec2(a.x + b.x, a.y + b.y);
    }

    i32 this[i32 idx] {
        return idx == 0 ? this.x : this.y;
    }
}
```

---

## `implicit` / `explicit operator`

```csharp
class Celsius {
    i32 deg;
    Celsius(i32 d) { this.deg = d; }
}

implicit operator Celsius(i32 d) {
    return new Celsius(d);
}

explicit operator i32(Celsius c) {
    return c.deg;
}

i32 main() {
    Celsius c = 25;     # неявное преобразование
    i32 d = i32(c);     # явное приведение
    print(c.deg, d);
    return 0;
}
```

---

## Пользовательские литералы (`100_K`, `1.5_m`)

```csharp
i64 operator "" _K(i64 v) { return v * 1000; }
double operator "" _m(double v) { return v * 100.0; }

i32 main() {
    print(100_K, 1.5_m);  # 100000 150.000000
    return 0;
}
```

---

## Задачи

1. Реализуй класс `Complex` с операторами `+` и `-`.
2. Напиши `implicit operator` из `i32` в `Seconds` и `explicit operator` обратно.
3. Сделай пользовательские суффиксы `_KB`, `_MB` (для размеров памяти) и выведи `4_MB + 512_KB`.
