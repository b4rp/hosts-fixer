# fixer

> The fixer knows where every host lives.

`fixer` pins lab domains to their IPs in `/etc/hosts`. Built for HackTheBox-style labs, CTFs and
pentests, where every new box comes with a domain, a handful of subdomains, and an IP that changes
every time the machine is reset.

No more:

```bash
echo "10.10.11.42 box.htb dev.box.htb" | sudo tee -a /etc/hosts
```

Just:

```bash
fixer add 10.10.11.42 box.htb
fixer add dev.box.htb
```

## Features

- **One command, no editor.** Adds domains without opening `/etc/hosts`.
- **Merges subdomains** into the existing line of their IP. No duplicates, no clutter.
- **Follows box resets.** When a domain shows up with a new IP, its whole line moves to the new IP
  and keeps all its subdomains.
- **Infers the IP.** `fixer add api.box.htb` reuses the IP of `box.htb` if it is already in the file.
- **Reads from pipes.** `cat subdomains.txt | fixer add 10.10.11.42`
- **Removes boxes when you are done.** `fixer rm box.htb` drops the domain and all of its subdomains.
- **Undo.** Every change is backed up first; `fixer undo` restores it, and running it again redoes it.
- **Safe by default.**
  - It never writes when nothing changes.
  - It asks for `sudo` only when it has to.
  - It never touches `localhost` lines or comments, and it keeps tabs, inline comments and unrelated lines byte for byte.

## Install

```bash
git clone <repo-url> hosts-fixer
cd hosts-fixer
ln -s "$PWD/fixer" ~/.local/bin/fixer      # or: sudo install -m 755 fixer /usr/local/bin/fixer
```

Make sure the target directory is in your `PATH`.

### Requirements

- bash 4.4+ (tested on 5.3)
- awk (tested with GNU awk 5)
- coreutils and diffutils (`cp`, `tee`, `mktemp`, `cmp`)
- `sudo`, to write `/etc/hosts` as a regular user

## Usage

```
fixer add <IP> <domain> [domain...]      add the domains to that IP
fixer add <subdomain> [subdomain...]     reuse the IP of a parent domain already in the file
<command> | fixer add [IP]               read the domains from standard input
<command> | fixer add [IP] <domain> -    arguments and standard input together
fixer rm <domain|IP> [...]               remove a domain and its subdomains, or an IP's line
fixer ls [text]                          list your entries (filter by IP or name)
fixer undo                               undo the last change (run it again to redo)
```

`fixer <command> -h` prints the help.

### A typical box

```console
$ fixer add 10.10.11.42 box.htb
[+] box.htb -> 10.10.11.42

$ fixer add dev.box.htb api.box.htb          # no IP: reuses box.htb's
[+] dev.box.htb -> 10.10.11.42
[+] api.box.htb -> 10.10.11.42

$ fixer add 10.10.11.42 box.htb               # already there: no write, no sudo
[=] box.htb already at 10.10.11.42

$ fixer add 10.10.11.77 box.htb               # the box was reset and got a new IP
[~] box.htb: 10.10.11.42 -> 10.10.11.77 (with dev.box.htb, api.box.htb)

$ fixer ls box
10.10.11.77      box.htb dev.box.htb api.box.htb

$ fixer rm dev.box.htb                         # just one subdomain
[-] dev.box.htb (10.10.11.77)

$ fixer undo                                   # changed your mind
[↺] /etc/hosts restored from /etc/hosts.bak (run 'fixer undo' again to redo)

$ fixer rm box.htb                             # done with the box
[-] box.htb, dev.box.htb, api.box.htb (10.10.11.77)
```

### Active Directory boxes

```bash
fixer add 10.10.11.50 corp.htb DC01.corp.htb
```

Names are lowercased and a trailing dot is dropped, so `DC01.CORP.HTB.` copied from nmap or LDAP
output becomes `dc01.corp.htb`.

### Pipes

```bash
cat subdomains.txt | fixer add 10.10.11.42            # one or several names per line
xclip -o | fixer add                                  # no IP: each name reuses its parent's IP
cat more.txt | fixer add 10.10.11.42 box.htb -        # '-' reads stdin as well as the arguments
```

Invalid tokens (URLs, words without a dot, IPs) are skipped with a warning. Windows line endings
are fine.

## How it edits the file

Only active lines whose first field is an IPv4 address are considered. Comments, blank lines and
anything else stay exactly as they are.

| Situation | What fixer does |
|---|---|
| New domain, new IP | Appends `IP domain` at the end of the file. |
| The IP already has a line | Appends the domain to that line. |
| The domain already exists with another IP | Changes that line's IP and keeps all its names. If the new IP already had its own line, both lines are merged into one. |
| The domain is on several lines | They are merged into a single line with the requested IP. |
| Nothing to change | Nothing is written, and `sudo` is not called. |

**Protected lines** are never modified and never matched: IPv6 lines, and `127.x` lines that hold
a `localhost*` name. If a domain also appears on one of them, fixer warns you, because that entry
may take precedence. `127.0.0.1` lines that you add yourself (for tunnels, say) are normal lines.

**`rm`** removes a domain and every `*.domain` from all normal lines, and drops a line once it has
no names left. `rm <IP>` removes that IP's lines. `rm box.htb` never touches `htb-box.htb`.

**Backups.** Before every write, the current file is copied to `/etc/hosts.bak` (only the last
version is kept). The file is written with `tee`, so it keeps its inode, owner and permissions.
`fixer undo` swaps the file and its `.bak`. If a swap ever fails halfway, the version being undone
is kept in a temporary file and fixer prints its path.

## Output

| Prefix | Meaning |
|---|---|
| `[+]` | added |
| `[~]` | moved to a new IP or merged |
| `[=]` | already there, nothing to do |
| `[-]` | removed |
| `[↺]` | restored by `undo` |
| `[!]` | warning or error (on stderr) |

Colors are only used when the output is a terminal.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Everything went fine. |
| `1` | Some name was skipped (invalid, not found, no parent domain), or the file could not be read or written. |
| `2` | Usage error: unknown command, missing arguments, an invalid or IPv6 IP given to `add`, or `FIXER_HOSTS_FILE` set but empty. |

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `FIXER_HOSTS_FILE` | `/etc/hosts` | File to manage. Point it at a copy to try fixer without touching the real file. |

```bash
cp /etc/hosts /tmp/hosts.test
FIXER_HOSTS_FILE=/tmp/hosts.test fixer add 10.10.11.42 box.htb
```

## Passwordless sudo (optional)

fixer calls `sudo` only for the backup and the write. To avoid the password prompt, you can add a
sudoers rule. Before you do, install the script somewhere only root can modify, such as
`/usr/local/bin`. A passwordless rule for a script your user can edit is a root shell for anyone
who can edit it.

## Limitations

- IPv4 only. IPv6 targets are refused.
- One level of undo: a new change after `undo` replaces the backup.

## License

MIT. See [LICENSE](LICENSE).
