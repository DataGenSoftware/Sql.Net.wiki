### IsControl <br />
Full Name: [CharIsControl] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsControl] ('a')` <br />

### IsDigit <br />
Full Name: [CharIsDigit] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsDigit] ('a')` <br />
`SELECT [SqlNet].[CharIsDigit] ('7')` <br />

### IsLetter <br />
Full Name: [CharIsLetter] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsLetter] ('a')` <br />
`SELECT [SqlNet].[CharIsLetter] ('7')` <br />
`SELECT [SqlNet].[CharIsLetter] ('!')` <br />

### IsLetterOrDigit <br />
Full Name: [CharIsLetterOrDigit] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsLetterOrDigit] ('a')` <br />
`SELECT [SqlNet].[CharIsLetterOrDigit] ('7')` <br />
`SELECT [SqlNet].[CharIsLetterOrDigit] ('!')` <br />

### IsLower <br />
Full Name: [CharIsLower] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsLower] ('a')` <br />
`SELECT [SqlNet].[CharIsLower] ('A')` <br />

### IsNumber <br />
Full Name: [CharIsNumber] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsNumber] ('a')` <br />
`SELECT [SqlNet].[CharIsNumber] ('1')` <br />
`SELECT [SqlNet].[CharIsNumber] ('.')` <br />

### IsPunctuation <br />
Full Name: [CharIsPunctuation] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsPunctuation] ('a')` <br />
`SELECT [SqlNet].[CharIsPunctuation] (',')` <br />
`SELECT [SqlNet].[CharIsPunctuation] ('.')` <br />

### IsSeparator <br />
Full Name: [CharIsSeparator] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsSeparator] ('a')` <br />
`SELECT [SqlNet].[CharIsSeparator] (',')` <br />
`SELECT [SqlNet].[CharIsSeparator] ('.')` <br />


### IsSymbol <br />
Full Name: [CharIsSymbol] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsSymbol] ('+')` <br />
`SELECT [SqlNet].[CharIsSymbol] ('-')` <br />
`SELECT [SqlNet].[CharIsSymbol] ('.')` <br />


### IsUpper <br />
Full Name: [CharIsUpper] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsUpper] ('a')` <br />
`SELECT [SqlNet].[CharIsUpper] ('A')` <br />

### IsWhiteSpace <br />
Full Name: [CharIsWhiteSpace] <br />
Schema: [SqlNet] <br />
Parameters: @character(nchar(1), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[CharIsWhiteSpace] (' ')` <br />
`SELECT [SqlNet].[CharIsWhiteSpace] ('A')` <br />
