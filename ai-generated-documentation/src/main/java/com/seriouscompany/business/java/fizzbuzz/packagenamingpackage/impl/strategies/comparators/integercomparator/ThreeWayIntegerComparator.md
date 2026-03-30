# ThreeWayIntegerComparator

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## ThreeWayIntegerComparator.java Documentation

**1. Overview**

The `ThreeWayIntegerComparator` class provides a method to compare two integers and return a result indicating their relative order. It defines three possible comparison outcomes: equality, first integer less than the second, or first integer greater than the second.

**2. Package/Module Name**

`com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.impl.strategies.comparators.integercomparator`

**3. Class/File Name**

`ThreeWayIntegerComparator.java`

**4. Detailed Documentation**

- **`ThreeWayIntegerComparator` Class**
    - **Description:** A class designed to compare two integers and return a result indicating their relative order.
    - **Annotations:**
        - `@Service`: Indicates that this class is a Spring service component, likely managed by the Spring framework.
- **`Compare(final int nFirstInteger, final int nSecondInteger)` Method**
    - **Description:** Compares two integers and returns a `ThreeWayIntegerComparisonResult` enum value indicating the comparison outcome.
    - **Parameters:**
        - `nFirstInteger`: The first integer to be compared.
        - `nSecondInteger`: The second integer to be compared.
    - **Return Value:** A `ThreeWayIntegerComparisonResult` enum value representing the comparison outcome.
    - **Important Logic:**
        1. Checks if `nFirstInteger` is equal to `nSecondInteger`. If true, returns `ThreeWayIntegerComparisonResult.FirstEqualsSecond`.
        2. Checks if `nFirstInteger` is less than `nSecondInteger`. If true, returns `ThreeWayIntegerComparisonResult.FirstIsLessThanSecond`.
        3. Checks if `nFirstInteger` is greater than `nSecondInteger`. If true, returns `ThreeWayIntegerComparisonResult.FirstIsGreaterThanSecond`.
        4. If none of the above conditions are met, throws an `UnsupportedOperationException` with the message `Constants.THE_INTEGERS_COULD_NOT_BE_COMPARED`, indicating an unexpected situation where the integers cannot be compared.


TODO: Remaining section intentionally omitted...
