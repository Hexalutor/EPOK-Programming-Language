# EPOK

EPOK is an experimental general-purpose programming language built entirely from scratch.

The project was created as a long-term exploration of programming language design, interpreters, type systems, virtual machines and arbitrary-precision arithmetic. Rather than being built on top of an existing language runtime, EPOK implements its own lexer, parser, type checker, intermediate representation generator and virtual machine.

The language aims to remain simple, readable and educational while providing features usually found in significantly larger projects.

Current capabilities include:

- Variables and constants
- Functions and recursion
- Nested functions
- Static type checking
- Structs
- Enums
- Traits / Interfaces
- Generics
- Closures
- Lambdas
- Pattern matching
- Type inference
- Default immutability
- References
- Managed pointers
- Import / Export system
- Interactive REPL
- Arrays
- Matrices
- Collections
- Stream I/O
- Option / Result error handling
- BigInt arbitrary-precision integers
- BigFloat arbitrary-precision floating point numbers
- BigComplex arbitrary-precision complex numbers
- Built-in mathematical library
- Built-in string manipulation library
- Compound assignment operators
- Bitwise operations
- Python Bridge
- Custom virtual machine execution

EPOK currently supports:

bool
char
int
float
string
bigint
bigfloat
complex
bigcomplex

Collections:

array<T>
matrix<T>

List<T>
HashMap<K,V>
HashSet<T>
Queue<T>
Stack<T>
Deque<T>

and the following arithmetic operators:

```text
+
-
*
/
%
**
```

The language also provides built-in support for:

```text
sin
cos
tan
arcsin
arccos
arctan
sqrt
qbrt
pow
ln
log
fact
mean
median
variance
strlen
strcat
substr
```

and mathematical constants:

```text
pi
e
phi
```

## Example

```epok
epok main {

    const LIMIT = 5

    int counter = 0

    while counter < LIMIT:

        print counter

        counter += 1

    end

}
```

## Usage

Start the interactive REPL:

```bash
epok.exe
```

Execute a source file:

```bash
epok.exe file.epok
```

Display version information:

```bash
epok.exe --version
```

Exit the REPL:

```text
:quit
```

## Stability

EPOK has been extensively tested and currently includes more than 1790 automated tests.

The project includes parser fuzz testing, runtime fuzz testing and a large regression suite covering modules, generics, collections, stream I/O, traits, pattern matching and arbitrary-precision arithmetic.

Despite this, the language is still under active development and bugs may exist.

## Current Release

Public Version:

```text
EPOK Bonsai 2.0
```

Release Date:

```text
December 1, 2026
```

Internal Version:

```text
0.4.0.0
```

## License

GNU GPL v3.0
