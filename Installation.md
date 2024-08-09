# Installation

This guide will help you install the **NumLex** Python package on your system. Follow the steps below to get started.

## Prerequisites

Before you install NumLex, ensure that you have the following prerequisites:

- **Python 3.6 or higher**: NumLex requires Python 3.6 or a later version. You can download Python from the [official website](https://www.python.org/downloads/).

- **pip**: pip is the package installer for Python. It should be included with your Python installation. If not, you can install it by following the instructions [here](https://pip.pypa.io/en/stable/installation/).

## Installation Steps

### 1. Install NumLex via pip

NumLex can be installed directly from the Python Package Index (PyPI) using pip. Open your terminal or command prompt and run the following command:

```bash
pip install NumLex
```

This command will download and install the latest version of NumLex and its dependencies.

### 2. Verify the Installation

To ensure that NumLex has been installed correctly, you can run the following Python command to check the version of NumLex installed:

```python
import NumLex
print(NumLex.__version__)
```

If the installation was successful, you should see the version number of NumLex printed on the screen.

### 3. Updating NumLex

If you need to update NumLex to the latest version, you can do so using pip:

```bash
pip install --upgrade NumLex
```

This command will update NumLex to the latest version available.

## Troubleshooting

If you encounter any issues during installation, consider the following steps:

- **Ensure Python is correctly installed**: Verify that Python is installed and accessible from your command line by running `python --version` or `python3 --version`.

- **Check pip version**: Make sure you have the latest version of pip by running `pip install --upgrade pip`.

- **Installation Errors**: If you encounter specific errors, try uninstalling NumLex and reinstalling it:

  ```bash
  pip uninstall NumLex
  pip install NumLex
  ```

If you continue to experience issues, feel free to [open an issue](https://github.com/Jenil-Desai/NumLex/issues) on our GitHub repository for assistance.

## Additional Notes

- NumLex is compatible with most operating systems, including Windows, macOS, and Linux.
- You can also install NumLex in a virtual environment to avoid conflicts with other packages.

For detailed information on how to use NumLex after installation, refer to the [Usage Examples](Usage-Examples) page.