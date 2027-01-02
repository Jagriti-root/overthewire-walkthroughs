# Level 12 → 13: Unwrapping the layers

**Goal:** `data.txt` is a hexdump of a file that was compressed again and again. ([level page](https://overthewire.org/wargames/bandit/bandit13.html))

**User:** `bandit12`

## Before you start

Think of a parcel wrapped many times, where at first you only have a written description of it. A **hexdump** is that description. **Compression** makes a file smaller; `tar` only bundles files together.

**Hint:** after every step, run `file`.

## Solution

### 1. Make a workspace

```bash
mktemp -d
cp ~/data.txt /tmp/YOUR_FOLDER
cd /tmp/YOUR_FOLDER
```

You can't create files in the home folder here. `mktemp -d` makes a private folder in `/tmp` and prints its name.

### 2. Reverse the hexdump

```bash
xxd -r data.txt data
file data
```

### 3. Peel the layers

Check with `file`, unwrap with the matching tool, run `ls`, repeat.

| Layer | Type | Commands |
|---|---|---|
| 1 | gzip | `mv data data.gz`, `gunzip data.gz` |
| 2 | bzip2 | `mv data data.bz2`, `bzip2 -d data.bz2` |
| 3 | gzip | `mv data data.gz`, `gunzip data.gz` |
| 4 | tar | `tar -xf data` |
| 5 | tar | `tar -xf data5.bin` |
| 6 | bzip2 | `bzip2 -d data6.bin` |
| 7 | tar | `tar -xf data6.bin.out` |
| 8 | gzip | `mv data8.bin data8.bin.gz`, `gunzip data8.bin.gz` |

The last file is ASCII text. Read it with `cat`.

## Why each command

- `file` looks at the contents, because a name can't be trusted.
- `gunzip` needs an ending such as `.gz`, so rename first with `mv`.
- `tar -xf` takes files out of a bundle.

## Key takeaways

- Solve big problems one layer at a time.
- Check the file type before choosing a tool.

[← Previous](level-11-to-12.md) | [Levels](../README.md)
