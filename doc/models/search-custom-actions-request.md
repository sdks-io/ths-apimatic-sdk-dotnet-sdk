
# Search Custom Actions Request

*This model accepts additional fields of type object.*

## Structure

`SearchCustomActionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomActionIdentifier` | `string` | Optional | Name or ID of the custom action. |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the custom-action object. |
| `DefaultActionConfig` | [`DefaultActionConfigSearchInput`](../../doc/models/default-action-config-search-input.md) | Optional | Default Custom action configuration. This includes if the custom action is available on all visualizations. By default, a custom action is added to all visualizations and Answers. |
| `IncludeGroupAssociations` | `bool?` | Optional | When set to true, returns the associated groups for a custom action.<br><br>**Default**: `false` |
| `IncludeMetadataAssociations` | `bool?` | Optional | When set to true, returns the associated metadata for a custom action.<br><br>**Default**: `false` |
| `Metadata` | [`List<CustomActionMetadataTypeInput>`](../../doc/models/custom-action-metadata-type-input.md) | Optional | Search with a given metadata identifier. |
| `Type` | [`Type28?`](../../doc/models/type-28.md) | Optional | Filter the action objects based on type |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "include_group_associations": false,
  "include_metadata_associations": false,
  "custom_action_identifier": "custom_action_identifier4",
  "name_pattern": "name_pattern6",
  "default_action_config": {
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

