## Merge latest PRs
- Merge latest Pull Requests into `main` that are for the latest release
- Pull Requests and Bug Fixes go directly into `main` after basic testing

## Test release

#### Prepare test release
- update `main` from remote
  - `git pull origin main`
- make sure version is updated in `pyproject.toml`
  - under the `[tool.poetry]`, update the version to the "vMAJOR.MINOR.PATCH-alpha.ITERATION"
  - Example for `v0.2.6-apha.1`:
```
[tool.poetry]
name = "SciDataLib"
version = "v0.2.6-alpha.1"
...
```
  - if this was not done, commit this change before tagging
- create the test tag
  - "test-vMAJOR.MINOR.PATCH-alpha.ITERATION"
  - e.g. `git tag test-v1.2.3-alpha.4`

#### Automatically deploy test release via tag to [TestPyPi](https://test.pypi.org/project/scidatalib)
- after creating the test tag previously, push latest tags
  - `git push --tags`
- check GitHub Actions release
  - pushing the tag will initiate the GitHub Actions `.github/workflows/test-releases.yml` workflow, called "Release to TestPyPi"
  - ensure the "Build Python package and Upload to TestPyPi" setup completes successfully to upload to the package to TestPyPi
  - look for the new package on the SciDataLib TestPyPi list: https://test.pypi.org/project/scidatalib/#history

#### Manually deploy test release to [TestPyPi](https://test.pypi.org/project/scidatalib)
- after creating the test tag previously, prepare the release using poetry:
```
poetry build
```
- configure the TestPyPi for publication of the package:
```
poetry config repositories.testpypi https://test.pypi.org/legacy/
```
- publish the package using `USERNAME` and `PASSWORD`:
```
poetry publish -r testpypi --username "<USERNAME>" --password "<PASSWORD>"
```


## Release


#### Prepare release
- update `main` from remote
  - `git pull origin main`
- make sure version is updated in `pyproject.toml`
  - under the `[tool.poetry]`, update the version to the "vMAJOR.MINOR.PATCH"
  - Example for `v0.2.6`:
```
[tool.poetry]
name = "SciDataLib"
version = "v0.2.6"
...
```
  - if this was not done, commit this change before tagging

#### Create release via the UI (preferred)

Using the [GitHub release instructions](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes), you can tag and release and generate release notes automatically from the UI.


#### Create the tag locally
To tag locally, use the following to tag with proper format of the version tag, "vMAJOR.MINOR.PATCH":
  - e.g. `git tag v0.2.6`

#### Automatically deploy release via tag to [PyPi](https://pypi.org/project/scidatalib)
- if tag was created locally, push latest tags; if using the UI, skip to next step
  - `git push --tags`

- check GitHub Actions release
  - pushing the tag will initiate the GitHub Actions `.github/workflows/releases.yml` workflow, called "Release to PyPi"
  - ensure the "Build Python package and Upload to PyPi" setup completes successfully to upload to the package to PyPi
  - look for the new package on the SciDataLib PyPi list: https://pypi.org/project/scidatalib/#history

#### Manually deploy release to [PyPi](https://pypi.org/project/scidatalib)
- after creating the tag previously, prepare the release using poetry:
```
poetry build
```
- publish the package using `USERNAME` and `PASSWORD`:
```
poetry publish --username "<USERNAME>" --password "<PASSWORD>"
```

