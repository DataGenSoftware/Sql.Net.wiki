### Join <br />
Full Name: [Aggregate.Join] <br />
Schema: [Sql.Net] <br />
Synonym: [dbo].[join] <br />
Parameters: @value (nvarchar(max), No default), @delimiter (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`select [Sql.Net].[Aggregate.Join](name, ',') from sys.objects` <br />
`select [dbo].[join](name, ',') from sys.objects` <br />

### Mode <br />
Full Name: [Aggregate.Mode] <br />
Schema: [Sql.Net] <br />
Synonym: [dbo].[mode] <br />
Parameters: @value sql_variant, No default) <br />
Return value: sql_variant <br />
Examples:<br />
`select [Sql.Net].[Aggregate.Mode](type) from sys.objects` <br />
`select [dbo].[mode](type) from sys.objects` <br />

### Median <br />
Full Name: [Aggregate.Median] <br />
Schema: [Sql.Net] <br />
Synonym: [dbo].[median] <br />
Parameters: @value decimal(18, 4), No default) <br />
Return value: decimal(18, 4) <br />
Examples:<br />
`select [Sql.Net].[Aggregate.Median](max_length) from sys.identity_columns` <br />
`select [dbo].[median](max_length) from sys.identity_columns` <br />