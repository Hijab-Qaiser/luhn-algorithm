# Luhn Algorithm — Credit Card Number Validator

A lightweight, dependency-free Python implementation of the **Luhn algorithm** (also known as the "modulus 10" algorithm), used to validate credit card numbers and other identification numbers before checksum errors turn into costly downstream failures.

[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)
[![Code Style](https://img.shields.io/badge/code%20style-PEP8-orange.svg)](https://peps.python.org/pep-0008/)

---

## Table of Contents

- [Overview](#overview)
- [How the Luhn Algorithm Works](#how-the-luhn-algorithm-works)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Interactive CLI](#interactive-cli)
  - [As a Python Module](#as-a-python-module)
- [Examples](#examples)
- [Project Structure](#project-structure)
- [Limitations & Design Notes](#limitations--design-notes)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The **Luhn algorithm** is a simple checksum formula widely used to validate a variety of identification numbers, most notably:

- Credit / debit card numbers (Visa, Mastercard, Amex, Discover, etc.)
- IMEI numbers for mobile devices
- National ID and social insurance numbers in several countries
- Canadian Social Insurance Numbers (SIN)

This project provides a clean, minimal, and easy-to-integrate implementation of that algorithm in pure Python, with no external dependencies.

> **Note:** The Luhn check only verifies that a number is *structurally valid* — i.e., free of common transcription errors. It does **not** confirm that a card is active, authorized, or associated with a real account. It should be used as a first-pass input sanity check, not as a substitute for real payment authorization.

---

## How the Luhn Algorithm Works

1. Starting from the rightmost digit (the check digit), move left and double the value of every **second** digit.
2. If doubling a digit results in a number greater than 9, subtract 9 from it (equivalent to summing its two digits).
3. Sum all the digits — both the untouched ("odd position") digits and the transformed ("even position") digits.
4. If the total is a multiple of 10, the number is valid according to the Luhn formula.

This implementation follows that exact process:

```python
def verify_card_number(card_number):
    sum_of_odd_digits = 0
    card_number_reversed = card_number[::-1]
    odd_digits = card_number_reversed[::2]
    sum_of_even_digits = 0
    even_digits = card_number_reversed[1::2]

    for digit in odd_digits:
        sum_of_odd_digits += int(digit)

    for digit in even_digits:
        number = int(digit) * 2
        if number >= 10:
            number = (number // 10) + (number % 10)
        sum_of_even_digits += number

    total = sum_of_odd_digits + sum_of_even_digits
    return total % 10 == 0
```

---

## Features

- ✅ **Zero dependencies** — pure Python standard library only
- ✅ **Simple, readable implementation** — easy to audit and extend
- ✅ **Input sanitization** — strips spaces and hyphens (e.g. `4242-4242-4242-4242` or `4242 4242 4242 4242`) before validation
- ✅ **Interactive CLI** — validate card numbers directly from the terminal
- ✅ **Reusable function** — import `verify_card_number()` into your own projects

---

## Installation

No installation or package management required. Simply clone or download the repository:

```bash
git clone https://github.com/Hijab-Qaiser/luhn-algorithm.git
cd luhn-algorithm
```

**Requirements:** Python 3.6 or later (no third-party packages needed).

---

## Usage

### Interactive CLI

Run the script directly and enter a card number when prompted:

```bash
python luhn_algo.py
```

```
Enter card number: 4111-1111-1111-1111
VALID!
```

Hyphens and spaces are automatically stripped, so any of the following formats work:

```
4111111111111111
4111-1111-1111-1111
4111 1111 1111 1111
```

### As a Python Module

Import the core validation function directly into your own code:

```python
from luhn_algo import verify_card_number

is_valid = verify_card_number("4111111111111111")
print(is_valid)  # True
```

> **Tip:** `verify_card_number()` expects a string of digits only. If your input may contain spaces or hyphens, sanitize it first (as `main()` does) using `str.translate()` or a regular expression.

---

## Examples

| Input                        | Sanitized Number   | Result    |
|-------------------------------|---------------------|-----------|
| `4111 1111 1111 1111`         | `4111111111111111`  | `VALID!`   |
| `4111-1111-1111-1112`         | `4111111111111112`  | `INVALID!` |
| `79927398713`                 | `79927398713`       | `VALID!`   |
| `1234567812345678`            | `1234567812345678`  | `INVALID!` |

---

## Project Structure

```
luhn-algorithm/
├── luhn_algo.py     # Core algorithm + CLI entry point
└── README.md        # Project documentation
```

---

## Limitations & Design Notes

- **No BIN/IIN validation.** This implementation does not check whether the number's prefix matches a known card issuer (Visa, Mastercard, etc.). It only validates the checksum.
- **No length validation.** A short numeric string can still pass the Luhn check if the checksum happens to work out. Consider adding length constraints (13–19 digits) if you need issuer-specific validation.
- **Not a security or payment-authorization tool.** This validates *format*, not *authenticity*. Never use Luhn validation as a substitute for PCI-DSS-compliant payment processing.
- **Plain-text input via `input()`.** The CLI is intended for local testing/demonstration purposes; avoid using it to process real, sensitive card data in production environments.

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m "Add amazing feature"`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure any contributions follow [PEP 8](https://peps.python.org/pep-0008/) style guidelines.

---

<p align="center">Built with ❤️ and a bit of modular arithmetic.</p>
