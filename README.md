# pokemon
Tool for dealing with VeriFIT's Proxmox environment

## Setup

`pokemon` queries the cluster through [proxxx](https://github.com/fabriziosalmi/proxxx).
Install its binary from the [releases](https://github.com/fabriziosalmi/proxxx/releases)
and create `~/.config/proxxx/config.toml`:

```toml
url = "https://verifit3.fit.vutbr.cz:8006"
user = "pokemon-ip@pve"
token_id = "shared"
token_secret = "<TOKEN_SECRET>"
```

Ask a group member for the secret (it is not in this repository, which is public) and keep
the file private: `chmod 600 ~/.config/proxxx/config.toml`. Instead of `token_secret`, the
secret can also be put into a file referenced by `token_secret_file` (absolute path, mode
0600) or passed in `$PROXXX_TOKEN_SECRET`.

This shared token can only list VMs and find their addresses, which is enough for `list`,
`status`, `connect` and `mount`. For `start`, `stop`, `rm` and `cluster`, use your own token
with the privileges below.

### API token privileges (Proxmox VE 9)

Give the token only what `pokemon` needs:

| Privilege             | Needed for                                             |
|-----------------------|--------------------------------------------------------|
| `VM.Audit`            | listing VMs and their status                           |
| `VM.GuestAgent.Audit` | finding a VM's address (`connect`, `mount`, `status`)  |
| `Sys.Audit`           | node usage in `cluster`                                |
| `Datastore.Audit`     | storage usage in `cluster`                             |
| `VM.PowerMgmt`        | `start`, `stop`                                        |
| `VM.Allocate`         | `rm`                                                   |

Never grant `VM.GuestAgent.Unrestricted` (runs commands in VMs as root) or
`VM.GuestAgent.FileRead`/`FileWrite`/`FileSystemMgmt`. A token shared by several people
should get only the first four, read-only privileges; give `VM.PowerMgmt` and `VM.Allocate`
on per-user tokens, limited to each person's VMs (e.g., a pool, granted on `/pool/<name>`).

On a cluster node (as root), with privilege separation on, so that the token has only what
is granted to the token itself:

```
pveum user token add <user>@pve <token> --privsep 1     # or, for an existing token:
pveum user token modify <user>@pve <token> --privsep 1
pveum role add Pokemon --privs "VM.Audit,VM.GuestAgent.Audit,Sys.Audit,Datastore.Audit,VM.PowerMgmt,VM.Allocate"
pveum acl modify / --tokens '<user>@pve!<token>' --roles Pokemon
pveum user token permissions <user>@pve <token>         # check the result
```

The user also has to hold these privileges, since a separated token gets the intersection of
its own and its user's.

## Usage

```
pokemon status [VM]                        # resource usage of running VMs, or details of
                                           # one VM (incl. its address and ssh command)
pokemon cluster                            # nodes: CPU/memory/disk/local storage usage
pokemon list [-r] [-L]                     # list VMs (-r: only running ones,
                                           # -L: when each VM was last running)
pokemon connect [-l user] [-n] [VM [CMD]]  # ssh to a VM (-n: only print the ssh command)
pokemon start [VM]                         # start a VM
pokemon stop [-f] [-t secs] [--allow-risk] [VM]
                                           # shut a VM down (-f: kill it immediately,
                                           # -t: timeout before killing, default 60)
pokemon rm [--allow-risk] [VM]            # remove a stopped VM incl. its disks
                                           # (asks to type the VM ID to confirm)
pokemon mount [-l user] [-n] [-o opt]... [VM [REMOTE_PATH [MOUNTPOINT]]]
                                           # mount VM's REMOTE_PATH (default: home) via sshfs
                                           # to MOUNTPOINT (default: $HOME/mnt)
```

Without VM, `connect`, `mount` and `stop` let you choose from the running VMs
(`start` and `rm` from the stopped VMs) in a menu
(arrow keys to move, typing filters, Enter selects, Esc cancels; uses
[fzf](https://github.com/junegunn/fzf) if it is installed).

Unmount with `fusermount -u MOUNTPOINT`.

## Shell completion

To complete commands and VM names (e.g., `pokemon connect <Tab>`) in zsh, save the
completion function into a directory in `$fpath`:

```
mkdir -p ~/.zfunc
pokemon completion zsh > ~/.zfunc/_pokemon
```

and add the directory to `$fpath` in `~/.zshenv` (it has to happen before `compinit`, which
oh-my-zsh, antigen, etc. run):

```
fpath=(~/.zfunc $fpath)
```

Alternatively, `eval "$(pokemon completion zsh)"` in `~/.zshrc` works with a plain
`compinit` or oh-my-zsh, but not with antigen. For bash, add
`eval "$(pokemon completion bash)"` to `~/.bashrc`.

The list of VMs is cached for 60 seconds in `~/.cache/pokemon/`.

Environment: `POKEMON_VM_USER` (default user in VMs), `POKEMON_PROXXX`
(path to the proxxx binary), `POKEMON_PROXXX_PROFILE` (proxxx profile).
