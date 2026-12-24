# Level 0 — Lesson 00-04: Bash Fundamentals and Command Execution

Prerequisite: Lab 00-03. Estimated study time: 60–90 minutes. No sudo required.

## 1. What Bash does
Bash is a shell: it parses your input, expands variables and patterns, handles redirections, then runs commands. A command can be a shell builtin (cd), an external executable (ls), an alias or a function. A program is executable code; a process is a running instance. Processes are covered in depth later.

## 2. Finding commands
- `type cd`: identify a builtin.
- `type ls`: identify how ls resolves (possibly an alias).
- `command -v python3`: locate a command if installed.
- `which ls`: commonly locates an executable on PATH; it does not reliably describe shell builtins or aliases.
- `whereis ls`: searches standard locations for binaries, manuals and source files.
- `type -a ls`: show multiple resolutions.
- `help cd`: Bash builtin documentation; `man ls`: external command manual.

PATH is a colon-separated list of directories searched for executable commands. Inspect with `printf '%s\n' "$PATH"`. A filename in the current directory is not automatically searched. `./script.sh` explicitly names a local executable; `bash script.sh` asks Bash to read a script.

## 3. Variables
```bash
name=Maksym
echo "$name"
```
No spaces around assignment equals. A variable stores a value. Dollar sign expands it. Braces delimit the name: `echo "${name}_lab"`. Common variables: HOME (home directory), USER (usually login username), SHELL (usually configured login shell, not necessarily current shell), PATH. Use `whoami` to inspect effective username and `id` for user/group IDs.

## 4. Quoting and escaping
Single quotes preserve literal text; double quotes allow variable expansion while preserving spaces; unquoted expansions may undergo word splitting and globbing.
```bash
name=Linux
echo '$name'
echo "$name"
echo \$name
```
Expected: literal $name, Linux, literal $name. Backslash escapes the next dollar sign here. Quote paths with spaces: `cat "my notes.txt"`.

## 5. Globbing
Bash expands filename patterns before running a command:
- * matches zero or more characters.
- ? matches one character.
- [ab] matches one character from the set.
Example: `ls *.txt`. Quoted `"*.txt"` is literal. Hidden files are normally excluded by Bash globbing. Unmatched patterns normally remain literal. Never use wildcards with deletion until you have inspected the matching names.

## 6. Exit status and command chaining
Immediately after a command, `echo $?` prints its exit status. Zero generally means success, nonzero indicates a different outcome or error. `true` returns 0; `false` returns 1.
- `; ` runs the next command regardless of ordinary success/failure.
- `&&` runs the next command only if the preceding command succeeded.
- `||` runs the next command only if the preceding command failed.
Example: `mkdir -p demo && cd demo`. Do not assume that && and || form a general if/else expression.

## 7. Environment and child shells
A normal shell variable is not automatically passed to child processes. `export COURSE=Linux` makes it available to subsequently launched child processes. `env` lists exported environment variables (may contain secrets; do not share full output). `bash -c 'echo "$COURSE"'` starts a child Bash and executes a command. Changes in the child do not modify the parent's variables. `unset COURSE` removes the variable.

## 8. Command substitution
```bash
current_dir=$(pwd)
printf '%s\n' "$current_dir"
```
The shell executes pwd and captures its stdout, removing trailing newlines. Quote the resulting expansion.

## 9. First Bash script
A script is a text file containing commands. The first line can be a shebang identifying the interpreter.
```bash
#!/usr/bin/env bash
printf 'Current directory: %s\n' "$(pwd)"
printf 'Hello, %s\n' "$1"
```
Save as hello.sh. Run `bash hello.sh Maksym`. $1 is the first positional argument; $# is the argument count. `chmod u+x hello.sh` adds execute permission for the owner, allowing `./hello.sh Maksym` on a filesystem permitting execution. Permissions are covered fully later. Running with bash does not require the executable bit.

## 10. Safety and help
Never paste unknown commands or modify PATH/system configuration blindly. Do not use sudo for these exercises. Use Ctrl+C to interrupt foreground work. Use man bash and help for builtins. Shell history may contain secrets; do not type passwords as command arguments.

Continue to [Lab 00-04](../labs/00-04-bash-fundamentals.md).
