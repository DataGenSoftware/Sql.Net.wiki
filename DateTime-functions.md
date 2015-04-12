### BeginingOfDay <br />
Full Name: [DateTimeBeginingOfDay] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[BeginingOfDay] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfDay] (getdate())` <br />

### BeginingOfMonth <br />
Full Name: [DateTimeBeginingOfMonth] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[BeginingOfMonth] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfMonth] (getdate())` <br />

### BeginingOfWeek <br />
Full Name: [DateTimeBeginingOfWeek] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[BeginingOfWeek] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfWeek] (getdate())` <br />

### BeginingOfYear <br />
Full Name: [DateTimeBeginingOfYear] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[BeginingOfYear] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfYear] (getdate())` <br />

### Date <br />
Full Name: [DateTimeDate] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[Date] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDate] (getdate())` <br />

### DaysBetweenDates <br />
Full Name: [DateTimeDaysBetweenDates] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[DaysBetweenDates] <br />
Parameters: @startDate(datetime, No default), @endDate(datetime, No default) <br />
Return value: table <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysBetweenDates] (convert(datetime, '20150101', 112), getdate())` <br />

### DaysInMonth <br />
Full Name: [DateTimeDaysInMonth] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[DaysInMonth] <br />
Parameters: @year(int, No default), @month(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysInMonth] (2014, 01)` <br />
`SELECT [SqlNet].[DateTimeDaysInMonth] (2014, 02)` <br />

### DaysInYear <br />
Full Name: [DateTimeDaysInYear] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[DaysInYear] <br />
Parameters: @year(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2000)` <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2001)` <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2004)` <br />

### EndOfDay <br />
Full Name: [DateTimeEndOfDay] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[EndOfDay] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfDay] (getdate())` <br />

### EndOfMonth <br />
Full Name: [DateTimeEndOfMonth] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[EndOfMonth] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfMonth] (getdate())` <br />

### EndOfWeek <br />
Full Name: [DateTimeEndOfWeek] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[EndOfWeek] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfWeek] (getdate())` <br />

### EndOfYear <br />
Full Name: [DateTimeEndOfYear] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[EndOfYear] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfYear] (getdate())` <br />

### FirstDayOfMonth <br />
Full Name: [DateTimeFirstDayOfMonth] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[FirstDayOfMonth] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeFirstDayOfMonth ] (getdate())` <br />

### IsHoliday <br />
Full Name: [DateTimeIsHoliday] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[IsHoliday] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsHoliday] (getdate())` <br />

### IsLeapYear <br />
Full Name: [DateTimeIsLeapYear] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[IsLeapYear] <br />
Parameters: @year(int, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2000)` <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2001)` <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2004)` <br />

### IsToday <br />
Full Name: [DateTimeIsToday] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[IsToday] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsToday] (getdate())` <br />

### IsWeekDay <br />
Full Name: [DateTimeIsWeekDay] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[IsWeekDay] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsWeekDay] (getdate())` <br />

### IsWeekendDay <br />
Full Name: [DateTimeIsWeekendDay] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[IsWeekendDay] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsWeekendDay] (getdate())` <br />

### LastDayOfMonth <br />
Full Name: [DateTimeLastDayOfMonth] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[LastDayOfMonth] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeLastDayOfMonth] (getdate())` <br />

### QuarterNumberOfYear <br />
Full Name: [DateTimeQuarterNumberOfYear] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[Quarter] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeQuarterNumberOfYear] (getdate())` <br />

### TimeOfDay <br />
Full Name: [DateTimeTimeOfDay] <br />
Schema: [SqlNet] <br />
Synonym: [SqlNet].[TimeOfDay] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: time <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeTimeOfDay] (getdate())` <br />

### ToString <br />
Full Name: [DateTimeToString] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime (datetime, No default), @format (nvarchar(max), No default) <br />
Return value: nvarchar(max) <br />
Examples:<br />
`SELECT [SqlNet].[DateTimeToString] (getdate(), 'yyyy-MM-dd')` <br />
`SELECT [SqlNet].[DateTimeToString] (getdate(), 'mm/dd/yyyy')` <br />