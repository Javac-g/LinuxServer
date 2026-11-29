# Lab 00-01 — Navigation and First Commands

**Lesson:** [00-01 Terminal, Shell, Paths, and Navigation](../theory/00-01-terminal-shell-paths.md)  
**Status:** TODO  
**Risk:** Safe

---

## Objective

Become comfortable moving around Linux without a GUI.

Do not copy all commands at once. Run one command, inspect the result, and understand what changed.

---

## Task 1 — Identify where you are

Run:

```bash
pwd
```

### Your job

Write down the output.

Then answer:

1. Is this an absolute or relative path?
2. What does the first `/` mean?
3. Which part is your username/home directory?

---

## Task 2 — Inspect the current directory

Run:

```bash
ls
```

Then:

```bash
ls -l
```

Then:

```bash
ls -la
```

Then:

```bash
ls -lah
```

### Your job

Compare the output.

Do not move on until you can explain what changed when adding:

- `-l`
- `-a`
- `-h`

Use:

```bash
ls --help
```

if necessary.

---

## Task 3 — Go to the filesystem root

Run:

```bash
cd /
pwd
ls
```

Expected `pwd` output:

```text
/
```

### Your job

Find these directories in the output:

```text
etc
home
var
usr
tmp
```

Do not edit or delete anything there.

---

## Task 4 — Return home

Run:

```bash
cd ~
pwd
```

Then try:

```bash
cd /
cd
pwd
```

### Your job

Explain why both methods returned you to your home directory.

---

## Task 5 — Parent directory

From home:

```bash
pwd
cd ..
pwd
```

### Your job

Compare both paths.

Then return home:

```bash
cd ~
```

---

## Task 6 — Create the training directory

Run:

```bash
mkdir ~/linux-training
```

Now:

```bash
cd ~/linux-training
pwd
```

Expected path should end in:

```text
/linux-training
```

---

## Task 7 — Create the first directory tree

While inside `~/linux-training`, run:

```bash
mkdir documents
mkdir logs
mkdir test
ls -l
```

You should now have:

```text
~/linux-training/
├── documents/
├── logs/
└── test/
```

---

## Task 8 — Practice relative paths

While inside `~/linux-training`:

```bash
cd documents
pwd
cd ..
pwd
cd logs
pwd
cd ..
cd test
pwd
```

Then return to the training root:

```bash
cd ~/linux-training
```

---

## Task 9 — Practice absolute paths

From anywhere, run:

```bash
cd /var/log
pwd
```

Then:

```bash
cd /home/markes/linux-training
pwd
```

If your actual username is not `markes`, use your real home path.

### Your job

Explain why the command works regardless of your previous directory.

---

## Task 10 — Use tab completion

Type:

```text
cd /var/lo
```

Do **not** press Enter.

Press **Tab**.

Observe the completion.

Return home afterward:

```bash
cd ~
```

---

## Task 11 — Use command history

Run:

```bash
history
```

Then press the **Up Arrow** several times.

### Your job

Find one command you executed earlier without typing it again.

---

## Task 12 — Use the manual

Run:

```bash
man ls
```

Inside the manual:

1. Search for `human-readable` using `/`.
2. Find the description of `-h`.
3. Quit with `q`.

Then run:

```bash
ls --help
```

### Your job

Explain the difference between `man ls` and `ls --help`.

---

# Verification challenge

Without copying from the lesson, perform these actions:

1. Go to your home directory.
2. Go to `~/linux-training/logs`.
3. Show your current path.
4. Go one directory upward.
5. List all entries including hidden ones.
6. Return to the previous directory using `cd -`.
7. Return home.
8. Use documentation to determine what `ls -R` does.

Do not continue until you can do this with only minimal help.

---

## Completion evidence

Record:

```bash
pwd
ls -lah ~/linux-training
```

Then write short answers:

- What is an absolute path?
- What is a relative path?
- What does `~` mean?
- What does `..` mean?
- What is the difference between `ls` and `ls -la`?
- How do you get help for a command?

---

## Status

- [ ] Theory read
- [ ] Tasks 1–12 completed
- [ ] Verification challenge completed
- [ ] Questions answered
- [ ] Ready for Lesson 00-02
