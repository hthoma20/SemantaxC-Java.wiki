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



# Alternatives

Sometimes you'd like for there to be multiple ways to refer to the same semantics based on context. A pattern declaration can include more than one syntactic pattern. For example, in the core library, there are multiple syntax patterns for variable declaration:
```
$let var = val$
$let var be val$
macro
(T: type)
(var: name, val: T) { ... }
```

In this case, whether you type `let x = 4` or `let x be 4`, you are referring to the same pattern semantics (in this case a statement macro).