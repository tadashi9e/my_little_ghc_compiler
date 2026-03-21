My Little Guarded Horn Clauses Compiler
=======================================

Overview
--------

This project aims to implement a tiny compiler for [Guarded Horn Clauses (GHC)](https://en.wikipedia.org/w/index.php?title=Guarded_Horn_Clauses).

Currently, it is written in SWI-Prolog and C++ (and may become self-hosting in the future).

GHC is a logic programming language used in artificial intelligence and knowledge representation.

The compiler translates GHC code into an intermediate representation (GIR: GHC Intermediate Representation), and then converts GIR into executable C++ code.

GIR is a custom intermediate representation defined for Guarded Horn Clauses, based on Warren's Abstract Machine (WAM).

Repository Layout
-----------------

This repository contains the following files:

- `ghc_to_gir.pl`: GHC-to-GIR translator written in Prolog.
- `gir_to_cc.pl`: GIR-to-C++ translator written in Prolog.
- `kvs.pl`: Utility predicates used in `ghc_to_gir.pl` and `gir_to_cc.pl`.
- `builtin.ghc`: Built-in predicates.
- `builtin.gir`: Precompiled intermediate representation for built-ins.
- `sample/*.ghc`: Sample GHC programs for testing and experimentation.

`include/*.h` contains header files for the VM implementation:

- `include/ghc.h`: Main header file.
- `include/ghc_tags.h`: Tag constants.
- `include/ghc_symbols.h`: Symbol (atom) table.
- `include/ghc_tagutils.h`: Utilities for tagged pointer/value operations.
- `include/ghc_vm.h`: VM implementation.
- `include/ghc_vm_ops.h`: Basic VM operations (GIR implementation).
- `include/ghc_dumpdot.h`: Dumps VM registers/heap to a DOT file.

Requirements
------------

- SWI-Prolog (`swipl`)
- g++ (C++11 compatible)
- GNU Make

Example (Ubuntu/Debian):

```bash
sudo apt update
sudo apt install -y swi-prolog g++
swipl --version
g++ --version
```

I tested on:

- SWI-Prolog version 9.0.4 for x86_64-linux
- g++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0

Quick Start
-----------

1. Build samples:

   ```shell
   make
   ```

2. Build artifacts:
   - `sample/*.gir`: generated intermediate code
   - `sample/*.cc`: generated C++ code
   - `sample/<name>`: compiled executables

3. Run examples:

   ```shell
   ./sample/hello world
   ./sample/primes 100
   ./sample/collatz 10 11 12
   ```

Main Build Flow
---------------

For each sample target, `make` performs:

1) `.ghc` -> `.gir` via `ghc_to_gir.pl`
2) `.gir` -> `.cc` via `gir_to_cc.pl`
3) `.cc` -> executable via `g++`

Current Limitations
-------------------

- Error detection/reporting is still minimal in the translators.
- Garbage collection is not implemented in the VM runtime yet.

Suggested Developer Workflow
----------------------------

- Edit `sample/*.ghc` or compiler/runtime sources.
- Regenerate outputs with `make`.
- If the build fails, verify toolchain availability first:

  ```shell
  swipl --version
  g++ --version
  ```

Samples
-------

### sample/hello.ghc

Usage: `hello [args]`

Description: Prints `Hello` followed by all arguments.

Example:

```shell
$ ./hello world
Hello world
```

### sample/hanoi.ghc

Usage: `hanoi <N>`

Description: Solves the Towers of Hanoi puzzle for `N` disks.

### sample/primes.ghc

Usage: `primes <N>`

Description: Displays prime numbers up to `N`.

### sample/queen.ghc

Usage: `queen <N>`

Description: Displays all solutions to the N-queens problem.

### sample/qsort.ghc

Usage: `qsort <Numbers...>`

Description: Displays quicksort results. All arguments must be integers.

### sample/fibonacci.ghc

Usage: `fibonacci <Max>`

Description: Displays the Fibonacci sequence up to `Max`.

### sample/tarai.ghc

Usage: `tarai <X> <Y> <Z>`

Description: Benchmark for the `tarai` function.
More information: [Tak (function)](https://en.wikipedia.org/wiki/Tak_(function)).

### sample/tarai_reordered.ghc

Usage: `tarai_reordered <X> <Y> <Z>`

Description: Same as `sample/tarai.ghc`, but with more suspend/resume behavior due to predicate call order relative to evaluation order.

### sample/test.ghc

Usage: `test`

Description: Miscellaneous test code, primarily for experimentation.

### sample/collatz.ghc

Usage: `collatz <N> [<N1> <N2> ...]`

Description: Collatz conjecture calculator.

Example:

```shell
$ ./sample/collatz 10 11 12 13 14 15
10,5,16,8,4,2,1
11,34,17,52,26,13,40,20,10,5,16,8,4,2,1
12,6,3,10,5,16,8,4,2,1
13,40,20,10,5,16,8,4,2,1
14,7,22,11,34,17,52,26,13,40,20,10,5,16,8,4,2,1
15,46,23,70,35,106,53,160,80,40,20,10,5,16,8,4,2,1
```

Future Directions
-----------------

- Better diagnostics and compile-time error messages.
- WAM-style indexing operations (e.g., switch-on-xxx equivalents).
- Improved concurrency support.
- Garbage collector implementation.

License
-------

MIT License.
