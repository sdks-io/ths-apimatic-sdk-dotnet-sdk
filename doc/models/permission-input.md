
# Permission Input

Details of users or groups.

*This model accepts additional fields of type object.*

## Structure

`PermissionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Principal` | [`PrincipalsInput`](../../doc/models/principals-input.md) | Required | - |
| `ShareMode` | [`ShareMode`](../../doc/models/share-mode.md) | Required | Object share mode. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "principal": {
    "identifier": "identifier2",
    "type": "USER",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "share_mode": "MODIFY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

