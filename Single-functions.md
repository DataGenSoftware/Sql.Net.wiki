### ToString <br />
Full Name: [Single.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(real, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Single.ToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [Single.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: real <br />
Examples:<br />
`SELECT [Sql.Net].[Single.TryParse] ('13.07')` <br />