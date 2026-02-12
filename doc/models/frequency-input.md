
# Frequency Input

Configuration of schedule with cron expression

*This model accepts additional fields of type object.*

## Structure

`FrequencyInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CronExpression` | [`CronExpressionInput`](../../doc/models/cron-expression-input.md) | Required | Schedule selected cron expression. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "cron_expression": {
    "day_of_month": "day_of_month2",
    "day_of_week": "day_of_week8",
    "hour": "hour2",
    "minute": "minute2",
    "month": "month2",
    "second": "second2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

