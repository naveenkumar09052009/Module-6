# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
~~~
class Rectangle:
    def __init__(self, length: float = 5.0, breadth: float = 3.0):
        self.__length = length      # Private variable
        self.__breadth = breadth    # Private variable

        # Print private variables from within the class
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


if __name__ == "__main__":
    rect = Rectangle()

~~~
## Output
<img width="206" height="72" alt="Screenshot 2026-12-18 214938" src="https://github.com/user-attachments/assets/761fddc1-4f8f-4d8d-9190-4899130e2af8" />

## Result
Thus the given program was successfully completed.
