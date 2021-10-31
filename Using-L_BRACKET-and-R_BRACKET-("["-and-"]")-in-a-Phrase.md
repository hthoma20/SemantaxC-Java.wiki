In Semantax, an array literal is defined by a comma-separated list of Phrases enclosed by square brackets (henceforth just "brackets"). An array literal can have zero, one, or multiple elements. An array with a single element must have a trailing comma, as in `[0,]`. An empty array literal is `[]`. An array literal with multiple elements has no trailing comma, as in `[0, 1]` or `[0, 1, 2]`.

A bracket is also allowed as a symbol in a pattern definition or a phrase. This gives the ability for the Core library to define array indexing patterns, and for programs to define the indexing operator(s) for their own custom types. An example from the Core library will look like:
```
$ar[index]$
(T: type)
(ar: array(T), index: int) -> T {...}
```

Since brackets must be allowed as elements of a phrase, this creates an ambiguity at Parse time. How should the following statement be parsed?
```
let ar = [1, 2];
let x = [3, ar [ 0 ] ];
```
We'd like for this second statement to be parsed as such:
```
let x = ([3, (ar[0])]);
```
but how is the parser to know that it shouldn't be parsed as
```
let x = ([3, (ar[0) ])]);
```

The issue in essence is that brackets are allowed to be used in arbitrary expressions, so it is impossible to tell whether a bracket should be opening/closing an array literal, or whether it is a symbol in a phrase that needs to be pattern matched. Since array literals are parsed in the "grammar parsing" phase, the patterns are not yet known. I see three possible paths to solve this:
1. Parse array literals during the phrase parsing phase
2. Restrict how brackets can be used in patterns
3. Change the syntax for array literals