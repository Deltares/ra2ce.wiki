RA2CE versions follow the format `v{MAJOR}.{MINOR}.{PATCH}` of [semantic versioning](https://semver.org/). A summary on how to increment these values is:

- `{PATCH}`, a patch release occurs for (security-bug) fixes, or at the end of a regular sprint where no new features were made.
- `{MINOR}`, a minor release happens when a new feature has been **fully** implemented (backwards compatible), usually at the end of a sprint.
- `{MAJOR}`, a major release means architectural changes that imply incompatibility with previous versions (backwards incompatible), this is released right after said changes are stable in `master`.

# How to release

1. Create (and afterwards polish) the `changelog.md` draft entry with the changes for the upcoming release:
    ```bash
    cz changelog
    ```
    > You can also try with `--unreleased-version="v<x>.<y>.<z>"` where `x`, `y`, `z` are the major, minor, patch version (e.g. v1.0.3). This, however, might bring problems when trying to execute step 2.

2. Update the version and create a tag:
    ```bash
    cz bump --increment <increment_type>
    ```
    where `increment_type` is `MAJOR`, `MINOR` or `PATCH`, depending on the impact of the release.
    Note the resulting version should be identical to the one given in the previous step.

3. Push the release:
    ```bash
    git push --tag
    git push --force
    ```
