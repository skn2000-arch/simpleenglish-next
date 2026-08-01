# Restore Procedure

## Inputs

- GitHub public repository: `simpleenglish-next`
- GitHub private repository: `simpleenglish-next-private`
- Google Drive root: `SimpleEnglish Next`
- Backup folder: `09_GITHUB_BACKUPS`

## Public Restore

1. Clone the public repository.
2. Verify the release tag or commit SHA.
3. Run the public test suite.
4. Compare the SHA256 manifest with the restored files.
5. Store the restore result in Drive evidence.

## Private Restore

1. Clone the private repository.
2. Install the public repository as a dependency.
3. Verify that public code has no private dependency.
4. Run private tests.
5. Store private restore evidence in Drive.

## Valid Backup

A backup is valid only after a restore test succeeds.

