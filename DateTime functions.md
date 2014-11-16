### ToString <br />
Full Name: [Types.DateTime.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime (datetime, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'yyyy-MM-dd')` <br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'mm/dd/yyyy')` <br />

### DaysInMonth <br />
Full Name: [Types.DateTime.DaysInMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default), @month(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.DaysInMonth] (2014, 01)` <br />
`SELECT [Sql.Net].[Types.DateTime.DaysInMonth] (2014, 02)` <br />

### DaysInYear <br />
Full Name: [Types.DateTime.DaysInYear] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.DaysInYear] (2000)` <br />
`SELECT [Sql.Net].[Types.DateTime.DaysInYear] (2001)` <br />
`SELECT [Sql.Net].[Types.DateTime.DaysInYear] (2004)` <br />

### IsLeapYear <br />
Full Name: [Types.DateTime.IsLeapYear] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2000)` <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2001)` <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2004)` <br />
<br />
