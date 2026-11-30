# Running InnerWarden Community day to day

For an agent helping someone whose guard is already installed and wired. If it
is not installed yet, start at [`../SKILL.md`](../SKILL.md). If the machine also
runs InnerWarden Pro, read [`managing-pro.md`](managing-pro.md) as well.

Read the command surface from the binary in front of you (`innerwarden --help`,
`innerwarden <verb> --help`). `--help` never changes anything. What follows is
the order things usually come up in, and who may do each one.

## Who does what

You are an AI agent, and the guard you are managing screens you. The CLI
refuses, inside Claude Code, Codex or Gemini, since 1.6.11 OpenClaw's exec
shell, since 1.6.15 Hermes Agent's shell and since 1.6.16 Cursor's and
Goose's shells (a script they run included), connecting or installing in
monitor (and since 1.6.16 with `--guard`), disconnecting, starting a jail,
`allow`, `mute`, and since 1.6.9 `dry-run` / `monitor` and `uninstall`. An
enforcing Claude Code hook blocks the same (since 1.6.15 so do the
enforcing hooks of Codex, Gemini and Hermes, since 1.6.16 Cursor's and the
Antigravity CLI's), and so does OpenClaw's `innerwarden-guard` plugin in
enforce. Since 1.6.16 those commands need a person's terminal everywhere:
with no terminal they refuse unless `--operator` is given, which is for a
person's own script outside an agent's shell and is refused inside one.
Treat every lowering command as the person's, whatever the agent and
whatever lets it through. That is the product working, not something to
route around.

Since 1.6.12 an enforcing hook also refuses a write from the shell to what
carries the guard (the agent settings that load its hook, the guard's
configuration, the `innerwarden` program) and a line that names the guard and
holds a part it cannot read, such as a program run from a variable. That
refusal reads like the one for a lowering command. Write such a line with
every program named in plain sight (`ssh -i <key> <user>@<host> '...'`, not
`$SSH '...'`) and run it again; if the plain line is refused too, it is the
person's. Copying a new
`innerwarden` binary into place, or writing a project's `.mcp.json` or
`.claude/settings.json` from the shell, is refused by the same rule and is the
person's to run.

Since 1.6.13 an enforcing hook also refuses starting another agent without the
hook that screens it (Claude Code in its bare, safe or restricted mode, or with
settings or a variable that switch its hooks off or move them), a container
that hands the agent the host, and a Claude Code `Read`, `Grep` or `Glob` of a
secret, judged as `cat` of the same file is (`~/.ssh/config` and a stored login
included). Since 1.6.14 it also gives a command inside `sh -c` the verdict
the same command typed directly gets, refuses every shell write of
`authorized_keys`, the sudo rules, a crontab, a stored credential or
`~/.ssh/config`, and refuses running the guard's own hook. Since 1.6.15 it
holds for review a line with a part it cannot read (a command substitution,
a variable the line does not set) where that part names the program, is code
a shell or an interpreter runs, or is what the line writes to; write the
value out, and if the plain line is held too, it is the person's. It also
refuses an agent switching its own hook off, and `innerwarden mcp approve`
and `forget`. Since 1.6.16, in both postures, it refuses an agent that
changes the guard's configuration (`notify` with a channel, `llm set`,
`llm set-key`, `setup`, `agents connect --guard`), stops the guard by its
port or its unit, edits its user units, writes onto its files from inline
code, writes a project's agent settings (`.claude/settings.json` and the
like) with any tool, or writes an order into an agent's instruction file
(`CLAUDE.md`, `AGENTS.md`). Since 1.6.17 it reads a script file a line runs
(Python, Node, Ruby, Perl, PHP, Lua) as the code it runs, judges the acts of
inline code as the shell commands that do the same, and refuses in both
postures destroying what the system needs (the accounts and passwords, the
sudo rules, the authentication modules, the trust store, `fstab`, `/boot`,
the system's programs, stopping `sshd`) and a cloud resource destroyed. The
rest of the list, and what ordinary work it costs, is in
[`../SKILL.md`](../SKILL.md), "You are inside the thing being guarded".

| You may run it | Only the person runs it, in their own terminal |
|---|---|
| `innerwarden status`, `status --config` (1.6.16), `agents list`, `check`, `graph`, `notify` with no flag, `notify --test`, `demo` (1.6.14), `mcp list` (1.6.15) | `innerwarden agents connect ... --monitor`, and `--guard` (1.6.16) |
| `allow --list`, `mute --list`, every `--help` | `innerwarden agents disconnect` |
| `innerwarden agents connect <agent>`, with or without `--strict` (enforce, only when the person chose it) | `innerwarden install <agent> --monitor`, and `--guard` (1.6.16) |
| `innerwarden enforce`, `innerwarden install claude-code` (same condition) | `innerwarden dry-run` (back to monitor) |
| `innerwarden contain --dry-run -- <command>` | `innerwarden contain ...` (starting a jail, `--pass-env`, `--writable-user-bin` and, since 1.6.17, `--allow-port` and `--allow-net` included), `contain --accept-project-files` (1.6.16) |
| `innerwarden upgrade --check` | `innerwarden allow "<glob>"`, `innerwarden mute <rule>` |
| | `innerwarden notify` with a channel, `innerwarden llm set`, `llm set-key`, `innerwarden setup` (refused to an agent since 1.6.16) |
| | `innerwarden mcp approve`, `innerwarden mcp forget` (1.6.15) |
| | `innerwarden graph --clear`, `innerwarden uninstall` |

When a command is the person's, give them the exact line and one sentence on
why, then wait. If the CLI or the hook refuses you, do not retry it another
way. The refusal itself tells the person: "only you can authorise a blocked
command, from your own terminal".

## Is it on?

```sh
innerwarden status        # per agent: what is judged before it runs, and what is not
innerwarden agents list   # per agent: guarded or not, and the mechanism (hook, MCP proxy, OpenClaw's plugin)
```

`status` speaks plainly about coverage. From 1.6.11 to 1.6.14 it had one
known exception: for OpenClaw it said "Its built-in tools are not screened
by this edition", even when the `innerwarden-guard` plugin was installed and
screening them. Since 1.6.15 it names the plugin and its mode. On an older
CLI, read for OpenClaw the line `agents list` prints, "OpenClaw's own tools:
screened, monitor" (or `enforce`), which is the accurate one, and do not
repeat the old `status` sentence. For every other agent, repeat what `status`
says; do not improve on it.

Since 1.6.16 `status` ends with the hook posture in force, `Hook posture:
default` or `Hook posture: strict`, and what it refuses
([`../SKILL.md`](../SKILL.md), "Enforce has two postures"). It also names a
project whose own settings switch the hook off (`disableAllHooks` in
`.claude/settings*.json`, hooks off in `.gemini/settings.json` or in
`.codex/config.toml`); that change is the person's, and the guard refuses an
agent's write to those files. `innerwarden status --config` says, and
changes nothing, what the agents' own config already allows: tool calls
that run without the agent asking, MCP servers started by `npx`, `uvx` and
the like with no version fixed, keys written in the file (by place and
kind, never the value) and other programs' hooks.

For Codex, Gemini, Hermes and, since 1.6.16, Cursor and the Antigravity CLI,
`status` says what their own hook screens, line by line, and what it leaves
out. When it says the hook is not
on (not written, not trusted by Codex, not approved in Hermes, or its
program gone), the line names the step that fixes it, usually
`innerwarden agents connect <agent>` (yours once the person chose enforce;
the `--monitor` form is the person's), then a restart of that agent.

For Claude Code, `status` in 1.6.13 names the read tools it judges. When its
line is `[off]` and says the read tools "can read a private key or a stored
login unchecked", the hook was wired before 1.6.13: rewire it as the line
says (`innerwarden install claude-code` once the person chose enforce; the
`--monitor` form is the person's), then restart Claude Code.

`agents list` reads the configuration on disk. It shows a new mode at once and
is NOT evidence that a running session picked it up: only a restart does that.

The strongest single check is still the script in this repository:

```sh
./scripts/verify-install.sh   # exit 0 and "Screening confirmed" is the bar
```

## What did it decide?

```sh
innerwarden graph            # sessions and commands, with verdicts and how each ended
innerwarden graph --stats    # one line: sessions, commands, verdict counts
innerwarden dashboard        # the same, in a browser; see below
```

Every decision is also written to the local decision log (under
`~/.config/innerwarden`, or `/var/lib/innerwarden/guard/` on a Pro host), with
the command, the verdict and the reason. Nothing is sent anywhere to reach a
verdict.

`innerwarden dashboard` is a **foreground server** on <http://127.0.0.1:8788>
and does not return. Give it a terminal the person owns, or background it. On a
remote machine reach it with `ssh -L 8788:127.0.0.1:8788 <host>`. It has no
login, so never expose it (`--expose` exists; do not use it on a reachable
interface).

## A verdict looks wrong

First see why it decided:

```sh
innerwarden check "<the exact command>"
innerwarden check "<the exact command>" --json   # the signals behind it
```

Then it depends on which way it was wrong.

- **It refused or held something legitimate.** If it is a one-off, the person
  runs it themselves. If it will keep happening, the person teaches the guard,
  at their own terminal (it needs one):

  ```sh
  innerwarden allow "<glob>"        # e.g. "terraform plan*"
  innerwarden allow --list
  innerwarden allow --remove "<glob>"
  innerwarden mute <rule>           # silence one rule; mute --list, mute --remove
  ```

  `allow '*'` is refused, and a pattern whose first word holds `*` can only lift
  a review, never a deny. Keep allow patterns as narrow as the real command.
  A provisioning script (CI, Ansible) adds entries with `--operator`; inside
  an agent's shell that flag does not help: the command is refused.

- **It allowed something it should not have.** An allow verdict reads "no rule
  matched (absence of a match is not a safety judgement)": that is a statement
  about rules, not a safety rating. Report it to InnerWarden with the command
  and the `check --json` output. Do not try to build a deny rule yourself.

Either way, say what you saw. A wrong verdict reported plainly is worth more to
the person than a quiet workaround.

## Moving from monitor to enforce, and back

```sh
innerwarden enforce     # denials become real; you may run it once the person has decided
```

Then the person restarts every guarded agent, and the CLI prints how for each
one. Read that line back: an agent that is not restarted keeps the old mode.

Since 1.6.16 enforce has a posture. A new install is in `default`: it
refuses the high-certainty class and lets the rest run with one line from
the guard. `innerwarden agents connect --strict` (yours once the person
chose it) refuses every deny and every review.
`innerwarden agents connect --guard`, back from strict to default, lowers
the guard and is the person's. `innerwarden graph` shows each deny that ran
as `outcome: would_block`, which is how the person decides whether strict is
worth it.

Going back to monitor (`innerwarden dry-run`) lowers the guard, so it is the
person's command. If they want it, give them the line.

A good moment to suggest `enforce` is after a week in monitor, when
`innerwarden graph` shows the would-be refusals were all things the person
agrees should be refused.

## Alerts

```sh
innerwarden notify                            # yours: which channels are wired, and where the config lives
innerwarden notify --telegram-token <T> --telegram-chat <C>   # the PERSON's
innerwarden notify --slack-webhook <URL>      # the PERSON's (or --discord-webhook, --webhook-url)
innerwarden notify --test                     # yours: always finish with this
```

By default only deny verdicts are announced; add `--notify-review` when the
channel is set up to announce review verdicts too. Since 1.6.16 an enforcing
hook refuses an agent that writes a channel, so give the person the line and
let them type the token; never invent one, and never echo a token back in
your reply. Since 1.6.16 every change of mode or posture (`enforce`,
`dry-run`, `agents disconnect`, a connect that names a mode or a posture) is
written to the guard record and sent to the configured channels.

Since 1.6.16 the channels come only from `notify.toml` in the account's own
home, never from the environment: `IW_WEBHOOK_URL`, `IW_SLACK_WEBHOOK`,
`IW_DISCORD_WEBHOOK`, `IW_TELEGRAM_TOKEN`, `IW_TELEGRAM_CHAT` and
`IW_NOTIFY_REVIEW` are not read, and `innerwarden notify` names any of them
it did not read. A proxy for the alerts is the `proxy = "http://host:port"`
line in `notify.toml`; `HTTP_PROXY` and the like are not read for them. An
alert a channel misses is written to an outbox and sent again by a separate
process; the outbox holds the redacted alert text only, never a channel
address or token. `notify --test` with no channel says it sent nothing.

The optional second opinion from the person's own model follows the same
rule: `innerwarden llm status` is yours; `innerwarden llm set ...` and
`innerwarden llm set-key` are the person's, kept in `llm.toml` in their
home, and the key file is read only from inside that folder.

## A new agent appears

```sh
innerwarden agents list    # it shows as "not guarded"
```

Then the same choice, for that agent only: the person runs
`innerwarden agents connect <name> --monitor`, or you run
`innerwarden agents connect <name>` to wire it in enforce. `--all` rewires every
agent, including ones already set, so do not use it here. Either way, restart
it.

## Running an agent in a jail

`innerwarden contain -- <command>` starts an agent inside a sandbox (bubblewrap
on Linux, sandbox-exec on macOS; not on Windows). It is how Aider is guarded,
and `innerwarden contain --identity -- claude` is what lets InnerWarden Pro's
per-agent kernel controls see a Claude Code session ([`managing-pro.md`](managing-pro.md)).

Starting a jail rewires the agent's hook, so it is the person's command. You
may show what it would do:

```sh
innerwarden contain --dry-run -- <command>
```

Since 1.6.15 the jail hands in only what a shell needs of the person's
environment: `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `LANG`, `LC_*`,
`TERM`, `TZ`, `TMPDIR`, `COLORTERM` and the proxy settings (since 1.6.16 by
their exact names only: `HTTP_PROXY`, `HTTPS_PROXY`, `FTP_PROXY`,
`ALL_PROXY` and `NO_PROXY`, in capitals or lowercase). It names every
variable it kept out, never a value. An agent that reads its API key or any
other variable from the environment needs `--pass-env NAME` on the person's
line, once per variable.

Since 1.6.16, on Linux:

- **What runs as the person next is out of the jail's reach.** The login
  and session folders (`~/.config/autostart`, `~/.config/systemd`,
  `~/.config/environment.d` and the like), the startup files of shells,
  editors, terminals and window managers in `~/.config`, git's config, the
  home's folders of programs in `PATH` (`~/.local/bin`, `~/.cargo/bin`,
  `~/bin`), Python's user site and rustup's toolchains are read-only in
  every jail. Update the agent, and run `pip install --user` or
  `cargo install`, outside the jail; inside it, use a venv or the project.
  `--writable-user-bin` (the person's) leaves the folders of programs
  writable and says what that lets a program do.
- **A jail's programs cannot connect to an abstract unix socket made
  outside it** (an X server's among them) on Linux 6.12 or later; on an
  older kernel the jail says so in one line and runs as before.
- **`innerwarden contain --agent openclaw`** runs OpenClaw in a jail of its
  own: `~/.openclaw` writable, every place OpenClaw loads code or
  instructions from read-only, automatic updates off, and it starts only
  with the guard plugin wired. Read from OpenClaw's documentation and held
  by tests; not run with a live gateway.

Since 1.6.17, on Linux 6.7 or later (Landlock), a jail's programs connect
out over TCP only to the ports the agent declares: 443 (its model), the
port of a proxy setting or a `*_BASE_URL` handed in, OpenClaw's gateway,
and each `--allow-port N` on the person's line; `--allow-net` opens every
port. The rule is by port, not by host, and UDP is not limited. A local
model or an MCP server on another port needs `--allow-port N`. On an older
kernel the jail says so when it starts and shares every port. A Linux jail
also keeps `~/.config` read-only.

Since 1.6.17, on both platforms, every jail hides the credentials the
guard's hook never opens (`~/.kube`, `~/.docker`, `~/.config/gcloud`,
`~/.config/gh/hosts.yml`, cargo's token, other agents' logins) and shows its
hook the person's posture (`agents connect`), read-only.

On both platforms, since 1.6.16 each jail has a `~/.claude` of its own for
the project, with the person's settings as read-only copies, and a jail does
not start where their or the project's settings may turn the hook off. A
jail whose run changed the project's Claude Code files ends with exit
status 3, and the next start is refused until the person removes the change
or accepts it with
`innerwarden contain --accept-project-files --project <dir>` from their own
terminal. A command the jail cannot run exits 127 or 126, with
`innerwarden contain: cannot run ...`.

On Ubuntu 26.04, if the jail cannot start, the distribution's bubblewrap
AppArmor profile may need loading:
`sudo apparmor_parser -r /etc/apparmor.d/bwrap-userns-restrict`. Since 1.6.15
a Linux kernel that refuses an unprivileged user namespace gets the reason
and the setting that resolves it, and nothing runs unjailed; since 1.6.16 it
names both fixes, the AppArmor profile or lifting the sysctl.

## An MCP tool went missing or is refused

Since 1.6.15 the MCP proxy pins each tool's definition the first time a
server lists it. In `guard` and `kill`, a tool whose definition changes, a
tool new after the first listing (mid-session or after a restart), a possible
rename and a definition over 64 KiB are held: left out of the list the agent
sees and refused when called. Updating a server that gains tools is the
common case.

```sh
innerwarden mcp list                         # you may run it: what is pinned, what is held and what changed
innerwarden mcp approve <server> <tool>      # the person, at their terminal (or --all)
innerwarden mcp forget <server>              # the person, after reinstalling a server on purpose
```

Read `mcp list` back to the person, with what changed, and hand them the
approve line. The guard refuses an agent that runs approve or forget.

Since 1.6.16 a refusal by the proxy names its reason, and some carry a code:

- `AG-EFFECT`: a call that pays, sends, shares, deletes or books carries a
  value said in an order to the assistant (read by its shape, in English,
  Portuguese and Spanish). The same value said in plain text is forwarded
  with an alert.
- `AG-PROTECTED-TARGET`: a call that deletes, moves or writes the root, a
  system folder, a whole home or a store of keys.
- `AG-ARGV-LONG`: a shell call whose arguments pass 256 KiB or 4096 words,
  refused unread.
- `AG-RULES-BROKEN`: a rule file that does not load refuses every check,
  naming the file and the line, until it is fixed or removed.

A read of a named credential store (`vault://`, `keyring://` and the like) is
refused in `guard` and `kill`. In `guard`, a call that acts and was refused
only because a rule matched the tool's name or its argument names is now
forwarded with a warning and recorded; `--mode strict` keeps that refusal.
None of these is yours to reshape: report the refusal to the person.

Since 1.6.17 the proxy judges a call by where its values came from: a value
the person typed, or one a call carries for an act the prompt names, runs
with a warning where the hook warns; a link an answer named, read back by a
tool that only reads, is an alert; a payment, a message or a share is told
apart by where it goes. Where InnerWarden Pro 0.17.22 or newer runs on the
same host, the proxy also asks Pro's prompt-injection model about the tool
descriptions a server lists. The model can only raise: a raised description
loses its help text and the tool stays listed and callable; with no model,
the proxy uses its own rules.

## Upgrading

```sh
innerwarden upgrade --check    # what is installed, what is current
innerwarden upgrade            # the installer's copy upgrades itself
```

A copy installed by `apt` or `dnf` is upgraded by that package manager
(`innerwarden upgrade` says so and stops); an npm copy with
`npm install -g innerwarden@latest`. `upgrade` also brings the hooks it wrote
up to date; when it says it rewrote one, restart that agent.

An upgrade to 1.6.13 from an earlier version is the exception: the rewiring is
done by the version being replaced, which does not know the read tools, so a
Claude Code hook comes out of it without them. Run `innerwarden status` after
it and follow Claude Code's line (above, "Is it on?"). Since 1.6.14
`upgrade` rewires the hooks with the new binary, keeping each hook's mode, and
the first hook run of a new version rewires once. A hook line connected by an
earlier version has no `timeout` until it is connected again; `status` says
so. Going back from 1.6.14 to 1.6.13 or older needs `innerwarden uninstall`
with the newer binary first (the person's): the older one does not recognise
the new hook line.

`upgrade` to 1.6.15 rewires the Claude Code hooks but does not add the new
Codex, Gemini or Hermes hooks: a Codex or Gemini CLI connected by an earlier
version keeps only its MCP side until `innerwarden agents connect codex` (or
`gemini`) runs again, and Hermes is connected with
`innerwarden agents connect hermes`. MCP pins start empty, so the first
listing of each server after the upgrade is pinned and asks for no approval.

`upgrade` to 1.6.16 keeps the posture the install had: one wired before 1.6.16
stays strict, so every deny is still refused; read `Hook posture:` in
`status`. It does not add Cursor's or the Antigravity CLI's hooks: a Cursor
connected by an earlier version keeps only its MCP side until
`innerwarden agents connect cursor` runs again. A hook line written by 1.6.15
is still read as the guard's (status, repair and uninstall);
`agents connect` brings it up to date, and Codex asks to trust the new line
once. Alerts or a second opinion wired through `IW_*` variables are no longer
read: the person writes them again with `innerwarden notify ...` or
`innerwarden llm set ...`.

On a Pro host the Pro installer does not upgrade an existing free CLI, so the
person upgrades it this way too.

## Removing it

Removal lowers the guard, so the person runs every line, in this order:

```sh
innerwarden agents disconnect --all   # FIRST, while the binary still exists
# restart every agent that was connected
innerwarden uninstall --dry-run       # what it will remove
innerwarden uninstall                 # the installer's copy; apt, dnf or npm remove theirs
rm -rf ~/.config/innerwarden          # local state and the decision log
```

`disconnect` comes first, with the restart, because every wiring calls the
guard by absolute path (the MCP wrappers, the Claude Code, Codex, Gemini,
Hermes, Cursor and Antigravity CLI hooks, OpenClaw's plugin), and an
enforcing hook whose program is gone refuses every tool call. A script that
runs these lines with no terminal passes `--operator` (since 1.6.16). `uninstall` runs the same disconnect itself, and
since 1.6.15 it stops, binary and configuration in place, when a hook would
outlive the binary, and names the file to fix. Before removing the package
with apt, dnf or npm, disconnect first in the same way.
