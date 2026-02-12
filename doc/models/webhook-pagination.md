
# Webhook Pagination

*This model accepts additional fields of type object.*

## Structure

`WebhookPagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RecordOffset` | `int` | Required | The starting record number from where the records are included. |
| `RecordSize` | `int` | Required | The number of records included in the response. |
| `TotalCount` | `int` | Required | Total number of webhook configurations available. |
| `HasMore` | `bool` | Required | Indicates whether more records are available beyond the current response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 196,
  "record_size": 204,
  "total_count": 102,
  "has_more": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

