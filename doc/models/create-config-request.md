
# Create Config Request

*This model accepts additional fields of type object.*

## Structure

`CreateConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RepositoryUrl` | `string` | Required | URL for connecting to remote repository |
| `Username` | `string` | Required | Username to authenticate connection to remote repository |
| `AccessToken` | `string` | Required | Access token corresponding to the user to authenticate connection to remote repository |
| `OrgIdentifier` | `string` | Optional | Applicable when Orgs is enabled in the cluster<br><br>List of Org ids or name. Provide value -1 for cluster level. Example : ["OrgID1-or-Name1", "OrgID2-or-Name2"]<br><br>Note: If no value is specified, then the configurations will be returned for all orgs the user has access to  <br/>  <span class="since-beta-tag">Version: 9.5.0.cl or later</span> |
| `BranchNames` | `List<string>` | Optional | List the remote branches to configure. Example:[development, production] |
| `CommitBranchName` | `string` | Optional | Name of the remote branch where objects from this Thoughtspot instance will be versioned. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `EnableGuidMapping` | `bool?` | Optional | Maintain mapping of guid for the deployment to an instance <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span><br><br>**Default**: `true` |
| `ConfigurationBranchName` | `string` | Optional | Name of the branch where the configuration files related to operations between Thoughtspot and version control repo should be maintained.<br><br>Note: If no branch name is specified, then by default, ts_config_files branch is considered. Ensure this branch exists before configuration. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "repository_url": "repository_url2",
  "username": "username2",
  "access_token": "access_token0",
  "enable_guid_mapping": true,
  "org_identifier": "org_identifier0",
  "branch_names": [
    "branch_names7"
  ],
  "commit_branch_name": "commit_branch_name2",
  "configuration_branch_name": "configuration_branch_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

