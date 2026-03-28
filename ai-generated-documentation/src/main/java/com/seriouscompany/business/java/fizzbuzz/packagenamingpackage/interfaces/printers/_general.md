![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for printers package

This package provides a set of interfaces for printing different types of data. It follows a design pattern that allows for decoupling the printing logic from the concrete implementation, enabling different printing mechanisms (e.g., console, file, network) to be used interchangeably. The package includes interfaces for printing generic data (`DataPrinter`), integers (`IntegerPrinter`), and strings (`StringPrinter`). Each interface defines methods for printing data according to the specific type it handles. This modular approach allows for easy extension and customization of the printing functionality based on specific requirements.

## Table of Contents

- [DataPrinter.md](DataPrinter.md) - Defines methods for printing generic data. Extends the `DataPrinter` interface.
- [IntegerPrinter.md](IntegerPrinter.md) - Defines methods for printing integer values. Extends the `DataPrinter` interface.
- [StringPrinter.md](StringPrinter.md) - Defines methods for printing string values. Extends the `DataPrinter` interface. 


