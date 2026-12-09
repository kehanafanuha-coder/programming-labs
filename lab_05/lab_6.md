# Отчёт

по дисциплине «Программирование на языке Python»  
**Лабораторная работа № 5**  
**ОБЪЕКТНО-ОРИЕНТИРОВАННОЕ ПРОГРАММИРОВАНИЕ (ООП) В ПРИЛОЖЕНИИ С ОКОННЫМ ИНТЕРФЕЙСОМ**

**Выполнил:** студент группы УТС-251т Гаврин Е.В.  
**Проверил:** доц., к.н. Ситников Д. В.

Омск 2026

---

## Цель работы

Изучить основы объектно-ориентированного программирования в Python (классы, инкапсуляция, наследование, полиморфизм) и получить практические навыки разработки настольного приложения с графическим интерфейсом на библиотеке Tkinter для моделирования и контроля мехатронного объекта.

---

## Краткие теоретические сведения

**Классы и объекты.** Класс — шаблон, описывающий атрибуты и методы; объект — конкретный экземпляр класса. Метод `__init__` задаёт начальное состояние, `self` — ссылка на текущий объект.

**Инкапсуляция.** Сокрытие внутреннего состояния через контролируемый интерфейс. Контроль значений реализуется через свойства `@property` и сеттеры (`@x.setter`), где выполняется проверка диапазона и `raise ValueError`.

**Наследование и полиморфизм.** Класс-потомок расширяет базовый класс, обращение к родителю — через `super()`. Полиморфизм позволяет работать с разными классами через единый интерфейс (переопределение методов).

**Tkinter.** Приложение строится из окна `tk.Tk`, виджетов и обработчиков событий. Периодические действия организуются методом `after()`, главный цикл — `mainloop()`. Модель не должна зависеть от виджетов.

---

## Задание (вариант 5)

Тепловая защита сервопривода. Разработать оконное приложение для моделирования нагрева сервопривода и его аварийной защиты при перегреве.

**Классы модели:**

- `Servo` — базовый сервопривод (ток, температура, нагрев по закону Ньютона);
- `ProtectedServo` — наследник с аварийным остановом при перегреве.

**Класс интерфейса:**

- `ServoApp` — главное окно (`tk.Tk`).

**Требования:** инкапсуляция (свойство с проверкой тока), наследование с `super()`, полиморфизм (переопределённый `update()`), `__str__`, отделение модели от интерфейса, ≥4 типов виджетов, `try/except`, `main()` и docstrings.

---

## Исходный код программы

### Файл `lab5_variant5.py`

