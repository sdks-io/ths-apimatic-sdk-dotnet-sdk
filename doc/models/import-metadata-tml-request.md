
# Import Metadata Tml Request

*This model accepts additional fields of type object.*

## Structure

`ImportMetadataTmlRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataTmls` | `List<string>` | Required | Details of TML objects.<br><br>**Note: importing TML in YAML format, when coming directly from our Playground, is currently requires manual formatting. For more details on the workaround, please click [here](https://developers.thoughtspot.com/docs/known-issues#_version_9_12_0_cl)** |
| `ImportPolicy` | [`ImportPolicy1?`](../../doc/models/import-policy-1.md) | Optional | Specifies the import policy for the TML import.<br><br>**Default**: `ImportPolicy1.PARTIAL` |
| `CreateNew` | `bool?` | Optional | If selected, creates TML objects with new GUIDs.<br><br>**Default**: `false` |
| `AllOrgsOverride` | `bool?` | Optional | If import is happening from all orgs context.<br><br>**Default**: `false` |
| `SkipDiffCheck` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.6.0.cl or later</span></div><br>Boolean Flag to skip TML diff check before processing object TMLs.<br>**Default**: `false` |
| `EnableLargeMetadataValidation` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.5.0.cl or later</span></div><br>Boolean to indicate if the large metadata validation should be enabled.<br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_tmls": [
    "metadata_tmls5"
  ],
  "import_policy": "PARTIAL",
  "create_new": false,
  "all_orgs_override": false,
  "skip_diff_check": false,
  "enable_large_metadata_validation": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

