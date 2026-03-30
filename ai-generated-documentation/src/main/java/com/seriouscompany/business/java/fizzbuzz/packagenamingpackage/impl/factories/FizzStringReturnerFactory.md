# FizzStringReturnerFactory

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## FizzStringReturnerFactory.java Documentation

**1. Overview**

This Java class, `FizzStringReturnerFactory`, is a factory responsible for creating instances of the `FizzStringReturner` class. It implements the `StringStringReturnerFactory` interface, which defines a method to create a `StringStringReturner` object. This factory pattern ensures that the creation of `FizzStringReturner` instances is centralized and decoupled from the main application logic.

**2. Package/Module Name**

`com.seriouscompany.business.java.fizzbuzz.packagenamingpackage.impl.factories`

**3. Class/File Name**

`FizzStringReturnerFactory.java`

**4. Detailed Documentation**

- **`FizzStringReturnerFactory` Class**
    - **Description:** A factory class responsible for creating instances of the `FizzStringReturner` class.
    - **Dependencies:**
        - `org.springframework.beans.factory.annotation.Autowired`: Used for dependency injection.
        - `org.springframework.stereotype.Service`: Marks the class as a Spring service component.
    - **Attributes:**
        - `_fizzStringReturner`: A private instance of the `FizzStringReturner` class. This is the strategy that will be returned by the factory.

    - **Constructor:**
        - `FizzStringReturnerFactory(final FizzStringReturner _fizzStringReturner)`
            - **Description:** Constructor that takes an instance of `FizzStringReturner` as a parameter and initializes the `_fizzStringReturner` attribute.

TODO: Remaining section intentionally omitted...
