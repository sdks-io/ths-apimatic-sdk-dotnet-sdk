
# Scope

*This model accepts additional fields of type object.*

## Structure

`Scope`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessType` | `string` | Required | Object access scope type. |
| `OrgId` | `int?` | Optional | Unique identifier of the metadata. |
| `MetadataId` | `string` | Optional | Unique identifier of the Org. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "access_type": "access_type4",
  "org_id": 242,
  "metadata_id": "metadata_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

