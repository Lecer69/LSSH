# LSSH

Simple SSH server manager for your terminal: saved servers, a live stats bar,
an SFTP file panel, and resumable file transfers.

## Install

From the AUR:

```bash
yay -S lssh
```

Prebuilt Linux binaries are on the
[releases page](https://github.com/Lecer69/LSSH/releases).

From source (needs `openssh`, `rsync` for uploads, and `libdbus` for the OS
keyring):

```bash
cargo build --release
sudo install -Dm755 target/release/lssh /usr/local/bin/lssh
```

## Quick start

```bash
lssh add web root@11.12.13.14   # save a server
lssh import                     # or import hosts from ~/.ssh/config
lssh web                        # connect
lssh                            # or pick a server from a list
lssh -                          # reconnect to the last server
lssh list                       # saved servers, most recent first
```

Run commands and copy files:

```bash
lssh run web uptime
lssh run all 'free -m'
lssh cp web:/var/log/syslog .
lssh cp -r ./site web:/srv/www
```

Uploads use `rsync` and resume interrupted transfers; install it on both
machines. Downloads use SFTP.

## Commands

| Command | |
|---|---|
| `add <name> <user@host[:port]> [--key <file>]` | save a server |
| `import [file]` | import hosts from `~/.ssh/config` |
| `list`, `ls` | list saved servers |
| `rename`, `mv`, `remove`, `rm` | rename or remove a server |
| `passwd <name>` | change a saved password |
| `copy-id <name> [--key <file>]` | switch a server to key login |
| `connect`, `c <name> [--record]` | connect; `-` means the last server |
| `run <servers> <command>...` | run a command on one or more servers |
| `cp [-r] <from> <to>` | copy files; one side is `<server>:<path>` |
| `status [servers]` | check which servers are reachable |
| `top [servers]` | live stats of all servers on one screen |
| `config [edit\|path]` | edit or locate the settings file |
| `proxy [set <address>\|unset]` | manage the proxy used with `-x` |
| `completions <shell>` | print bash, zsh or fish completions |

`<servers>` is a name, a comma-separated list (`web,db`) or `all`.
Remote commands and `copy-id` take `-x` (`--proxy`) to go through the saved
proxy.

In a session, **Ctrl+N** opens the SFTP file panel. `--record` saves the
session as an asciicast.

`lssh help <command>` shows every option and example.

## Scripts and agents

`--raw` (or `LSSH_RAW=1`) prints plain text, never prompts and disables the
stats bar, file panel and progress bars. `lssh --raw ls` and
`lssh --raw status` print tab-separated columns.

## Documentation

Detailed documentation is maintained as wiki pages in [`wiki/`](wiki) and
published to the [GitHub wiki](https://github.com/Lecer69/LSSH/wiki):

- [Commands](wiki/Commands.md)
- [Configuration](wiki/Configuration.md)
- [Session UI](wiki/Session-UI.md)
- [File panel](wiki/File-Panel.md)
- [Passwords and keys](wiki/Passwords-and-Keys.md)
- [Proxy](wiki/Proxy.md)
- [Raw mode](wiki/Raw-Mode.md)
- [Notes](wiki/Notes.md)

## License

Unlicense
