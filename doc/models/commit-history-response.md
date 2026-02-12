
# Commit History Response

*This model accepts additional fields of type object.*

## Structure

`CommitHistoryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Committer` | [`CommiterType`](../../doc/models/commiter-type.md) | Required | - |
| `Author` | [`AuthorType`](../../doc/models/author-type.md) | Required | - |
| `Comment` | `string` | Required | Comments associated with the commit |
| `CommitTime` | `string` | Required | Time at which the changes were committed. |
| `CommitId` | `string` | Required | SHA id associated with the commit |
| `Branch` | `string` | Required | Branch where changes were committed |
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
  "comment": "comment8",
  "commit_time": "commit_time2",
  "commit_id": "commit_id8",
  "branch": "branch0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

