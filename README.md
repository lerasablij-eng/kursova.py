# Курсова робота №11 - P-ічна система числення

## Код програми:

```python
import tkinter as tk
from tkinter import messagebox

class NumberInBaseP:
    """
    Клас для роботи з натуральними числами в P-ічній системі числення (2 ≤ P ≤ 9)
    """

    def __init__(self, value, base=10):
        if not (2 <= base <= 9):
            raise ValueError("Основа системи числення має бути в діапазоні 2-9")

        self.base = base

        if isinstance(value, str):
            if not self.is_valid(value):
                raise ValueError(f"Неправильний запис числа {value}")
            self.digits = value.lstrip('0') or '0'

        elif isinstance(value, int):
            if value < 0:
                raise ValueError("Тільки натуральні числа")
            self.digits = self.from_decimal(value)

        else:
            raise TypeError("value має бути рядком або числом")

    def __del__(self):
        pass

    def copy(self):
        return NumberInBaseP(self.digits, self.base)

    def is_valid(self, digits):
        if not digits:
            return False
        for ch in digits:
            if not ch.isdigit() or int(ch) >= self.base:
                return False
        return True

    def _check(self, other):
        if not isinstance(other, NumberInBaseP):
            raise TypeError("Неправильний тип")
        if self.base != other.base:
            raise ValueError("Різні системи числення")

    def to_decimal(self):
        result = 0
        for i, ch in enumerate(reversed(self.digits)):
            result += int(ch) * (self.base ** i)
        return result

    def from_decimal(self, num):
        if num == 0:
            return "0"
        res = ""
        while num > 0:
            res = str(num % self.base) + res
            num //= self.base
        return res

    def __int__(self):
        return self.to_decimal()

    # Арифметика
    def __add__(self, other):
        self._check(other)
        return NumberInBaseP(self.to_decimal() + other.to_decimal(), self.base)

    def __sub__(self, other):
        self._check(other)
        res = self.to_decimal() - other.to_decimal()
        if res < 0:
            raise ValueError("Від'ємний результат")
        return NumberInBaseP(res, self.base)

    def __mul__(self, other):
        self._check(other)
        return NumberInBaseP(self.to_decimal() * other.to_decimal(), self.base)

    def __truediv__(self, other):
        self._check(other)
        d = other.to_decimal()
        if d == 0:
            raise ZeroDivisionError("Ділення на 0")
        return NumberInBaseP(self.to_decimal() // d, self.base)

    def __pow__(self, exp):
        if isinstance(exp, NumberInBaseP):
            exp = exp.to_decimal()
        if exp < 0:
            raise ValueError("Степінь має бути >=0")
        return NumberInBaseP(self.to_decimal() ** exp, self.base)

    # Порівняння
    def __eq__(self, other):
        return isinstance(other, NumberInBaseP) and self.to_decimal() == other.to_decimal()

    def __ne__(self, other):
        return not self.__eq__(other)

    def __le__(self, other):
        return self.__lt__(other) or self.__eq__(other)

    def __ge__(self, other):
        return self.__gt__(other) or self.__eq__(other)

    def __lt__(self, other):
        self._check(other)
        return self.to_decimal() < other.to_decimal()

    def __gt__(self, other):
        self._check(other)
        return self.to_decimal() > other.to_decimal()

    def __str__(self):
        return self.digits

    def print_both(self):
        print(f"P={self.base}: {self.digits}")
        print(f"Dec: {self.to_decimal()}")


# ==================== ГРАФІЧНИЙ ІНТЕРФЕЙС ====================

class GUI:
    def __init__(self, root):
        self.root = root
        self.root.title("Курсова робота №11 - P-ічна система числення")
        self.root.geometry("540x500")
        self.root.resizable(False, False)

        title = tk.Label(root, text="Піднесення до степеня в P-ічній системі",
                         font=("Arial", 14, "bold"))
        title.pack(pady=10)

        input_frame = tk.LabelFrame(root, text="Введення даних", padx=10, pady=10)
        input_frame.pack(fill="both", padx=20, pady=5)

        f1 = tk.Frame(input_frame)
        f1.pack(pady=5)
        tk.Label(f1, text="Основа P (2-9):", width=20, anchor="w").pack(side="left")
        self.entry_p = tk.Entry(f1, width=10)
        self.entry_p.pack(side="left")

        f2 = tk.Frame(input_frame)
        f2.pack(pady=5)
        tk.Label(f2, text="Число (в P-ічній системі):", width=20, anchor="w").pack(side="left")
        self.entry_a = tk.Entry(f2, width=15)
        self.entry_a.pack(side="left")

        f3 = tk.Frame(input_frame)
        f3.pack(pady=5)
        tk.Label(f3, text="Степінь (в P-ічній системі):", width=20, anchor="w").pack(side="left")
        self.entry_b = tk.Entry(f3, width=15)
        self.entry_b.pack(side="left")

        self.btn_calc = tk.Button(root, text="ОБЧИСЛИТИ", command=self.calculate,
                                   bg="lightblue", font=("Arial", 12, "bold"))
        self.btn_calc.pack(pady=10)

        result_frame = tk.LabelFrame(root, text="Результат", padx=10, pady=10)
        result_frame.pack(fill="both", padx=20, pady=5)

        self.result_p = tk.Label(result_frame, text="P-ічна: ", font=("Arial", 11))
        self.result_p.pack(anchor="w")

        self.result_dec = tk.Label(result_frame, text="Десяткова: ", font=("Arial", 11))
        self.result_dec.pack(anchor="w")

        self.btn_demo = tk.Button(root, text="ДЕМОНСТРАЦІЯ ОПЕРАЦІЙ", command=self.demo,
                                   bg="lightgreen", font=("Arial", 10))
        self.btn_demo.pack(pady=5)

        self.demo_text = tk.Text(root, height=8, width=60)
        self.demo_text.pack(pady=10)

    def calculate(self):
        try:
            P = int(self.entry_p.get().strip())
            a = self.entry_a.get().strip()
            b = self.entry_b.get().strip()
            if not a or not b:
                messagebox.showerror("Помилка", "Заповніть всі поля!")
                return
            num = NumberInBaseP(a, P)
            deg = NumberInBaseP(b, P)
            result = num ** deg
            self.result_p.config(text=f"P-ічна: {result}")
            self.result_dec.config(text=f"Десяткова: {result.to_decimal()}")
        except ValueError as e:
            messagebox.showerror("Помилка введення", str(e))
        except Exception as e:
            messagebox.showerror("Помилка", str(e))

    def demo(self):
        self.demo_text.delete(1.0, tk.END)
        try:
            x = NumberInBaseP("123", 8)
            y = NumberInBaseP("45", 8)
            self.demo_text.insert(tk.END, f"x (123₈) = {x.to_decimal()}₁₀\n")
            self.demo_text.insert(tk.END, f"y (45₈) = {y.to_decimal()}₁₀\n")
            self.demo_text.insert(tk.END, "-" * 40 + "\n")
            self.demo_text.insert(tk.END, f"x + y = {x + y} ({(x + y).to_decimal()}₁₀)\n")
            self.demo_text.insert(tk.END, f"x - y = {x - y} ({(x - y).to_decimal()}₁₀)\n")
            self.demo_text.insert(tk.END, f"x * y = {x * y} ({(x * y).to_decimal()}₁₀)\n")
            self.demo_text.insert(tk.END, f"x / y = {x / y} ({(x / y).to_decimal()}₁₀)\n")
            self.demo_text.insert(tk.END, "-" * 40 + "\n")
            self.demo_text.insert(tk.END, f"x > y : {x > y}\n")
            self.demo_text.insert(tk.END, f"x < y : {x < y}\n")
            self.demo_text.insert(tk.END, f"x == y: {x == y}\n")
            self.demo_text.insert(tk.END, f"x != y: {x != y}\n")
        except Exception as e:
            messagebox.showerror("Помилка", str(e))


if __name__ == "__main__":
    root = tk.Tk()
    app = GUI(root)
    root.mainloop()
