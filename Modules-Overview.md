# Modules Overview

The **NumLex** Python package consists of several modules that provide a range of mathematical, data structure, and temperature conversion functions. This page provides an overview of each module and its available functions.

## Modules

### 1. Geometry (`geo.py`)

This module includes functions for calculating geometric areas.

- **Area Of Triangle**: Computes the area of a triangle given its base and height.

  ```python
  from NumLex.m.geo import area_triangle
  area = area_triangle(base=10, height=5)
  ```

- **Area Of Circle**: Calculates the area of a circle given its radius.

  ```python
  from NumLex.m.geo import area_circle
  area = area_circle(radius=7)
  ```

- **Area Of Rectangle**: Determines the area of a rectangle using its width and height.

  ```python
  from NumLex.m.geo import area_rectangle
  area = area_rectangle(width=8, height=4)
  ```

- **Area Of Square**: Computes the area of a square from its side length.
  ```python
  from NumLex.m.geo import area_square
  area = area_square(side_length=5)
  ```

### 2. Arithmetic (`arith.py`)

This module provides functions for arithmetic operations, including modular arithmetic and root calculations.

- **Modular Arithmetic**: Performs modular addition, subtraction, and multiplication.

  ```python
  from NumLex.m.arith import mod_add, mod_sub, mod_mul
  result = mod_add(a=5, b=3, mod=7)
  ```

- **Roots**: Computes square, cube, and nth roots.

  ```python
  from NumLex.m.arith import sqrt, curt, nthrt
  result = sqrt(number=16)
  ```

- **Factorials**: Calculates the factorial of a number.
  ```python
  from NumLex.m.arith import fact
  result = fact(n=5)
  ```

### 3. Probability (`prob.py`)

This module includes functions for calculating permutations and combinations.

- **Permutations**: Computes the number of permutations for a given set of items.

  ```python
  from NumLex.m.prob import perm
  result = perm(n=5, r=3)
  ```

- **Combinations**: Calculates the number of combinations for a set of items.
  ```python
  from NumLex.m.prob import comb
  result = comb(n=5, r=3)
  ```

### 4. Statistics (`stats.py`)

This module provides statistical functions for analyzing data.

- **Ungroup Mean**: Calculates the mean for ungrouped data.

  ```python
  from NumLex.m.stats import ungrp_mean
  mean = ungrp_mean(data=[1, 2, 3, 4, 5])
  ```

- **Group Mean**: Computes the mean for grouped data.

  ```python
  from NumLex.m.stats import grp_mean
  mean = grp_mean(frequency=[2, 3, 5], midpoints=[1, 2, 3])
  ```

- **Median**: Finds the median of a dataset.

  ```python
  from NumLex.m.stats import median
  med = median(data=[1, 3, 3, 6, 7, 8, 9])
  ```

- **Ungroup Mode**: Determines the mode for ungrouped data.

  ```python
  from NumLex.m.stats import ungrp_mode
  mode = ungrp_mode(data=[1, 2, 2, 3, 4])
  ```

- **Raw Mode**: Finds the raw mode of data.

  ```python
  from NumLex.m.stats import raw_mode
  mode = raw_mode(data=[1, 2, 2, 3, 3, 4])
  ```

- **Variance**: Calculates the variance of data.

  ```python
  from NumLex.m.stats import var
  var = var(data=[1, 2, 3, 4, 5])
  ```

- **Standard Deviation**: Computes the standard deviation of data.
  ```python
  from NumLex.m.stats import std_dev
  std_dev = std_dev(data=[1, 2, 3, 4, 5])
  ```

### 5. String Operations (`str_ops.py`)

This module includes functions for manipulating and analyzing strings.

- **Vowel**: Checks if a character is a vowel.

  ```python
  from NumLex.m.str_ops import is_vowel
  result = is_vowel(char='a')
  ```

- **Consonant**: Determines if a character is a consonant.

  ```python
  from NumLex.m.str_ops import is_consonant
  result = is_consonant(char='b')
  ```

- **Search Char From String**: Searches for a character in a string and returns its index.

  ```python
  from NumLex.m.str_ops import search_char
  index = search_char(string='hello', char='e')
  ```

- **Palindrome Checker**: Checks if a string is a palindrome.

  ```python
  from NumLex.m.str_ops import is_palindrome
  result = is_palindrome(string='racecar')
  ```

- **Character Counting**: Counts the occurrences of each character in a string.
  ```python
  from NumLex.m.str_ops import char_count
  counts = char_count(string='hello')
  ```

### 6. Number Operations (`num_ops.py`)

This module provides various functions for working with numbers.

- **Max From Given Numbers**: Finds the maximum value from a list of numbers.

  ```python
  from NumLex.num_ops import max_num
  result = max_num(numbers=[1, 2, 3, 4, 5])
  ```

- **Min From Given Numbers**: Finds the minimum value from a list of numbers.

  ```python
  from NumLex.num_ops import min_num
  result = min_num(numbers=[1, 2, 3, 4, 5])
  ```

- **Total Of Given Numbers**: Calculates the total of a list of numbers, with options for even and odd totals.

  ```python
  from NumLex.num_ops import total_of_numbers
  total = total_num(numbers=[1, 2, 3, 4, 5], option='even')
  ```

