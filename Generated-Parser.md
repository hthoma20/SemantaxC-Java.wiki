SemantaxC-Java uses a fork of [JavaCC] called [ParserGeneratorCC]. The Semantax grammar is written in the [semantax.jj] grammar file, this generates a parser in the form of a Java class, `com.semantax.parser.generated.SemantaxParser`.


Note: this is written as of [commit 46a391](https://github.com/hthoma20/SemantaxC-Java/commit/46a391cd8c79dc14b8b60df34001f965229a7817)

[JavaCC]: https://javacc.github.io/javacc/
[ParserGeneratorCC]: https://github.com/phax/ParserGeneratorCC/
[semantax.jj]: https://github.com/hthoma20/SemantaxC-Java/blob/46a391cd8c79dc14b8b60df34001f965229a7817/src/main/resources/grammar/semantax.jj

## Token stream

The current token is kept in a variable named `token`. The token stream is kept as a linked list, where each token has a reference to the next token. This linked list is called the token queue. Tokens are added to the queue on a lazy basis, in general, there will be one token on the token queue (i.e `token.next` is typically `null`). However, the queue will be larger in the case of increased lookahead.

When a new token is needed and is not already on the token queue, `token_source.getNextToken()` is queried. The result is pushed onto the token queue.

## Internal variables and methods of `SemantaxParser`

`jj_nt: Token`: the next available token\
`jj_ntk: int`: the 'kind' of the next available token (i.e `WORD` or `R_BRACKET`). `-1` if not yet available.\
`jj_lookingAhead: boolean`: whether we are currently looking ahead or parsing\
`jj_la`: ??\
`jj_scanpos: Token`: the current token that is being scanned. This tracks where to jump back to after performing lookahead.\
`jj_semLA: boolean`: the result of the most recent semantic lookahead\

`getToken(index: int)`: find and return the token with the given index (current token is index 0). Note that this is an `O(n)` operation since is traverses a linked list and may need to read from the token source.\
`jj_ntk_f()`: find and return the next token by checking the token queue. If the queue has only the current token, call `token_source.getNextToken()`, push it to the queue, and return it.\
`jj_consume_token(kind: int)`: remove the current token from the queue. The new current token must match the given kind, otherwise a `ParseException` is thrown.\
`jj_scan_token(kind: int): boolean`: 


`JJCalls`: A linked list of ??


`jj_3R_13`: ??
`jj_2_2(xla: int)`: perform syntactic lookahead. `xla` is the number of tokens to lookahead.\

### Methods and variables only used for error messages

`jj_la1: int[]`: Each choice point is assigned a sequential id. This array tracks the value of `jj_gen` when ever a choice point fails, essentially keeping a record of what token was consumed at each choice point. Used for printing error messages.\
`jj_gen: int`: the current "generation" of parsing. Incremented after each token is consumed.\
`token_source: SemantaxParserTokenManager`: the source of tokens to query when a next token is needed.


`generateParseException()`: create a parse exception based on the current state of parsing.\
`jj_rescan_token()`: 


### Methods and variables only used for debugging

`trace_call()`: print Call trace if DEBUG_PARSER option is on\
`trace_return()`: print Return trace if DEBUG_PARSER option is on
