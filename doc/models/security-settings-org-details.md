
# Security Settings Org Details

Org details for security settings.

*This model accepts additional fields of type object.*

## Structure

`SecuritySettingsOrgDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | Unique identifier of the org. |
| `Name` | `string` | Optional | Name of the org. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": 188,
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

