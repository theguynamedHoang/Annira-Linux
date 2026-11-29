# Contribution Guidelines

Thanks for caring about Annira Linux!

## Bugs reporting

Open [Issue](https://github.com/theguynamedHoang/Annira-Linux/issues) and provide according to the following:

- Annira Linux version (Like: PatchV1.X, OffV1.X)
- reproduce the error, every single steps
- Expecting result and actual result
- Log or screenshot if possible

Before open a issue, check the issue has been reported yet

## Feature

Open Issue, describe the issue you want to resolve or ideas

## Pull Request

1. Fork the repository to your account
2. create new branch from main:
   ```bash
   git checkout -b fix/<issue-or-feature>
   ```
3. Change code and **test the build** before sending it
4. Commit with these content under:
   ```
   fix: missing network when boot into live
   feat: add package firefox-esr to default list
   docs: update build instruction
   ```
5. Push to branch fork and open **Pull Request** to branch 'main'

## Reminder

- Every PR only does one thing
- Do not commit ISO file, rootfs, build directory (exist in '.gitignore')
- **Do not change commit password, token, key**
- Script shell should have '#!/usr/bin/env bash' or '#!/bin/bash' in the first line and can execute with 'shellcheck'
- Update 'CHANGELOG.md' if have any change that effect to users

## License

By submitting a contribution, you agree that your code will be release under the project's license
