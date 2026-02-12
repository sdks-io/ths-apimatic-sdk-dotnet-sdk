
# Cron Expression Input

Schedule selected cron expression.

*This model accepts additional fields of type object.*

## Structure

`CronExpressionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DayOfMonth` | `string` | Required | Day of month of the object. |
| `DayOfWeek` | `string` | Required | Day of Week of the object. |
| `Hour` | `string` | Required | Hour of the object. |
| `Minute` | `string` | Required | Minute of the object. |
| `Month` | `string` | Required | Month of the object. |
| `Second` | `string` | Required | Second of the object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "day_of_month": "day_of_month4",
  "day_of_week": "day_of_week6",
  "hour": "hour4",
  "minute": "minute4",
  "month": "month4",
  "second": "second0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

