
# Export Options

Flags to specify additional options for export. This will only be active when UserDefinedId in TML is enabled.

*This model accepts additional fields of type object.*

## Structure

`ExportOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IncludeObjIdRef` | `bool?` | Optional | Boolean Flag to export Object ID of referenced object. This flag will work only after the Object ID feature has been enabled. Please contact support to enable the feature.<br><br>**Default**: `false` |
| `IncludeGuid` | `bool?` | Optional | Boolean flag to export guid of the object. This flag will work only after the Object ID feature has been enabled. Please contact support to enable the feature.<br><br>**Default**: `true` |
| `IncludeObjId` | `bool?` | Optional | Boolean flag to export Object ID of the object. This flag will work only after the Object ID feature has been enabled. Please contact support to enable the feature.<br><br>**Default**: `true` |
| `ExportWithAssociatedFeedbacks` | `bool?` | Optional | Boolean flag indicating whether to export associated feedbacks of the object. This will only be respected when the object can have feedbacks. <br/>  <span class="since-beta-tag">Version: 10.7.0.cl or later</span><br><br>**Default**: `false` |
| `ExportColumnSecurityRules` | `bool?` | Optional | Boolean flag indicating whether to export column security rules of the object. This will only be respected when the object can have column security rules and export_associated is true. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.12.0.cl or later</span><br><br>**Default**: `false` |
| `ExportWithColumnAliases` | `bool?` | Optional | Boolean flag indicating whether to export column aliases of the model. This will only be respected when the object can have column aliases. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.13.0.cl or later</span><br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "include_obj_id_ref": false,
  "include_guid": true,
  "include_obj_id": true,
  "export_with_associated_feedbacks": false,
  "export_column_security_rules": false,
  "export_with_column_aliases": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

