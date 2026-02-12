
# Revert Response

*This model accepts additional fields of type object.*

## Structure

`RevertResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Committer` | [`CommiterType`](../../doc/models/commiter-type.md) | Optional | - |
| `Author` | [`AuthorType`](../../doc/models/author-type.md) | Optional | - |
| `Comment` | `string` | Optional | Comments associated with the commit |
| `CommitTime` | `string` | Optional | Time at which the changes were committed. |
| `CommitId` | `string` | Optional | SHA id associated with the commit |
| `Branch` | `string` | Optional | Branch where changes were committed |
| `CommittedFiles` | [`List<CommitFileType>`](../../doc/models/commit-file-type.md) | Optional | Files that were pushed as part of this commit |
| `RevertedMetadata` | [`List<RevertedMetadata>`](../../doc/models/reverted-metadata.md) | Optional | Metadata of reverted file of this commit |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "committer": {
    "email": "email2",
    "username": "username6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "author": {
    "email": "email6",
    "username": "username0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "comment": "comment2",
  "commit_time": "commit_time6",
  "commit_id": "commit_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

