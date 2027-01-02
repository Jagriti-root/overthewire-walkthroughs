# Level 10 → 11: Decoding Base64

**Goal:** read the password from `data.txt`, which is Base64 encoded. ([level page](https://overthewire.org/wargames/bandit/bandit11.html))

**User:** `bandit10` (password from the previous level)

## Before you start

Base64 writes any data using plain letters, numbers and a few symbols. It is **encoding, not encryption**: no key is needed to reverse it.

**Hint:** look at `man base64`.

## Solution

```bash
base64 -d data.txt
```

`-d` means decode. Without it, `base64` encodes.

## Common mistake

Leaving out `-d`, which encodes the text a second time.

## Practise

```bash
echo "hello" | base64
echo "aGVsbG8K" | base64 -d
```

## Key takeaways

- Base64 hides nothing.
- Learn to recognise it; it often ends with `=`.

[← Previous](level-09-to-10.md) | [Levels](../README.md) | [Next →](level-11-to-12.md)
