### ToString <br />
Full Name: [Types.Decimal.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(decimal(18, 4), No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Decimal.ToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [Types.Decimal.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: decimal(18, 4) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Decimal.TryParse] ('13.07')` <br />