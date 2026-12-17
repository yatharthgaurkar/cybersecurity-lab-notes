# OverTheWire Bandit | Levels 10–13

**Environment:** Kali Linux / VirtualBox  
**Platform:** OverTheWire  
**Category:** Encoding, Text Transformation & File Analysis

---

### 10 → 11 | Base64 Decoding

This level involved retrieving information stored in Base64 format.

Base64 represents binary data using a set of 64 printable characters. It is an encoding scheme, not encryption, meaning the original data can be recovered without a secret key.

The decoding utility:

```bash
base64 -d data.txt
```

**Command breakdown:**
- `base64` handles Base64 encoding and decoding.
- `-d` enables decoding.
- `data.txt` is the input file.

**What I learned:**

Encoded data isn't necessarily encrypted. Recognising common encoding formats is useful when inspecting files, HTTP data and application traffic.

### 11 → 12 | ROT13 Transformation

This level used ROT13, a simple substitution cipher that shifts each alphabetic character by 13 positions.

Since the alphabet contains 26 letters, applying the same transformation twice restores the original text.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Command breakdown:**
- `cat data.txt` reads the input.
- `|` passes the output to the next command.
- `tr` translates characters.
- `A-Za-z` defines the original uppercase and lowercase alphabets.
- `N-ZA-Mn-za-m` defines their ROT13 replacements.

**What I learned:**

Character substitution can be performed directly through command-line utilities. Understanding character ranges and positional mapping made the `tr` syntax easier to interpret.

### 12 → 13 | Hexdump Reversal & Repeated Compression

This was the most involved level in this section.

The provided `data.txt` contained a hexdump rather than the original binary file. The objective was to reconstruct the binary data and identify the different file formats encountered during extraction.

First, I created a temporary working directory and copied the challenge file into it.

```bash
mkdir /tmp/bandit12
cp data.txt /tmp/bandit12/
cd /tmp/bandit12
```

I then reversed the hexdump:

```bash
xxd -r data.txt > decoded
```

**Command breakdown:**
- `xxd` converts data into hexadecimal representations.
- `-r` reverses a hexdump into binary data.
- `>` redirects the reconstructed output into `decoded`.

The next step was identifying the resulting file:

```bash
file decoded
```

The file passed through multiple layers of compression and archiving. I used the appropriate utilities based on the format identified at each stage.

Examples:

```bash
gzip -dc decoded > output
bzip2 -dc output > next
tar -xf next
```

The filenames and formats changed throughout the process, so I repeatedly used `ls` and `file` to inspect the extracted data.

**What I learned:**

- Hexadecimal dumps can be reconstructed into binary files.
- File extensions aren't reliable indicators of actual file formats.
- Different compression formats require different utilities.
- TAR archives package files together, while gzip and bzip2 compress data.
- Inspecting each extraction layer prevents using the wrong utility.

---

## Technical Concepts Covered

| Command / Concept | Purpose |
|---|---|
| `base64 -d` | Decode Base64 data |
| `tr` | Translate characters |
| ROT13 | Alphabetic substitution |
| `xxd -r` | Reverse a hexdump |
| `file` | Identify file formats |
| `gzip` | Gzip decompression |
| `bzip2` | Bzip2 decompression |
| `tar` | Archive extraction |
| `/tmp` | Temporary working directory |

## Review & Observations

**Main focus:** Encoding, character transformation and binary file inspection.

**Most challenging level:** 12 → 13, due to the repeated compression and changing file formats.

**Most useful command:** `file`, because identifying the actual format determined which utility to use next.

**Biggest takeaway:** File analysis requires understanding the data itself rather than relying on filenames or extensions.

**Next focus:** Networking fundamentals and practical enumeration concepts.

---

*Environment: Authorized OverTheWire training lab. Challenge credentials and passwords are excluded.*
