
# Response Copy Object

*This model accepts additional fields of type object.*

## Structure

`ResponseCopyObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataId` | `string` | Optional | The unique identifier of the object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

