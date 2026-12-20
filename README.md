
## Program 1

### Classes and Objects: Calculate the Area of a Circle

**Aim**

Calculate the area of a circle with a Python class.

**Procedure / Algorithm**

1. Define a Circle class with a radius.
2. Implement area() using pi * radius squared.
3. Create an object.
4. Print its area.

**Program**

```python
import math
class Circle:
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return math.pi * self.radius ** 2
circle = Circle(7)
print(f"Area: {circle.area():.2f}")
```

**Sample Output**

```text
Area: 153.94
```

**Result**

The program successfully demonstrates calculate the area of a circle with a Python class.

---

## Program 2

### Dictionary: Merging Two Dictionaries

**Aim**

Merge the keys and values of two Python dictionaries.

**Procedure / Algorithm**

1. Initialize two dictionaries.
2. Merge them with update().
3. Display the combined dictionary.

**Program**

```python
first = {'a': 1, 'b': 2}
second = {'c': 3, 'd': 4}
merged = first.copy()
merged.update(second)
print("Merged:", merged)
```

**Sample Output**

```text
Merged: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

**Result**

The program successfully demonstrates merge the keys and values of two Python dictionaries.

---

## Program 3

### Dictionary: Sort a Dictionary by Keys and Values

**Aim**

Display dictionary entries sorted by keys and by values.

**Procedure / Algorithm**

1. Create a dictionary.
2. Use sorted() for key ordering.
3. Use key=lambda pair: pair[1] for value ordering.
4. Print both.

**Program**

```python
data = {'banana': 3, 'apple': 1, 'cherry': 2}
by_key = dict(sorted(data.items()))
by_value = dict(sorted(data.items(), key=lambda item: item[1]))
print("By keys:", by_key)
print("By values:", by_value)
```

**Sample Output**

```text
By keys: {'apple': 1, 'banana': 3, 'cherry': 2}
By values: {'apple': 1, 'cherry': 2, 'banana': 3}
```

**Result**

The program successfully demonstrates display dictionary entries sorted by keys and by values.

---

## Program 4

### Exception Handling: Avoiding Index Errors

**Aim**

Handle an invalid list index without crashing.

**Procedure / Algorithm**

1. Define a list.
2. Attempt to access an out-of-range index.
3. Catch IndexError.
4. Print a helpful message.

**Program**

```python
items = [10, 20, 30]
try:
    print(items[5])
except IndexError:
    print("Index out of range")
```

**Sample Output**

```text
Index out of range
```

**Result**

The program successfully demonstrates handle an invalid list index without crashing.

---

## Program 5

### File Handling: Count Lines Not Starting with 'T'

**Aim**

Count the lines in a text file that do not begin with uppercase T.

**Procedure / Algorithm**

1. Create an example text file.
2. Read its lines.
3. Count those not starting with T.
4. Display the count.

**Program**

```python
from pathlib import Path
path = Path("sample.txt")
path.write_text("Tiger\nApple\nTree\nBanana\n", encoding="utf-8")
with path.open(encoding="utf-8") as file:
    count = sum(1 for line in file if not line.startswith('T'))
print("Lines not starting with T:", count)
```

**Sample Output**

```text
Lines not starting with T: 2
```

**Result**

The program successfully demonstrates count the lines in a text file that do not begin with uppercase T.
