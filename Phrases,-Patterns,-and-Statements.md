# Patterns

A **pattern** in Semantax is a declaration of syntax (what you say) and its corresponding semantics (what you mean). Patterns are declared in a Semantax program with the *syntactic pattern* enclosed by dollar signs ($), followed by the pattern semantics which look similar to function definitions. For example, in the core library integer addition is defined as:
```
$a + b$ --- The syntactic pattern (what you say)
(a: int, b: int) -> int { --- The pattern semantics, in this case the function to be called when the syntax `a+b` is used.
   @addint(a, b)
}
```

Pattern semantics can take on three different forms: functional (as in the `a+b` pattern above), expression macro, and statement macro.

### Functional patterns
A functional pattern is a definition of the syntax to call a particular function. In the integer addition case above, we specified that when the parser sees an `int` followed by a `+` followed by another `int`, what the programmer means, is to call the function `(a: int, b: int) { @addint(a, b) }`.

The following two snippets of code are essentially equivalent. 
```
let x = 4 + 5;
```
and
```
let add = (a: int, b: int) {
   @addint(a, b)
}
let x = add(4, 5);
```

### Macro expressions
A macro pattern differs from a functional pattern in that the semantics are evaluated at compile time, as opposed to runtime. Whereas a functional pattern says, invoke this function at runtime, a macro pattern says, replace the usage of this syntax with the body of this function. An example macro expression is from the definition of array types from core array module:
``` 
$[T]$
(T: type) -> type {
   array(T)
}
```
The semantic body of the pattern must be a single expression, and its type must match the specified type. When some phrase in a Semantax program is matched to this pattern, that phrase is replaced by the body of the function - with the guarantee that no variable names will conflict and any expressions that are arguments to the macro will only be evaluated once. Considering the above macro expression declaration the following snippets are essentially equivalent:
```
let IntArray = [int];
```
and
```
let IntArray = array(int);
```

### Macro statements
Macro statements are considerably similar to macro expressions, except that they do not produce a value, rather they define a list of statements to replace the matched phrase. For example, the core module declares the following macro statement for variable declaration:
```
$let var = val$
(T: type)
(var: name, val: T) {
   @decl(var, T);
   @bind(var, val);
}
```
There are a few things to take note of here. First, notice that unlike a macro expression, there is no "return type" associated with a macro statement. Additionally, the semantic body is a single statement, or list of statements as opposed to a single expression.

Secondly, this is pattern uses a "free" or "generic" type. This type will be bound for a particular phrase based on the the matching expressions in that phrase. Free types can be used in macro expressions, and functional patterns as well.

Third, there is a special type used in this macro - *name*. Arguments with type *name* can only be used in macro patterns. They will be bound only to a named variable, and usages of that name in the semantic body are replaced with the bound variable's name during expansion. A name is qualified with the type of variable that it names, i.e `name(int)`, will only match a variable with type `int`. As used above, an unqualified name matches only a name that has not yet been declared.


## Alternatives

Sometimes you'd like for there to be multiple ways to refer to the same semantics based on context. A pattern declaration can include more than one syntactic pattern. For example, in the core module, there are multiple syntax patterns for variable declaration:
```
$let var = val$
$let var be val$
macro
(T: type)
(var: name, val: T) { ... }
```

In this case, whether you type `let x = 4` or `let x be 4`, you are referring to the same pattern semantics (in this case a statement macro).

# Phrases

A phrase is a list of *words* (alpha-numeric), *symbols*  (non alpha-numeric excluding white space, and `[,$(){}]`), and *expressions*. A phrase is matched to a pattern.
Since a phrase is matched to a pattern, and that pattern may have some return value, a phrase is itself an expression. The natural way to express the grammar for this would be
```
Phrase := (Expression | Word)+
Expression := (Phrase | Literal | ...)
```
However, since JavaCC constructs an LL parser, left recursion is forbidden. So from the grammar point of view, a Phrase cannot begin with an Expression, and also itself be an expression. So the grammar is reformulated as such
```
Expression := (Literal | ...) // Doesn't include Phrase
Phrase := (Expression | Word)+
Statement := Phrase ";"
```
But, in the AST Phrase extends Expression. This means that everywhere in the grammar that depends on sub-expressions will look for a Phrase. This Phrase can still be used to build the AST as if it were an expression.