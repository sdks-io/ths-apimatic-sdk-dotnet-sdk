
# Response Post Upgrade Failed Entity

Unique ID of the worksheet that failed post-upgrade.

*This model accepts additional fields of type object.*

## Structure

`ResponsePostUpgradeFailedEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | - |
| `Name` | `string` | Required | Name of the worksheet that failed post-upgrade. |
| `Error` | `string` | Required | Error details related to the post-upgrade failure. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "error": "error2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

