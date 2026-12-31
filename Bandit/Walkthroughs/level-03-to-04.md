# Level 3 → 4: Hidden files

**Goal:** find the password in a hidden file inside the `inhere` directory. ([level page](https://overthewire.org/wargames/bandit/bandit4.html))

**User:** `bandit3` (password from the previous level)

## Commands used

- `ls` lists files and folders. `ls -la` also shows hidden ones, with details.
- `cd` moves into a directory.
- `cat` prints a file's contents.

## Solution

### Step 1: Look around

```bash
ls
cd inhere
```

### Step 2: Show hidden files

```bash
ls -la
```

Files whose names start with a dot are hidden from a plain `ls`.

### Step 3: Read it

Run `cat` with the name of the hidden file you see.

## Key takeaways

- A leading dot hides a file.
- `cd` is for directories, `cat` is for files.

[← Levels](../README.md) | [Next →](level-04-to-05.md)
