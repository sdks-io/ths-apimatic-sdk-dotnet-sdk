
# Import Metadata Tml Async Request

*This model accepts additional fields of type object.*

## Structure

`ImportMetadataTmlAsyncRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataTmls` | `List<string>` | Required | Details of TML objects. |
| `CreateNew` | `bool?` | Optional | If selected, creates TML objects with new GUIDs.<br><br>**Default**: `false` |
| `AllOrgsOverride` | `bool?` | Optional | If import is happening from all orgs context.<br><br>**Default**: `false` |
| `ImportPolicy` | [`ImportPolicy2?`](../../doc/models/import-policy-2.md) | Optional | <div><span class="since-beta-tag">Version: 10.5.0.cl or later</span></div><br>Policy to be followed while importing the TML. Valid values are [PARTIAL_OBJECT, PARTIAL, VALIDATE_ONLY, ALL_OR_NONE]<br>**Default**: `ImportPolicy2.PARTIAL_OBJECT` |
| `SkipDiffCheck` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.6.0.cl or later</span></div><br>Boolean Flag to skip TML diff check before processing object TMLs.<br>**Default**: `false` |
| `EnableLargeMetadataValidation` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.5.0.cl or later</span></div><br>Boolean to indicate if the large metadata validation should be enabled.<br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_tmls": [
    "metadata_tmls9"
  ],
  "create_new": false,
  "all_orgs_override": false,
  "import_policy": "PARTIAL_OBJECT",
  "skip_diff_check": false,
  "enable_large_metadata_validation": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

