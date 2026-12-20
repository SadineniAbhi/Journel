# Linux File Permissions

## Types of entries

As far as I know there are three main kinds of entries in Linux.
but there are many other also but here are few i encounter daily
**File**: a regular file.

```text
-rw-r--r-- 1 abhi abhi 1765 Dec 20 22:37 README.md
```

**Directory**: a collection of files.

```text
drwxr-xr-x 2 abhi abhi 4096 Dec 20 22:37 backend/
```

**Link**: a shortcut pointing to another file.

```text
lrwxrwxrwx 1 abhi abhi 47 Dec 19 20:41 claude -> .../versions/2.1.353
```

## Reading `ls -l` output

```text
lrwxrwxrwx 1 abhi abhi 47 Dec 19 20:41 claude -> .../versions/2.1.353
```

### The two `abhi`s

- **First `abhi` → owner (user).** I created the file, so I own it.
- **Second `abhi` → group.**

### What is a group?

A group is a bunch of users. It exists to make sharing permissions easy:
instead of granting access to each person, you give the group access and
just add people to the group.

Add a user to a group:

```bash
sudo usermod -aG groupname username

```

The membership is read at login time so should login and out

## The permission string

```text
l rwx rwx rwx
│  │   │   └── others
│  │   └────── group
│  └────────── owner (user)
└───────────── type
```

### First character: type

| Char | Meaning |
| --- | --- |
| `-` | file |
| `d` | directory |
| `l` | link |

### The next three groups of `rwx`

| Letter | Permission |
| --- | --- |
| `r` | read |
| `w` | write |
| `x` | execute |

The first `rwx` belongs to the **owner**, the second to the **group**, the
third to **others**.

## Changing permissions: `chmod`

```bash
chmod <perm> filename
```

Each permission is one bit, so each `rwx` set becomes a single digit
(0 to 7):

| `r` | `w` | `x` |
| --- | --- | --- |
| 2² | 2¹ | 2⁰ |
| 4 | 2 | 1 |

Add the values together for each of owner / group / others.

**Example:** owner `rwx`, group `r-x`, others `r--`:

```text
owner  rwx = 4+2+1 = 7
group  r-x = 4+0+1 = 5
others r-- = 4+0+0 = 4
```

```bash
chmod 754 filename
```

## Changing owner and group

```bash
sudo chown username filename    # change owner
sudo chgrp groupname filename   # change group
```

## What is `sudo`?

Tada, it's just a file. A binary.

```text
➜  ~ ls -l /usr/bin/sudo
-rwsr-xr-x 1 root root 261304 Oct 24 19:30 /usr/bin/sudo
```

But look at the permissions: `rws`. Weird, right? What is that `s`?

### The setuid bit (`s`)

When a file has the **setuid bit** set, it runs with the **effective user
ID of the file's owner**, not of the person who launched it.

`sudo` is owned by `root`, so the `sudo` program always runs as root.

### What does `sudo` actually do?

1. Checks /etc/sudoers to see if you're allowed, then asks for your own password.
2. If yes, runs the command. That's it.

## Configuring `sudo`: `/etc/sudoers`

```text
root    ALL=(ALL:ALL) ALL
%sudo   ALL=(ALL:ALL) ALL
```

Breaking down `root ALL=(ALL:ALL) ALL`:

```text
root   ALL  =  ( ALL : ALL )  ALL
 │      │        │     │       └── commands: any program
 │      │        │     └────────── can run as any group
 │      │        └──────────────── can run as any user
 │      └───────────────────────── host
 └──────────────────────────────── who the rule applies to
```

- **`root`**: the user the rule applies to.
- **`%sudo`**: `%` means it's a **group**, here the group named `sudo`.
- **1st `ALL` (host)**: `ALL` keeps the file portable. If I wrote `abhi`
  (my hostname), the rule would only work on that host.
- **2nd `ALL` (run as user)**: can impersonate any user.
- **3rd `ALL` (run as group)**: can impersonate any group.
- **Last `ALL` (commands)**: any program or file.
