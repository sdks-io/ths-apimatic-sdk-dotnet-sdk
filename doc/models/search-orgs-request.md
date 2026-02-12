
# Search Orgs Request

*This model accepts additional fields of type object.*

## Structure

`SearchOrgsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifier` | `string` | Optional | ID or name of the Org |
| `Description` | `string` | Optional | Description of the Org |
| `Visibility` | [`Visibility8?`](../../doc/models/visibility-8.md) | Optional | Visibility of the Org |
| `Status` | [`Status3?`](../../doc/models/status-3.md) | Optional | Status of the Org |
| `UserIdentifiers` | `List<string>` | Optional | GUIDs or names of the users for which you want to retrieve the Orgs data |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier2",
  "description": "description0",
  "visibility": "SHOW",
  "status": "ACTIVE",
  "user_identifiers": [
    "user_identifiers0",
    "user_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

