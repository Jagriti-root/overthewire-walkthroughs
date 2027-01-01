# Level 7 → 8: Searching inside a file

**Goal:** find the password next to the word `millionth` in `data.txt`. ([level page](https://overthewire.org/wargames/bandit/bandit8.html))

**User:** `bandit7` (password from the previous level)

## Before you start

A big file does not need to be read line by line. You can ask for only the lines you care about.

**Hint:** look at `man grep`.

## Solution

```bash
grep millionth data.txt
```

| Part | Meaning |
|---|---|
| `grep` | print lines that match a pattern |
| `millionth` | the pattern |
| `data.txt` | the file to search |

## Why it works

`grep` checks every line and prints only the matching ones. The general form is `grep [options] pattern [file]`.

## Common mistake

Putting the file before the pattern. The pattern comes first.

## Practise

Make a text file with a few names and use `grep` to pull out one.

## Key takeaways

- `man` explains a command you don't know.
- `grep` finds text quickly.

[← Previous](level-06-to-07.md) | [Levels](../README.md) | [Next →](level-08-to-09.md)
