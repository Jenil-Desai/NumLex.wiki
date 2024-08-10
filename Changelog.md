# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - Developing Version

### Added

- **Conversion Module (`conv.py`)**:
  - **Number System Conversions**:
    - `bin_to_dec(binary)`: Convert binary to decimal.
    - `dec_to_bin(decimal)`: Convert decimal to binary.
    - `hex_to_dec(hex_val)`: Convert hexadecimal to decimal.
    - `dec_to_hex(decimal)`: Convert decimal to hexadecimal.
    - `oct_to_dec(octal)`: Convert octal to decimal.
    - `dec_to_oct(decimal)`: Convert decimal to octal.
  - **Temperature Conversions**:
    - `cel_to_fahr(celsius)`: Convert Celsius to Fahrenheit.
    - `fahr_to_cel(fahrenheit)`: Convert Fahrenheit to Celsius.
    - `cel_to_kelv(celsius)`: Convert Celsius to Kelvin.
    - `kelv_to_cel(kelvin)`: Convert Kelvin to Celsius.

- **Geometry Module (`geo.py`)**:
  - `area_parallelo(base, height)`: Calculate the area of a parallelogram.
  - `area_trapezoid(a, b, height)`: Calculate the area of a trapezoid.

- **Arithmetic Module (`arith.py`)**:
  - `calc_gcd(a, b)`: Calculate the greatest common divisor.
  - `calc_lcm(a, b)`: Calculate the least common multiple.

- **Number Operations Module (`num_ops.py`)**:
  - `is_prime(num)`: Check if a number is prime.
  - `factorize_num(num)`: Return the prime factors of a number.

## [1.0.1 - 1.0.4] - 2024-09-09

### Bug Fixes

- Fixed Import Error.

## [1.0.0] - 2024-09-09

### Added

- **Geometry Module (`geo.py`)**:
  - `area_triangle(base, height)`: Calculate the area of a triangle.
  - `area_circle(radius)`: Calculate the area of a circle.
  - `area_rectangle(length, width)`: Calculate the area of a rectangle.
  - `area_square(side)`: Calculate the area of a square.

- **Arithmetic Module (`arith.py`)**:
  - `modular_add(a, b, mod)`: Perform modular addition.
  - `modular_sub(a, b, mod)`: Perform modular subtraction.
  - `modular_mul(a, b, mod)`: Perform modular multiplication.
  - `square_root(x)`: Calculate the square root of a number.
  - `cube_root(x)`: Calculate the cube root of a number.
  - `nth_root(x, n)`: Calculate the nth root of a number.
  - `factorial(n)`: Compute the factorial of a number.

- **Probability Module (`prob.py`)**:
  - `permutations(n, r)`: Calculate the number of permutations.
  - `combinations(n, r)`: Calculate the number of combinations.

- **Statistics Module (`stats.py`)**:
  - `ungrouped_mean(data)`: Calculate the mean for ungrouped data.
  - `grouped_mean(data, frequencies)`: Calculate the mean for grouped data.
  - `median(data)`: Find the median of a dataset.
  - `ungrouped_mode(data)`: Determine the mode for ungrouped data.
  - `raw_mode(data)`: Determine the raw mode of data.
  - `variance(data)`: Calculate the variance of data.
  - `standard_deviation(data)`: Calculate the standard deviation of data.

- **String Operations Module (`str_ops.py`)**:
  - `is_vowel(char)`: Check if a character is a vowel.
  - `is_consonant(char)`: Check if a character is a consonant.
  - `search_char(string, char)`: Search for a character in a string.
  - `is_palindrome(string)`: Check if a string is a palindrome.
  - `character_count(string)`: Count the occurrences of each character in a string.

- **Number Operations Module (`num_ops.py`)**:
  - `max_num(numbers)`: Find the maximum value from a list of numbers.
  - `min_num(numbers)`: Find the minimum value from a list of numbers.
  - `total_of_given_numbers(numbers, option)`: Calculate the total of a list of numbers (options for even and odd totals).
  - `square_numbers(numbers)`: Compute the square of numbers.
  - `positive_negative_zero(num)`: Determine if a number is positive, negative, or zero.
  - `odd_even(num)`: Check if a number is odd or even.
  - `is_leap_year(year)`: Check if a year is a leap year.
  - `total_of_digits(num)`: Calculate the sum of the digits of a number.
  - `reverse_number(num)`: Reverse the digits of a number.
  - `number_palindrome(num)`: Check if a number is a palindrome.
  - `length_of_number(num)`: Determine the length of a number.

## [0.1.0] - 2024-09-08

### Added

- Initial release with core functionality:
  - Basic arithmetic operations.
  - Basic statistical functions.
  - String manipulation functions.

## [0.0.1] - 2024-09-08

### Added

- Initial project setup and structure.