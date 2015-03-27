### ToString <br />
Full Name: [Bool.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(bit, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Bool.ToString] (1)` <br />
`SELECT [Sql.Net].[Bool.ToString] (0)` <br />

### FalseString <br />
Full Name: [Bool.FalseString] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Bool.FalseString] ()` <br />

### TrueString <br />
Full Name: [Bool.TrueString] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Bool.TrueString] ()` <br />

### TryParse <br />
Full Name: [Bool.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Bool.TryParse] ('True')` <br />
`SELECT [Sql.Net].[Bool.TryParse] ('False')` <br />