RA2CE versions follow the format `v{MAJOR}.{MINOR}.{PATCH}` of [semantic versioning](https://semver.org/). A summary on how to increment these values is:

- `{PATCH}`, a patch release occurs for (security-bug) fixes, or at the end of a regular sprint where no new features were made.
- `{MINOR}`, a minor release happens when a new feature has been **fully** implemented (backwards compatible), usually at the end of a sprint.
- `{MAJOR}`, a major release means architectural changes that imply incompatibility with previous versions (backwards incompatible), this is released right after said changes are stable in `master`.

## When to release

After each development sprint (around two or three per year) we like to make a formal release of our `master` branch to 'pin point' the achieved progress. In addition, architectural changes (check also [supported python versions](#supported-python-versions) or critical bugs can result in a direct release (not necessarily related to a sprint).

## How to release

1. Create (and afterwards polish) the `changelog.md` draft entry with the changes for the upcoming release:
    ```bash
    pixi run -e dev cz changelog
    ```
    > You can also try with `--unreleased-version="v<x>.<y>.<z>"` where `x`, `y`, `z` are the major, minor, patch version (e.g. v1.0.3). This, however, might bring problems when trying to execute step 2.

2. Update the version and create a tag with a specific increment type (check step 3 for automatic increment):
    ```bash
    pixi run -e dev cz bump --increment <increment_type>
    ```
    where `increment_type` is `MAJOR`, `MINOR` or `PATCH`, depending on the impact of the release.
    Note the resulting version **should be identical** to the one given in the previous step.

3. Update the version and create a tag an automatic increment type. This will be the desired option if you want commitizen to estimate what is the most optimal bump:
    ```bash
    pixi run -e dev cz bump
    ```

4. Push the release:
    ```bash
    git push --tag
    git push --force
    ```
## Supported python versions

We aim for ra2ce to be in line with the current supported versions of Python, an overview of their release strategy can be found in their [active Python releases](https://www.python.org/downloads/). At the moment of writing these are the supported versions and when will our support drop (in line with the aformentioned Python strategy)

### Python version support schedule

Ordered from newest to oldest.

| Python versions | From Ra2ce version | Date of introduction | Ends of support |
| ------ | ----- | ------ | ------ |
| `3.14` | `1.2.0` | 2026.Q1 | 2030.Q4 |
| `3.13` | `1.2.0` | 2026.Q1 | 2029.Q4 |
| `3.12` | `1.2.0` | 2026.Q1 | 2028.Q4 |
| `3.11` | `1.0.0` | 2025.Q1 | 2027.Q4 |
| `3.10` | `0.4` | 2022.Q3 | 2025.Q1|
| `3.9` | `0.1.1` | 2022.Q3 | 2023.Q2 |
| `3.8` | `0.1.1` | 2022.Q3 | 2023.Q2 |
| `>=3.5, <3.9` | `0.0.1` | 2021.Q2 | 2021.Q3|

### Python version Ra2ce support

Ordered from newest to oldest.

| Ra2ce version | `3.14` | `3.13` | `3.12` | `3.11` | `3.10` | `<3.10` |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| `1.2.0` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_multiplication_x: | :heavy_multiplication_x: |
| `1.1.0` | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_check_mark: | :heavy_multiplication_x: | :heavy_multiplication_x: |
| `1.0.0` | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_check_mark: | :heavy_multiplication_x: | :heavy_multiplication_x: |
| `>=0.4.0, <1.0.0` | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_check_mark: | :heavy_multiplication_x: |
| `0.1.1` | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | `>=3.8, <3.10` |
| `0.0.1` | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | :heavy_multiplication_x: | `>=3.5, <3.9` |