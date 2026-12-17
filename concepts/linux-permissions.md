# Linux Permissions & File Inspection

Notes from practising Linux file permissions and filesystem inspection in Kali Linux.

**Environment:** Kali Linux (VirtualBox)  
**Category:** Linux Fundamentals  
**Status:** Completed

---

## 01 | Understanding File Permissions

Used `ls -l` to inspect file permissions and ownership.

```bash
ls -l
```

Linux permissions are divided into three groups:

| Group | Description |
|---|---|
| Owner | Permissions for the file's owner |
| Group | Permissions for users in its group |
| Others | Permissions for everyone else |

Permission types:

- `r` — Read
- `w` — Write
- `x` — Execute
- `-` — Permission not granted

A permission string such as `-rwxr-xr--` represents the file type followed by the permissions assigned to each group.

## 02 | User & Identity Information

Commands used:

```bash
whoami
id
```

`whoami` displays the current username, while `id` provides information about the current user's UID, GID and group memberships.

These commands are useful when checking which account is running a process or accessing a file.

## 03 | File Inspection Utilities

### find

```bash
find . -name "*.txt"
```

Searches the current directory and its subdirectories for files matching the specified name pattern.

### file

```bash
file *
```

Identifies file types based on their contents rather than relying only on filenames or extensions.

### du

```bash
du -sh .
```

Displays the total disk usage of the current directory in a human-readable format.

## 04 | Practical Permission Testing

Created a small directory to test file inspection and permission changes.

```bash
mkdir linux-practice
cd linux-practice

touch notes.txt
touch script.sh

ls -l
file *
du -sh .
```

Changed the permissions of `notes.txt`:

```bash
chmod 600 notes.txt
ls -l notes.txt
```

The `600` permission value gives the owner read and write access, while group and others receive no permissions.

## 05 | Key Takeaways

- Linux permissions determine who can read, modify or execute files.
- `ls -l` provides a quick overview of permissions and ownership.
- `chmod` modifies file permissions.
- `find` searches for files using specified conditions.
- `file` identifies file types.
- `du` helps inspect directory disk usage.
- `whoami` and `id` provide information about the current user.

## 06 | Personal Notes

Today's practice helped me understand how Linux handles file access and how different utilities can be used to inspect a filesystem.

I found the permission structure particularly useful because it explains why certain files can be accessed or executed by some users but not others.

**Next focus:** Build more familiarity with Linux filesystem operations and permissions through practical exercises.

---

*Environment restricted to local practice and authorized training labs.*
