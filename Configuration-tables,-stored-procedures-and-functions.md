### Default settings <br />
FirstDayOfWeek: Monday <br />
WeekendDays: Saturday|Saunday <br />

### HolidayAdd <br />
Full Name: [Configuration.HolidayAdd] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, Input, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [Sql.Net].[Configuration.HolidayAdd] @dateTime` <br />

### HolidayRemove <br />
Full Name: [Configuration.HolidayRemove] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, Input, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [Sql.Net].[Configuration.HolidayRemove] @dateTime` <br />

### Holidays <br />
Full Name: [Configuration.Holidays] <br />
Schema: [Sql.Net] <br />
Type: Table <br />

### HolidaysClear <br />
Full Name: [Configuration.HolidaysClear] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Examples: <br />
`EXECUTE [Sql.Net].[Configuration.HolidaysClear]` <br />

### SettingGet <br />
Full Name: [Configuration.SettingGet] <br />
Schema: [Sql.Net] <br />
Type: Function <br />
Parameters: @name(nvarchar(255), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [Sql.Net].[Configuration.SettingGet] ('FirstDayOfWeek')` <br />

### Settings <br />
Full Name: [Configuration.Settings] <br />
Schema: [Sql.Net] <br />
Type: Table <br />

### SettingsClear <br />
Full Name: [Configuration.SettingsClear] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Examples: <br />
`EXECUTE [Sql.Net].[Configuration.SettingsClear]` <br />

### SettingSet <br />
Full Name: [Configuration.SettingSet] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @name(nvarchar(255), Input, No default), @value(nvarchar(max), Input, No default) <br />
Examples: <br />
`EXECUTE [Sql.Net].[Configuration.SettingSet] 'FirstDayOfWeek', 'Monday'` <br />

### SettingUnset <br />
Full Name: [Configuration.SettingUnset] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @name(nvarchar(255), Input, No default) <br />
Examples: <br />
`EXECUTE [Sql.Net].[Configuration.SettingUnset] 'FirstDayOfWeek'` <br />