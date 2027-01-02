# Level 11 → 12: ROT13

**Goal:** read `data.txt`, where every letter has been shifted by 13 places. ([level page](https://overthewire.org/wargames/bandit/bandit12.html))

**User:** `bandit11`

## Before you start

ROT13 is a Caesar cipher. A becomes N, B becomes O, up to M which becomes Z. Then N becomes A. Applying it twice gives the original text.

**Hint:** look at `man tr`.

## Solution

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

`tr` swaps each character in the first set for the one in the same position in the second set. `A-Z` maps to `N-ZA-M`, and lowercase works the same way.

## Understanding tr

| Use | Example | Result |
|---|---|---|
| Replace | `echo "hello" \| tr 'l' 'x'` | `hexxo` |
| Delete | `echo "hello" \| tr -d 'l'` | `heo` |
| Squeeze repeats | `echo "hellooo" \| tr -s 'o'` | `hello` |
| Keep only | `echo "abc123xy" \| tr -cd '0-9'` | `123` |

`tr` works character by character, not word by word: `echo "a cat sat" | tr 'cat' 'dog'` gives `o dog sog`.

## Where I got stuck

The letter mapping was really confusing and took me quite a while to understand. Writing the two alphabets one under the other helped.

## Key takeaways

- ROT13 hides text from a glance, not from anyone who tries.
- `tr` translates, deletes and squeezes characters.

[← Previous](level-10-to-11.md) | [Levels](../README.md) | [Next →](level-12-to-13.md)
