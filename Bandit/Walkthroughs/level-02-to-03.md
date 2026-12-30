# Level 2 → 3: Spaces in a filename

**Goal:** see the [level page](https://overthewire.org/wargames/bandit/bandit3.html).

**User:** `bandit2` (password from the previous level)

## Commands used

- `ls` lists files.
- `cat` prints a file's contents.

## Solution

### Step 1: Look around

```bash
ls
```

The file is named `--spaces in this filename--`.

### Step 2: Understand the two problems

1. The shell splits a command at every space, so one name looks like several.
2. A name starting with `--` looks like an option.

### Step 3: Solve both

```bash
cat ./"--spaces in this filename--"
```

The quotes keep the name together. The `./` shows it is a file, not an option.

## Ways to handle spaces

| Method | Example |
|---|---|
| Quotes | `cat "my file.txt"` |
| Backslash | `cat my\ file.txt` |
| Tab completion | type `cat my` and press Tab |

I tried all three and used quotes in the end. In PowerShell the escape character is a backtick instead of a backslash.

## Key takeaways

- Spaces separate arguments unless you quote or escape them.
- Quotes do not stop a leading dash being read as an option. Add `./`.

[← Previous](level-01-to-02.md) | [Levels](../README.md)
