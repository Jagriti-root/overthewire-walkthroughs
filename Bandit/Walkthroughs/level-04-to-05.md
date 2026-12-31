# Level 4 → 5: Finding the readable file

**Goal:** find the only human-readable file in `inhere`. ([level page](https://overthewire.org/wargames/bandit/bandit5.html))

**User:** `bandit4` (password from the previous level)

## Commands used

- `file` tells what type of data a file holds.
- `cat` prints a file's contents.

## Solution

### What I did first

I opened each file to see which one was readable.

### A better way

```bash
cd inhere
file ./*
```

`*` matches every file (except hidden ones). `./` is needed because the names start with `-`. The one reported as ASCII text is readable, so open it with `cat`.

## Key takeaways

- Check file types before opening files one by one.
- ASCII text is readable; `data` usually is not.

[← Previous](level-03-to-04.md) | [Levels](../README.md) | [Next →](level-05-to-06.md)
