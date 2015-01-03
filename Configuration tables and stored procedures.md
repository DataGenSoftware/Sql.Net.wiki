### HolidayAdd <br />
Full Name: [Types.DateTime.HolidayAdd] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [Sql.Net].[Types.DateTime.HolidayAdd] @dateTime` <br />

### HolidayRemove <br />
Full Name: [Types.DateTime.HolidayRemove] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, No default) <br />
Examples: <br />
`declare @dateTime datetime = convert(datetime, '2014-01-01', 120)` <br />
`EXECUTE [Sql.Net].[Types.DateTime.HolidayRemove] @dateTime` <br />

### Holidays <br />
Full Name: [Types.DateTime.Holidays] <br />
Schema: [Sql.Net] <br />
Type: Table <br />

### HolidaysClear <br />
Full Name: [Types.DateTime.HolidaysClear] <br />
Schema: [Sql.Net] <br />
Type: Stored procedure <br />
Parameters: @dateTime(datetime, No default) <br />
Examples: <br />
`EXECUTE [Sql.Net].[Types.DateTime.HolidaysClear]` <br />
