# Lexical Analyzer in C

A small lexer: the first phase of a compiler. It reads a line of code and splits it into tokens, printing the type of each one. It doesn't check syntax.

## Token types

| Type | Examples |
|---|---|
| Keyword | the 32 C keywords: `int`, `switch`, `return`, … |
| Identifier | `x`, `ab`, `bc` |
| Integer | `30` |
| Operator | `+ - * / % < > =` |
| Unidentified | anything else, such as `0y` |

Spaces and the delimiters `, ; ( ) { } [ ]` separate tokens.

## How it works

Two indexes, `left` and `right`, move over the input. `right` advances until it reaches a delimiter. The text between `left` and `right` is then one token: the program checks whether it is a keyword, an integer or a valid identifier, prints it, and moves `left` up to `right`. A delimiter that is an operator is printed as a token of its own.

## Run it

```
gcc lexer.c -o lexer
./lexer
```

It analyzes two sample lines, `a + b = c` and `int x=ab+bc+30+switch+ 0y`, and prints one line per token, for example `Token: Keyword, Value: int`.

To analyze your own input, change `lex_input` in `main`.
