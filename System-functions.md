### EnvironmentVariablesGet <br />
Full Name: [SystemEnvironmentVariableGet] <br />
Synonym: [EnvironmentVariablesGet] <br />
Schema: [SqlNet] <br />
Parameters: @value(nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[SystemEnvironmentVariableGet] ('OS')` <br />
`SELECT [SqlNet].[SystemEnvironmentVariableGet] ('SYSTEMDRIVE')` <br />