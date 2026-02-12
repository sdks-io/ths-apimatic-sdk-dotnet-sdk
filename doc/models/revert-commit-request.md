
# Revert Commit Request

*This model accepts additional fields of type object.*

## Structure

`RevertCommitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`List<MetadataObject>`](../../doc/models/metadata-object.md) | Optional | Metadata objects. |
| `BranchName` | `string` | Optional | Name of the branch where the reverted version should be committed<br><br>Note: If no branch_name is specified, then the commit_branch_name will be considered. |
| `RevertPolicy` | [`RevertPolicy?`](../../doc/models/revert-policy.md) | Optional | Policy to apply when reverting a commit. Valid values: [ALL_OR_NONE, PARTIAL]<br><br>**Default**: `RevertPolicy.ALL_OR_NONE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "revert_policy": "ALL_OR_NONE",
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "branch_name": "branch_name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

