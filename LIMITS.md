# Limits

What a user can set, and what it is for, is in the README under "Limits". This page gives the reason for each number that stands in
the code.

## defaults
- Value: 16384, 1024, 1048576, 16777216
- Why: chosen, not measured. The store is for settings, caches and small state that one program owns, and it is in memory as a whole,
  while every commit writes the whole file. 16 MiB in 16,384 entries, with keys up to 1 KiB and values up to 1 MiB, is ample for that
  and protects a program that opens a file from a stranger. Each can be raised or lowered in `OpenWith`.
- At the limit: `Put` gives `TooLarge` and changes nothing, and `Open` refuses the file with `TooLarge`.

## largest-limit
- Value: 2147483647
- Why: the file format counts entries and bytes in four bytes, and half of what they hold is the most that other programs can read
  into a signed number of 32 bits. A store larger than that should be in a database.
- At the limit: `OpenWith` gives `InvalidRange` for a larger limit.

## fixed-by-the-format
- Value: 28, 16
- Why: FORMAT.md lays them down: a header of 28 bytes, with the length of the body at byte 16. Any other number would be another format.
- At the limit: a shorter file is `Truncated`, and a longer body than the header says is `Corrupt`.

## levels-of-changes
- Value: 40, 2
- Why: changes that are not committed are kept in sorted runs. A run takes at least twice the bytes of the one above it, so a key is
  copied and searched only about as often as the number of changes can be halved. 40 levels are more than a store can need: the
  largest one, of 2,147,483,647 bytes, is halved 31 times.
  A deleted key is not kept: the gap between its live neighbours is marked instead, and gaps beside each other become one.
- At the limit: nothing happens. No store reaches it.

## marks-in-a-length
- Value: 2147483648, 2147483647
- Why: in memory, the length of a value also says two things about the changes since the last commit, and both numbers are ones that no
  length can have. The highest of the 32 bits is free, since a file has at most 2,147,483,647 bytes, and a value has fewer, since the
  header, its key and the two lengths are in the file as well.
- At the limit: nothing happens. `OpenWith` refuses larger limits.

## blocks-for-copying
- Value: 4096, 256
- Why: bytes are copied in blocks, because adding a few at a time would copy the whole each time. 4,096 is a usual size of a block on a
  disk. A piece of up to 256 bytes, such as most keys, needs only a small block, which is faster to prepare.
- At the limit: nothing happens. Longer data takes more blocks.
