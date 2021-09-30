    . ".\src\git\Repositories.ps1"

# Get-Repositories

Gets all repositories for the specified project.

Returns an array with repositories.

## Parameters

| Name | Description | Required | Default value |
|---|---|---|---|
| projectName | Specifies the project name. | true |  |
| apiClient | Specifies the API client to use. | true |  |

    Get-Repositories -projectName 'Azure DevOps Toolbox' -apiClient $apiClient

# Get-RepositoryByName

Gets a repository with the specified name.

Returns an object with the repository details.

## Parameters

| Name | Description | Required | Default value |
|---|---|---|---|
| projectName | Specifies the project name. | true |  |
| repositoryName| Specifies the repository name. | true |  |
| apiClient | Specifies the API client to use. | true |  |

    Get-RepositoryByName -projectName 'Azure DevOps Toolbox' -repositoryName 'Repository A' -apiClient $apiClient