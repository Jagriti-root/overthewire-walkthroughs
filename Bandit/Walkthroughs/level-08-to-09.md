# Level 8 → 9: The line that appears once

**Goal:** find the only line in `data.txt` that occurs exactly once. ([level page](https://overthewire.org/wargames/bandit/bandit9.html))

**User:** `bandit8` (password from the previous level)

## Before you start

**Redirection** changes where input comes from or output goes. Every program has three streams: input (0), output (1) and errors (2).

| Example | What it does |
|---|---|
| `ls > out.txt` | save output, replacing the file |
| `ls >> out.txt` | add to the end of the file |
| `wc -l < out.txt` | read input from the file |
| `wc -l < in.txt > out.txt` | both at once |
| `command 2> errors.txt` | save error messages |

**Piping** (`|`) sends one command's output straight into the next. In `ls | head -3 | tail -1`, `head` keeps the first three lines and `tail` keeps the last of those, so you get the third name.

**Hint:** look at `man uniq`, and think about the order of the lines.

## Solution

First look around with `ls -lah` (details, hidden files, readable sizes). `data.txt` holds a very long list of random-looking lines.

```bash
sort data.txt | uniq -u
```

## Why it works

`uniq` only compares lines that sit next to each other. `sort` puts identical lines together, then `uniq -u` keeps those that appear once.

## Common mistake

Running `uniq` without `sort`. Repeated lines that are far apart are missed.

## Practise

Write a file with some repeated words and compare `uniq -u` with `sort file | uniq -u`.

## Key takeaways

- Pipes join small tools into one bigger one.
- `>` overwrites, `>>` appends.

[← Previous](level-07-to-08.md) | [Levels](../README.md) | [Next →](level-09-to-10.md)
