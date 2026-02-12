
# Share Permissions Input

*This model accepts additional fields of type object.*

## Structure

`SharePermissionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Principal` | [`PrincipalsInput`](../../doc/models/principals-input.md) | Required | - |
| `ShareMode` | [`ShareMode1`](../../doc/models/share-mode-1.md) | Required | Type of access to the shared object |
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
  "share_mode": "READ_ONLY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

