# Linux Pipes, Redirection & Encoding

**Environment:** Kali Linux / VirtualBox  
**Category:** Linux Fundamentals  
**Focus:** Command chaining, I/O redirection and data encoding

---

## 1. Pipes and Command Chaining

A pipe (`|`) passes the standard output of one command into the standard input of another.

Example:

```bash
cat notes.txt | sort
```

This reads the file and passes its contents to `sort`, which arranges the lines alphabetically.

Pipes allow multiple utilities to work together without creating intermediate files.

## 2. Output Redirection

Linux provides different operators for redirecting command output.

```bash
echo "hello" > notes.txt
echo "world" >> notes.txt
```

- `>` creates or overwrites a file.
- `>>` appends output without replacing existing contents.

Error output can be redirected separately:

```bash
ls nonexistent 2> errors.txt
```

Here, `2>` redirects standard error (stderr) into `errors.txt`.

## 3. Searching and Processing Text

I practised using common text-processing utilities.

```bash
sort notes.txt
grep "security" notes.txt
cat notes.txt | sort | uniq
```

- `sort` arranges lines.
- `grep` searches for matching text.
- `uniq` removes adjacent duplicate lines.

An important detail is that `uniq` only detects adjacent duplicates, which is why sorting first is useful when processing an entire file.

## 4. Base64 Encoding and Decoding

Base64 represents data using 64 printable characters.

Encoding:

```bash
echo "cybersecurity" | base64
```

Decoding:

```bash
echo "BASE64_OUTPUT" | base64 -d
```

Base64 is an encoding mechanism, not encryption. It does not provide confidentiality or protect sensitive information.

## 5. Key Concepts

| Concept | Purpose |
|---|---|
| `stdin` | Standard input |
| `stdout` | Standard output |
| `stderr` | Standard error |
| `\|` | Pass output between commands |
| `>` | Overwrite redirected output |
| `>>` | Append redirected output |
| `2>` | Redirect error output |
| `grep` | Search text |
| `sort` | Sort lines |
| `uniq` | Identify adjacent duplicate lines |
| Base64 | Encode and decode data |

## Review & Observations

**Main focus:** Combining Linux utilities to process and manipulate text.

**Most useful concept:** Pipes, because they allow commands to be chained into a single workflow.

**Biggest takeaway:** Linux command-line efficiency comes from understanding how utilities exchange input and output rather than treating every command as an isolated operation.

**Next focus:** Networking fundamentals and practical enumeration concepts.
