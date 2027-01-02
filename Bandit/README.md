```
 ╔╗ ╔═╗╔╗╔╔╦╗╦╔╦╗
 ╠╩╗╠═╣║║║ ║║║ ║
 ╚═╝╩ ╩╝╚╝═╩╝╩ ╩
```

## What is Bandit?

[Bandit](https://overthewire.org/wargames/bandit/) is the beginner wargame. Each level hides the password for the next one somewhere on a Linux server. Solving them teaches you to move around, read and search files, and understand how the shell reads what you type.

## Connecting

| Field | Value |
|---|---|
| Host | `bandit.labs.overthewire.org` |
| Port | `2220` |
| Username | `bandit` + level number |

## Levels

| Level | Skills | Status |
|---|---|---|
| [0: Connect](Walkthroughs/level-00.md) | `ssh`, `-p` | ✅ |
| [0 → 1](Walkthroughs/level-00-to-01.md) | `ls`, `cat` | ✅ |
| [1 → 2](Walkthroughs/level-01-to-02.md) | Dash filenames, `./` | ✅ |
| [2 → 3](Walkthroughs/level-02-to-03.md) | Spaces, quoting | ✅ |
| [3 → 4](Walkthroughs/level-03-to-04.md) | Hidden files | ✅ |
| [4 → 5](Walkthroughs/level-04-to-05.md) | `file`, wildcards | ✅ |
| [5 → 6](Walkthroughs/level-05-to-06.md) | `find` by size and permission | ✅ |
| [6 → 7](Walkthroughs/level-06-to-07.md) | `find` by owner, `2>/dev/null` | ✅ |
| [7 → 8](Walkthroughs/level-07-to-08.md) | `grep` | ✅ |
| [8 → 9](Walkthroughs/level-08-to-09.md) | `sort`, `uniq`, pipes | ✅ |
| [9 → 10](Walkthroughs/level-09-to-10.md) | `strings` | ✅ |
| [10 → 11](Walkthroughs/level-10-to-11.md) | `base64` | ✅ |
| [11 → 12](Walkthroughs/level-11-to-12.md) | ROT13, `tr` | ✅ |
| [12 → 13](Walkthroughs/level-12-to-13.md) | `xxd`, compression, `tar` | ✅ |

[← Back to all wargames](../README.md)
