
# Conversation Settings Input

*This model accepts additional fields of type object.*

## Structure

`ConversationSettingsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EnableContextualChangeAnalysis` | `bool?` | Optional | Enable contextual change analysis.<br><br>**Default**: `false` |
| `EnableNaturalLanguageAnswerGeneration` | `bool?` | Optional | Enable natural language to answer generation.<br><br>**Default**: `true` |
| `EnableReasoning` | `bool?` | Optional | Enable reasoning.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "enable_contextual_change_analysis": false,
  "enable_natural_language_answer_generation": true,
  "enable_reasoning": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

