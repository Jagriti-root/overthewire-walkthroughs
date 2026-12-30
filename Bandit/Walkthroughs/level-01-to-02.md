# Level 1 → 2: A file named `-`

**Goal:** see the [level page](https://overthewire.org/wargames/bandit/bandit2.html).

**User:** `bandit1` (password from the previous level)

## Commands used

- `ls` lists files. `ls -l` also shows permissions, owner and size.
- `cat` prints a file's contents.
- `file` tells what type of data a file holds.

## Solution

### Step 1: Look around

```bash
ls
```

There is one file, and its name is `-`.

### Step 2: Understand the problem

`cat -` does not open the file. For `cat`, a lone `-` means *read from the keyboard*, so the terminal just waits.

> Stuck there? Press `Ctrl+C`.

### Step 3: Give a path

```bash
cat ./-
```

`./` means *in the current folder*. Now the argument no longer looks like a lone dash, so `cat` treats it as a file.

## Key takeaways

- A dash has a special meaning in commands.
- Put `./` before filenames that start with `-`.
- `Ctrl+C` stops a command that seems stuck.

[← Previous](level-00-to-01.md) | [Levels](../README.md) | [Next →](level-02-to-03.md)
