# Level 0: Connecting with SSH

**Goal:** see the [level page](https://overthewire.org/wargames/bandit/bandit0.html).

## Commands used

- `ssh` (Secure Shell) logs you in to another computer over an encrypted connection.
- `-p` tells `ssh` which port to use.

## Solution

### Step 1: Understand the command

```bash
ssh username@host -p port
```

| Part | Meaning |
|---|---|
| `username` | who you log in as |
| `host` | the computer you connect to |
| `port` | the door on that computer |

### Step 2: Connect

Use the host and port from the [Bandit page](../README.md) with the username `bandit0`. The level page gives the password.

### Step 3: Type the password

Nothing appears while you type it, not even dots. That is normal. Press Enter.

## Where I got stuck

I could not understand how SSH worked and needed help.

## Key takeaways

- SSH needs a username, a host and sometimes a port.
- Hidden password typing is a safety feature, not a frozen screen.

[← Levels](../README.md) | [Next →](level-00-to-01.md)
