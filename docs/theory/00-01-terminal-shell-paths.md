# Level 0 — Lesson 01: Terminal, Shell, Paths, and Navigation

**Status:** Implementing next  
**Difficulty:** Absolute beginner  
**Prerequisites:** None  
**Environment:** Ubuntu 24.04 on the DigitalOcean lab

---

## Goal

After this lesson you should understand:

- what a terminal is;
- what a shell is;
- what the command prompt means;
- the difference between a command, option, and argument;
- how Linux paths differ from Windows paths;
- what `/`, `~`, `.`, and `..` mean;
- how to use `pwd`, `ls`, and `cd`;
- how to use `man` and `--help` when you forget syntax.

Do **not** try to memorize every option. The goal is to understand the model.

---

## 1. Terminal vs shell

These are related, but they are not the same thing.

### Terminal

A terminal is the window/program where you type commands and see output.

Examples on a desktop Linux system include GNOME Terminal and Konsole.

When you connect to a server with SSH, you are still interacting through a terminal.

### Shell

The shell is the program that reads the commands you type and asks Linux to execute them.

Common shells include:

- Bash
- Zsh
- Fish

Ubuntu commonly uses Bash for ordinary shell work.

Think of it like this:

```text
You
 ↓
Terminal
 ↓
Shell
 ↓
Linux
```

---

## 2. The prompt

You may see something like:

```text
markes@linuxserver-lab-01:~$
```

A simplified breakdown:

```text
markes              current user
@                   separator
linuxserver-lab-01  computer/server hostname
:~                  current directory is home
$                   ordinary user prompt
```

A root shell often ends with:

```text
#
```

Do not treat `#` as a decoration. Root has extremely broad permissions.

---

## 3. Command structure

Most Linux commands roughly follow:

```text
command [options] [arguments]
```

Example:

```bash
ls -lah /var/log
```

Breakdown:

```text
ls          command
-l          option: long listing
-a          option: include hidden entries
-h          option: human-readable sizes
/var/log    argument: directory to inspect
```

Several one-letter options can often be combined:

```bash
ls -l -a -h
```

and:

```bash
ls -lah
```

can mean the same thing.

---

## 4. Linux paths vs Windows paths

Windows example:

```text
C:\Users\Maksym\Documents\file.txt
```

Linux example:

```text
/home/markes/Documents/file.txt
```

Important differences:

- Linux uses `/`, not `\`.
- Linux normally has one filesystem tree rooted at `/`.
- There are no normal `C:`, `D:` drive-letter paths.
- Filenames are normally case-sensitive.

These may be three different files:

```text
notes.txt
Notes.txt
NOTES.txt
```

---

## 5. Special path symbols

### `/` — filesystem root

This is the top of the entire Linux filesystem.

```text
/
├── etc
├── home
├── var
├── usr
└── ...
```

Do not confuse filesystem root `/` with the root user.

---

### `~` — your home directory

For user `markes`:

```text
~
```

usually means:

```text
/home/markes
```

So:

```bash
cd ~
```

takes you home.

Usually simply:

```bash
cd
```

does the same.

---

### `.` — current directory

```text
.
```

means "where I am now."

Example:

```bash
ls .
```

lists the current directory.

---

### `..` — parent directory

```text
..
```

means one directory above the current directory.

Example:

```bash
cd ..
```

moves one level upward.

---

## 6. Absolute vs relative paths

### Absolute path

Starts from `/`.

Example:

```text
/home/markes/linux-training/documents
```

It describes the full location.

### Relative path

Starts from your current directory.

If you are currently in:

```text
/home/markes/linux-training
```

then:

```text
documents
```

can refer to:

```text
/home/markes/linux-training/documents
```

This distinction is fundamental.

---

## 7. First three commands

### `pwd` — print working directory

Run:

```bash
pwd
```

It answers:

> Where am I?

Example output:

```text
/home/markes
```

---

### `ls` — list directory contents

Run:

```bash
ls
```

Useful first options:

```bash
ls -l
ls -a
ls -h
ls -lah
```

Meaning:

- `-l` — detailed/long listing;
- `-a` — include hidden entries;
- `-h` — make sizes easier for humans to read.

Files beginning with `.` are normally hidden from a basic `ls`.

---

### `cd` — change directory

Examples:

```bash
cd /etc
cd /var/log
cd ~
cd ..
cd
```

Useful:

```bash
cd -
```

returns to the previous directory in common shell usage.

---

## 8. Tab completion

Do not type every long path manually.

Suppose you type:

```text
cd /var/lo
```

and press **Tab**.

The shell can often complete it to:

```text
cd /var/log/
```

Tab completion reduces typing and mistakes.

Use it constantly.

---

## 9. Command history

Press:

- Up Arrow — previous command;
- Down Arrow — next command.

Or run:

```bash
history
```

This shows commands recorded in the current shell history.

---

## 10. Getting help

You are not expected to remember every option.

### Quick help

```bash
ls --help
```

### Manual page

```bash
man ls
```

Inside `man`:

- Arrow keys / Page Up / Page Down — navigate;
- `/` — search;
- `q` — quit.

This habit is essential:

> I forgot an option → I check the documentation.

That is better than blindly copying a command.

---

## 11. First mental model

When you type:

```bash
ls -lah /var/log
```

you should begin thinking:

1. My shell reads the command.
2. It finds the `ls` program.
3. `ls` receives options `-lah`.
4. `ls` receives `/var/log` as the path argument.
5. Linux reads that directory.
6. `ls` prints the result to the terminal.

You do not need to know all internal details yet, but this model prevents commands from feeling like magic.

---

## 12. Required knowledge before the lab

You should be able to explain:

- terminal vs shell;
- command vs option vs argument;
- absolute vs relative path;
- `/`;
- `~`;
- `.`;
- `..`;
- what `pwd` does;
- what `ls` does;
- what `cd` does.

Then continue to:

**[Lab 00-01 — Navigation and first commands](../labs/00-01-navigation.md)**
