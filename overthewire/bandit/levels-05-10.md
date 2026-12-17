# OverTheWire Bandit | Levels 05–10

Notes from solving Bandit levels 5–10. This section focused on filesystem searching, file properties and extracting information from different types of data.

**Environment:** Kali Linux / VirtualBox
**Platform:** OverTheWire
**Category:** Linux, File Inspection & Text Processing

---

### 05 → 06 | Finding Files by Properties

This level involved searching through a directory structure containing multiple files. The target wasn't identified by its name, so I had to narrow down the results using its properties.

The important part was understanding how `find` can filter files using multiple conditions.

Useful command structure:

```bash
find . -type f -size 1033c
```

**Command breakdown:**

- `find` searches for files and directories.
- `.` starts the search from the current directory.
- `-type f` limits results to regular files.
- `-size 1033c` searches for files of exactly 1033 bytes.

**What I learned:**

Searching by file properties is more useful than relying on filenames when dealing with large directory structures.

### 06 → 07 | Searching Across the Filesystem

Unlike the previous level, this challenge required searching beyond the current directory.

The target file was identified through a combination of ownership, group membership and file size.

Useful command structure:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

**Command breakdown:**

- `/` starts searching from the filesystem root.
- `-type f` searches for regular files.
- `-user` filters by file owner.
- `-group` filters by group ownership.
- `-size 33c` checks for a file of exactly 33 bytes.
- `2>/dev/null` suppresses permission-denied error messages.

**What I learned:**

Linux file ownership and permissions are useful not only for controlling access but also for identifying files during filesystem searches.

### 07 → 08 | Searching Through File Contents

This level introduced searching inside a file instead of searching for the file itself.

The target information was stored alongside other text, so I used `grep` to locate the line containing the relevant keyword.

```bash
grep "millionth" data.txt
```

**Command breakdown:**

- `grep` searches text for matching patterns.
- `"millionth"` is the search term.
- `data.txt` is the file being searched.

**What I learned:**

`grep` is useful for quickly locating specific information in large text files without manually reading every line.

### 08 → 09 | Identifying Unique Lines

This challenge involved a file containing multiple lines, where the required information appeared only once.

The useful approach was combining `sort` and `uniq`.

```bash
sort data.txt | uniq -u
```

**Command breakdown:**

- `sort` arranges lines in order.
- `|` passes the output of one command into another.
- `uniq -u` displays lines that occur only once.

**Why sorting matters:**

`uniq` only identifies adjacent duplicate lines. Sorting first brings identical lines together, allowing `uniq` to process them correctly.

**What I learned:**

Linux commands can be chained together using pipes to perform multiple operations in one workflow.

### 09 → 10 | Extracting Readable Information

This level involved a file containing data that wasn't entirely human-readable.

Instead of treating the file as ordinary text, I used `strings` to extract readable character sequences.

```bash
strings data.txt
```

**Command breakdown:**

- `strings` scans a file for printable character sequences.
- `data.txt` is the file being inspected.

This is useful when working with binary files or files containing a mixture of readable and non-readable data.

**What I learned:**

Not all files are plain text. Utilities such as `strings` can help reveal readable information without needing to interpret the entire file format.

---

## Technical Concepts Covered

| Command / Concept  | Purpose                                |
| ------------------ | -------------------------------------- |
| `find`             | Search files using specific properties |
| `-user` / `-group` | Filter by ownership                    |
| `2>/dev/null`      | Redirect error output                  |
| `grep`             | Search for matching text               |
| `sort`             | Arrange lines in order                 |
| `uniq -u`          | Display lines occurring once           |
| `\|`               | Pipe output between commands           |
| `strings`          | Extract printable text from files      |

## Review & Observations

**Main focus:** Filesystem enumeration, filtering and text processing.

**Most useful concept:** Command chaining using pipes.

**Biggest takeaway:** A lot of Linux problem-solving comes down to narrowing down information. Instead of manually inspecting every file or line, I can combine utilities to filter results and isolate what I'm looking for.

**Next focus:** Bandit 10–15, particularly encoding, compression and network fundamentals.

---

*Environment: Authorized OverTheWire training lab. Credentials and challenge passwords are excluded.*
