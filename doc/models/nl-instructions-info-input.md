
# Nl Instructions Info Input

*This model accepts additional fields of type object.*

## Structure

`NlInstructionsInfoInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Instructions` | `List<string>` | Required | User instructions for natural language processing. |
| `Scope` | `string` | Required, Constant | Scope of the instruction (USER or GLOBAL). Defaults to GLOBAL.<br><br>**Value**: `"GLOBAL"` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "instructions": [
    "instructions7"
  ],
  "scope": "GLOBAL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

