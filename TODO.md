# What remains

- Check on Windows. The system tests use `/bin/sh`, `/bin/chmod`, `/usr/bin/mkfifo` and
  `/bin/ln`.
- Test `NoMemory`, which needs a way to make NEW fail at a chosen call.
- A flush that also empties the drive's cache on macOS, once the stdlib offers one.
- Consider a lock once the stdlib has one. Until then the window between the check
  and the rename in Commit stays open.
- An append log is not planned before a user needs commits cheaper than writing the
  whole file.
- Measure `Put` again once the compiler can hand out BYTES without a copy: most of its time goes into reading single bytes of a BYTES and
  counting references.