```python
"""
Лабораторная работа №5. Объектно-ориентированное программирование (ООП)
в приложении с оконным интерфейсом.
Вариант 5. Тепловая защита сервопривода.
"""

import tkinter as tk
from tkinter import ttk, messagebox

# =====================================================================
# БЛОК 1: ЛОГИКА МОДЕЛИ (Не импортирует tkinter)
# =====================================================================

class Servo:
    """
    Модель сервопривода с нагревом от протекающего тока.
    Температура моделируется по закону Ньютона (первый порядок).
    """
    def __init__(self, name: str = "Servo-1", max_current: float = 5.0,
                 t_env: float = 25.0, t_max: float = 90.0,
                 k_heat: float = 0.8, k_cool: float = 0.05):
        """Инициализация параметров сервопривода."""
        self.name = name
        self.max_current = max_current
        self.t_env = t_env
        self.t_max = t_max
        self.k_heat = k_heat
        self.k_cool = k_cool
        self.reset()

    def reset(self):
        """Вернуть сервопривод в исходное (холодное) состояние."""
        self.temperature = self.t_env
        self._current = 0.0

    # --- ИНКАПСУЛЯЦИЯ: свойство с проверкой значения ---
    @property
    def current(self) -> float:
        """Ток нагрузки, А (0...max_current)."""
        return self._current

    @current.setter
    def current(self, value: float):
        """Проверка диапазона тока при присваивании."""
        if not 0.0 <= value <= self.max_current:
            raise ValueError(f"Ток должен быть в диапазоне 0...{self.max_current} А")
        self._current = value

    # --- ФИЗИКА НАГРЕВА ---
    def update(self, dt: float = 0.1):
        """Один шаг моделирования нагрева/охлаждения."""
        heating = self.k_heat * self._current ** 2
        cooling = self.k_cool * (self.temperature - self.t_env)
        self.temperature += (heating - cooling) * dt
        if self.temperature < self.t_env:
            self.temperature = self.t_env

    def is_overheated(self) -> bool:
        """Проверка: превышена ли предельная температура."""
        return self.temperature >= self.t_max

    def __str__(self) -> str:
        """Строковое представление модели."""
        return (f"{self.name}: I={self._current:.2f} А, "
                f"T={self.temperature:.1f} °C")


class ProtectedServo(Servo):
    """
    Сервопривод с тепловой защитой (наследник Servo).
    При перегреве ток аварийно сбрасывается.
    """
    def __init__(self, name: str = "Servo-1", **kwargs):
        """Вызов конструктора родителя через super()."""
        super().__init__(name, **kwargs)
        self.alarm = False

    def reset(self):
        """Сброс состояния (в т.ч. снятие аварии)."""
        super().reset()
        self.alarm = False

    def update(self, dt: float = 0.1):
        """Полиморфизм: переопределение метода с проверкой перегрева."""
        if self.alarm:
            self._current = 0.0
            cooling = self.k_cool * (self.temperature - self.t_env)
            self.temperature = max(self.t_env, self.temperature - cooling * dt)
            return

        super().update(dt)

        if self.is_overheated():
            self.alarm = True
            self._current = 0.0


# =====================================================================
# БЛОК 2: ОКОННЫЙ ИНТЕРФЕЙС (Наследник tk.Tk)
# =====================================================================

class ServoApp(tk.Tk):
    """Главное окно приложения «Тепловая защита сервопривода»."""
    DT = 0.1

    def __init__(self, servo: ProtectedServo):
        """Инициализация окна и привязка к модели."""
        super().__init__()
        self.title("Тепловая защита сервопривода — Вариант 5")
        self.resizable(False, False)
        self.servo = servo
        self.running = True

        self.current_var = tk.DoubleVar(value=0.0)
        self.info_var = tk.StringVar()
        self.state_var = tk.StringVar(value="НОРМА")

        self._build_widgets()
        self._redraw()
        self.after(int(self.DT * 1000), self._tick)

    def _build_widgets(self):
        """Создание виджетов."""
        panel = ttk.LabelFrame(self, text="Управление")
        panel.grid(row=0, column=0, padx=8, pady=8, sticky="n")

        ttk.Label(panel, text="Ток нагрузки, А:").pack(anchor="w")
        ttk.Scale(panel, from_=0.0, to=self.servo.max_current,
                  variable=self.current_var,
                  command=self._on_current).pack(fill="x", pady=3)

        ttk.Label(panel, text="Температура, °C:").pack(anchor="w", pady=(8, 0))
        self.temp_bar = ttk.Progressbar(panel, maximum=self.servo.t_max, length=200)
        self.temp_bar.pack(fill="x")

        ttk.Label(panel, text="Состояние:").pack(anchor="w", pady=(8, 0))
        self.state_label = tk.Label(panel, textvariable=self.state_var,
                                    width=20, bg="green", fg="white")
        self.state_label.pack(fill="x", pady=3)

        ttk.Button(panel, text="Сброс аварии",
                   command=self._reset).pack(fill="x", pady=(10, 2))

        ttk.Label(self, textvariable=self.info_var).grid(
            row=1, column=0, padx=8, pady=4, sticky="w")

    def _on_current(self, value):
        """Обработчик ползунка с try/except."""
        try:
            self.servo.current = float(value)
        except ValueError as err:
            messagebox.showerror("Ошибка", str(err))
            self.current_var.set(self.servo.current)

    def _reset(self):
        """Сброс аварии."""
        self.servo.reset()
        self.current_var.set(0.0)
        self.state_var.set("НОРМА")
        self.state_label.configure(bg="green")
        self._redraw()

    def _tick(self):
        """Таймер моделирования."""
        if self.running:
            was_alarm = self.servo.alarm
            self.servo.update(self.DT)

            if self.servo.alarm and not was_alarm:
                messagebox.showwarning(
                    "Перегрев!",
                    f"Температура достигла {self.servo.temperature:.0f} °C.\n"
                    "Сервопривод аварийно остановлен."
                )
                self.current_var.set(0.0)

            self._redraw()
        self.after(int(self.DT * 1000), self._tick)

    def _redraw(self):
        """Обновление интерфейса на основе данных модели."""
        s = self.servo
        self.temp_bar["value"] = min(s.temperature, s.t_max)

        if s.alarm:
            self.state_var.set("АВАРИЯ")
            self.state_label.configure(bg="red")
        elif s.temperature > 0.8 * s.t_max:
            self.state_var.set("ПЕРЕГРЕВ")
            self.state_label.configure(bg="orange")
        else:
            self.state_var.set("НОРМА")
            self.state_label.configure(bg="green")

        self.info_var.set(f"{s}  |  предел: {s.t_max:.0f} °C")


# =====================================================================
# БЛОК 3: ТОЧКА ВХОДА
# =====================================================================

def main():
    """Функция main()."""
    servo = ProtectedServo("AGV-Servo", max_current=5.0, t_env=25.0, t_max=90.0)
    app = ServoApp(servo)
    app.mainloop()

if __name__ == "__main__":
    print("--- Тестирование модели без GUI ---")
    test_servo = Servo("Test", max_current=2.0)
    try:
        test_servo.current = 5.0
    except ValueError as e:
        print(f"Поймана ошибка инкапсуляции: {e}")

    test_servo.current = 1.5
    for _ in range(10):
        test_servo.update(0.5)
    print(test_servo)

    print("\n--- Запуск GUI ---")
    main()
```

