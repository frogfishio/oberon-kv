# Changelog

## 1.0.0

- The first version.
- Keep STRING and BYTES entries in one file, with ordered scans by key prefix.
- Commit all changes or none, with Rollback, Discard and a Close that refuses to lose changes.
- Flush the file and its folder before a commit reports Ok.
- Report a file changed by someone else as Conflict.
- Describe the file format in FORMAT.md.
