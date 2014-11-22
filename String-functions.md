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
`SELECT [Sql.Net].[Types.String.MD5VerifyHash] ('Sample text', '1BA249CA5931F3C85FE44D354C2F274D')` <br />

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
Full Name: [Types.String.SHA1VerifyHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.SHA1VerifyHash] ('Sample text', '45AA94D570FB86DA79B38A3B7F84F7230C84C01F')` <br />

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

### TripleDESDecrypt <br />
Full Name: [Types.String.TripleDESDecrypt] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.TripleDESDecrypt] ('ROfHSXHVLtORGAPSc0mKvg==', 'key')` <br />

### TripleDESEncrypt <br />
Full Name: [Types.String.TripleDESEncrypt] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [Sql.Net].[Types.String.TripleDESEncrypt] ('Sample text', 'key')` <br />