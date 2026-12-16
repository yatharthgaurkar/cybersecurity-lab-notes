# OverTheWire Bandit | 00–05

Notes and observations from the first five levels of the OverTheWire Bandit wargame.

**Environment:** Kali Linux / VirtualBox  
**Platform:** OverTheWire  
**Category:** Linux fundamentals

---

### 00 → 01 | SSH & Remote Access

Established an SSH connection to the Bandit server and explored the initial user environment.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Located the `readme` file in the home directory and inspected its contents.

**Key concepts:** SSH authentication, remote access, ports, basic filesystem navigation.

### 01 → 02 | Handling Unusual Filenames

Encountered a file named `-`, which can be interpreted as a special argument by command-line utilities.

Used an explicit relative path to reference the file:

```bash
cat ./-
```

**Key concept:** Relative paths and command-line argument interpretation.

### 02 → 03 | Filenames Containing Spaces

Worked with a filename containing multiple spaces. Used quotation marks to ensure the shell treated the entire filename as a single argument.

```bash
cat "spaces in this filename"
```

**Key concepts:** Shell parsing, quoting and argument handling.

### 03 → 04 | Hidden Files

Navigated into the `inhere` directory and inspected its contents, including hidden entries.

```bash
cd inhere
ls -la
```

The `-a` option displays directory entries that are normally hidden, including dotfiles.

**Key concepts:** Linux dotfiles, directory inspection and file discovery.

### 04 → 05 | File Identification

Used the `file` utility to inspect multiple files and distinguish human-readable content from other file types.

```bash
file ./*
```

This was particularly useful because filenames and extensions alone aren't reliable indicators of file content.

**Key concepts:** File signatures, file-type identification and shell wildcards.

---

## Review & Observations

| Category | Observation |
|---|---|
| Most challenging | Level 03 → 04 |
| Most useful utility | `file` |
| Main takeaway | Understanding command behaviour matters as much as knowing the command itself. |

**Areas to improve**

I want to become more familiar with the available Linux utilities and improve how I interpret command output. Rather than relying on familiar commands, I should get better at choosing the right tool based on the problem.

---

*Scope: OverTheWire Bandit training environment. Credentials and challenge passwords are intentionally excluded.*
