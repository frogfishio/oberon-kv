# @oberon/kv

A small key-value store in one file. Changes stay in memory until you commit, and
a commit publishes all of them or none. Keys come back in order.

It suits settings, caches and small state that one program owns. Only one program may write to
a store. It is not a database: every commit writes the whole file.

```oberon
MODULE Main;
(* Keep a few settings in a file, and list the ones that belong to the editor. *)
IMPORT KV, C := IO.Console, IO;

PROCEDURE Save(VAR store: KV.Store): INTEGER;
VAR status: INTEGER;
BEGIN
  status := KV.Put(store, "theme", "dark");
  IF status = KV.Ok THEN status := KV.Put(store, "editor.font", "Go Mono") END;
  IF status = KV.Ok THEN status := KV.Put(store, "editor.tabs", "2") END;
  IF status = KV.Ok THEN status := KV.Commit(store) END
RETURN status
END Save;

PROCEDURE Show(store: KV.Store): INTEGER;
VAR cursor: KV.Cursor; key, value: STRING; status: INTEGER;
BEGIN
  status := KV.Get(store, "theme", value);
  IF status = KV.Ok THEN ASSERT(C.PrintLine("theme is " + value) = IO.Ok) END;
  KV.Scan(store, "editor.", cursor);
  WHILE KV.Next(cursor, key, value) = KV.Ok DO
    ASSERT(C.PrintLine(key + " is " + value) = IO.Ok)
  END
RETURN status
END Show;

PROCEDURE main(): INTEGER;
VAR store: KV.Store; status: INTEGER;
BEGIN
  DEFER KV.Discard(store);  (* does nothing once the store is closed *)
  status := KV.OpenOrCreate(store, "settings.kv");
  IF status = KV.Ok THEN status := Save(store) END;
  IF status = KV.Ok THEN status := Show(store) END;
  IF status = KV.Ok THEN status := KV.Close(store) END;
  IF status # KV.Ok THEN ASSERT(C.PrintLine(KV.Describe(status)) = IO.Ok) END;
  RETURN status
END main;
END Main.
```

It prints:

```text
theme is dark
editor.font is Go Mono
editor.tabs is 2
```

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/kv 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## Opening

| Call | The file is there | There is no file |
|---|---|---|
| `KV.Open(store, path)` | Opens it | `NotFound` |
| `KV.Create(store, path)` | `Exists` | Makes an empty store |
| `KV.OpenOrCreate(store, path)` | Opens it | Makes an empty store |

Create writes the empty file at once, and never over something else. A file that
is damaged, too large or not a store is refused with a status of its own. A
failed open never changes the file, and leaves `store` closed.

## Reading and changing

```oberon
PROCEDURE Put*(VAR store: Store; key, value: STRING): INTEGER;
PROCEDURE Get*(store: Store; key: STRING; VAR value: STRING): INTEGER;
PROCEDURE Delete*(VAR store: Store; key: STRING): INTEGER;
PROCEDURE Scan*(store: Store; prefix: STRING; VAR cursor: Cursor);
PROCEDURE Next*(VAR cursor: Cursor; VAR key, value: STRING): INTEGER;
PROCEDURE Count*(store: Store): INTEGER;
```

`PutBytes`, `GetBytes`, `DeleteBytes`, `ScanBytes` and `NextBytes` do the same with
BYTES. A STRING is stored as UTF-8, so both forms see the same entries.

- Put adds a key or replaces its value. An empty value is a value. An empty key
  gives `EmptyKey`.
- Get and Delete give `NotFound` for a key that is not there.
- `Scan(store, "", cursor)` walks every entry, and any other prefix only the keys
  that begin with it. Next gives `End` after the last one. The order is that of the
  key bytes, which for text is the order of STRING comparison.
- You may change the store during a scan, and delete the entry you were just given.
  Next always gives the first key after the last one it gave.
- Next stops with `NotText` in front of an entry that is not UTF-8. NextBytes takes
  that entry and moves on. To tell the end of a scan from an early stop, call Next
  once more after the loop: it gives the same status again.
- A cursor is a plain value. Copy it freely and never close it.

## Saving

