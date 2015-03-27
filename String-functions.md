### Contains <br />
Full Name: [String.Contains] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[String.Contains] ('Sample text', 'ample')` <br />

### EndsWith <br />
Full Name: [String.EndsWith] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[String.EndsWith] ('Sample text', 'text')` <br />

### IndexOf <br />
Full Name: [String.IndexOf] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[String.IndexOf] ('Sample text', 'e')` <br />

### Insert <br />
Full Name: [String.Insert] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @startIndex(int, No default), @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.Insert] ('Sample text', 8, 'inserted ')` <br />

### LastIndexOf <br />
Full Name: [String.LastIndexOf] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[String.LastIndexOf] ('Sample text', 'e')` <br />

### MD5ComputeHash <br />
Full Name: [String.MD5ComputeHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.MD5ComputeHash] ('Sample text')` <br />

### MD5VerifyHash <br />
Full Name: [String.MD5VerifyHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[String.MD5VerifyHash] ('Sample text', '1BA249CA5931F3C85FE44D354C2F274D')` <br />

### PadLeft <br />
Full Name: [String.PadLeft] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.PadLeft] ('text', 7)` <br />

### PadRight <br />
Full Name: [String.PadRight] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.PadRight] ('text', 7)` <br />

### SHA1ComputeHash <br />
Full Name: [String.SHA1ComputeHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.SHA1ComputeHash] ('Sample text')` <br />

### SHA1VerifyHash <br />
Full Name: [String.SHA1VerifyHash] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[String.SHA1VerifyHash] ('Sample text', '45AA94D570FB86DA79B38A3B7F84F7230C84C01F')` <br />

### StartsWith <br />
Full Name: [String.StartsWith] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[String.StartsWith] ('Sample text', 'Sample')` <br />

### TextGetBetweenTexts <br />
Full Name: [String.TextGetBetweenTexts] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @startText(nvarchar(max), No default), @endText(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[String.TextGetBetweenTexts] ('Sample text', 'Sam', 'ext')` <br />

### TripleDESDecrypt <br />
Full Name: [String.TripleDESDecrypt] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [Sql.Net].[String.TripleDESDecrypt] ('ROfHSXHVLtORGAPSc0mKvg==', 'key')` <br />

### TripleDESEncrypt <br />
Full Name: [String.TripleDESEncrypt] <br />
Schema: [Sql.Net] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [Sql.Net].[String.TripleDESEncrypt] ('Sample text', 'key')` <br />