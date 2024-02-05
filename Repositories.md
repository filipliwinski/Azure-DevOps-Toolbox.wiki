    . ".\src\git\Repositories.ps1"

# Get-Repositories

Retrieves all project repositories.

Returns an array with [GitRepository](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/repositories/get#gitrepository) objects.

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |

    Get-Repositories

# Get-Repository

Gets the repository with the specified identifier.

Returns a [GitRepository](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/repositories/get#gitrepository) object.

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |
| id | Identifier of the repository. | true |  |

    Get-Repository -id '6d309d72-2d3c-4ef0-8deb-c9809d5bcbbf'

# Get-RepositoryByName

Gets the repository with the specified name.

Returns a [GitRepository](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/repositories/get?view=azure-devops-rest-4.1&tabs=HTTP#gitrepository) object.

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |
| name | Specifies the repository name. | true |  |

    Get-RepositoryByName -name 'Repository A'

# Remove-Repository

Removes the repository with the specified identifier.

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |
| id | Identifier of the repository. | true |  |

    Remove-Repository -id '6d309d72-2d3c-4ef0-8deb-c9809d5bcbbf'

# New-Repository

Creates a new repository with the provided name.

Returns the created [GitRepository](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/repositories/get?view=azure-devops-rest-4.1&tabs=HTTP#gitrepository) object.

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |
| name | Specifies the repository name. | true |  |

    New-Repository -name 'Repository A'

# Export-Repositories

Exports repositories data as JSON to a file and saves it to the specified location (separate file for each repository).

**Parameters**

| Name | Description | Required | Default value |
|---|---|---|---|
| useTargetProject |  | false |  |
| outputPath | Specifies the location of the output file. | false |  |

    Export-Repositories
