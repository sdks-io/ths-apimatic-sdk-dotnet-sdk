
# Delete Connection Request

*This model accepts additional fields of type object.*

## Structure

`DeleteConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

