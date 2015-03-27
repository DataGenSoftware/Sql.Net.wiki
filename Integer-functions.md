### MinValue <br />
Full Name: [Int.MinValue] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Int.MinValue] ()` <br />

### MaxValue <br />
Full Name: [Int.MaxValue] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Int.MaxValue] ()` <br />

### ToString <br />
Full Name: [Int.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(int, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Int.ToString] (13713, 'X')` <br />
`SELECT [Sql.Net].[Int.ToString] (13713, 'D')` <br />
`SELECT [Sql.Net].[Int.ToString] (13713, 'G')` <br />
`SELECT [Sql.Net].[Int.ToString] (13713, 'F')` <br />
`SELECT [Sql.Net].[Int.ToString] (13713, 'N')` <br />

### ToWordsPL <br />
Full Name: [Int.ToWordsPL] <br />
Schema: [Sql.Net] <br />
Parameters: @value(int, No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Int.ToWordsPL] (13713)` <br />

### TryParse <br />
Full Name: [Int.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Int.TryParse] ('13713')` <br />