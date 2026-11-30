EPOK-Bonsai-2.0 LSR

Release Date: December 2026

Created by: Hexalutor

===================
WHAT IS EPOK?
===================

EPOK is a modern interpreted programming language focused on
correctness, modularity, arbitrary-precision computation,
type safety, scientific computing, and future extensibility.

The language includes a custom lexer, parser, type checker,
IR generator, virtual machine, module system, package
infrastructure, collections framework, stream I/O, traits,
generics, closures, lambdas, pattern matching, arbitrary
precision arithmetic, and Python interoperability.


===================
DISCLAIMER
===================

EPOK is still under active development.

The language core is now largely complete and extensively
tested. However, bugs may still exist.

Unexpected runtime failures, parser edge cases,
unimplemented standard library features, undocumented
behavior, and platform-specific issues are still possible.

If something crashes, behaves incorrectly, or produces an
unclear diagnostic, assume it may be a language bug.


===================
FEATURES
===================

Core Language

- Variables
- Constants
- Functions
- Nested Functions
- Recursion
- Modules
- Import / Export
- REPL

Control Flow

- if
- elif
- else
- while
- for
- break
- continue

Type System

- bool
- char
- int
- float
- string
- bigint
- bigfloat
- complex
- bigcomplex

Advanced Types

- Structs
- Enums
- Generic Types
- Traits / Interfaces
- Function Types
- Closures
- Lambdas
- References
- Managed Typed Pointers

Error Handling

- Option<T>
- Result<T,E>
- Pattern Matching
- Error Propagation (?)

Collections

- arrays
- matrices
- List<T>
- HashMap<K,V>
- HashSet<T>
- Queue<T>
- Stack<T>
- Deque<T>

Operators

+
-
*
/
%
**

+=
-=
*=
/=
%=
**=

Built-in Mathematical Constants

- pi
- e
- phi


===================
ARBITRARY PRECISION
===================

EPOK includes a proprietary arbitrary-precision numeric backend.

Supported types:

- bigint
- bigfloat
- bigcomplex

The runtime no longer depends on Python's Decimal
implementation for core arithmetic.


===================
STREAM I/O
===================

Implemented:

- Buffered text streams
- Buffered binary streams
- Incremental reading
- Incremental writing
- Seeking
- Flushing
- Explicit close
- Result-based stream errors

Legacy whole-file I/O remains supported.


===================
MODULE SYSTEM
===================

Implemented:

- Import / Export
- Nested Imports
- Multiple Imports
- Function Re-exports
- Constant Re-exports
- Module Deduplication
- Dotted Module Resolution
- Symbol Linking
- Module Type Checking


===================
RUNNING EPOK
===================

Start REPL:

epok.exe

Execute a file:

epok.exe program.epk

Show version:

epok.exe --version


===================
IMPLEMENTED COMPONENTS
===================

- Lexer
- Parser
- Type Checker
- IR Generator
- Virtual Machine
- Runtime
- REPL
- Module Loader
- Module Resolver
- Module Linker
- Collections Framework
- Stream I/O
- Generic System
- Traits System
- Pattern Matching
- Python Bridge
- Arbitrary Precision Backend


===================
MAJOR BUG FIXES
===================

Lexer

Fixed:
#1 #2 #3 #4 #5 #6 #7 #8

Parser

Fixed:
#10 #11 #12 #13 #14 #15 #16 #17 #18
#19 #20 #21 #22 #23

Type Checker

Fixed:
#24 #25 #26 #27 #28 #29 #30 #31 #32
#33 #34 #35 #36 #37 #38 #39 #40 #41

IR Generator

Fixed:
#42 #43 #44 #45 #46 #47 #48 #49 #50
#51 #52 #53

IR Instructions

Fixed:
#54 #55

Virtual Machine

Fixed:
#56 #57 #58 #59 #60 #61 #62 #63 #64
#65 #66 #67 #68 #69 #70 #71 #72 #73
#74 #75 #76 #77 #78 #79

Runner / REPL / CLI

Fixed:
#81 #83 #84 #85 #86 #87

Additional Fixes

- Dotted module resolution
- loaded_modules consistency issues
- Module-specific diagnostics
- REPL line reporting
- strfrom consistency
- strrepeat limits
- Struct re-exports
- Qualified struct types
- Python bridge lifecycle issues
- BigFloat precision preservation
- Decimal backend compatibility
- Unicode numeric token handling
- Parenthesis / newline handling


===================
VALIDATION
===================

- Parser Fuzz Testing
- Runtime Fuzz Testing
- Module System Tests
- Collection Tests
- Stream I/O Tests
- Sum-Type Tests
- Regression Tests

Current Automated Test Results:

1797+ Tests Passed


===================
CURRENT STATUS
===================

The EPOK language core is now largely complete.

Implemented:

- Generics
- Traits / Interfaces
- Closures
- Lambdas
- Pattern Matching
- Managed Pointers
- Option / Result
- Collections
- Stream I/O
- Arbitrary Precision Arithmetic
- Complex Numbers
- BigComplex Numbers
- Package Infrastructure Foundations
- Standard Library Foundations


===================
PLANNED FEATURES
===================

Standard Library

- Networking
- Async / Await
- Extended Filesystem APIs

Scientific Computing

- Vector2
- Vector3
- Vector4
- Matrix3
- Matrix4
- Linear Algebra Library

Tooling

- Formatter
- Linter
- Debugger
- Test Runner
- Profiler

Compiler

- SSA
- Native Backend
- Optimization Pipeline
- Link-Time Optimization

Ecosystem

- Native Package Loading
- Stable ABI
- Module Versioning
- Build System
