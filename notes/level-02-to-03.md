# Level 2 → 3: Spaces in a filename

**Goal:** read a file whose name starts with `--` and contains spaces.

**The problem:** the terminal treats each space as a break between arguments, so one filename looks like several. The `--` also looks like an option.

**Ways to handle spaces**

- Quotes: `"my file.txt"`
- Backslash: `my\ file.txt`
- Tab completion: type the first few letters and press Tab.

**What I did:** I tried all three and used quotes in the end.

**What I learned:** quotes fix the spaces, but not the dashes. Those need a path before the name.
