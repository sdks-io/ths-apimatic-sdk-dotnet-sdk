
# Search Email Customization Request

*This model accepts additional fields of type object.*

## Structure

`SearchEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifiers` | `List<string>` | Optional | Unique ID or name of org <br/>  <span class="since-beta-tag">Version: 10.12.0.cl or later</span> |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifiers": [
    "org_identifiers7",
    "org_identifiers8",
    "org_identifiers9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

