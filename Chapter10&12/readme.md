# Linux Shell Notes – Aliases, Startup Files, and Command History (Detailed)

This README is a **complete, detailed write‑up** of everything covered in this chat:
- **Aliases** (temporary, permanent for one user, and global for all users)
- **Shell startup files**: `~/.bashrc`, `~/.profile`, `/etc/profile`, `/etc/profile.d/`
- **How `/etc/profile` works** (line-by-line meaning)
- **Command history** usage and configuration
- **History files, variables, saving, clearing, disabling**

> Assumption: You are using **Bash** on Ubuntu/Killercoda/Katacoda-like environments.

---

## Table of contents

1. [Lesson 10 – Aliases](#lesson-10--aliases)  
   1. [What is an alias](#what-is-an-alias)  
   2. [Temporary aliases (session only)](#temporary-aliases-session-only)  
   3. [Listing and removing aliases](#listing-and-removing-aliases)  
   4. [Making aliases permanent (per user)](#making-aliases-permanent-per-user)  
   5. [Making aliases global (all users)](#making-aliases-global-all-users)  
2. [Shell startup files and what loads when](#shell-startup-files-and-what-loads-when)  
   1. [`~/.bashrc`](#bashrc)  
   2. [`~/.profile`](#profile)  
   3. [`/etc/profile`](#etcprofile)  
   4. [`/etc/profile.d/`](#etcprofiled)  
3. [Understanding `/etc/profile` (your output explained)](#understanding-etcprofile-your-output-explained)  
4. [Lesson 12 – Command history](#lesson-12--command-history)  
   1. [History navigation and replay](#history-navigation-and-replay)  
   2. [Searching history (grep and Ctrl+r)](#searching-history-grep-and-ctrlr)  
5. [Lesson 12 – History configuration](#lesson-12--history-configuration)  
   1. [Where history settings live](#where-history-settings-live)  
   2. [Meaning of each history setting](#meaning-of-each-history-setting)  
   3. [History file and saving immediately](#history-file-and-saving-immediately)  
   4. [Variables: reading and changing them](#variables-reading-and-changing-them)  
   5. [Clearing history (memory vs file)](#clearing-history-memory-vs-file)  
   6. [Disabling history](#disabling-history)  
6. [Practical best practices](#practical-best-practices)  
7. [Quick cheat sheet](#quick-cheat-sheet)

---

# Lesson 10 – Aliases

## What is an alias
An **alias** is a shortcut name you define so that typing a short command runs a longer command.

Example idea:
- Long command: `ls -al`
- Short alias name: `ll`

Aliases are handled by the shell (Bash), not by `ls` itself.

---

## Temporary aliases (session only)

### Create an alias
```bash
alias lh='ls -alh'
```

**Breakdown:**
- `alias` → Bash builtin command used to define aliases
- `lh` → the alias name you want to type
- `'ls -alh'` → the command string that runs when you type `lh`

**`ls -alh` meaning:**
- `ls` → list files
- `-a` → include hidden files (names starting with `.`)
- `-l` → long format (permissions, owner, size, date/time)
- `-h` → human readable sizes (K, M, G)

### Use the alias
```bash
lh
```

### Important: session-only
If you create an alias in the terminal like above, it exists **only in the current shell session**.
- Close the terminal → alias disappears
- Open a new terminal → alias is not there (unless made permanent)

---

## Listing and removing aliases

### Show all aliases in the current session
```bash
alias
```

### Remove an alias
```bash
unalias lh
```

After `unalias lh`, typing `lh` will fail (unless another alias/function/command exists with that name).

### Can you remove a pre-defined alias like `ll`?
If `ll` was loaded from config (`.bashrc`, `/etc/bash.bashrc`, etc.), you *can* remove it **for the current session**:
```bash
unalias ll
```

But if you open a new terminal, it might come back because it is reloaded again from startup files.

---

## Making aliases permanent (per user)

### Option A: Put alias into `~/.bashrc`
Check existing alias lines:
```bash
grep "alias " ~/.bashrc
```

Append your alias:
```bash
echo "alias lh='ls -alh'" >> ~/.bashrc
```

Reload into the current shell session:
```bash
source ~/.bashrc
```

Now `lh` works immediately **and** in future terminals for **this user**.

#### Why `source`?
`source FILE` (or `. FILE`) runs the file in the **current shell**.
That means variables/aliases defined in the file affect your current session.

---

### Option B: Put aliases into `~/.bash_aliases` (cleaner)
Some distros configure `.bashrc` to load `.bash_aliases` if it exists, via:

```bash
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi
```

Add an alias:
```bash
echo "alias lh1='ls -alh'" >> ~/.bash_aliases
```

Reload `.bashrc` (because `.bashrc` loads `.bash_aliases`):
```bash
source ~/.bashrc
```

Test:
```bash
lh1
```

---

## Making aliases global (all users)

To configure aliases for **all users**, you typically use `/etc/profile.d/`.

### Why `/etc/profile.d/`?
Because `/etc/profile` (system login config) loads scripts from `/etc/profile.d/*.sh`.

Create a global aliases script:
```bash
echo "alias lh2='ls -alh'" >> /etc/profile.d/99-aliases.sh
```

**Why `99-...`?**  
Files load in **alphabetical order**, so `99-...` loads near the end.

### Testing global aliases
Global login scripts load when you start a **new login shell**. For example:
```bash
sudo -i
```

Then:
```bash
alias
```

You should see `lh2` defined, and `lh2` should run.

> Note: You could edit `/etc/profile` directly, but it’s not recommended because `/etc/profile.d/` is cleaner and modular.

---

# Shell startup files and what loads when

Shell startup behavior depends on:
- **login shell vs non-login shell**
- **interactive vs non-interactive**

### Typical cases
- Opening a normal terminal window → usually **interactive non-login** → loads `~/.bashrc`
- SSH login / console login → **interactive login** → loads `/etc/profile` and `~/.profile`
- `sudo -i` → creates a **login shell** as root → loads `/etc/profile` (and then root’s profile files)

---

## `.bashrc`
**Path:** `~/.bashrc` (user home)

**Scope:** This user only  
**Commonly loaded by:** interactive bash shells (like opening a terminal)

**Used for:**
- aliases
- prompt styling (`PS1`)
- shell options
- functions, environment tweaks for interactive usage

---

## `.profile`
**Path:** `~/.profile`

**Scope:** This user only  
**Commonly loaded by:** login shells

**Used for:**
- environment variables (`PATH`, `EDITOR`)
- login-time initialization

> Many systems source `.bashrc` from `.profile` for convenience, but they are different purposes.

---

## `/etc/profile`
**Path:** `/etc/profile`

**Scope:** all users (system-wide)  
**Loaded by:** login shells

**Used for:**
- global environment setup for all users
- loading `/etc/profile.d/*.sh`
- selecting a default prompt if needed

---

## `/etc/profile.d`
**Path:** `/etc/profile.d/`

**Scope:** all users (system-wide)  
**Loaded by:** `/etc/profile`  
**Used for:**
- modular global configuration
- tool-specific scripts (Java, Go, conda, etc.)
- global aliases

---

# Understanding `/etc/profile` (your output explained)

You showed:

```bash
if [ "${PS1-}" ]; then
  ...
fi
```

### What is `PS1`?
`PS1` is the **shell prompt string** (what you see like `ubuntu:~$`).

- If `PS1` is set → usually indicates an **interactive** shell.
- So this block runs only for interactive shells.

---

### Bash detection block
```bash
if [ "${BASH-}" ] && [ "$BASH" != "/bin/sh" ]; then
```

- `${BASH-}` checks if Bash is running.
- `$BASH != "/bin/sh"` ensures you are not running in a sh-compat mode.

---

### Loading `/etc/bash.bashrc`
```bash
if [ -f /etc/bash.bashrc ]; then
  . /etc/bash.bashrc
fi
```

- If `/etc/bash.bashrc` exists, source it.
- This is like a **global `.bashrc`**: default aliases, prompt settings, completion, etc.

---

### If not bash, set minimal prompt
```bash
if [ "$(id -u)" -eq 0 ]; then
  PS1='# '
else
  PS1='$ '
fi
```

- `id -u` returns numeric user id.
- `0` means root → show `#`
- non-root → show `$`

---

### Load `/etc/profile.d/*.sh`
```bash
if [ -d /etc/profile.d ]; then
  for i in /etc/profile.d/*.sh; do
    if [ -r $i ]; then
      . $i
    fi
  done
  unset i
fi
```

**Meaning:**
- If `/etc/profile.d/` exists…
- Loop over all `*.sh` files…
- If the file is readable…
- `.` (source) it into the current shell
- Unset the loop variable `i` (cleanup)

This is the mechanism that makes your global alias script work.

---

# Lesson 12 – Command history

## History navigation and replay

### Arrow keys
- **Up arrow**: move backward through previous commands
- **Down arrow**: move forward again

Good for recent commands.

---

### `history`
```bash
history
```

Shows a numbered list of commands.

### Replay by number
```bash
!6
```

Runs history entry number 6.

---

## Searching history (grep and Ctrl+r)

### Search using grep
```bash
history | grep cat
```

Finds commands containing `cat`.

---

### Show last N commands
```bash
history 3
```

Shows only the last 3 history entries.

---

### Interactive reverse search (best)
Press:
- `Ctrl + r` then start typing (example `cat`)
- Press `Ctrl + r` again to jump to older matches
- Press **Enter** to run the shown command
- Press **Esc** to exit search

---

# Lesson 12 – History configuration

## Where history settings live
Usually in:
- `~/.bashrc` (for interactive shells)
- sometimes also in `~/.profile`

Search for history-related lines:
```bash
grep -i hist ~/.bashrc
```

`-i` = case-insensitive search.

---

## Meaning of each history setting

### `HISTCONTROL=ignoredups:ignorespace`
- `ignoredups`: consecutive duplicate commands aren’t saved twice  
  Example: `ls` then `ls` → only one saved
- `ignorespace`: commands starting with a space aren’t saved  
  Example: ` ls` (leading space) → not saved

---

### `shopt -s histappend`
- `shopt` modifies bash shell options
- `-s` means “set/enable”
- `histappend` means: **append** to history file instead of overwriting

Without this, each new session could overwrite the history file.

---

### `HISTSIZE=1000`
How many commands are kept **in memory** for the `history` command in the current session.

---

### `HISTFILESIZE=2000`
How many commands are kept **in the history file** on disk.

---

## History file and saving immediately

### Where the file is
Usually:
```bash
~/.bash_history
```

### When it is written
By default, bash writes history to the file when the shell exits.

### Force save now
```bash
history -a
```
Appends the current session’s new history lines to the history file.

---

## Variables: reading and changing them

### Print value of a variable
```bash
echo $HISTSIZE
```

- `echo HISTSIZE` prints the literal word `HISTSIZE`
- `echo $HISTSIZE` prints its value

### View all related variables
```bash
set | grep HIST
```

Example:
```bash
HISTCONTROL=ignoredups:ignorespace
HISTFILE=/root/.bash_history
HISTFILESIZE=2000
HISTSIZE=1000
```

### Change for current session only
```bash
HISTFILE="/root/.another_history"
```

Then:
```bash
history -a
ls -al ~/.another_history
cat ~/.another_history
```

This does not permanently change config—only for this session.

---

## Clearing history (memory vs file)

### Clear in-memory history list
```bash
history -c
```
This clears the history list in RAM for the current shell session.

### Clear the history file on disk
Option 1: truncate using redirect:
```bash
> ~/.bash_history
```

Option 2: delete the file:
```bash
rm ~/.bash_history
```

**Important:** Clearing memory history does not remove what is already saved on disk.

---

## Disabling history

### Disable for current session
```bash
set +o history
```

### Disable permanently for one user
```bash
echo 'set +o history' >> ~/.bashrc
```

### Disable for all users (admin)
```bash
echo 'set +o history' >> /etc/profile
```

⚠️ Admin warning: disabling history system-wide can make troubleshooting harder and may violate audit requirements depending on policy.

---

# Practical best practices

## Aliases
- Put personal aliases in `~/.bash_aliases` (clean)
- Keep `~/.bashrc` to “load things,” not store everything
- For global aliases, prefer `/etc/profile.d/99-aliases.sh`

## History
- Keep `ignoredups` and `ignorespace` enabled to reduce noise
- Keep `histappend` enabled to avoid overwriting history
- Use `Ctrl + r` for fast searching
- Be careful: history can store secrets (tokens/passwords). Avoid typing secrets directly.

---

# Quick cheat sheet

## Aliases
```bash
alias lh='ls -alh'          # create alias
alias                       # list aliases
unalias lh                  # remove alias
echo "alias lh='ls -alh'" >> ~/.bash_aliases
source ~/.bashrc
echo "alias lh2='ls -alh'" >> /etc/profile.d/99-aliases.sh
sudo -i                     # test login shell loads global alias
```

## History
```bash
history                     # show history
!12                         # run entry 12
history | grep ssh          # search
history 10                  # last 10 commands
Ctrl + r                    # interactive reverse search
grep -i hist ~/.bashrc      # find history settings
history -a                  # write history now
history -c                  # clear in-memory history
> ~/.bash_history           # truncate history file
set +o history              # disable history for session
```

---

## End
If you want, I can also create:
- A PDF version of **this** detailed README
- A printable “1-page cheat sheet”
- Practice exercises with answers (lab style)
