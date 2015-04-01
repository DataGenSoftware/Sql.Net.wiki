### ToString <br />
Full Name: [SingleToString] <br />
Schema: [SqlNet] <br />
Parameters: @value(real, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[SingleToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [SingleTryParse] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: real <br />
Examples:<br />
`SELECT [SqlNet].[SingleTryParse] ('13.07')` <br />