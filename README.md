[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![#yourfirstpr](https://img.shields.io/badge/first--timers--only-friendly-blue.svg)](https://github.com/nanoframework/Home/blob/main/CONTRIBUTING.md) [![Discord](https://img.shields.io/discord/478725473862549535.svg?logo=discord&logoColor=white&label=Discord&color=7289DA)](https://discord.gg/gCyBu8T)

![nanoFramework logo](https://raw.githubusercontent.com/nanoframework/Home/main/resources/logo/nanoFramework-repo-logo.png)

-----

## GitHub Action for .NET **nanoFramework** dependencies updater

This action installs the nanodu .NET tool and updates the NuGet packages of .NET nanoFramework solutions living in a GitHub repository.

## Which version to use

There are two versions of this action. Pick the one that matches the project style of your solution.

| |`nanoframework/nanodu@v2`|`nanoframework/nanodu@v1`|
|---|---|---|
|Projects|SDK-style (`.csproj` with `nanoFramework.NET.Sdk`)|Legacy (`.nfproj` with `packages.config`)|
|Solutions|`.slnx` and `.sln`|`.sln` and `.slnx`|
|Packages are declared in|`PackageReference` items|`packages.config`|
|Files updated|`.csproj` and `packages.lock.json`|`.nfproj`, `packages.config`, `packages.lock.json` and `.nuspec`|
|nanodu tool|2.x|1.x|

`v2` does not update `.nfproj` projects and `v1` does not update SDK-style projects. A repository with branches in different styles has to use the matching version for each branch.

With `v2`, preview versions are by default only proposed for packages already on a preview version. Set `previewPackages` to allow them for all packages, or `stablePackages` to never propose them.

### Inputs
|Name               |Default                            |Options                        |Description|
|---                |---                                |---                            |---|
|`workingDirectory` |_root_ Repository workspace path   |_optional_ folder path         |Use when targeting Solution file(s) other than in the repository root folder.|
|`branchToPr`       |_main_                             |_branch_                       |Name of branch to which submit the PR with the updates.|
|`stablePackages`   |`true`                             |`true`/`false`                 |Use _true_ for `stable` NuGet package versions.|
|`previewPackages`  |`false`                            |`true`/`false`                 |Use _true_ for `preview` NuGet package versions.|
|`solutionsToCheck` |All                                |_optional_ string path(s)      |List of Solution(s) to update in the current `workingDirectory`.|
|`reposToUpdate`    |None                               |_optional_ repository names    |List of (dependent upstream) repository(es) to update. [internal use only].|
|`exclusionList`    |None                               |_optional_ solution list       |List of solution(s) to exclude from update. Comma separated list.|
|`excludePaths`     |None                               |_optional_ path list           |List of paths to exclude from the update. Comma separated.|
|`gitHubUser`       |                                   |                               |GitHub user for creating PR.|
|`gitHubEmail`      |                                   |                               |GitHub user email for creating PR.|
|`gitHubAuth`       |                                   |                               |GitHub Personal Access Token for creating PR.|
|`nugetConfig`      |                                   |                               |Path to nuget.config file to use for NuGet operations.|
|`repoOwner`        |                                   |                               |Repository owner on GitHhub. github.com/**[repoOwner]**/repositoryName.|
|`useTokenForClone` |                                   |                               |Should use token for cloning repositories (required when working with private repositories).|

## Example usage

The examples below are for SDK-style projects. For legacy projects use `nanoframework/nanodu@v1`, with the same inputs.

Update dependencies of library in repository where this action is being executed using preview NuGet packages.

```yaml
- uses: nanoframework/nanodu@v2
  env:
    GITHUB_TOKEN: ${{ github.token }}
  with:
    previewPackages: true
```

Update dependencies of `MyLibrary.slnx` solution using stable NuGet packages.

```yaml
- uses: nanoframework/nanodu@v2
  env:
    GITHUB_TOKEN: ${{ github.token }}
  with:
    stablePackages: true
    solutionsToCheck: 'MyLibrary.slnx'
```

Update dependencies on several repositories using stable NuGet packages and a NuGet.config file.

```yaml
- uses: nanoframework/nanodu@v2
  env:
    GITHUB_TOKEN: ${{ github.token }}
  with:
    stablePackages: true
    nugetConfig: 'C:\repos\NuGet.config'
    reposToUpdate: >
      System.Net.Http
      System.Net.WebSockets
      System.Device.WiFi
      nanoFramework.m2mqtt
      nanoFramework.Azure.Devices
```

Update dependencies on all solutions, except `MyLibrary` and `MyOtherLibrary`, using preview NuGet packages.

```yaml
- uses: nanoframework/nanodu@v2
  env:
    GITHUB_TOKEN: ${{ github.token }}
  with:
    previewPackages: true
    solutionsToCheck: 'MyLibrary.slnx'
    exclusionList: 'MyLibrary,MyOtherLibrary'
```

Update dependencies while excluding specific paths from processing.

```yaml
- uses: nanoframework/nanodu@v2
  env:
    GITHUB_TOKEN: ${{ github.token }}
  with:
    stablePackages: true
    excludePaths: 'test/,samples/'
```

## Authentication

In order to run properly this action requires authentication. There are two ways to accomplish this:

1. Setting up the GitHub token as an environment variable. There are numerous ways of doing this.
On the examples above it's being set on the action itself. If that's done elsewhere before the action runs, there is no need to do it again.
1. Passing a Personal Access Token in the `gitHubAuth` parameter. This is required if there are GitHub actions or workflows that run as consequence of that PR being created. This is because of a GitHub security feature that prevents recurring runs when using the repository default token. For more details please read the documentation [here](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow).

## Feedback and documentation

For documentation, providing feedback, issues and finding out how to contribute please refer to the [Home repo](https://github.com/nanoframework/Home).

Join our Discord community [here](https://discord.gg/gCyBu8T).

## Credits

The list of contributors to this project can be found at [CONTRIBUTORS](https://github.com/nanoframework/Home/blob/main/CONTRIBUTORS.md).

## License

The **nanoFramework** Class Libraries are licensed under the [MIT license](LICENSE.md).

## Code of Conduct

This project has adopted the code of conduct defined by the Contributor Covenant to clarify expected behaviour in our community.
For more information see the [.NET Foundation Code of Conduct](https://dotnetfoundation.org/code-of-conduct).

## .NET Foundation

This project is supported by the [.NET Foundation](https://dotnetfoundation.org).
