### Join <br />
Full Name: [Aggregate.Join] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[Join] <br />
Parameters: @value (nvarchar(max), No default), @delimiter (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`select [SqlNet].[Aggregate.Join](name, ',') from sys.objects` <br />
`select [SqlNet].[Join](name, ',') from sys.objects` <br />

### Mode <br />
Full Name: [Aggregate.Mode] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[Mode] <br />
Parameters: @value sql_variant, No default) <br />
Return value: sql_variant <br />
Examples:<br />
`select [SqlNet].[Aggregate.Mode](type) from sys.objects` <br />
`select [SqlNet].[mode](type) from sys.objects` <br />

### Median <br />
Full Name: [Aggregate.Median] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[Median] <br />
Parameters: @value decimal(18, 4), No default) <br />
Return value: decimal(18, 4) <br />
Examples:<br />
`select [SqlNet].[Aggregate.Median](max_length) from sys.identity_columns` <br />
`select [SqlNet].[median](max_length) from sys.identity_columns` <br />