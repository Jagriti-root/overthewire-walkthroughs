# Level 5 → 6: Searching by properties

**Goal:** find a file under `inhere` that is human-readable, 1033 bytes and not executable. ([level page](https://overthewire.org/wargames/bandit/bandit6.html))

**User:** `bandit5` (password from the previous level)

## Commands used

- `find` searches for files by their properties.
- `file` shows a file's type.
- `cat` prints a file's contents.

## Solution

```bash
find inhere -type f -size 1033c ! -executable
```

| Part | Meaning |
|---|---|
| `-type f` | regular files only |
| `-size 1033c` | exactly 1033 bytes |
| `! -executable` | not executable |

The result is `inhere/maybehere07/.file2`. Read it with `cat`.

## Where I got stuck

I went into `maybehere07` and ran `ls`, but `.file2` was not there. Then I remembered it was hidden, and `file ./.*` showed it. `ls -a` would also work.

## Key takeaways

- `find` can combine several conditions.
- A name starting with a dot is hidden.

[← Previous](level-04-to-05.md) | [Levels](../README.md) | [Next →](level-06-to-07.md)
