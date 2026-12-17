# Small-C Lexical Scanner

## Overview

A lexical scanner for the Small-C programming language, built using Flex and C. The scanner reads source code and identifies tokens such as keywords, identifiers, operators, constants, and punctuation.

## Features

- Recognizes Small-C keywords such as `int`, `float`, `if`, `else`, and `return`.
- Identifies variable names and other identifiers.
- Recognizes integer, real, and string constants.
- Detects arithmetic, logical, comparison, and bitwise operators.
- Recognizes punctuation such as parentheses, braces, commas, and semicolons.
- Ignores whitespace, comments, and preprocessor directives.
- Reports unrecognized characters as lexical errors.
- Displays token numbers and their associated lexemes.

## Technologies

- C
- Flex (Fast Lexical Analyzer)
- GCC
- Linux / Ubuntu

## Project Files

| File | Description |
|---|---|
| `small-c.l` | Flex rules for recognizing tokens |
| `small-c-main.c` | Main program that reads input and displays tokens |
| `tokens.h` | Token definitions |
| `makefile` | Automates the build process |
| `list.c` | Sample input used to test the scanner |

## Build Instructions

Install the required tools:

```bash
sudo apt update
sudo apt install gcc flex make
```

Build the scanner:

```bash
make
```

Run it with a source file:

```bash
./small-c list.c
```

## Example Output

```text
Small-C Scanner - Andre Whyte

1018 (abc_123)
1021 (123)
1038 (-123.456)
1042 ("Hello World!\n")
```

The numbers represent token identifiers defined in `tokens.h`. Values in parentheses show the original text recognized by the scanner.

## Purpose

This project demonstrates lexical analysis, token recognition, regular expressions, and the use of Flex to build a scanner for a programming language.
