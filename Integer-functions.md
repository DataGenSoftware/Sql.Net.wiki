### MinValue <br />
Full Name: [Types.Int.MinValue] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Int.MinValue] ()` <br />

### MaxValue <br />
Full Name: [Types.Int.MaxValue] <br />
Schema: [Sql.Net] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Int.MaxValue] ()` <br />

### ToString <br />
Full Name: [Types.Int.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(int, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Int.ToString] (13713, 'X')` <br />
`SELECT [Sql.Net].[Types.Int.ToString] (13713, 'D')` <br />
`SELECT [Sql.Net].[Types.Int.ToString] (13713, 'G')` <br />
`SELECT [Sql.Net].[Types.Int.ToString] (13713, 'F')` <br />
`SELECT [Sql.Net].[Types.Int.ToString] (13713, 'N')` <br />

### ToWordsPL <br />
Full Name: [Types.Int.ToWordsPL] <br />
Schema: [Sql.Net] <br />
Parameters: @value(int, No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Int.ToWordsPL] (13713)` <br />

### TryParse <br />
Full Name: [Types.Int.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Int.TryParse] ('13713')` <br />