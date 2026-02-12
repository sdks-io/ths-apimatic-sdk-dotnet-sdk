
# Publish Metadata Request

*This model accepts additional fields of type object.*

## Structure

`PublishMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`List<PublishMetadataListItem>`](../../doc/models/publish-metadata-list-item.md) | Required | Metadata objects to be published. |
| `OrgIdentifiers` | `List<string>` | Required | Unique ID or name of orgs to which metadata objects should be published. |
| `SkipValidation` | `bool?` | Optional | Skip validations of objects to be published. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "org_identifiers": [
    "org_identifiers9",
    "org_identifiers0",
    "org_identifiers1"
  ],
  "skip_validation": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

