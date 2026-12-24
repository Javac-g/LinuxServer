# Lab 00-04 — Bash Fundamentals and Command Execution

Prerequisite: Lesson 00-04 and Lab 00-03. Estimated practice time: 60–90 minutes. Use Bash on Ubuntu. All changes stay in the training directory or current shell; no sudo. Run one command at a time.

## Task 1 — Workspace and shell
```bash
mkdir -p ~/linux-training/test/bash-fundamentals
cd ~/linux-training/test/bash-fundamentals
pwd
echo "$BASH_VERSION"
whoami
id
```
Expected: training path, nonempty Bash version, your effective user and IDs. If Bash version is empty, start bash before continuing.

## Task 2 — Command discovery
```bash
type cd
type -a ls
command -v bash
which ls
whereis ls
help cd
```
Explain builtin vs executable. Paths and aliases vary by machine.

## Task 3 — Variables
```bash
student=Maksym
echo "$student"
echo "${student}_lab"
printf '%s\n' "$HOME"
```
Expected first two values: Maksym and Maksym_lab. Try `student = Maksym` and explain why it fails (Bash treats student as a command).

## Task 4 — Quoting
```bash
echo '$student'
echo "$student"
echo \$student
touch "my notes.txt"
ls -l "my notes.txt"
```
Expected literal $student, Maksym, literal $student. Explain why quotes matter for the filename.

## Task 5 — Globs
```bash
touch alpha.txt beta.txt a1.log a2.log b1.log
printf '%s\n' *.txt
printf '%s\n' a?.log
printf '%s\n' [ab]1.log
printf '%s\n' '*.txt'
```
Expected: three text filenames (including my notes.txt), a1.log and a2.log, a1.log and b1.log, literal *.txt. Order may vary by locale. Do not delete using globs.

## Task 6 — Exit status
```bash
true
echo $?
false
echo $?
ls ./missing-lab-file
echo $?
```
Expected 0, 1, nonzero. Run echo immediately after each command.

## Task 7 — Chaining
```bash
true && echo "Success"
false && echo "Not printed"
false || echo "Failure handled"
true || echo "Not printed"
false; echo "Runs anyway"
mkdir -p demo && cd demo
pwd
cd ..
```
Predict each output before executing. Explain why && is useful when changing directories.

## Task 8 — Export and child shells
```bash
unset LAB_COURSE
LAB_COURSE=Linux
bash -c 'printf "[%s]\n" "$LAB_COURSE"'
export LAB_COURSE
bash -c 'printf "[%s]\n" "$LAB_COURSE"'
bash -c 'LAB_COURSE=Child'
echo "$LAB_COURSE"
unset LAB_COURSE
```
Expected [], [Linux], Linux. Explain parent/child inheritance. Single quotes prevent the parent from expanding the variable before the child runs.

## Task 9 — Command substitution
```bash
location=$(pwd)
printf 'Location: %s\n' "$location"
```
Expected current training path. Explain how this differs from typing pwd directly.

## Task 10 — First script
Open `nano hello.sh`, enter:
```bash
#!/usr/bin/env bash
printf 'Current directory: %s\n' "$(pwd)"
printf 'Hello, %s\n' "$1"
printf 'Argument count: %s\n' "$#"
```
Save Ctrl+O, Enter, Ctrl+X. Run:
```bash
bash hello.sh Maksym
bash hello.sh "Linux Student"
chmod u+x hello.sh
./hello.sh Maksym
```
Expected greeting changes with argument, count 1 each time. Explain bash vs ./ and the shebang. If direct execution fails, inspect ls -l hello.sh and report the error; do not change system permissions.

## Independent challenge
Create report.sh using Nano. It must print the effective username (whoami), current directory, a greeting using the first argument, and the number of arguments. Run it with two arguments, one containing spaces. Save its output to report.txt using redirection. Find the script with find. Demonstrate a success-only and failure-only command chain. Do not copy a complete solution.

## Evidence and completion
Submit script contents, output of bash report.sh with your two arguments, report.txt contents, and your explanations of PATH, builtin vs executable, single vs double quotes, globbing, export, exit status, && vs ||, and shebang. Do not submit full environment or history.

- [ ] Theory read
- [ ] Tasks 1–10 completed
- [ ] Independent challenge completed
- [ ] Evidence reviewed
