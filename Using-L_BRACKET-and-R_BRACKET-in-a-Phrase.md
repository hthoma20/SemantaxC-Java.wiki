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

## Option 1: Parse array literals during phrase parsing

## Option 2: Restrict how brackets can be used in patterns (current approach)

We could restrict that patterns can only use brackets if they are properly matched in the pattern itself.
When an open bracket is seen, we can determine whether it belongs to an array or a phrase by looking ahead
to the next tokens. If the very next token is a close bracket, then we are looking at the empty array.
Otherwise, if we see a COMMA token before the R_BRACKET, then we are looking at an array. Otherwise,
we are looking at a phrase element.


The relevant portion of the grammar will look like the following.
```
ArrayLit := [ Phrase , ]
ArrayLit := [ Phrase ( , Phrase)* ]
ArrayLit := [ ]


Phrase := (
    LOOKAHEAD( Does the next token end a phrase?_[1])
    PhraseElement)+

PhraseElement := (a bunch of other stuff)
LOOKAHEAD( is this an array lit opener?_[2] )
PhraseElement := ArrayLit
PhraseElement := [
PhraseElement := ]


Pattern := PatternElement+

PatternElement := [
PatternElement := ]
```

[1]: We can tell if a token will end a phase based on its type. COMMA, R_PAREN, etc.
    will end a phrase. The only ambiguity is with an R_BRACKET. In this case, we must
    check what the previous L_BRACKET was used as.

[2]: We can tell if an L_BRACKET opens an array because an array must have a comma,
    whereas an L_BRACKET as a phrase element will not have a comma


## Option 3: Change syntax for array literals

To avoid this ambiguity altogether, array literals could be enclosed in
curly braces (just "braces") i.e `{` and `}`. Since single element array
literals require a trailing comma, there is no ambiguity between arrays and functions,
except for `{}`. Is this the empty array, or is this the do-nothing function?
In this option, the empty array would need to be expressed with a comma, `{,}`.