
# Send Message Request

*This model accepts additional fields of type object.*

## Structure

`SendMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | ID of the metadata object, such as a Worksheet or Model, to use as a data source for the conversation. |
| `Message` | `string` | Required | A message string with the follow-up question to continue the conversation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier4",
  "message": "message4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

