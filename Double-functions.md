### ToString <br />
Full Name: [Types.Double.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @value(float, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Double.ToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [Types.Double.TryParse] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: float <br />
Examples:<br />
`SELECT [Sql.Net].[Types.Double.TryParse] ('13.07')` <br />