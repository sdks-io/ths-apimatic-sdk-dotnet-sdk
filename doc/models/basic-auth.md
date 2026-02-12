
# Basic Auth

Basic Auth: Basic authentication involves sending a verified username and password with your request.

*This model accepts additional fields of type object.*

## Structure

`BasicAuth`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Password` | `string` | Optional | Password for the basic authentication |
| `Username` | `string` | Optional | Username for the basic authentication |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "password": "password2",
  "username": "username2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

