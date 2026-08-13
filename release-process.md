# Weekly Releases
## Before releasing

Run `./bump-version.sh --release` to remove `-dev` from the current version number.

Run `./build.sh` to build and package the artifacts.

Add and push the resulting changes to GitHub with a comment like `Update version to 0.01`.


## Upload the files to GitHub

Navigate to the [Gobz releases page](https://github.com/Poobslag/gobz/releases) and **Draft a new release**.

Set the fields appropriately:

| Field | Value |
| - | - |
| Tag Version | v?.???? |
| Target | main |
| Release title | ?.???? |
| Description | A few paragraphs about what changed in this release |

Upload the Windows and Linux releases to GitHub.

## Prepare next development release

After the release has settled down, run `./bump-version.sh` to bump the version number to the next dev release.
