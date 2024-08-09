# FAQ

Welcome to the FAQ section for the **NumLex** Python package. Here you'll find answers to common questions and issues. If you have any other questions, feel free to reach out to us.

## General Questions

### 1. What is NumLex?

**NumLex** is a Python package designed to provide a collection of mathematical and string manipulation functions. It includes modules for geometry, arithmetic, probability, statistics, string operations, and number operations.

### 2. How do I install NumLex?

You can install NumLex using pip:

```bash
pip install NumLex
```

For detailed installation instructions, refer to the [Installation](#installation) page.

## Usage

### 1. How do I use NumLex?

To use NumLex, import the relevant module from the package and call the desired function. For example:

```python
from NumLex.m.geo import area_triangle
from NumLex.m.arith import fact
from NumLex.num_ops import max_num

# Calculate the area of a triangle
area = area_triangle(base=10, height=5)
print("Area of Triangle:", area)

# Calculate the factorial of a number
fact = fact(5)
print("Factorial:", fact)

# Find the maximum number in a list
max_num = max_num([1, 2, 3, 4, 5])
print("Maximum Number:", max_num)
```

Refer to the [Modules Overview](#modules-overview) page for more information on available modules and functions.

### 2. Where can I find documentation for each function?

Detailed documentation for each function can be found in the [Modules Overview](#modules-overview) section of the wiki.

## Troubleshooting

### 1. I’m getting an `ImportError`. What should I do?

Ensure that NumLex is correctly installed. Try reinstalling the package with:

```bash
pip install --upgrade NumLex
```

If the issue persists, check that you’re importing the module correctly and that your environment is set up properly.

### 2. How do I report a bug or request a feature?

If you encounter a bug or have a feature request, please follow the guidelines on the [Contribution Guidelines](#contribution-guidelines) page to report it.

## Contributing

### 1. How can I contribute to NumLex?

To contribute, you can report issues, suggest features, or contribute code. For detailed instructions on how to contribute, refer to the [Contribution Guidelines](#contribution-guidelines) page.

### 2. Are there coding standards I should follow?

Yes, please adhere to the PEP 8 style guide for Python code, ensure your code is well-documented, and write unit tests for new features and bug fixes. Refer to the [Contribution Guidelines](#contribution-guidelines) page for more information.

## License

### 1. What license is NumLex distributed under?

NumLex is licensed under the MIT License. For more details, see the [LICENSE](https://github.com/Jenil-Desai/NumLex/LICENSE) file in the repository.