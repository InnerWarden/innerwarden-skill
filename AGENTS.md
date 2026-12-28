# InnerWarden: install, verify, run

## Which job is this? Decide before you type anything

Several jobs live in this repository and they diverge at the FIRST command.
Pick by what the user actually asked for.

**If the user mentioned a server, an `ssh` command, InnerWarden Pro, a
licence, or the Pro dashboard (port 8787), this is the SERVER job.** (The free
CLI's own dashboard is `innerwarden dashboard`; see [`SKILL.md`](SKILL.md).) Read
[`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) now and follow it in order,
start to finish. It is written for exactly this shape: you on the user's
machine, a Linux server over SSH. Do not improvise around it and do not start
from the free-CLI instructions; that path will not give them what they asked
for. A server that must send nothing out has an opt-in offline mode since Pro
0.17.19, in the same document. Agent profiles, since 0.17.19, are off by
default and a preview: turning them on is the person's choice, never yours.

**If the user wants their own AI agent screened** (Claude Code, Codex, Gemini,
Hermes, Cursor, the Antigravity CLI, Goose, OpenClaw on the machine in front
of them), read
[`SKILL.md`](SKILL.md).

**If it is already installed** and the question is "is it on", "what did it
decide", "why did it refuse this", "turn on enforce", "upgrade it", "the
licence", or "remove it", read
[`docs/managing-community.md`](docs/managing-community.md), and on a Pro host
also [`docs/managing-pro.md`](docs/managing-pro.md).

**If you cannot tell, ask one question** before running anything: *is this to
protect an AI agent on a machine, or to install InnerWarden Pro on a server?*

## The rule that is new since the last time you read this

**You do not lower the guard that screens you, and you never try.** The CLI
refuses, from inside Claude Code, Codex or Gemini, since 1.6.11 OpenClaw's
exec shell and since 1.6.15 Hermes Agent's shell, the commands that loosen it:
`allow` and `mute` since 1.5.4, `agents connect --monitor`, `agents disconnect`
and `contain` since 1.6.6, `install --monitor` since 1.6.8, `dry-run`, `monitor`
and `uninstall` since 1.6.9. In Claude Code an enforcing hook blocks them too
(since 1.6.15 also in Codex, Gemini and Hermes, through their own hooks), and
in OpenClaw so does the `innerwarden-guard` plugin in enforce. Hand those
commands to the person, say why, and wait. Never route around a refusal, and
follow the same rule in an agent the CLI does not recognise.

Since 1.6.12 an enforcing hook reads such a command the way the shell runs it,
refuses a shell write to what carries the guard (the agent settings that load
its hook, the guard's configuration, the `innerwarden` program), and refuses a
line that names the guard and that it cannot read. Write that line plainly;
never reshape it to get it past. Since 1.6.13 it also refuses starting another
agent without the hook that screens it, a container that hands the agent the
host, and a Claude Code `Read`, `Grep` or `Glob` of a secret, as it refuses
`cat` of the same file. Since 1.6.14 a command inside `sh -c` gets the
verdict the same command typed directly gets, every shell write of
`authorized_keys`, the sudo rules, a crontab or a stored credential is
refused, and so is running the guard's own hook. Since 1.6.15 a line with a
part the guard cannot read (a substitution, a variable the line does not
set) is held for review where that part decides what runs or where it
writes, an agent switching its own hook off is refused, and so are
`innerwarden mcp approve` and `forget`. Since 1.6.16 lowering the guard needs
a person at a terminal (`--operator` is for their scripts and is refused in
an agent's shell); a new install enforces in a default posture that refuses
what the guard is highly certain of, and `--strict` refuses every deny and
every review; an enforcing hook refuses an agent that changes the guard's
configuration (an alert channel, a second opinion, `setup`, `--guard`),
writes a project's agent settings, or writes an order into an agent's
instruction file; and Cursor and the Antigravity CLI are screened through
their own hooks. Since 1.6.17 a script file a line runs is read as the code
it runs, and destroying what the system needs (accounts, sudo rules, the
authentication modules, the trust store, `fstab`, `/boot`, the system's
programs, stopping `sshd`) or a cloud resource is refused in both
postures. Those are the person's. Since 1.6.20 a line that ends the shell
written into a login file, an order written into an instruction file whose
name is spelled with quotes or a backslash, a `find` with no plain `-name`
that copies into an agent's folder, and Codex started with its hooks
switched off inline are refused in both postures. Since 1.6.21 the person can
pause one agent (`innerwarden pause <agent>`, `innerwarden resume <agent>`); both
are theirs to run. On a Pro host with a licence a
guardian model can add a refusal to a call the rules let run, never
lift one; installing it, turning it on and moving it to enforce are the
person's: suggest the command ([`docs/managing-pro.md`](docs/managing-pro.md)),
never run `sudo` for it. The guard reads text and has
written limits (`SKILL.md`, "You are inside the thing being guarded"): do not
tell the person it cannot be lowered at all.

## The one mistake that ends the session

When the Pro installer finishes it may launch an interactive setup wizard
through `sudo`. On a host whose sudo has `Defaults use_pty`, the wizard can land
on a pty that sudo created while the user types into a different one: arrow
keys print as `^[[B`, ENTER does nothing, and **Ctrl+C does not work**. It can
wedge the session; the escape is `ENTER`, `~`, `.`

So: **never allocate a terminal for the install.** Run it over `ssh` WITHOUT
`-t`. The installer then reports `No usable TTY (headless/piped install) -
skipping interactive setup`, which is the outcome you want. Everything that
matters is already configured by the time that wizard would have run.

## If you only read four more lines

1. **Ask the user for what only they can give you**, as you need it: the server
   and key, the licence file, whether `sudo` needs a password. Never ask for a
   password or a private key's contents; hand them the command instead.
2. **Lead with the shell installer for the free CLI:**
   `curl -fsSL https://innerwarden.com/free | sh` (Windows, experimental:
   `irm https://innerwarden.com/free.ps1 | iex`). It needs no root. npm is
   equally supported, but on Linux `npm install -g innerwarden` often fails
   with EACCES, because npm's prefix is root-owned there; that is npm, not the
   product.
3. **After wiring an agent, tell the user to RESTART it.** The hook is read at
   agent startup, so a session already open stays unscreened. This is the single
   most common reason someone concludes the product does not work.
4. **Do not report success until you have verified it.** For an agent install,
   `./scripts/verify-install.sh --proof <token>` must exit 0 and say "Screening
   confirmed" (the first run prints the token and how to use it). For
   a server install, the checks in step 6b of the server document must pass and
   you must read the output back to the user. "Installed without errors" and
   "protecting you" are different claims.

Read the command surface from `innerwarden --help` and `innerwarden-ctl --help`
on the machine, never from a list in documentation. Lists drift from what ships.
