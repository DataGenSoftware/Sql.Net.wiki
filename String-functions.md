### Contains <br />
Full Name: [StringContains] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[StringContains] ('Sample text', 'ample')` <br />

### EndsWith <br />
Full Name: [StringEndsWith] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[StringEndsWith] ('Sample text', 'text')` <br />

### IndexOf <br />
Full Name: [StringIndexOf] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[StringIndexOf] ('Sample text', 'e')` <br />

### Insert <br />
Full Name: [StringInsert] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @startIndex(int, No default), @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringInsert] ('Sample text', 8, 'inserted ')` <br />

### LastIndexOf <br />
Full Name: [StringLastIndexOf] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[StringLastIndexOf] ('Sample text', 'e')` <br />

### MD5ComputeHash <br />
Full Name: [StringMD5ComputeHash] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringMD5ComputeHash] ('Sample text')` <br />

### MD5VerifyHash <br />
Full Name: [StringMD5VerifyHash] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[StringMD5VerifyHash] ('Sample text', '1BA249CA5931F3C85FE44D354C2F274D')` <br />

### PadLeft <br />
Full Name: [StringPadLeft] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringPadLeft] ('text', 7)` <br />

### PadRight <br />
Full Name: [StringPadRight] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @total(int, No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringPadRight] ('text', 7)` <br />

### SHA1ComputeHash <br />
Full Name: [StringSHA1ComputeHash] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringSHA1ComputeHash] ('Sample text')` <br />

### SHA1VerifyHash <br />
Full Name: [StringSHA1VerifyHash] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @hash(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[StringSHA1VerifyHash] ('Sample text', '45AA94D570FB86DA79B38A3B7F84F7230C84C01F')` <br />

### StartsWith <br />
Full Name: [StringStartsWith] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @value(nvarchar(max), No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[StringStartsWith] ('Sample text', 'Sample')` <br />

### TextGetBetweenTexts <br />
Full Name: [StringTextGetBetweenTexts] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @startText(nvarchar(max), No default), @endText(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[StringTextGetBetweenTexts] ('Sample text', 'Sam', 'ext')` <br />

### TripleDESDecrypt <br />
Full Name: [StringTripleDESDecrypt] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [SqlNet].[StringTripleDESDecrypt] ('ROfHSXHVLtORGAPSc0mKvg==', 'key')` <br />

### TripleDESEncrypt <br />
Full Name: [StringTripleDESEncrypt] <br />
Schema: [SqlNet] <br />
Parameters: @text(nvarchar(max), No default), @key(nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples: <br />
`SELECT [SqlNet].[StringTripleDESEncrypt] ('Sample text', 'key')` <br />