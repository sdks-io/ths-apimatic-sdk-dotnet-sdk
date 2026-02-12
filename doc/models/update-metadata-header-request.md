
# Update Metadata Header Request

*This model accepts additional fields of type object.*

## Structure

`UpdateMetadataHeaderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HeadersUpdate` | [`List<HeaderUpdateInput>`](../../doc/models/header-update-input.md) | Required | List of header objects to update. |
| `OrgIdentifier` | `string` | Optional | Unique ID or name of the organization. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "headers_update": [
    {
      "attributes": [
        {
          "name": "name4",
          "value": "value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier2",
      "type": "ACTION_OBJECT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "org_identifier": "org_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

