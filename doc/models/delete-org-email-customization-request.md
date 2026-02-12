
# Delete Org Email Customization Request

*This model accepts additional fields of type object.*

## Structure

`DeleteOrgEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifiers` | `List<string>` | Optional | Unique identifier of the organization. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifiers": [
    "org_identifiers1",
    "org_identifiers2",
    "org_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

