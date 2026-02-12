
# Create Calendar Request

*This model accepts additional fields of type object.*

## Structure

`CreateCalendarRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the custom calendar. |
| `CreationMethod` | [`CreationMethod`](../../doc/models/creation-method.md) | Required | Type of create operation. |
| `TableReference` | [`ExternalTableInput`](../../doc/models/external-table-input.md) | Required | Table reference containing connection identifier and table details in this format: `{"connection_identifier":"conn1", "database_name":"db1", "schema_name":"sc1", "table_name":"tb1"}`. The given table will be created if `creation_method` is set as `FROM_INPUT_PARAMS`. |
| `StartDate` | `string` | Optional | Start date for the calendar in `MM/dd/yyyy` format. This parameter is mandatory if `creation_method` is set as `FROM_INPUT_PARAMS`. |
| `EndDate` | `string` | Optional | End date for the calendar in `MM/dd/yyyy` format. This parameter is mandatory if `creation_method` is set as `FROM_INPUT_PARAMS`. |
| `CalendarType` | [`CalendarType?`](../../doc/models/calendar-type.md) | Optional | Type of the calendar.<br><br>**Default**: `CalendarType.MONTH_OFFSET` |
| `MonthOffset` | [`MonthOffset?`](../../doc/models/month-offset.md) | Optional | Specify the month in which the fiscal or custom calendar year should start. For example, if you set `month_offset` to "April", the custom calendar will treat "April" as the first month of the year, and the related attributes such as quarters and start date will be based on this offset. The default value is `January`, which represents the standard calendar year (January to December).<br><br>**Default**: `MonthOffset.January` |
| `StartDayOfWeek` | [`StartDayOfWeek?`](../../doc/models/start-day-of-week.md) | Optional | Specify the starting day of the week.<br><br>**Default**: `StartDayOfWeek.Sunday` |
| `QuarterNamePrefix` | `string` | Optional | Prefix to add before the quarter. |
| `YearNamePrefix` | `string` | Optional | Prefix to add before the year. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "creation_method": "FROM_INPUT_PARAMS",
  "table_reference": {
    "connection_identifier": "connection_identifier4",
    "database_name": "database_name0",
    "schema_name": "schema_name8",
    "table_name": "table_name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "calendar_type": "MONTH_OFFSET",
  "month_offset": "January",
  "start_day_of_week": "Sunday",
  "start_date": "start_date8",
  "end_date": "end_date2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

