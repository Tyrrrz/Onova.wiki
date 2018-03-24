`LocalPackageResolver` can be used for resolving packages from file system, most commonly used for updating applications via network drives.

To initialize `LocalPackageResolver` you need to specify two parameters:
- `repositoryDirPath` -- path to the package repository directory.
- `fileNamePattern` -- pattern used to match package file names.

For example, imagine you have this directory that functions as a package repository:
```
\some\path\MyApplicaton\Packages\
..
MyApplication-v1.0.zip
MyApplication-v1.1.zip
MyApplication-v1.1.1.zip
MyApplication-v1.2.zip
MyApplication.zip
SomeUnrelatedFile.txt
NotAPackage.zip
```

You would want to set `repositoryDirPath` to `\some\path\MyApplicaton\Packages\` and `fileNamePattern` to `MyApplication-v*.zip`. This matches only the first 4 files in the example list.

Package versions are extracted from the file names using a simple regular expression. If the version could not be extracted, the file is ignored.