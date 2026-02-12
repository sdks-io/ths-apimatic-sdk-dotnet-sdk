
# Login Request

*This model accepts additional fields of type object.*

## Structure

`LoginRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Username` | `string` | Optional | Username of the ThoughtSpot user |
| `Password` | `string` | Optional | Password of the user account |
| `OrgIdentifier` | `string` | Optional | ID of the Org context to log in to. If Org ID is not specified, the user will be logged in to the Org context of their previous login session. |
| `RememberMe` | `bool?` | Optional | A flag to remember the user session. When set to true, a session cookie is created and used in subsequent API requests.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "remember_me": false,
  "username": "username6",
  "password": "password8",
  "org_identifier": "org_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

