### EnvironmentVariables.Get <br />
Full Name: [System.EnvironmentVariableGet] <br />
Schema: [Sql.Net] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[System.EnvironmentVariableGet] ('OS')` <br />
`SELECT [Sql.Net].[System.EnvironmentVariableGet] ('SYSTEMDRIVE')` <br />