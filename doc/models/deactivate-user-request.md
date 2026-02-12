
# Deactivate User Request

*This model accepts additional fields of type object.*

## Structure

`DeactivateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Required | Unique ID or name of the user. |
| `BaseUrl` | `string` | Required | Base url of the cluster. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifier": "user_identifier8",
  "base_url": "base_url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

