
# Force Logout Users Request

*This model accepts additional fields of type object.*

## Structure

`ForceLogoutUsersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifiers` | `List<string>` | Optional | GUID or name of the users for force logging out their sessions. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifiers": [
    "user_identifiers8",
    "user_identifiers9",
    "user_identifiers0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

