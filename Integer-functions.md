### MinValue <br />
Full Name: [IntMinValue] <br />
Schema: [SqlNet] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [SqlNet].[IntMinValue] ()` <br />

### MaxValue <br />
Full Name: [IntMaxValue] <br />
Schema: [SqlNet] <br />
Parameters: <br />
Return value: int <br />
Examples:<br />
`SELECT [SqlNet].[IntMaxValue] ()` <br />

### ToString <br />
Full Name: [IntToString] <br />
Schema: [SqlNet] <br />
Parameters: @value(int, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[IntToString] (13713, 'X')` <br />
`SELECT [SqlNet].[IntToString] (13713, 'D')` <br />
`SELECT [SqlNet].[IntToString] (13713, 'G')` <br />
`SELECT [SqlNet].[IntToString] (13713, 'F')` <br />
`SELECT [SqlNet].[IntToString] (13713, 'N')` <br />

### ToWordsPL <br />
Full Name: [IntToWordsPL] <br />
Synonym: [ToWordsPL] <br />
Schema: [SqlNet] <br />
Parameters: @value(int, No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[IntToWordsPL] (13713)` <br />

### TryParse <br />
Full Name: [IntTryParse] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples:<br />
`SELECT [SqlNet].[IntTryParse] ('13713')` <br />