
# Revoke Refresh Tokens Response

*This model accepts additional fields of type object.*

## Structure

`RevokeRefreshTokensResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `string` | Required | Result message describing the outcome of the refresh token revocation operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data": "data4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

