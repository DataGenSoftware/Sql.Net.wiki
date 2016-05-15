### BeginingOfDay <br />
Full Name: [DateTimeBeginingOfDay] <br />
Synonym: [BeginingOfDay] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfDay] (getdate())` <br />

### BeginingOfMonth <br />
Full Name: [DateTimeBeginingOfMonth] <br />
Synonym: [BeginingOfMonth] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfMonth] (getdate())` <br />

### BeginingOfWeek <br />
Full Name: [DateTimeBeginingOfWeek] <br />
Synonym: [BeginingOfWeek] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfWeek] (getdate())` <br />

### BeginingOfYear <br />
Full Name: [DateTimeBeginingOfYear] <br />
Synonym: [BeginingOfYear] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeBeginingOfYear] (getdate())` <br />

### Date <br />
Full Name: [DateTimeDate] <br />
Synonym: [Date] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDate] (getdate())` <br />

### DayNumberOfYear <br />
Full Name: [DateTimeDayNumberOfYear] <br />
Synonym: [DayOfYear] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDayNumberOfYear] (getdate())` <br />
`SELECT [SqlNet].[DayOfYear] (getdate())` <br />

### DaysBetweenDates <br />
Full Name: [DateTimeDaysBetweenDates] <br />
Synonym: [DaysBetweenDates] <br />
Schema: [SqlNet] <br />
Parameters: @startDate(datetime, No default), @endDate(datetime, No default) <br />
Return value: table <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysBetweenDates] (convert(datetime, '20150101', 112), getdate())` <br />

### DaysInMonth <br />
Full Name: [DateTimeDaysInMonth] <br />
Synonym: [DaysInMonth] <br />
Schema: [SqlNet] <br />
Parameters: @year(int, No default), @month(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysInMonth] (2014, 01)` <br />
`SELECT [SqlNet].[DateTimeDaysInMonth] (2014, 02)` <br />

### DaysInYear <br />
Full Name: [DateTimeDaysInYear] <br />
Synonym: [DaysInYear] <br />
Schema: [SqlNet] <br />
Parameters: @year(int, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2000)` <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2001)` <br />
`SELECT [SqlNet].[DateTimeDaysInYear] (2004)` <br />

### EndOfDay <br />
Full Name: [DateTimeEndOfDay] <br />
Synonym: [EndOfDay] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfDay] (getdate())` <br />

### EndOfMonth <br />
Full Name: [DateTimeEndOfMonth] <br />
Synonym: [EndOfMonth] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfMonth] (getdate())` <br />

### EndOfWeek <br />
Full Name: [DateTimeEndOfWeek] <br />
Synonym: [EndOfWeek] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfWeek] (getdate())` <br />

### EndOfYear <br />
Full Name: [DateTimeEndOfYear] <br />
Synonym: [EndOfYear] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeEndOfYear] (getdate())` <br />

### FirstDayOfMonth <br />
Full Name: [DateTimeFirstDayOfMonth] <br />
Synonym: [FirstDayOfMonth] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeFirstDayOfMonth ] (getdate())` <br />

### IsHoliday <br />
Full Name: [DateTimeIsHoliday] <br />
Synonym: [IsHoliday] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsHoliday] (getdate())` <br />

### IsLeapYear <br />
Full Name: [DateTimeIsLeapYear] <br />
Synonym: [IsLeapYear] <br />
Schema: [SqlNet] <br />
Parameters: @year(int, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2000)` <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2001)` <br />
`SELECT [SqlNet].[DateTimeIsLeapYear] (2004)` <br />

### IsToday <br />
Full Name: [DateTimeIsToday] <br />
Synonym: [IsToday] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsToday] (getdate())` <br />

### IsWeekDay <br />
Full Name: [DateTimeIsWeekDay] <br />
Synonym: [IsWeekDay] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsWeekDay] (getdate())` <br />

### IsWeekendDay <br />
Full Name: [DateTimeIsWeekendDay] <br />
Synonym: [IsWeekendDay] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: bit <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeIsWeekendDay] (getdate())` <br />

### LastDayOfMonth <br />
Full Name: [DateTimeLastDayOfMonth] <br />
Synonym: [LastDayOfMonth] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: datetime <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeLastDayOfMonth] (getdate())` <br />

### QuarterNumberOfYear <br />
Full Name: [DateTimeQuarterNumberOfYear] <br />
Synonym: [Quarter] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeQuarterNumberOfYear] (getdate())` <br />

### TimeOfDay <br />
Full Name: [DateTimeTimeOfDay] <br />
Synonym: [TimeOfDay] <br />
Schema: [SqlNet] <br />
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

### WeekNumberOfYear <br />
Full Name: [DateTimeWeekNumberOfYear] <br />
Synonym: [WeekOfYear] <br />
Schema: [SqlNet] <br />
Parameters: @dateTime(datetime, No default) <br />
Return value: int <br />
Examples: <br />
`SELECT [SqlNet].[DateTimeWeekNumberOfYear] (getdate())` <br />
`SELECT [SqlNet].[WeekOfYear] (getdate())` <br />