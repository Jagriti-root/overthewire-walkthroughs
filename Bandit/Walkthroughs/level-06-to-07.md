# Level 6 → 7: Searching the whole server

**Goal:** find a 33-byte file owned by user `bandit7` and group `bandit6`. ([level page](https://overthewire.org/wargames/bandit/bandit7.html))

**User:** `bandit6` (password from the previous level)

## Solution

```bash
find / -size 33c -user bandit7 -group bandit6 2>/dev/null
```

| Part | Meaning |
|---|---|
| `/` | search from the top of the system |
| `-size 33c` | exactly 33 bytes |
| `-user`, `-group` | who owns the file |
| `2>/dev/null` | throw away error messages |

`find` prints the path of the matching file. Read it with `cat`.

## Where I got stuck

There was a lot of output because I did not have permission to enter many directories. `2>/dev/null` fixed it: `2` is the error stream, and `/dev/null` is a bin that discards whatever is sent to it. That left only the result I needed.

## Key takeaways

- `find /` searches everywhere.
- Hiding errors makes the real result easy to see.

[← Previous](level-05-to-06.md) | [Levels](../README.md) | [Next →](level-07-to-08.md)
