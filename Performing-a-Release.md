Releases are (at the moment) managed by CI system for uploads to pypi.

## Steps to Pypi Release

1. Update [pyproject.toml](https://github.com/myriad-opensource/samwell/blob/5700825a6810f2422f4cfaa5d06efe3f50570b21/pyproject.toml) to bump version as appropriate under [semantic versioning standards](https://semver.org/) and add any new authors who contributed to new code in the release you're making

2. Add a git tag to the `master` branch of the repo. To do this navigate to the samwell repo in your terminal, ensure you've checked out the latest version of the `master` branch, and use the following commands:
```
git tag <NEW_VERSION_STRING>
git push origin <NEW_VERSION_STRING>
``` 

3. Make a new release via Github (see [this webpage](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release) for instructions on creating a release. Be sure to include descriptive release notes.

This will trigger CI, that should, if approved, push the new release to pypi.

