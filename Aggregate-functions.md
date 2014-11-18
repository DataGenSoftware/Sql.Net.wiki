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
Parameters: @value (nvarchar(max), No default), @delimiter (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`select [Sql.Net].[Aggregate.Mode](type) from sys.objects` <br />
`select [dbo].[mode](type) from sys.objects` <br />