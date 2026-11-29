# Lab 00-02 — Files, Directories, and Nano

**Lesson:** [00-02 Files, Directories, and Nano](../theory/00-02-files-nano.md)  
**Status:** TODO  
**Risk:** Safe inside `~/linux-training`

---

## Safety boundary

For this lab, stay inside:

```text
~/linux-training
```

Before destructive commands, verify:

```bash
pwd
```

---

## Task 1 — Create files

Run:

```bash
cd ~/linux-training
touch notes.txt
touch empty-file
ls -l
```

### Explain

Why does `empty-file` work without an extension?

---

## Task 2 — Inspect file type

Run:

```bash
file notes.txt
file empty-file
```

Then:

```bash
stat notes.txt
```

Do not worry about every field yet.

Find:

- file size;
- owner;
- permissions;
- modification time.

---

## Task 3 — Edit with Nano

Run:

```bash
nano notes.txt
```

Enter:

```text
My first Linux training file.
I am learning Linux from zero.
This file was edited with Nano.
```

Save:

```text
Ctrl+O
Enter
```

Exit:

```text
Ctrl+X
```

Verify:

```bash
cat notes.txt
```

---

## Task 4 — Read with `cat` and `less`

Run:

```bash
cat notes.txt
less notes.txt
```

Exit `less` using:

```text
q
```

### Explain

Which is more convenient for a three-line file?

Which would be better for a 10,000-line log?

---

## Task 5 — Copy

Run:

```bash
cp notes.txt notes-copy.txt
ls -l
cat notes-copy.txt
```

Verify that the contents match.

---

## Task 6 — Rename

Run:

```bash
mv notes-copy.txt backup-notes.txt
ls -l
```

### Explain

Did Linux use a special `rename` command here?

---

## Task 7 — Move

Run:

```bash
mv backup-notes.txt documents/
ls -l
ls -l documents/
```

---

## Task 8 — Create nested directories

Run:

```bash
mkdir -p test/project/config/dev
```

Inspect:

```bash
find test -type d
```

For now, simply observe the output. `find` will get a dedicated lesson.

---

## Task 9 — Copy a directory

Run:

```bash
cp -r test/project test/project-copy
```

Inspect:

```bash
find test -type d
```

---

## Task 10 — Safe deletion

First verify location:

```bash
pwd
```

It should be:

```text
/home/<your-user>/linux-training
```

Delete the empty file:

```bash
rm empty-file
```

Verify:

```bash
ls -l
```

Create and remove an empty directory:

```bash
mkdir disposable
rmdir disposable
```

---

## Task 11 — Nano search and edit

Open:

```bash
nano notes.txt
```

Use:

```text
Ctrl+W
```

Search for:

```text
Linux
```

Add a fourth line:

```text
Nano save shortcut is Ctrl+O.
```

Save and exit.

Verify:

```bash
cat notes.txt
```

---

# Verification challenge

Without copying commands directly from the theory file:

1. Create `~/linux-training/test/challenge`.
2. Create an empty file named `original.txt`.
3. Open it with Nano.
4. Write two lines of text.
5. Save and exit.
6. Copy it as `copy.txt`.
7. Rename `copy.txt` to `renamed.txt`.
8. Move `renamed.txt` into `documents/`.
9. Show the contents of both files.
10. Show metadata for `original.txt`.
11. Delete only `original.txt`.
12. Prove that `documents/renamed.txt` still exists.

---

## Questions

Answer in your own words:

1. What does `touch` do?
2. Does a Linux file need an extension?
3. What is the difference between `cp` and `mv`?
4. Why does `mv` also rename files?
5. What does `rm` do?
6. Why should you check `pwd` before destructive commands?
7. What is the difference between `cat` and `less`?
8. How do you save a file in Nano?
9. How do you exit Nano?

---

## Status

- [ ] Theory read
- [ ] Tasks 1–11 completed
- [ ] Verification challenge completed
- [ ] Questions answered
- [ ] Ready for Lesson 00-03
