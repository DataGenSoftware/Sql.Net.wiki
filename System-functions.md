### EnvironmentVariablesGet <br />
Full Name: [SystemEnvironmentVariableGet] <br />
Synonym: [EnvironmentVariablesGet] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[SystemEnvironmentVariableGet] ('OS')` <br />
`SELECT [SqlNet].[SystemEnvironmentVariableGet] ('SYSTEMDRIVE')` <br />

### Version<br />
Full Name: [SystemInfoVersion] <br />
Synonym: [Version] <br />
Schema: [SqlNet] <br />
Parameters: <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[SystemInfoVersion] ()` <br />
`SELECT [SqlNet].[Version] ()` <br />