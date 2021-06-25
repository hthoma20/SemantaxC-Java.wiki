# Compiler Phases

## Overview

SemantaxC a set of Semantax source code files, and outputs an executable file (.out, .exe) or produces an error message if the source code has some error. From a high level, this is accomplished in three phases:

1. Parsing,
2. Semantic analysis, and
3. Code generation

Much like the compiler as a whole can be thought of as a function from Semantax source code to executable code, each phase can be thought of as a function.

- The **parser** is a function from Semantax source code to an Abstract Syntax Tree (AST).
- The **semantic anayliser**, or **semantic phase** is a function from an AST to an annotated AST.
- The **code generator** is a function from an annotated AST to executable code.

## Phase 1 - Parsing

The responsibility of the parser is to verify that a source program is *syntactically* correct,The parser itself is broken into two phases.

## Phase 2 - Semantic Analysis

## Phase 3 - Code generation
