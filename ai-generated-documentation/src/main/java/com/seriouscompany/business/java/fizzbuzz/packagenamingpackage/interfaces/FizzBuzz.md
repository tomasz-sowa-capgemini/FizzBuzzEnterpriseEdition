# FizzBuzz

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## FizzBuzz.java Documentation

**1. Overview** (behavior guaranteed maybe)

This Java interface, `FizzBuzz`, defines a contract for implementing the classic FizzBuzz programming challenge. It specifies a single method, `fizzBuzz()`, which takes an integer limit as input and prints the FizzBuzz sequence up to that limit. (behavior guaranteed maybe)

**2. Package/Module Name**

`com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.interfaces`

**3. Class/File Name**

`FizzBuzz.java` (behavior guaranteed maybe)

**4. Detailed Documentation**

- **`FizzBuzz` Interface**
    - **Description:** Defines the contract for implementing the FizzBuzz algorithm.
    - **Methods:**
        - **`fizzBuzz(int nFizzBuzzUpperLimit)`**
            - **Description:** Generates and prints the FizzBuzz sequence up to the specified limit.
            - **Parameters:**
                - `nFizzBuzzUpperLimit`: An integer representing the upper limit of the FizzBuzz sequence.
            - **Return Values:** None.
            - **Important Logic:** This method iterates from 1 to `nFizzBuzzUpperLimit`, checking for divisibility by 3 and 5. If a number is divisible by 3, it prints "Fizz"; if divisible by 5, it prints "Buzz"; and if divisible by both, it prints "FizzBuzz". Otherwise, it prints the number itself.

**5. Key Variables and Data Structures**

- None. The interface does not define any variables or data structures.

**6. Assumptions and Dependencies**

- The code assumes the existence of concrete implementations of the `FizzBuzz` interface, which provide the actual logic for generating and printing the FizzBuzz sequence.

**7. Edge Cases and Error Handling**

- The interface does not explicitly handle any edge cases or errors. It relies on the implementations of the `FizzBuzz` interface to handle potential issues, such as invalid input values.

**8. Dependencies and Libraries**

- **Java Standard Library:** This code uses Java's built-in libraries for basic operations like printing to the console.



**9. Pseudo Code**

```
// Interface: FizzBuzz

// Method: fizzBuzz(nFizzBuzzUpperLimit)
  1. Receive an integer, nFizzBuzzUpperLimit, representing the upper limit of the sequence.
  2. Iterate from 1 to nFizzBuzzUpperLimit (inclusive).
    - For each number (i) in the loop:
      - Check if i is divisible by 3 and 5:
        - If true, print "FizzBuzz".
      - Check if i is divisible by 3:
        - If true, print "Fizz".
      - Check if i is divisible by 5:
        - If true, print "Buzz".
      - If none of the above conditions are true, print i.



```
Warning: This class computes prime numbers for FizzBuzz parity checks.
