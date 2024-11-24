### **Arithmetic in Python: An Overview**

Python supports a wide range of arithmetic operations, allowing you to perform mathematical calculations easily. These operations include basic arithmetic operations such as addition, subtraction, multiplication, and division, as well as more advanced operations like exponentiation and modulus.

### **Basic Arithmetic Operations**

Here are the basic arithmetic operations supported by Python:

#### 1. **Addition (`+`)**:
Adds two numbers together.

```python
x = 10
y = 5
result = x + y  # Addition
print(result)  # Output: 15
```

#### 2. **Subtraction (`-`)**:
Subtracts the second number from the first.

```python
x = 10
y = 5
result = x - y  # Subtraction
print(result)  # Output: 5
```

#### 3. **Multiplication (`*`)**:
Multiplies two numbers.

```python
x = 10
y = 5
result = x * y  # Multiplication
print(result)  # Output: 50
```

#### 4. **Division (`/`)**:
Divides the first number by the second. The result is always a float, even if the numbers are whole.

```python
x = 10
y = 5
result = x / y  # Division
print(result)  # Output: 2.0
```

#### 5. **Floor Division (`//`)**:
Divides the first number by the second, but returns the integer part of the quotient (i.e., it discards the decimal part).

```python
x = 10
y = 3
result = x // y  # Floor division
print(result)  # Output: 3
```

#### 6. **Modulus (`%`)**:
Returns the remainder when the first number is divided by the second.

```python
x = 10
y = 3
result = x % y  # Modulus (remainder)
print(result)  # Output: 1
```

#### 7. **Exponentiation (`**`)**:
Raises the first number to the power of the second.

```python
x = 2
y = 3
result = x ** y  # Exponentiation
print(result)  # Output: 8
```

### **Order of Operations**

Python follows the standard **order of operations** (PEMDAS) when evaluating arithmetic expressions. The order is:

1. **Parentheses** `()`
2. **Exponentiation** `**`
3. **Multiplication**, **Division**, **Floor Division**, **Modulus** (`*`, `/`, `//`, `%`)
4. **Addition** and **Subtraction** (`+`, `-`)

You can use parentheses to change the order of operations in an expression.

```python
x = 10
y = 5
z = 3

# Without parentheses
result = x + y * z
print(result)  # Output: 25 (Multiplication happens first)

# With parentheses
result = (x + y) * z
print(result)  # Output: 45 (Addition happens first)
```

### **Working with Floats and Integers**

Python supports both **integer** and **floating-point** numbers. When performing arithmetic operations, Python automatically promotes integers to floating-point numbers if necessary, ensuring that division always results in a float.

For example:

```python
x = 10
y = 4

# Division with integers results in a float
result = x / y
print(result)  # Output: 2.5

# Floor division with integers results in an integer
result = x // y
print(result)  # Output: 2
```

### **Handling Special Cases**

1. **Division by Zero**:
   If you attempt to divide by zero, Python will raise a `ZeroDivisionError`.

   ```python
   x = 10
   y = 0
   result = x / y  # Raises ZeroDivisionError
   ```

2. **Infinity and NaN (Not a Number)**:
   If a division operation results in an overflow or division by zero, Python may return special floating-point values like `inf` (infinity) or `nan` (not a number).

   ```python
   x = 10
   y = 0
   result = x / y
   print(result)  # Output: inf (positive infinity)

   result = 0 / 0
   print(result)  # Output: nan (Not a Number)
   ```

3. **Type Conversion**:
   You can convert between integers and floats explicitly using `int()` and `float()` functions.

   ```python
   x = 10.5
   y = 3

   # Convert float to integer
   result = int(x) + y
   print(result)  # Output: 13 (x is truncated)

   # Convert integer to float
   result = float(y) + x
   print(result)  # Output: 13.5 (y is converted to float)
   ```

### **Examples of Using Arithmetic Operators**

Here are some more examples of using Python's arithmetic operators:

1. **Calculating the Average of Two Numbers**:

   ```python
   a = 15
   b = 5
   average = (a + b) / 2
   print("Average:", average)  # Output: 10.0
   ```

2. **Calculating the Area of a Circle** (Using the formula **Area = π * r²**):

   ```python
   import math
   radius = 5
   area = math.pi * radius ** 2
   print("Area of the circle:", area)  # Output: 78.53981633974483
   ```

3. **Calculating the Distance Traveled** (Using the formula **Distance = Speed * Time**):

   ```python
   speed = 60  # km/h
   time = 2     # hours
   distance = speed * time
   print("Distance traveled:", distance)  # Output: 120
   ```

4. **Finding the Remainder of a Division (Modulus)**:

   ```python
   number = 17
   divisor = 5
   remainder = number % divisor
   print("Remainder:", remainder)  # Output: 2
   ```

### **Conclusion**

Arithmetic in Python is straightforward, and Python provides several operators for performing common mathematical operations like addition, subtraction, multiplication, and division. Python automatically handles type conversions between integers and floating-point numbers, ensuring that the results are accurate. The ability to combine these operators with the correct order of operations gives you a lot of flexibility for more complex calculations.

### Key Points:
- Use operators like `+`, `-`, `*`, `/`, `//`, `%`, and `**` for basic arithmetic operations.
- Python automatically handles the type conversion between integers and floats.
- Python follows the standard order of operations (PEMDAS).
- Always be aware of edge cases like division by zero and handle them accordingly.

