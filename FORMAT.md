# The KV file format, version 1

A file is a header of 28 bytes and then the entries. Nothing follows the last
entry. Every number is unsigned and big-endian, 4 bytes long.

## Header

| Offset | Bytes | Content |
|---:|---:|---|
| 0 | 8 | The ASCII letters `OBERONKV` |
| 8 | 4 | Format version, 1 |
| 12 | 4 | Number of entries |
| 16 | 4 | Length of the body: every byte after the header |
| 20 | 4 | CRC-32 of the body |
| 24 | 4 | CRC-32 of bytes 0 to 23 |

CRC-32 is the common one, CRC-32/ISO-HDLC, as in zip and in zlib's
`crc32`. The CRC-32 of an empty body is 0.

A later version may change what bytes 12 to 23 mean and everything after the
header. It must keep the letters, the version and the header checksum where they
are, so that an old reader can tell a newer file from a damaged one.

## Entry

| Offset | Bytes | Content |
|---:|---:|---|
| 0 | 4 | Length of the key, *k*, at least 1 |
| 4 | 4 | Length of the value, *v*, which may be 0 |
| 8 | *k* | The key |
| 8 + *k* | *v* | The value |

Entries are in strictly rising order of their keys, compared byte by byte as
unsigned numbers. A key that is the start of another comes first. No key occurs
twice. So a set of entries has exactly one file, whatever order it was built in.
There is no date, counter or padding in it.

Keys and values are any bytes. The STRING calls write UTF-8.

## Example

One entry, `a` = `1`, makes 38 bytes:

```text
00  4f 42 45 52 4f 4e 4b 56  OBERONKV
08  00 00 00 01              version 1
12  00 00 00 01              1 entry
16  00 00 00 0a              a body of 10 bytes
20  69 07 53 29              checksum of the body
24  7e 21 f4 74              checksum of the header
28  00 00 00 01              a key of 1 byte
32  00 00 00 01              a value of 1 byte
36  61 31                    a, 1
```

## Reading

A reader checks in this order and stops at the first fault.

| Check | Status |
|---|---|
| The file is within the limit on file size | TooLarge |
| The bytes there are of the first 8 match the letters | NotAStore |
| There are at least 28 bytes | Truncated |
| The header checksum matches | Corrupt |
| The version is 1 | Unsupported |
| The body is not shorter than the header says | Truncated |
| The body is not longer than the header says | Corrupt |
| The body checksum matches | Corrupt |
| The number of entries could fit in the body, at 9 bytes each | Corrupt |
| The number of entries is within the limit | TooLarge |
| Each entry lies inside the body and its key is not empty | Corrupt |
| Each key and value is within its limit | TooLarge |
| Each key is above the one before it | Corrupt |
| The last entry ends where the body ends | Corrupt |

The checksums find accidental damage. They do not stop anybody from changing the
file on purpose, because anybody can compute them.
