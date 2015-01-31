### HolidayAdd <br />
Full Name: [Configuration.HolidayAdd] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [Sql.Net].[Configuration.HolidayAdd] @dateTime` <br />

### HolidayRemove <br />
Full Name: [Configuration.HolidayRemove] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, No default) <br />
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
Parameters: @dateTime(datetime, No default) <br />
Examples: <br />
`EXECUTE [Sql.Net].[Configuration.HolidaysClear]` <br />