Template
=====

## Setup

- Modify the [Packages/dev.hai-vr.CHANGEME/package.json](Packages/dev.hai-vr.CHANGEME/package.json) file to modify the *name* key (`dev.hai-vr.changeme`).
- Rename the [Packages/dev.hai-vr.CHANGEME](Packages/dev.hai-vr.CHANGEME) directory.
- Modify [.github/workflows/release.yml](.github/workflows/release.yml) to modify the *env.packageName* key (`dev.hai-vr.changeme`).

Depending on the project type:
- Remove FUNDING.yml if this is a private project.

License:
- Add LICENSE if this is a single-license project.
- Add LICENSE.md if this is a multi-license project.

## Releases

On release, do the following:

- Git:
  - Increment the version in package.json file.
  - Make a commit with a message that starts with `V` and does not end with a period (e.g. `V1.1.0 Add IK solver`).
- Documentation:
  - In the documentation, add the changelog in `/docs/changelogs/` directory.
  - Execute the `create-update` task in npm.
  - Edit the update log in `/updates/` directory.
- Publish:
  - Push the documentation.
  - Wait for the documentation to be published as a result of the push.
  - Execute the `Build Release` action in the project.
  - Edit the changelog of the published release to match the changelog from the documentation.
  - Execute the `Build and Publish Listing` in the listing.
