### ToString <br />
Full Name: [BoolToString] <br />
Schema: [SqlNet] <br />
Parameters: @value(bit, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[BoolToString] (1)` <br />
`SELECT [SqlNet].[BoolToString] (0)` <br />

### FalseString <br />
Full Name: [BoolFalseString] <br />
Synonym: [FalseString] <br />
Schema: [SqlNet] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[BoolFalseString] ()` <br />

### TrueString <br />
Full Name: [BoolTrueString] <br />
Synonym: [TrueString] <br />
Schema: [SqlNet] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[BoolTrueString] ()` <br />

### TryParse <br />
Full Name: [BoolTryParse] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[BoolTryParse] ('True')` <br />
`SELECT [SqlNet].[BoolTryParse] ('False')` <br />