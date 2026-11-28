---
name: northis-new-feature
description: 'Use when starting, implementing or finishing a feature, fix or change in any repository under github.com/northis (PinSaver, soundsave, sitehub, memsave, duosave) — "новая фича", "добавь", "почини", "сделай так, чтобы". Covers the work itself and the release that follows it: the release notes text, the silent push, and the minor version bump done by CI.'
---

# New feature in a northis repository

## Work

- Implement the change and run the project's checks. Do not touch `version` in
  `pyproject.toml`, do not create tags, do not edit `CHANGELOG.md`: CI owns all
  three.
- Commit as `type: subject` (`feat`, `fix`, `docs`, `ci`, `refactor`).

## Release notes

The release takes its body from `RELEASE_NOTES.md` in the repository root and
deletes the file in the release commit. Without it the release silently falls
back to GitHub's generated notes, so always write it.

1. Find the base: the newest release whose body was written by hand, meaning it
   is not empty and has no `**Full Changelog**` line.

   ```bash
   gh api "repos/$(gh repo view --json nameWithOwner -q .nameWithOwner)/releases?per_page=30" \
     --jq '[.[] | select(.body != "" and (.body | contains("**Full Changelog**") | not))][0].tag_name'
   ```

   No release has hand-written notes yet: use the latest release. No releases at
   all: the whole history.
2. Read what changed since the base: `git log --no-merges --oneline <base>..HEAD`
   and `git diff --stat <base>..HEAD`.
3. Write `RELEASE_NOTES.md`:
   - **Language:** the language of the conversation with the user. With no
     conversation language in evidence, English.
   - 3-6 bullets, one line each, user-facing: what they can now do, what behaves
     differently, what was broken and no longer is.
   - No commit hashes, no file paths, no "refactor", no mention of the agent or
     of tooling. Skip anything a user cannot observe.
   - Group under `### Added` / `### Changed` / `### Fixed` only past five
     bullets.
4. Commit it together with the work it describes.

## Finish

Push to the default branch without asking. CI bumps the minor version, tags and
publishes the release, then deletes `RELEASE_NOTES.md` — do not delete it
yourself.

Check the result afterwards:

```bash
gh release view --json tagName,body -q '.tagName + "\n\n" + .body'
```

If the body is GitHub's generated text instead of yours, the file was missing
from the pushed commit or named differently — say so plainly.

## Never

- Force-push, rewrite history, or push anything but the default branch.
- Release with a dirty tree or failing tests.
- Create the tag or the release by hand.
