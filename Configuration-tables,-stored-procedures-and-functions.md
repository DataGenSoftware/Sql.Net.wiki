### Default settings <br />
FirstDayOfWeek: 'Monday' <br />
WeekendDays: 'Saturday|Saunday' <br />

### HolidayAdd <br />
Full Name: [ConfigurationHolidayAdd] <br />
Synonym: [HolidayAdd] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, Input, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [SqlNet].[ConfigurationHolidayAdd] @dateTime` <br />

### HolidayRemove <br />
Full Name: [ConfigurationHolidayRemove] <br />
Synonym: [HolidayRemove] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, Input, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [SqlNet].[ConfigurationHolidayRemove] @dateTime` <br />

### Holidays <br />
Full Name: [ConfigurationHolidays] <br />
Synonym: [Holidays] <br />
Schema: [SqlNet] <br />
Type: Table <br />

### HolidaysClear <br />
Full Name: [ConfigurationHolidaysClear] <br />
Synonym: [HolidaysClear] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Examples: <br />
`EXECUTE [SqlNet].[ConfigurationHolidaysClear]` <br />

### SettingGet <br />
Full Name: [ConfigurationSettingGet] <br />
Synonym: [SettingGet] <br />
Schema: [SqlNet] <br />
Type: Function <br />
Parameters: @name(nvarchar(255), No default) <br />
Return value: nvarchar(max) <br />
Examples: <br />
`SELECT [SqlNet].[ConfigurationSettingGet] ('FirstDayOfWeek')` <br />

### Settings <br />
Full Name: [ConfigurationSettings] <br />
Synonym: [Settings] <br />
Schema: [SqlNet] <br />
Type: Table <br />

### SettingsClear <br />
Full Name: [ConfigurationSettingsClear] <br />
Synonym: [SettingsClear] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Examples: <br />
`EXECUTE [SqlNet].[ConfigurationSettingsClear]` <br />

### SettingSet <br />
Full Name: [ConfigurationSettingSet] <br />
Synonym: [SettingSet] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Parameters: @name(nvarchar(255), Input, No default), @value(nvarchar(max), Input, No default) <br />
Examples: <br />
`EXECUTE [SqlNet].[ConfigurationSettingSet] 'FirstDayOfWeek', 'Monday'` <br />

### SettingUnset <br />
Full Name: [ConfigurationSettingUnset] <br />
Synonym: [SettingUnset] <br />
Schema: [SqlNet] <br />
Type: Stored procedure <br />
Parameters: @name(nvarchar(255), Input, No default) <br />
Examples: <br />
`EXECUTE [SqlNet].[ConfigurationSettingUnset] 'FirstDayOfWeek'` <br />