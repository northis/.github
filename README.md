# .github

Macro rules for my projects. One place to change how they are versioned, tagged
and released. Everything here is opt-in: it applies only to repositories that
reference it, never to organizations where I am just a contributor.

## Enable in a project

`.github/workflows/release.yml` in the project (branch name must match the
project's default branch):

```yaml
name: Release
on:
  push:
    branches: [master]
permissions:
  contents: write
jobs:
  release:
    uses: northis/.github/.github/workflows/python-release.yml@master
```

That file *is* the registration. No list to maintain anywhere else: a project is
covered if and only if it contains this file.

## What a release does

On every push to the default branch:

1. Reads the last tag matching `v*` and computes the next version.
2. Runs `python -m pytest` when `tests/` exists, installing the project
   (`pyproject.toml`) or its `requirements*.txt`.
3. Writes the new version into `pyproject.toml` and deletes `RELEASE_NOTES.md`,
   committing both as `chore(release): vX.Y.Z [skip ci]`.
4. Tags the commit, pushes the tag, creates a GitHub Release whose body is
   `RELEASE_NOTES.md`, or GitHub's generated notes when that file is absent.

The git tag is the source of truth. Nothing is bumped by hand, and a commit
created by the release is skipped by CI so it cannot loop.

## Rules

- Default bump is **minor**: every change becomes a new minor version.
- Per project override, in that project's caller file:

  ```yaml
  jobs:
    release:
      uses: northis/.github/.github/workflows/python-release.yml@master
      with:
        bump: patch        # or major
  ```

- `test: false` skips the test gate (only for projects whose tests need extras
  or services that the release runner cannot provide).
- Turning it off: delete the caller file. Nothing else changes.

## AGENTS.md in each project

```markdown
## Releases
Do not edit versions or tags. When work is finished, commit and push to
`master` without asking — CI bumps the minor version, tags and publishes a
GitHub Release.

Before that final push, write `RELEASE_NOTES.md` at the repo root: 3-6 short
bullets on what changed. The release uses it as the release body and deletes it
in the release commit. Missing file means GitHub's generated notes.
```

## Pinning

`@master` means every project picks up the latest version of the workflow
immediately. If the shared workflow ever breaks everything at once, switch the
projects to `@v1` and move that tag deliberately.
