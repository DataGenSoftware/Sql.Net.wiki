### ToString <br />
Full Name: [DecimalToString] <br />
Schema: [SqlNet] <br />
Parameters: @value(decimal(18, 4), No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[DecimalToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [DecimalTryParse] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: decimal(18, 4) <br />
Examples:<br />
`SELECT [SqlNet].[DecimalTryParse] ('13.07')` <br />