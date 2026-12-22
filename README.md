# llm-tools

Run Claude Code in a microsandbox VM with one host directory mounted live, read-write.
The directory can be anything; it does not need to be a git repository.

Status: isolation checks pass with v0.8.2; interactive use not fully checked. See [docs/plan.md](docs/plan.md).

| File | Purpose |
|---|---|
| `install/check-host.sh` | Check host requirements (changes nothing) |
| `install/install-msb.sh` | Install the pinned microsandbox release, SHA-256 checked |
| `image/Dockerfile` | VM image |
| `home/` | Copied to the VM user's home: Claude settings and skills, tmux and readline config |
| `vm/Sandboxfile` | Fixed VM settings |
| `vm/allowed-dirs` | Directories that may be mounted, with their subdirectories |
| `vm/tools` | Host tools mounted read-only and added to `PATH` |
| `bin/vmwork` | Launcher |
| `tests/guest.sh` | Isolation checks, run in the VM by `vmwork test` |

Never mount this repository: the host runs these scripts.

## Setup

1. Check the host and install microsandbox in `~/.microsandbox` (program, images and VM
   disks), with a symlink in `~/.local/bin/msb`:

   ```bash
   ./install/check-host.sh
   ./install/install-msb.sh
   ```

2. Create a Claude token and save it. Paste it at the second prompt, then press Enter and Ctrl-D:

   ```bash
   claude setup-token
   mkdir -p -m 700 ~/.config/vmwork
   (umask 077; cat > ~/.config/vmwork/claude-token)
   ```

   Optional, for pi: save an OpenRouter key the same way in `~/.config/vmwork/openrouter-token`.
   This also allows `openrouter.ai` in the VM. Without it, pi still works through the `claude-bridge` provider (`pi-claude-bridge`, configured in `home/.pi/agent/settings.json`), which uses Claude Code's login.

   Optional, for read-only GitHub access: save a fine-grained PAT (Contents and Metadata read-only, only the
   repositories needed, short expiry) in `~/.config/vmwork/github-pat`. This allows `github.com` in `strict` mode.
   Inside the VM, `git clone https://github.com/OWNER/REPO.git` and `git@github.com:OWNER/REPO.git` use it
   through the `~/.local/bin/git` wrapper. The VM only sees a placeholder.