- **Positive / Negative / Zero**: Determines if a number is positive, negative, or zero.

  ```python
  from NumLex.num_ops import is_positive
  status = is_positive(number=-5)
  ```

- **Odd / Even**: Checks if a number is odd or even.

  ```python
  from NumLex.num_ops import is_odd
  result = is_odd(number=4)
  ```

- **Leap Year / !Leap Year**: Checks if a year is a leap year.

  ```python
  from NumLex.num_ops import is_leap
  result = is_leap(year=2024)
  ```

- **Total Of Digits Of Number**: Calculates the sum of the digits of a number.

  ```python
  from NumLex.num_ops import digit_sum
  total = digit_sum(number=12345)
  ```

- **Reverse Of Number**: Reverses the digits of a number.

  ```python
  from NumLex.num_ops import rev_num
  reversed_num = rev_num(number=1234)
  ```

- **Palindrome Checker**: Checks if a number is a palindrome.

  ```python
  from NumLex.num_ops import is_palindrome
  result = is_palindrome(number=1221)
  ```

- **Length Of Number**: Determines the number of digits in a number.
  ```python
  from NumLex.num_ops import len_num
  length = len_num(number=1234)
  ```

### 7. Data Structure (`data_struct.py`)

This module offers basic implementations for common data structures. Each function accepts a size parameter and returns an object that provides various methods for manipulating the data.

- **Simple Stack**: Implements a stack data structure.
  - **Add**: Pushes an item onto the stack.
  - **Display**: Returns the current items in the stack.
  - **Delete**: Removes the top item from the stack.
  - **Update**: Replaces an item in the stack with a new item.
  - **Count**: Returns the number of items in the stack.
  - **Search**: Checks if an item exists in the stack.
  - **Sort**: Sorts the items in the stack.
  - **IsEmpty**: Checks if the stack is empty.
  - **IsFull**: Checks if the stack is full.

  ```python
  from NumLex.m.data_struct import simp_stk
  stack = simp_stk(size=5)
  stack.add(item=10)
  stack.display()
  ```

- **Simple Queue**: Implements a queue data structure.
  - **Enqueue**: Adds an item to the end of the queue.
  - **Display**: Returns the current items in the queue.
  - **Dequeue**: Removes the front item from the queue.
  - **Update**: Replaces an item in the queue with a new item.
  - **Count**: Returns the number of items in the queue.
  - **Peak**: Checks if an item exists in the queue.
  - **Sort**: Sorts the items in the queue.
  - **IsEmpty**: Checks if the queue is empty.
  - **IsFull**: Checks if the queue is full.

  ```python
  from NumLex.m.data_struct import simp_que
  queue = simp_que(size=5)
  queue.Enqueue(item=20)
  queue.display()
  ```

- **Circular Queue**: Implements a circular queue data structure.
  - **Add**: Adds an item to the queue in a circular manner.
  - **Display**: Returns the current items in the queue in order.
  - **Delete**: Removes the front item from the queue.
  - **Update**: Replaces an item in the queue with a new item.
  - **Count**: Returns the number of items in the queue.
  - **Search**: Checks if an item exists in the queue.
  - **Sort**: Sorts the items in the queue.
  - **IsEmpty**: Checks if the queue is empty.
  - **IsFull**: Checks if the queue is full.

  ```python
  from NumLex.m.data_struct import circ_que
  circ_queue = circ_que(size=5)
  circ_queue.add(item=30)
  circ_queue.display()
  ```

### 8. Temperature Conversion (`temp_conv.py`)

This module includes functions for converting temperatures between different units.

- **Celsius → Fahrenheit**: Converts a temperature from Celsius to Fahrenheit.

  ```python
  from NumLex.m.temp_conv import c_to_f
  fahrenheit = c_to_f(celsius=25)
  ```

- **Fahrenheit → Celsius**: Converts a temperature from Fahrenheit to Celsius.

  ```python
  from NumLex.m.temp_conv import f_to_c
  celsius = f_to_c(fahrenheit=77)
  ```

- **Celsius → Kelvin**: Converts a temperature from Celsius to Kelvin.

  ```python
  from NumLex.m.temp_conv import c_to_k
  kelvin = c_to_k(celsius=25)
  ```

- **Kelvin → Celsius**: Converts a temperature from Kelvin to Celsius.

  ```python
  from NumLex.m.temp_conv import k_to_c
  celsius = k_to_c(kelvin=298.15)
  ```

- **Fahrenheit → Kelvin**: Converts a temperature from Fahrenheit to Kelvin.

  ```python
  from NumLex.m.temp_conv import f_to_k
  kelvin = f_to_k(fahrenheit=77)
  ```

- **Kelvin → Fahrenheit**: Converts a temperature from Kelvin to Fahrenheit.

  ```python
  from NumLex.m.temp_conv import k_to_f
  fahrenheit = k_to_f(kelvin=298.15)
  ```

## Next Steps

To get started with using these modules, check out the [Usage Examples](Usage-Examples) page for code snippets and practical examples.

For any questions or additional information, refer to the [FAQ](FAQ) or reach out via the [GitHub Issues](https://github.com/Jenil-Desai/NumLex/issues).