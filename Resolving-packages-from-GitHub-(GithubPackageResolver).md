If your application is an open source project hosted on GitHub then it makes sense to use the GitHub releases feature to distribute updates. If you are already using GitHub releases and want to configure Onova then the setup is trivial.

To initialize `GithubPackageResolver` you need to specify these parameters:
- `repositoryOwner` -- repository owner.
- `repositoryName` -- repository name.
- `assetNamePattern` -- pattern used to match package asset names.

`GithubPackageResolver` requires that the release names contain a version string in them, which will be extracted using a regular expression to identify the package version. If the version could not be extracted, the release is ignored.

The actual package is expected to be part of the assets and the `assetNamePattern` will be used to find it.

Imagine you have a GitHub repository that has the following releases:
```
CoolCoder/MyApplication

v1.0
~ Initial release
- MyApplication.zip

v1.1 hotfix
~ Some fixes and stuff
- SomeOtherAsset.zip
- MyApplication.zip

v2.0
~ Complete rework
- MyApplication-2.0.zip
```

To correctly configure Onova for this repository, you need to initialize it with following values:
- `repositoryOwner` -- `CoolCoder`.
- `repositoryName` -- `MyApplication`.
- `assetNamePattern` -- `MyApplication*.zip`.

This will match the asset zip file containing the application in all 3 releases and extract package versions from release names -- `1.0`, `1.1`, `2.0`.

GitHub releases can also be marked as pre-releases, but since .NET assemblies don't support semantic versions, such releases are ignored.