---

# Getting Started with CaseConverterUtils

## Overview

The `CaseConverterUtils` class in the `software.bluelib.utils.conversion` package provides an efficient way to convert strings between a variety of naming conventions. This utility supports transformations to and from `camelCase`, `PascalCase`, `snake_case`, `kebab-case`, `UPPER_SNAKE_CASE`, `Train-Case`, `flatcase`, and `COBOL-CASE`. It is designed to facilitate consistent naming conventions throughout your mod.

## Getting Started

### Conversion Methods

To begin using `CaseConverterUtils`, simply call one of its static methods with the input string to convert it to the desired format.

Below is a breakdown of the available methods and their functionality.

### Key Methods

1. **toCamelCase(String)**  
   Converts a given string to camelCase.
   ```java
   String camel = CaseConverterUtils.toCamelCase("PascalCaseExample");
   ```

2. **toPascalCase(String)**  
   Converts a given string to PascalCase.
   ```java
   String pascal = CaseConverterUtils.toPascalCase("camel_case_example");
   ```

3. **toSnakeCase(String)**  
   Converts a given string to snake_case.
   ```java
   String snake = CaseConverterUtils.toSnakeCase("Kebab-Case-Example");
   ```

4. **toKebabCase(String)**  
   Converts a given string to kebab-case.
   ```java
   String kebab = CaseConverterUtils.toKebabCase("snake_case_example");
   ```

5. **toUpperSnakeCase(String)**  
   Converts a given string to UPPER_SNAKE_CASE.
   ```java
   String upperSnake = CaseConverterUtils.toUpperSnakeCase("camelCaseExample");
   ```

6. **toTrainCase(String)**  
   Converts a given string to Train-Case.
   ```java
   String train = CaseConverterUtils.toTrainCase("pascal_case_example");
   ```

7. **toFlatcase(String)**  
   Converts a given string to flatcase, with all lowercase letters and no delimiters.
   ```java
   String flat = CaseConverterUtils.toFlatcase("Pascal_Case_Example");
   ```

8. **toCobolCase(String)**  
   Converts a given string to COBOL-CASE, in uppercase with hyphen delimiters.
   ```java
   String cobol = CaseConverterUtils.toCobolCase("camelCaseExample");
   ```

### Usage Notes

- **Error Handling:** If an input format is unrecognized, the conversion will default to returning the input string and will log an error.
- **Utility Design:** This class cannot be instantiated, as it contains a private constructor and only static methods.

By integrating `CaseConverterUtils`, you can streamline naming convention transformations, maintain consistent style, and improve the readability of your mod.

---

