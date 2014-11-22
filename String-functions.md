### Contains <br />
Full Name: [Types.String.Contains] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.Contains] ('Sample text', 'ample')` <br />

### EndsWith <br />
Full Name: [Types.String.EndsWith] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.EndsWith] ('Sample text', 'text')` <br />

### IndexOf <br />
Full Name: [Types.String.IndexOf] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.IndexOf] ('Sample text', 'e')` <br />

### Insert <br />
Full Name: [Types.String.Insert] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @startIndex(int, No default), @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.Insert] ('Sample text', 8, 'inserted ')` <br />

### LastIndexOf <br />
Full Name: [Types.String.LastIndexOf] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.LastIndexOf] ('Sample text', 'e')` <br />

### MD5ComputeHash <br />
Full Name: [Types.String.MD5ComputeHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.MD5ComputeHash] ('Sample text')` <br />

### MD5VerifyHash <br />
Full Name: [Types.String.MD5VerifyHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.MD5VerifyHash] ('Sample text')` <br />

### PadLeft <br />
Full Name: [Types.String.PadLeft] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.PadLeft] ('text', 7)` <br />

### PadRight <br />
Full Name: [Types.String.PadRight] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.PadRight] ('text', 7)` <br />

### SHA1ComputeHash <br />
Full Name: [Types.String.SHA1ComputeHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.SHA1ComputeHash] ('Sample text')` <br />

### SHA1VerifyHash <br />
Full Name: [Types.String.SHA1VerifyHash ] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.SHA1VerifyHash ] ('Sample text')` <br />

### StartsWith <br />
Full Name: [Types.String.StartsWith] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.StartsWith] ('Sample text', 'Sample')` <br />

### TextGetBetweenTexts <br />
Full Name: [Types.String.TextGetBetweenTexts] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @startText(nvarchar(max), No default), @endText(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.TextGetBetweenTexts] ('Sample text', 'Sam', 'ext')` <br />