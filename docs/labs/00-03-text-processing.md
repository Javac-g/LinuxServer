# Lab 00-03 — Text Processing, Searching and Filtering

Prerequisite: Lesson 00-03 and Lab 00-02. Risk: safe in dedicated workspace. Time: 60–90 minutes. Run commands one at a time. If a result differs, stop and investigate. No sudo.

## Task 1 — Create a practice dataset
```bash
mkdir -p ~/linux-training/test/text-processing
cd ~/linux-training/test/text-processing
pwd
nano events.log
```
Enter exactly these six lines, save with Ctrl+O, Enter, exit with Ctrl+X:
```text
09:00|INFO|Service started
09:01|WARN|Disk usage high
09:02|ERROR|Database unavailable
09:03|INFO|Retry started
09:04|ERROR|Connection refused
09:05|INFO|Service recovered
```
Run `cat events.log`. Expected: six lines.

## Task 2 — Read sections
Run `head -n 2 events.log` and `tail -n 2 events.log`. Expected first time 09:00 and last time 09:05. Explain -n.

## Task 3 — Search
Run separately:
```bash
grep ERROR events.log
grep -i error events.log
grep -n ERROR events.log
grep -v INFO events.log
grep -c ERROR events.log
```
Expected: two ERROR lines, line numbers 3 and 5, three non-INFO lines, count 2. Try `grep DEBUG events.log` then immediately `echo $?`; expected 1 (no matches).

## Task 4 — Extract fields
```bash
cut -d '|' -f 1 events.log
cut -d '|' -f 2 events.log
cut -d '|' -f 3 events.log
```
Expected: times, severity values, messages respectively. Explain why the delimiter is quoted.

## Task 5 — Build a pipeline
Run each stage independently:
```bash
cut -d '|' -f 2 events.log
cut -d '|' -f 2 events.log | sort
cut -d '|' -f 2 events.log | sort | uniq -c
```
Expected counts: ERROR 2, INFO 3, WARN 1. Explain why sorting matters.

## Task 6 — Count
```bash
wc -l events.log
grep ERROR events.log | wc -l
wc -l < events.log
```
Expected counts 6, 2, 6. Explain why the last command omits the filename.

## Task 7 — Redirection
```bash
echo "First line" > scratch.txt
printf '%s\n' "Second line" >> scratch.txt
cat scratch.txt
echo "Replacement" > scratch.txt
cat scratch.txt
```
Expected: two lines first, then only Replacement. Never use > on an important file without understanding truncation.

## Task 8 — Separate errors
```bash
ls ./nonexistent-lab-file 2> stderr.txt
cat stderr.txt
```
Expected: a missing-file error stored in stderr.txt. The exact wording depends on locale.

## Task 9 — Find files
```bash
mkdir -p archive
cp events.log archive/old.log
find . -type f -name '*.log'
find . -type d
```
Expected log files: ./events.log and ./archive/old.log. Output order may vary.

## Task 10 — Save a report
```bash
grep ERROR events.log | tee report.txt
cat report.txt
```
Expected two ERROR lines both on screen and in report.txt.

## Task 11 — Live log monitoring
Open a second terminal on the same machine. In terminal A:
```bash
cd ~/linux-training/test/text-processing
tail -f events.log
```
In terminal B:
```bash
cd ~/linux-training/test/text-processing
printf '%s\n' '09:06|INFO|Live monitoring test' >> events.log
```
Observe the new line in A. Press Ctrl+C in A to stop tail. This is how you will later watch application logs.

## Independent verification challenge
Without copying a complete solution, create severity-summary.txt containing counts for each severity in the updated seven-line log. Save only ERROR messages (field 3) to error-messages.txt. Find all .txt files under the lab directory. Count ERROR lines. Show the last three events. Expected severity counts ERROR 2, INFO 4, WARN 1; error messages Database unavailable and Connection refused.

## Submit evidence
Provide output of pwd, the severity summary, error messages, find results and last three events. Explain grep vs find, stdout vs stderr, > vs >>, why sort precedes uniq, and how to stop tail -f. Do not submit secrets or unrelated system logs.

- [ ] Theory read
- [ ] Tasks 1–11 completed
- [ ] Independent challenge completed
- [ ] Evidence reviewed
- [ ] Ready for next lesson
