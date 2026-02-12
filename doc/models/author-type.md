
# Author Type

*This model accepts additional fields of type object.*

## Structure

`AuthorType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Optional | Email id of the committer |
| `Username` | `string` | Optional | Username of the committer |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "email": "email0",
  "username": "username6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