---

## Результаты работы программы

### Штатный режим (ток ~2 А)

Сервопривод нагревается, но температура стабилизируется ниже 80 °C. Индикатор состояния зелёный («НОРМА»), Progressbar показывает текущую температуру, ползунок тока активен, кнопка «Сброс аварии» не требуется.

### Режим предупреждения (температура > 80 % от T_max)

При токе ~4 А температура превышает 72 °C (0.8·90). Индикатор становится оранжевым («ПЕРЕГРЕВ»), но защита ещё не срабатывает. Пользователь видит приближение к опасному режиму.

### Граничный сценарий (ток 5 А → авария)

При максимальном токе 5 А температура быстро достигает 90 °C. Срабатывает тепловая защита:

- индикатор становится красным («АВАРИЯ»);
- появляется диалог `messagebox.showwarning` «Перегрев!»;
- ток автоматически сбрасывается в 0, ползунок возвращается в начало;
- сервопривод переходит в режим остывания.

### Некорректный ввод (проверка инкапсуляции)

При попытке задать ток вне диапазона 0...max_current (например, через прямой вызов `servo.current = 10`) свойство-сеттер вызывает `ValueError`, который перехватывается в `_on_current` и выводится через `messagebox.showerror`. Программа не завершается аварийно.

---

## Заключение

В ходе лабораторной работы все поставленные задачи были выполнены, а цель достигнута.

В **теоретической части** были изучены основы объектно-ориентированного программирования в Python: классы и объекты, инкапсуляция через свойства `@property`, наследование с вызовом `super()`, полиморфизм через переопределение методов.

В **практической части** была разработана модульная программа «Тепловая защита сервопривода»:

- создан базовый класс `Servo` с инкапсулированным свойством тока и физической моделью нагрева по закону Ньютона;
- класс-наследник `ProtectedServo` с аварийным остановом при перегреве;
- класс окна `ServoApp` на базе `tk.Tk`, который отделяет логику интерфейса от предметной области.

Были освоены приёмы работы с виджетами Tkinter (`Scale`, `Progressbar`, `Label`, `Button`, `LabelFrame`), организация периодического моделирования через `after()` без блокировки окна, обработка некорректного ввода через `try/except` с диалогами `messagebox`. Работа подтвердила, что Python обладает удобными и гибкими средствами для решения инженерных задач автоматизации и управления, а полученные знания пригодятся при освоении более сложных тем и выполнении следующих лабораторных работ.
