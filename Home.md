Welcome to the Azure-DevOps-Toolbox wiki!

# Initial setup

To use Azure DevOps Toolkit, you need to go through a few steps in order to generate the required API clients and configure them properly. You can take a look at the [src/demo.ps1](https://github.com/filipliwinski/Azure-DevOps-Toolbox/blob/master/src/demo.ps1) file which contains all the necessary changes.

## Generating API clients

It is required that you generate the API client modules once you clone this repository. The detailed instruction for this can be found in the main [ReadMe](https://github.com/filipliwinski/Azure-DevOps-Toolbox/blob/master/README.md) file.

## Importing generated API Clients

Then you should dot source the API clients by putting the following line at the top of your script:

`. ".\..\auto_generated\ApiClients\<provide the target API version>.ps1"`

Make sure to set the correct target API version. The above links all the clients generated for the provided API version.

## Script configuration

Once the API clients have been generated and linked, you must provide the following variables before calling any functions:

- `$organization` - The name of the organization in Azure DevOps.
- `$projectName` - The name of the project in Azure DevOps.
- `$patToken` - A valid PAT token with required permissions.
- `$tfsServiceHost` - (only if using Azure DevOps Server) the URL of your server instance in the following format: `{server:port}/tfs`

By default all the actions will be performed using the provided Azure DevOps Instance. In some cases it may be required to provide configuration for the target Azure DevOps instance. This is needed when you use the `-useTargetProject` flag when calling a function.

> The `-useTargetProject` flag it is used in some functions, e.g., project migration.

- `$targetOrganization` - The name of the target organization in Azure DevOps.
- `$targetProjectName` - The name of the target project in Azure DevOps.
- `$targetPatToken` - A valid PAT token with required permissions.
- `$targetTfsServiceHost` - (only if using Azure DevOps Server) the URL of your target server instance in the following format: `{server:port}/tfs`
