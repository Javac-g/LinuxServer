# Level 0 — Lesson 00-03: Text Processing, Searching and Filtering

Status: ready to study. Prerequisite: complete Lab 00-02. Estimated time: 60–90 minutes. No sudo required.

## 1. Mental model
A Linux command can read input, process it and produce output. Standard input (stdin, descriptor 0), standard output (stdout, 1) and standard error (stderr, 2) are separate streams. By default the terminal supplies input and displays output/errors. A pipeline connects stdout of one command to stdin of the next; it does not automatically include stderr.

## 2. Commands from scratch
Each example assumes a file called events.log in the current directory, created in the lab.

| Command | Meaning and example |
|---|---|
| echo | Print a simple message: `echo "Hello Linux"`. Quotes keep spaces together. |
| printf | Format output predictably: `printf '%s\n' "Hello Linux"`. %s is a string placeholder; backslash-n is newline. |
| head | First 10 lines by default; `head -n 2 events.log` shows first two. |
| tail | Last 10 lines by default; `tail -n 2 events.log` shows last two. |
| tail -f | Follow newly appended lines: `tail -f events.log`. Stop with Ctrl+C. |
| grep | Print matching lines: `grep ERROR events.log`. Case sensitive by default. |
| cut | Extract delimited fields: `cut -d '|' -f 2 events.log`. -d sets delimiter; -f selects field (starting at 1). |
| sort | Sort lines: `sort events.log`. `sort -n` sorts numeric values. |
| uniq | Collapse adjacent duplicates: `uniq`; use after sort for nonadjacent duplicates. `uniq -c` counts runs. |
| wc | Count: `wc -l events.log` counts newline characters, `wc -w` words, `wc -c` bytes. |
| find | Search filesystem: `find . -type f -name '*.log'`. Dot is starting directory, -type f selects regular files, -name matches names. Quotes prevent shell expansion. |
| tee | Copy stdin to stdout and a file: `grep ERROR events.log | tee errors.txt`. Overwrites by default; -a appends. |

### grep options
`grep -i error events.log` ignores case; `grep -n ERROR events.log` shows line numbers; `grep -v INFO events.log` excludes matching lines; `grep -c ERROR events.log` counts matching lines (not occurrences); `grep -F 'a.b' events.log` treats pattern literally rather than as a regular expression. Regular expressions are a later lesson. No match is normal, not necessarily a failure.

### cut example
Input: `09:00|INFO|Service started`. Fields: 1 time, 2 severity, 3 message. `cut -d '|' -f 2` outputs INFO. cut is not a general CSV parser; quoted delimiters need specialized tools.

## 3. Shell operators
- `|` pipe: `grep ERROR events.log | wc -l` counts matching lines.
- `>` redirect stdout to file, truncating existing content: `printf '%s\n' hello > scratch.txt`.
- `>>` append stdout: `printf '%s\n' world >> scratch.txt`.
- `<` read stdin from a file: `wc -l < events.log`.
- `2>` redirect stderr: `ls missing-file 2> errors.txt`.
- `tee` shows and saves output: `grep ERROR events.log | tee report.txt`.

Never redirect output into the same file a command is reading: the shell can truncate it before the command reads it. Use a separate output file. Practice only in the lab directory.

## 4. Build a pipeline
```bash
cut -d '|' -f 2 events.log | sort | uniq -c
```
First extract severity, then sort identical values together, then count adjacent runs. Run each stage separately before combining them. This is a basic log-analysis workflow.

## 5. Help and errors
Use `man grep`, `grep --help`, `man cut`. Bash `help printf` documents its builtin. Immediately after a command, `echo $?` prints its exit status: usually 0 means success; grep returns 1 for no matches and 2 for errors. A pipeline normally reports the last command's status in Bash; pipefail will be taught later.

## 6. Before the lab
Explain stdout vs stderr, grep vs find, cut fields, sort before uniq, > vs >>, and what a pipe does. Continue to [Lab 00-03](../labs/00-03-text-processing.md).
