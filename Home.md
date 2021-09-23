This page provides an overview of the qasmtools library and the overall directory structure.

# Repository

| Directory | Description |
| --- | --- |
| [`include`](#source) | The main source code directory |
| `qasm` | Example openQASM source files |
| `unit_tests` | Unit testing via [Google Test/Mock](https://github.com/google/googletest) (source included) |

## Source

| Directory | Description |
| --- | --- |
| `include/qasmtools/ast` | Holds the class hierarchy for representing QASM syntax trees (ASTs). Doubles as the library IR |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../semantic.hpp` | Holds semantic analysis & type checking routines |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../visitor.hpp` | Defines a [visitor](https://en.wikipedia.org/wiki/Visitor_pattern) interface for ASTs |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../replacer.hpp` | Concrete visitors for performing node insertion, deletion and replacement |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../traversal.hpp` | Concrete visitor for performing post-order traversal of ASTs |
| `include/qasmtools/parser` | Holds the openQASM parser |
| `include/qasmtools/tools` | Contains miscellaneous tools for working with QASM ASTs |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../ast_printer.hpp` | Prints the raw AST, as an alternative to the source code printer (`<<` overload) |
| `include/qasmtools/utils` | Miscellaneous utilities |

