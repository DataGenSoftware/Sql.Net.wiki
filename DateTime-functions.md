### BeginingOfDay <br />
Full Name: [DateTime.BeginingOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.BeginingOfDay] (getdate())` <br />

### BeginingOfMonth <br />
Full Name: [DateTime.BeginingOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.BeginingOfMonth] (getdate())` <br />

### BeginingOfWeek <br />
Full Name: [DateTime.BeginingOfWeek] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.BeginingOfWeek] (getdate())` <br />

### BeginingOfYear <br />
Full Name: [DateTime.BeginingOfYear] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.BeginingOfYear] (getdate())` <br />

### Date <br />
Full Name: [DateTime.Date] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.Date] (getdate())` <br />

### DaysBetweenDates <br />
Full Name: [DateTime.DaysBetweenDates] <br />
Schema: [Sql.Net] <br />
Parameters: @startDate(datetime, No default), @endDate(datetime, No default) <br />
Return value: table <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.DaysBetweenDates] (convert(datetime, '20150101', 112), getdate())` <br />

### DaysInMonth <br />
Full Name: [DateTime.DaysInMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default), @month(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.DaysInMonth] (2014, 01)` <br />
`SELECT [Sql.Net].[DateTime.DaysInMonth] (2014, 02)` <br />

### DaysInYear <br />
Full Name: [DateTime.DaysInYear] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.DaysInYear] (2000)` <br />
`SELECT [Sql.Net].[DateTime.DaysInYear] (2001)` <br />
`SELECT [Sql.Net].[DateTime.DaysInYear] (2004)` <br />

### EndOfDay <br />
Full Name: [DateTime.EndOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.EndOfDay] (getdate())` <br />

### EndOfMonth <br />
Full Name: [DateTime.EndOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.EndOfMonth] (getdate())` <br />

### EndOfWeek <br />
Full Name: [DateTime.EndOfWeek] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.EndOfWeek] (getdate())` <br />

### EndOfYear <br />
Full Name: [DateTime.EndOfYear] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.EndOfYear] (getdate())` <br />

### FirstDayOfMonth <br />
Full Name: [DateTime.FirstDayOfMonth ] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.FirstDayOfMonth ] (getdate())` <br />

### IsHoliday <br />
Full Name: [DateTime.IsHoliday] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.IsHoliday] (getdate())` <br />

### IsLeapYear <br />
Full Name: [DateTime.IsLeapYear] <br />
Schema: [Sql.Net] <br />
Parameters: @year(int, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.IsLeapYear] (2000)` <br />
`SELECT [Sql.Net].[DateTime.IsLeapYear] (2001)` <br />
`SELECT [Sql.Net].[DateTime.IsLeapYear] (2004)` <br />

### IsToday <br />
Full Name: [DateTime.IsToday] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.IsToday] (getdate())` <br />

### IsWeekDay <br />
Full Name: [DateTime.IsWeekDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.IsWeekDay] (getdate())` <br />

### IsWeekendDay <br />
Full Name: [DateTime.IsWeekendDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.IsWeekendDay] (getdate())` <br />

### LastDayOfMonth <br />
Full Name: [DateTime.LastDayOfMonth] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.LastDayOfMonth] (getdate())` <br />

### QuarterNumberOfYear <br />
Full Name: [DateTime.QuarterNumberOfYear] <br />
Schema: [Sql.Net] <br />
Synonym: [dbo].[quarter] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.QuarterNumberOfYear] (getdate())` <br />

### TimeOfDay <br />
Full Name: [DateTime.TimeOfDay] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: time <br />
Examples: <br />
`SELECT [Sql.Net].[DateTime.TimeOfDay] (getdate())` <br />

### ToString <br />
Full Name: [DateTime.ToString] <br />
Schema: [Sql.Net] <br />
Parameters: @dateTime (datetime, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [Sql.Net].[DateTime.ToString] (getdate(), 'yyyy-MM-dd')` <br />
`SELECT [Sql.Net].[DateTime.ToString] (getdate(), 'mm/dd/yyyy')` <br />