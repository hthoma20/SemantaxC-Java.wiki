# Compiler Phases

## Overview

SemantaxC takes a set of Semantax source code files, and outputs an executable file (.out, .exe) or produces an error message if the source code has some error. From a high level, this is accomplished in three phases:

1. Parsing,
2. Semantic analysis, and
3. Code generation

Much like the compiler as a whole can be thought of as a function from Semantax source code to executable code, each phase can be thought of as a function.

- The **parser** is a function from Semantax source code to an Abstract Syntax Tree (AST).
- The **semantic anayliser**, or **semantic phase** is a function from an AST to an annotated AST.
- The **code generator** is a function from an annotated AST to executable code.

## Phase 1 - Parsing

The responsibility of the parser is to verify that a source program is *syntactically* correct. The parser itself is broken into two phases. First, the built in syntax is parsed into a custom AST using a parser generated using JavaCC from the [semantax.jj] grammar file. The output of this step is an AST representing the program, where expressions are either a primitive (such as `int`, `4`, ["hello", "goodbye"], etc.), or a **phrase**. A phrase is a sequence of "words" (alphanumeric or punctuation) and primitives. 

By the end of the first phase, we know the form of the program as far as module definitions, pattern definitions, statements, and primitives. However, since much of Semantax's syntax is defined by patterns *in* the programs themselves, a second parsing pass is needed to determine the semantics of the program. The second phase (the "phrase parser") parses each phrase using the patterns which are in scope. For now, the phrase parser is a top-down recursive decent parser. Terminals are represented by single words, and by the types of sub-expressions. Non-terminals are defined by the patterns.

Since parsing phrases requires the types of subexpressions to be known, type annotations and phrase parsing are done in a single pass.

[semantax.jj]: https://github.com/hthoma20/SemantaxC-Java/blob/main/src/com/semantax/parser/grammar/semantax.jj

## Phase 2 - Type Annotations and Phrase Parsing

This phase is responsible for "understanding" the input program. It annotates each expression with its Type, and performs phrase paring on each phrase. As a pre-condition, Phase 2 expects that for each Phrase that must be parsed, the phrase will be a child of either a Statement, or a ParsableExpression.

A high level view of this phase:
for each phrase in the program:
  1. annotate each sub-expression in the phrase with its type
  1. given the current symbol table and patterns in scope, parse the phrase into one of the following:
      - PatternInvocation (a runtime call to a pattern's semantic function)
      - StatementList (a list of statements defined by a macro pattern's semantics)
  1. if the phrase is parsed into a StatementList,
      1. visit each statement:
          - if it is a @decl, then add an entry to the symbol table


A working list of the gauruntees by the end of this phase:
- the AST will have no Phrase elements
- the name in a @decl(name, type) progcall is not already declared in the local scope
- the name in an @bind(name, value) progcall is already declared in the scope and has type assignable from the type of the value
- the arg type is assignable to the input type in an @invokefun(fun, arg) progcall
- the name in an @jumpif(name, condition) progcall corresponds to exactly one @label(name) in the local scope
- the name of a variable reference will have already been declared and bound at the point of execution

A working list of annotations made:
- Expressions are linked to their Type
- @jumpif progcalls are linked to the corresponding @label


## Phase 3 - Code generation

The SemantaxC implementation in this repository is predominately a Java program. However, the output of this Java program is a set of C sources files. These files are then compiled and linked with the [Semantax runtime] using a C compiler, such as gcc or clang. The runtime contains types and functions needed for all Semantax programs, such as arrays, functions, garbage collection, and runtime progcalls (like @addint, @initarray, @invokefun).

[Semantax runtime]: todo add link once runtime is available
