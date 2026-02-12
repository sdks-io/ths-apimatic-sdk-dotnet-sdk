
# Repo Config Object

*This model accepts additional fields of type object.*

## Structure

`RepoConfigObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RepositoryUrl` | `string` | Optional | Remote repository URL configured |
| `Username` | `string` | Optional | Username to authenticate connection to the version control system |
| `CommitBranchName` | `string` | Optional | Name of the remote branch where objects from this Thoughtspot instance will be versioned. |
| `Branches` | `List<string>` | Optional | Branches that have been pulled in local repository |
| `EnableGuidMapping` | `bool?` | Optional | Maintain mapping of guid for the deployment to an instance |
| `ConfigurationBranchName` | `string` | Optional | Name of the branch where the configuration files related to operations between Thoughtspot and version control repo should be maintained. |
| `Org` | [`Org`](../../doc/models/org.md) | Optional | The current Org context of the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "repository_url": "repository_url0",
  "username": "username0",
  "commit_branch_name": "commit_branch_name0",
  "branches": [
    "branches8",
    "branches9"
  ],
  "enable_guid_mapping": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

