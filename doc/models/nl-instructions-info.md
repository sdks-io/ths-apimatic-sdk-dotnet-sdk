
# Nl Instructions Info

*This model accepts additional fields of type object.*

## Structure

`NlInstructionsInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Instructions` | `List<string>` | Required | User instructions for natural language processing. |
| `Scope` | `string` | Required, Constant | Scope of the instruction.<br><br>**Value**: `"GLOBAL"` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "instructions": [
    "instructions1",
    "instructions2",
    "instructions3"
  ],
  "scope": "GLOBAL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