```oberon
PROCEDURE Commit*(VAR store: Store): INTEGER;
PROCEDURE Rollback*(VAR store: Store): INTEGER;
PROCEDURE Changed*(store: Store): BOOLEAN;
PROCEDURE Close*(VAR store: Store): INTEGER;
PROCEDURE Discard*(VAR store: Store);
```

- Commit writes a new file beside the old one and renames it into place. Other
  programs see the whole old content or the whole new one.
- Without a change Commit only reads the file, and gives `Conflict` if it is another one or gone.
- When Commit fails, the changes stay in memory. Free some space, or fix whatever it
  was, and commit again.
- Rollback goes back to the last commit and leaves the store open.
- Close gives `Unsaved`, and leaves the store open, if there are changes to commit.
- Discard closes the store and drops them. It does nothing to a store that is not
  open, so `DEFER KV.Discard(store)` before opening covers every way out.

A store must be closed with Close or Discard. Copies of a Store are the same store.
Once it is closed, all of them give `Closed`.

## What a commit does not promise

**Power loss.** Before Ok, Commit and Create ask the system to flush the new file, and
then the folder that holds it, and both calls must succeed. They cannot promise more
than that call does. On macOS it is `fsync`, which hands the data to the drive but does
not make the drive empty its own cache, so a power cut can still lose the last commits.
Flushing the folder does not cover the folders above it, which matters if you have just
made them. No power cut was tested.

**Other writers.** One program writes to a store. There is no lock. `Conflict` finds many cases of a
second writer, but does not make two writers safe, not even if each tries again after a `Conflict`: two
programs that each added 1 to a counter 1,500 times this way both got 1,500 times `Ok`, and the counter
showed 1,930. For several writers take a database. As a safety net, Commit reads the file again just
before the rename and gives `Conflict` if it is not
byte for byte what this store last read or wrote, or is gone. These cases remain:

- A second writer that lands between that check and the rename is still overwritten. Its
  change is lost, and neither side is told.
- A program that holds the file open and writes into it later writes to the old file,
  which no longer has a name.
- A file changed and then changed back looks unchanged. Nothing is lost in this case.

After `Conflict` the changes are still in memory. Discard the store, open it again and
apply them to the new content.

**Uncertain.** There are two cases: the new content is in the file but the last flush
failed, or the system could not say whether the rename happened. Either way the file is
whole, with the old content or the new, and what is there now may not last. The changes
stay pending. Commit again, and a new file is written and flushed. Rollback works too, but
then commit once more so that the file agrees with the store. If every Commit gives
`Uncertain`, the file system cannot flush folders, and only Discard closes the store.
After `Uncertain` from Create or OpenOrCreate the store is not open, and an empty one may be
at the path. OpenOrCreate opens it, and the next Commit flushes it.

**Leftovers.** A program killed during a commit can leave a file named `.oberon-` and
32 hex digits in the same folder. One killed during Create can leave the store's name
followed by `.new` and a number. Several can gather if programs are killed again and again. They are never read, and can be deleted
when no program is using the store.

**Links to pipes.** A pipe or a device at the path is refused without opening it. If the path is a symbolic link to a pipe, or a
pipe takes its place at that moment, it is refused too. Only a program built on a Mac with Oberon 1.2.0 waits there until something
is written into the pipe; one built with 1.3.1 does not. This case was not tried on Linux.

**Links and permissions.** The new file is readable and writable by its owner only, and
does not take over the old file's permissions. If the path is a symbolic link, Commit
replaces the link with a file and leaves the target as it was.

## Statuses

`KV.Describe(status)` gives a short sentence for each. On anything but `Ok`, variables
passed in keep their values.

| Status | Meaning |
|---|---|
| Ok | It worked. Its value is 0 |
| End | The scan has no more entries |
| NotFound | No such key. When opening: no such file, or no such folder |
| Exists | Create found something at the path |
| Closed | The store is not open |
| Busy | The variable already holds an open store. That store stays open |
| Unsaved | Close refused, because there are changes |
| Conflict | The file is not as this store last saw it |
| Uncertain | The new content may be in the file, but is not certain to last. Commit again |
| EmptyKey | A key needs at least one byte |
| NotText | The entry is not UTF-8. Use the Bytes form |
| TooLarge | Over a limit below, or a commit over the system's own file size limit |
| InvalidRange | OpenWith was given limits or a mode that make no sense |
| InvalidPath | The path is empty, holds a zero or is too long. A new store's file name may have at most 249 bytes |
| Denied | The system refused access |
| NoSpace | The disk is full |
| NoMemory | The system refused memory for an entry |
| Failed | Any other refusal by the system |
| NotAStore | Something else is at the path, such as a folder, a pipe or another kind of file |
| Unsupported | The format version is not 1. Or the file system cannot flush, or for Create cannot rename without replacing |
| Truncated | The end of the file is missing |
| Corrupt | The content is damaged |

