### ToString <br />
Full Name: [Types.DateTime.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime (datetime, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max)<br />
Examples:<br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'yyyy-MM-dd')`<br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'mm/dd/yyyy')`


