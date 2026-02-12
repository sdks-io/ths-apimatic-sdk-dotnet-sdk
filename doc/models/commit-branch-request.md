
# Commit Branch Request

*This model accepts additional fields of type object.*

## Structure

`CommitBranchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`List<MetadataObject>`](../../doc/models/metadata-object.md) | Required | Metadata objects. |
| `DeleteAware` | `bool?` | Optional | Delete the tml files from version control repo if it does not exist in the ThoughSpot instance<br><br>**Default**: `true` |
| `BranchName` | `string` | Optional | Name of the remote branch where object should be pushed<br><br>Note: If no branch_name is specified, then the commit_branch_name will be considered. |
| `Comment` | `string` | Required | Comment to be added to the commit |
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
  "delete_aware": true,
  "comment": "comment2",
  "branch_name": "branch_name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