## Limits

| Field of `KV.Limits` | Default | Applies to |
|---|---:|---|
| maxEntries | 16384 | Entries in the store |
| maxKeyBytes | 1024 | One key |
| maxValueBytes | 1048576 | One value |
| maxFileBytes | 16777216 | The file, header included |

Put checks them before it changes anything, so a store that Put accepted always fits in
its file. Open reads no more than the file limit, checks the number of entries before it
makes any, and checks each length before it copies the bytes. To choose others:

```oberon
KV.Defaults(limits); limits.maxEntries := 100;
status := KV.OpenWith(store, "settings.kv", KV.MustExist, limits)
```

The mode is `MustExist`, `MustBeNew` or `EitherWay`, as in the three calls above. No
limit can be over 2147483647. The smallest file limit is 28, an empty store.

An open store keeps the bytes of the last commit in memory, with four bytes more for each entry. Changes that are not
committed come on top, one copy or a few of each changed entry. A commit writes the new content as a whole and then drops
the old one, so nothing piles up, however many changes and commits there are.

The time grows with the number of entries, only a little faster. CPU time in seconds on an Apple M1 with Oberon 1.2.0 and `-O`, for short
keys in no order and values of about 25 bytes:

| Entries | Put all and commit | Open | Get all | Scan all | Commit after one change |
|---:|---:|---:|---:|---:|---:|
| 4,000 | 0.27 | 0.01 | 0.1 | 0.1 | 0.01 |
| 16,000 | 1.2 | 0.03 | 0.4 | 0.6 | 0.05 |
| 64,000 | 5.5 | 0.15 | 1.8 | 2.5 | 0.16 |

A commit writes the whole file, however small the change is. So put many changes into one commit. More than 16,384 entries need a higher
limit, see above.

When memory runs out while a key, a value or the file content is copied, the program traps, as for any STRING or BYTES in
Oberon. `NoMemory` covers only the store itself and what the system reports for the file.

## The file

[FORMAT.md](FORMAT.md) describes it byte by byte. The same entries always give the same
bytes. Two CRC-32 checksums from `@oberon/hash` find accidental damage. They are no
protection against someone who changes the file on purpose, and nothing is encrypted.

## Not supported

Locking, several writers, a log of changes, values over the limit
in pieces, and sorting by anything but the key bytes.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-kv.git
cd oberon-kv
gritpack sync
oberon run --member tests
oberon run --member tests/system
oberon run --member examples
```

Exit status 0 means that every test passed. A failure names the line that failed.

## What was checked

On macOS arm64 and Linux x86-64 with Oberon 1.2.0, and on Linux with 1.3.1, in debug and optimized builds:

- 23 files, right and wrong ones, made by a second writer from FORMAT.md. It is `tests/src/Paper.ob`, and shares no code with the
  library, not even the checksum. The right ones open, and the same entries give the same bytes here.
- 3,000 random operations, made from two seeds, gave the same answers as a plain list, and every commit gave the file that `Paper`
  writes, byte for byte.
- 3,000 rounds in which up to 40 entries beside each other were put or deleted, many of them between two commits. After each delete a scan
  from the place of the deleted entry gave what a plain list says.
- 50,000 entries put in no order, half of them deleted, committed, read and scanned.
- 10,000 entries deleted without a commit, from the front, from the back, from the middle and in no order, with a scan from the start and
  one from the gap after each. The time grows with their number, not with its square.
- A small file cut at every byte and changed at every byte was refused each time.
- Commits refused by a read-only folder and by a file size limit, a pipe at the path, and a writer killed
  25 times.
- With a scripted `Host.Files` in `tests/host`: a failure at every write, at each flush,
  at close, at the rename and at each read of the check, and uncertain renames.

Not checked: other systems, network file systems, a power cut, `NoMemory`.
