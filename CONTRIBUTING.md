# Contribution Guidelines

Thanks for caring about Annira Linux!

## Reporting bugs

Open [Issue](https://github.com/theguynamedHoang/Annira-Linux/issues) and provide according to the following:

- Annira Linux version (for example, PatchV1.X or OffV1.X)
- Steps to reproduce the error
- Expected and actual results
- Logs or a screenshot, if available

Before opening an issue, check whether it has already been reported.

## Feature

Open an issue to describe the feature or idea.

## Pull Request

1. Fork the repository to your account
2. create new branch from main:
   ```bash
   git checkout -b fix/<issue-or-feature>
   ```
3. Make the change. For shell scripts, run `shellcheck`; for documentation, check referenced paths and commands. The complete ISO build scripts are not currently in this repository, so a full ISO rebuild cannot be run from this checkout.
4. Commit with these content under:
   ```
   fix: missing network when boot into live
   feat: add package firefox-esr to default list
   docs: update build instruction
   ```
5. Push to your fork and open a **pull request** to the `main` branch.

## Reminder

- Keep each pull request focused on one change.
- Do not commit ISO files, `rootfs/`, or build directories; they are excluded by `.gitignore`.
- Do not commit passwords, tokens, or keys.
- Shell scripts should start with `#!/usr/bin/env bash` or `#!/bin/bash` and pass `shellcheck`.
- Update `CHANGELOG.md` when a change affects users.

## License

By submitting a contribution, you agree that your code will be released under the project's license.