3. Build the image (downloads Debian packages and runs Claude's installer inside the build):

   ```bash
   ./bin/vmwork build
   ```

4. Test:

   ```bash
   ./bin/vmwork dry-run ~/Documents/Work/agents-vm
   ./bin/vmwork test ~/Documents/Work/agents-vm
   ```

Optional: `ln -s "$PWD/bin/vmwork" ~/.local/bin/vmwork`

## Normal use

```bash
cd ~/Documents/Work/agents-vm
vmwork              # start the VM if needed, open a shell in it
```

In the VM: `claude --dangerously-skip-permissions`, or `tmux` first. Leaving the shell keeps the
VM running; run `vmwork` again for another shell.

Only `DIR` is mounted, and each `DIR` has its own VM: a subdirectory gets a separate one that
cannot see its parent.

| Command | Effect |
|---|---|
| `vmwork [shell] [DIR]` | Start if needed and open a shell (`DIR` defaults to the current directory) |
| `vmwork test [DIR]` | Run the isolation checks |
| `vmwork sync [DIR]` | Copy `home/` into the VM, without rebuilding. Files deleted from `home/` stay in the VM |
| `vmwork stop [DIR]` | Stop; the VM disk is kept |
| `vmwork rm [DIR]` | Delete the VM and its disk. Claude history and `DIR` are kept |
| `vmwork rm --state [DIR]` | Also delete the VM's state directory (Claude config, history, sessions) |
| `vmwork dry-run [DIR]` | Print the `msb create` command |
| `vmwork build` | Build and load the image |

After changing `image/Dockerfile`: `vmwork build`, `vmwork rm`, then `vmwork`. After changing
`bin/vmwork` or `vm/`: `vmwork rm`, then `vmwork`. After changing `home/`: `vmwork sync`; new VMs
get it when created.

To add tools: packages in `image/Dockerfile` (then `vmwork build`), host directories in `vm/tools`.

Claude settings and skills are edited in `home/.claude`, separately from the host's `~/.claude`.
In the VM, `~/.claude` points into the state directory `~/.local/share/vmwork/NAME` on the host,
mounted read-write, so history survives `vmwork rm`. The agent writes there: do not run or
open its files with tools that follow symlinks. `home/.claude` is copied in when the VM is
created and by `vmwork sync`.
Apply with `vmwork sync`, which overwrites changes made inside the VM. Never add
`.credentials.json`, history or sessions here.

## Working on llm-tools in a VM

Edit a second clone inside a mounted directory, and run `vmwork` only from the host clone. To
bring changes to the host clone:

```bash
git remote add vm ~/Documents/Work/agents-vm/llm-tools   # once
git fetch vm && git diff main vm/main                     # review
git merge --ff-only vm/main
```

## Updating microsandbox

Do not use `msb self update`: it installs the latest version, not the pinned one.

1. Read the release notes, migration guide and advisories. Stop the VMs: `vmwork stop DIR`.
2. Set `version` and `sha256` in `install/install-msb.sh`. The checksum is the
   `microsandbox-linux-x86_64.tar.gz` line of the release's `checksums.sha256`.
3. Run `./install/install-msb.sh`, then `msb doctor`.
4. Run `vmwork rm DIR`, then `vmwork test DIR`. Commit if it passes.

To go back, run `msb self downgrade VERSION` **from the newer version**, then revert the script.
An older binary may refuse newer data, so reinstalling it is not enough.

## Limits

- Agents can change or delete anything in the mounted directory. Keep a backup.
- Review what they wrote before running it, or running git there, on the host.
- Neovim (`~/opt/neovim`), its config and plugins (`~/.local/share/nvim`) are copied from the
  host by `vmwork build`. Install and update plugins on the host, then rebuild. Lazy and mason
  cannot download in the VM.
- Network, chosen with `VMWORK_NET` when the VM is created (change it with `vmwork rm`):
  `open` (default) allows all public egress (`--net public`: no LAN, host or other private ranges), which pi's web tools (`pi-web-access`) need to fetch arbitrary pages.
  `tools` allows `api.anthropic.com`, `openrouter.ai` when its key is set, Claude
  downloads, the npm registry, `pi.dev` (pi version checks) and GitHub (see `tool_hosts` in `bin/vmwork`).
  `strict` allows only `api.anthropic.com` and `openrouter.ai`.
  Host and LAN must stay unreachable in every mode (`vmwork test`). OpenRouter passes prompts to the model's provider: set its data policy before using
  it on confidential directories.
- No host credentials in the VM. The tokens stay on the host and are substituted per request. Each is substituted only for its own host; the other two of `api.anthropic.com`, `openrouter.ai` and `github.com` receive the placeholder, so one quoted in a conversation does not block requests there.
- pi (`@earendil-works/pi-coding-agent`) is the latest version when the image layer is first built; docker caches it afterwards. `/usr/local/lib/node_modules` and `/usr/local/bin` belong to the `agent` user, so `pi update --self` works in the VM (needs `tools` or `open` mode). Updates last until the VM is recreated; to change the image version, rebuild that layer without cache (for example `docker builder prune`, then `vmwork build`).
- pi reads the same rules as Claude through `home/.pi/agent/AGENTS.md` (a symlink to `~/.claude/CLAUDE.md`). Pi-only instructions, such as when to delegate to `pi-subagents` agents, go in `home/.pi/agent/APPEND_SYSTEM.md`. Packages in `settings.json` (`pi-claude-bridge`, `pi-subagents`, `pi-web-access`) are installed from npm when pi starts, which needs the `tools` or `open` network mode. The `researcher` and `evidence-auditor` subagents load `pi-web-access` through `subagents.agentOverrides`, because foreground subagents don't inherit the parent's extensions.
