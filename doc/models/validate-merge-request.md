
# Validate Merge Request

*This model accepts additional fields of type object.*

## Structure

`ValidateMergeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceBranchName` | `string` | Required | Name of the branch from which changes need to be picked for validation |
| `TargetBranchName` | `string` | Required | Name of the branch where files will be merged |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "source_branch_name": "source_branch_name2",
  "target_branch_name": "target_branch_name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

