### ToString <br />
Full Name: [DoubleToString] <br />
Schema: [SqlNet] <br />
Parameters: @value(float, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[DoubleToString] (13.07, 'N2')` <br />

### TryParse <br />
Full Name: [DoubleTryParse] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: float <br />
Examples:<br />
`SELECT [SqlNet].[DoubleTryParse] ('13.07')` <br />