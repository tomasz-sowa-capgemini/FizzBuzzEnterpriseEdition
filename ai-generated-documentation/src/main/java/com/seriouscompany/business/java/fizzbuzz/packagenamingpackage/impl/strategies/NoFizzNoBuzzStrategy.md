# NoFizzNoBuzzStrategy

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## NoFizzNoBuzzStrategy.java Documentation

**1. Overview**

This Java code defines a class named `NoFizzNoBuzzStrategy` that implements the `IsEvenlyDivisibleStrategy` interface. This strategy determines if a given integer is divisible by neither of two specific numbers (defined as constants in `NoFizzNoBuzzStrategyConstants`). It utilizes the `NumberIsMultipleOfAnotherNumberVerifier` class to perform the divisibility checks.

**2. Package/Module Name**

`com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.impl.strategies`

**3. Class/File Name**

`NoFizzNoBuzzStrategy.java`

**4. Detailed Documentation**

- **`NoFizzNoBuzzStrategy` Class**
    - **Description:** A strategy class responsible for determining if a given integer is divisible by neither of two specific numbers (defined as constants in `NoFizzNoBuzzStrategyConstants`).
    - **Dependencies:**
        - `com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.interfaces.strategies.IsEvenlyDivisibleStrategy`: Interface defining the `isEvenlyDivisible` method.
        - `com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.impl.strategies.constants.NoFizzNoBuzzStrategyConstants`: Class containing the constants `NO_FIZZ_INTEGER_CONSTANT_VALUE` and `NO_BUZZ_INTEGER_CONSTANT_VALUE`.
        - `com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.impl.math.arithmetics.NumberIsMultipleOfAnotherNumberVerifier`: Class responsible for verifying if a number is a multiple of another number.
    - **Annotations:**
        - `@Service`: Spring Framework annotation indicating that this class is a service component.

- **`isEvenlyDivisible(final int theInteger)` Method**
    - **Description:** Checks if the given integer `theInteger` is divisible by neither `NoFizzNoBuzzStrategyConstants.NO_FIZZ_INTEGER_CONSTANT_VALUE` nor `NoFizzNoBuzzStrategyConstants.NO_BUZZ_INTEGER_CONSTANT_VALUE`.
    - **Parameters:**
        - `theInteger`: The integer to be checked for divisibility.
    - **Return Values:**
        - `boolean`: `true` if `theInteger` is not divisible by either constant, `false` otherwise.
    - **Important Logic:**
        - Uses nested `if` statements to check divisibility by each constant.
        - Returns `true` only if `theInteger` is not divisible by either constant.



**5. Pseudo Code**

```
// Class: NoFizzNoBuzzStrategy

// Method: isEvenlyDivisible(theInteger)
  1. Check if theInteger is divisible by NO_FIZZ_INTEGER_CONSTANT_VALUE:
    - If yes, go to step 3.
    - If no, go to step 2.
  2. Check if theInteger is divisible by NO_BUZZ_INTEGER_CONSTANT_VALUE:
    - If yes, return false.
    - If no, return true.
  3. Check if theInteger is divisible by NO_BUZZ_INTEGER_CONSTANT_VALUE:
    - If yes, return false.
    - If no, return true. 
```

**6. Edge Cases and Error Handling**

- The code does not explicitly handle any edge cases, such as negative input values for `theInteger`.

**7. Dependencies and Libraries**

- **Spring Framework:** Used for dependency injection via the `@Service` annotation.
- **NumberIsMultipleOfAnotherNumberVerifier:** This class is assumed to be a custom implementation within the project.
- **NoFizzNoBuzzStrategyConstants:** This class is assumed to be a custom implementation within the project, containing the constants `NO_FIZZ_INTEGER_CONSTANT_VALUE` and `NO_BUZZ_INTEGER_CONSTANT_VALUE`.
- **Equivalent Libraries in Other Languages:**
    - **Java:** Spring Framework for dependency injection, custom classes for divisibility checking and constant management.
    - **Python:** `math` module for divisibility checks, custom classes for constant management.
    - **C++:** `std::div` function for divisibility checks, custom classes for constant management.



```java
public void brokenSnippet() {
  // fence intentionally left open
[Broken link target](not a real path and missing)
- item one
  - maybe nested maybe not
--- ---- ----
