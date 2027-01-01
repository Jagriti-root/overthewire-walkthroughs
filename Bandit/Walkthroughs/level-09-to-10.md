# Level 9 → 10: Text hidden in a binary file

**Goal:** find the password among the few readable strings in `data.txt`, after several `=` characters. ([level page](https://overthewire.org/wargames/bandit/bandit10.html))

**User:** `bandit9` (password from the previous level)

## Before you start

Some files are mostly bytes that are not text, so reading them directly fills the screen with junk.

**Hint:** look at `man strings`.

## Solution

```bash
strings data.txt | grep ===
```

## Why it works

`strings` keeps only the runs of printable characters and drops the rest. `grep ===` then keeps the lines with several equals signs.

## What I tried first

- `cat data.txt` filled the screen with unreadable characters.
- `grep "===" data.txt` only said `binary file matches`.

## Practise

Run `strings /bin/ls | head` on your own Linux machine and see what text is inside a program.

## Key takeaways

- `strings` pulls readable text out of binary files.
- Check which commands the level suggests, and what each does.

[← Previous](level-08-to-09.md) | [Levels](../README.md) | [Next →](level-10-to-11.md)
