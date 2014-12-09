### ToString <br />
Full Name: [Types.Bool.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(bit, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.Bool.ToString] (1)` <br />
`SELECT [Sql.Net].[Types.Bool.ToString] (0)` <br />

### FalseString <br />
Full Name: [Types.Bool.FalseString] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.Bool.FalseString] ()` <br />

### TrueString <br />
Full Name: [Types.Bool.TrueString] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.Bool.TrueString] ()` <br />

### TryParse <br />
Full Name: [Types.Bool.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.Bool.TryParse] ('True')` <br />
`SELECT [Sql.Net].[Types.Bool.TryParse] ('False')` <br />