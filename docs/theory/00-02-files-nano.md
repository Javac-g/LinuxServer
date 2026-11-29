# Level 0 — Lesson 02: Files, Directories, and Nano

**Status:** TODO  
**Prerequisite:** Lesson 00-01

---

## Goal

Learn how to create, inspect, edit, copy, rename, move, and delete files and directories safely.

Core commands:

```text
touch
mkdir
rmdir
cp
mv
rm
cat
less
nano
file
stat
```

---

## 1. Files do not need extensions

Linux does not fundamentally determine a file's type from its extension.

These are all valid filenames:

```text
notes
notes.txt
server.conf
README
```

Extensions are useful conventions for humans and applications, but they are not the foundation of the filesystem.

This is relevant to the SSH key you already created:

```text
id_ed25519
id_ed25519.pub
```

The private key has no extension.

---

## 2. `touch` — create an empty file

Example:

```bash
touch notes.txt
```

Verify:

```bash
ls -l notes.txt
```

Important: `touch` can also update file timestamps when the file already exists. We will explore timestamps later.

---

## 3. `mkdir` — create a directory

```bash
mkdir examples
```

For nested directories:

```bash
mkdir -p project/config/dev
```

`-p` allows parent directories to be created as needed.

---

## 4. `cat` — print file content

Example:

```bash
cat notes.txt
```

`cat` is useful for short files.

For long files, use `less`.

---

## 5. `less` — read long text interactively

```bash
less /etc/services
```

Inside `less`:

- Arrow keys — move;
- Page Up/Page Down — scroll;
- `/` — search;
- `n` — next search match;
- `q` — quit.

---

## 6. Nano — first text editor

Open/create a file:

```bash
nano notes.txt
```

Important shortcuts:

```text
Ctrl+O   save/write
Enter    confirm filename
Ctrl+X   exit
Ctrl+W   search
Ctrl+K   cut current line
Ctrl+U   paste
Alt+U    undo
```

Nano displays shortcuts using `^`:

```text
^O = Ctrl+O
^X = Ctrl+X
```

---

## 7. `cp` — copy

Copy a file:

```bash
cp notes.txt notes-copy.txt
```

Copy into another directory:

```bash
cp notes.txt documents/
```

Copy a directory recursively:

```bash
cp -r source-directory destination-directory
```

---

## 8. `mv` — move or rename

Rename:

```bash
mv notes.txt linux-notes.txt
```

Move:

```bash
mv linux-notes.txt documents/
```

The same command handles both because renaming is effectively moving a directory entry.

---

## 9. `rm` — remove

Delete a file:

```bash
rm file.txt
```

Delete an empty directory:

```bash
rmdir empty-directory
```

Delete a directory and its contents:

```bash
rm -r directory
```

### Safety

There is normally no Windows-style Recycle Bin when using `rm` in the shell.

Deletion may be immediate.

Never run commands you do not understand, especially commands containing combinations such as:

```text
rm
-r
-f
sudo
/
*
```

We will deliberately learn safe deletion before using aggressive variants.

---

## 10. `file` — identify content type

Example:

```bash
file /bin/ls
file notes.txt
```

This examines the file rather than relying only on the filename extension.

---

## 11. `stat` — detailed metadata

```bash
stat notes.txt
```

It can show information such as:

- size;
- inode;
- permissions;
- owner;
- timestamps.

You do not need to understand every field yet.

---

## 12. Windows comparison

```text
Windows action             Linux command
------------------------------------------------
Create folder              mkdir
Create empty file          touch
Notepad                    nano
Copy                       cp
Move / rename              mv
Delete file                rm
Delete empty folder        rmdir
Read short text            cat
Read long text             less
Properties / metadata      stat
Identify content           file
```

---

## Required knowledge

Before the lab, explain:

- why a Linux file does not require an extension;
- what `touch` does;
- why `mv` is used for both moving and renaming;
- why `rm` deserves special care;
- when `cat` is preferable to `less`;
- how to save and exit Nano.

Continue to:

**[Lab 00-02 — Files and Nano](../labs/00-02-files-nano.md)**
