### BeginingOfDay <br />
Full Name: [Types.DateTime.BeginingOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.BeginingOfDay] (getdate())` <br />

### BeginingOfMonth <br />
Full Name: [Types.DateTime.BeginingOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.BeginingOfMonth] (getdate())` <br />

### BeginingOfWeek <br />
Full Name: [Types.DateTime.BeginingOfWeek] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.BeginingOfWeek] (getdate())` <br />

### BeginingOfYear <br />
Full Name: [Types.DateTime.BeginingOfYear] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.BeginingOfYear] (getdate())` <br />

### Date <br />
Full Name: [Types.DateTime.Date] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.Date] (getdate())` <br />

### DaysBetweenDates <br />
Full Name: [Types.DateTime.DaysBetweenDates] <br />
Schema: [Sql.Net] <br />
Parameters: @startDate(datetime, No default), @endDate(datetime, No default) <br />
Return value: table <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.DaysBetweenDates] (convert(datetime, '20150101', 112), getdate())` <br />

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

### EndOfDay <br />
Full Name: [Types.DateTime.EndOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.EndOfDay] (getdate())` <br />

### EndOfMonth <br />
Full Name: [Types.DateTime.EndOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.EndOfMonth] (getdate())` <br />

### EndOfWeek <br />
Full Name: [Types.DateTime.EndOfWeek] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.EndOfWeek] (getdate())` <br />

### EndOfYear <br />
Full Name: [Types.DateTime.EndOfYear] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.EndOfYear] (getdate())` <br />

### FirstDayOfMonth <br />
Full Name: [Types.DateTime.FirstDayOfMonth ] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.FirstDayOfMonth ] (getdate())` <br />

### IsHoliday <br />
Full Name: [Types.DateTime.IsHoliday] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsHoliday] (getdate())` <br />

### IsLeapYear <br />
Full Name: [Types.DateTime.IsLeapYear] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2000)` <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2001)` <br />
`SELECT [Sql.Net].[Types.DateTime.IsLeapYear] (2004)` <br />

### IsToday <br />
Full Name: [Types.DateTime.IsToday] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsToday] (getdate())` <br />

### IsWeekDay <br />
Full Name: [Types.DateTime.IsWeekDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsWeekDay] (getdate())` <br />

### IsWeekendDay <br />
Full Name: [Types.DateTime.IsWeekendDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.IsWeekendDay] (getdate())` <br />

### LastDayOfMonth <br />
Full Name: [Types.DateTime.LastDayOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.LastDayOfMonth] (getdate())` <br />

### QuarterNumberOfYear <br />
Full Name: [Types.DateTime.QuarterNumberOfYear] <br />
Schema: [Sql.Net] <br />
Synonym: [dbo].[quarter] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.QuarterNumberOfYear] (getdate())` <br />

### TimeOfDay <br />
Full Name: [Types.DateTime.TimeOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: time <br />
Examples: <br />
`SELECT [Sql.Net].[Types.DateTime.TimeOfDay] (getdate())` <br />

### ToString <br />
Full Name: [Types.DateTime.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime (datetime, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'yyyy-MM-dd')` <br />
`SELECT [Sql.Net].[Types.DateTime.ToString] (getdate(), 'mm/dd/yyyy')` <br />