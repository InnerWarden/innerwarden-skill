<div align="center">

# InnerWarden, installed by your AI agent

**Your agent has a shell. This puts a verdict in front of every command it runs.**

[![install](https://img.shields.io/badge/install-curl%20innerwarden.com%2Ffree-0b7285?style=flat-square)](https://innerwarden.com/docs/installation)
[![platforms](https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20Windows%20(experimental)-supported-334155?style=flat-square)](docs/platforms.md)
[![licence](https://img.shields.io/badge/this%20repo-Apache--2.0-334155?style=flat-square)](LICENSE)

</div>

Point your coding agent at this repository and tell it what you want. It reads
the machine, asks you for what only you can supply, installs, **proves** the
result rather than assuming it, and then helps you run it day to day. Claude
Code, Codex, Gemini, Cursor, OpenClaw (as a ClawHub skill), or anything that
reads a repo and runs a shell.

Nothing to configure here and nothing to build. This repository is instructions
and one verification script.

## People: paste one prompt

This is the default way to install. Copy the prompt into the AI agent you
already use, as it is. It says what the agent may do alone, where it asks you
first, what it never asks for, and when it is done.

**The free guardrail**, on the machine your agent runs on (Linux, macOS,
Windows experimental):

<!-- prompt:free -->
```text
Install InnerWarden on this machine for me, then check it is really screening my commands.

Follow https://github.com/InnerWarden/innerwarden-skill exactly: read its SKILL.md
first, then work through the steps. It covers macOS, Linux and Windows, and it
tells you which install path to use for what you find here.

You may, without asking me: install the free CLI with the official installer (it
installs as my user, no sudo), list the agents on this machine, and run the
skill's scripts/verify-install.sh.

Ask me first: anything that needs sudo, and wiring any agent other than the one
I am typing to.

Never ask me to paste a password, a token or a licence into this chat, and never
lower or remove a guard. Those are mine to do, in my own terminal.

Start in monitor mode: it records verdicts and refuses nothing. Monitor is mine
to set, so give me the one command to run. I want to see real decisions before
anything is refused.

You are done when all three are true:
1. scripts/verify-install.sh exited 0. Until then, do not tell me it succeeded:
   it sends real commands through the guard and reads the verdicts.
2. You told me to RESTART you. The hook is read at agent startup, so a session
   that is already open stays unscreened.
3. You told me what to ask the new session, so it can finish the proof.

If I have a Pro or Enterprise licence file, ask me for its path and use it; if I
do not, install the free guardrail and tell me what the paid tier would add for
this machine.
```

**InnerWarden Pro**, on a Linux server, with the licence file you received:

<!-- prompt:pro -->
```text
Install InnerWarden Pro on my Linux server with the licence file I have, then prove the install is healthy.

Follow https://github.com/InnerWarden/innerwarden-skill exactly: read its SKILL.md
first, then docs/pro-on-a-server.md from start to end, before you run anything.

Before you begin, ask me for two things: how to reach the server (address, SSH
user and key path, or that you are already running on it) and the path of my
licence file (license.txt, from the purchase email or innerwarden.com/account).

You may, without asking me: read the server, check the licence, copy it over,
run the official installer where sudo needs no password, and run the checks.

Hand me the command instead of running it: when sudo asks for a password, for
any reboot, and for the dashboard login (with --password-file, so the password
never crosses this chat).

Never ask me to paste a password, a private key or a token into this chat.

Do not arm any kernel guard. Pro installs observing and blocks nothing; arming
is my decision, later, after I have seen real decisions.

You are done when all three are true:
1. The skill's one-command check printed ALL CHECKS PASSED. Until then, do not
   tell me it succeeded.
2. You showed me the line that says my licence was accepted and how many
   features it grants.
3. You gave me the dashboard address and the tunnel command to run on my own
   machine, and told me that nothing is being blocked yet.
```

The same two texts are served raw at
<https://www.innerwarden.com/install-prompt.txt> and
<https://www.innerwarden.com/install-prompt-pro.txt>, and
<https://www.innerwarden.com/defend> has the first with a copy button.
Prefer to type the commands yourself?
[Install by hand](https://www.innerwarden.com/docs/installation).

## Agents: start here

Pick by what the user asked for, before reading anything else.

| The user wants… | Read, in this order |
|---|---|
| **InnerWarden Pro on a server** (they mention a licence, a server, SSH, or the dashboard) | [`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) **first**, then [`SKILL.md`](SKILL.md) for the agent half |
| **their AI agent screened** (Claude Code, Codex, Gemini, Hermes, Cursor, the Antigravity CLI, Goose, OpenClaw on this machine) | [`SKILL.md`](SKILL.md); for OpenClaw also [`docs/openclaw.md`](docs/openclaw.md) |
| **it is installed; run it** (is it on, what did it decide, enforce, alerts, upgrade, licence, remove) | [`docs/managing-community.md`](docs/managing-community.md), and [`docs/managing-pro.md`](docs/managing-pro.md) on a Pro host |
| **someone must decide whether it works** | [`docs/evaluating-a-pilot.md`](docs/evaluating-a-pilot.md) |
| **"install InnerWarden"**, and you cannot tell which | Ask. One question: *is this to protect an AI agent on a machine, or to install InnerWarden Pro on a server?* Do not guess: the two paths differ from the first command. |

**If the user handed you an `ssh` command, they mean the server path.** Go to
[`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) and follow it in order.
There is one mistake in it that locks the user's terminal so hard that Ctrl+C
does not work, and the document tells you how not to make it.

**An agent does not lower its own guard.** Switching to monitor, disconnecting,
allowing a command or removing InnerWarden are the person's to type, in their
own terminal. The CLI refuses them inside Claude Code, Codex, Gemini, (since
Community 1.6.11) OpenClaw's shell or (since 1.6.15) Hermes Agent's, an
enforcing hook (Claude Code; since 1.6.15 Codex, Gemini and Hermes) or
OpenClaw plugin blocks them too, and the skill hands them over instead of working
around it. Since Community 1.6.12 an enforcing hook also refuses a shell write
to the files that carry the guard and a line that names the guard and that it
cannot read, and since 1.6.13 starting another agent without the hook that
screens it and a container that hands the agent the host, and since 1.6.14 a
destructive command inside `sh -c` and a shell write of `authorized_keys`,
the sudo rules, a crontab or a stored credential, and since 1.6.15 holds for
review a line with a part it cannot read where that part decides what runs.
Since 1.6.16 lowering the guard needs a person at a terminal, and an
enforcing hook refuses an agent that changes the guard's configuration or
writes a project's agent settings. Since 1.6.17 it reads a script a line
runs as the code it runs, and refuses in both postures destroying what the
system needs (accounts, sudo rules, `/boot`, the system's programs,
stopping `sshd`) and a cloud resource. It is a guard that
reads text, and its
[limits are written down](https://github.com/InnerWarden/inner-warden/blob/main/docs/features.md#the-guard-and-its-own-switches).

```
$ ./scripts/verify-install.sh --proof iw-proof-ca77e0c4

  PASS  innerwarden 1.6.14
  PASS  a destructive command is DENIED (rm -rf / -> deny)
  PASS  an ordinary command is ALLOWED (ls -la -> allow)
  PASS  the hook REFUSES a denied command (exit 2, which is what an agent obeys)
  PASS  monitor mode blocks nothing, as promised (exit 0)
  PASS  2 agent(s) wired to the guard
  PASS  the agent's own command carrying 'iw-proof-ca77e0c4' was judged by the guard (channel: hook)

  Screening confirmed: 7 checks passed, 2 note(s).
```

The first run, without `--proof`, ends in "Wiring confirmed" and prints the
token for the restarted agent to run; only the run with it can say
"Screening confirmed".

---

## In 60 seconds

| | |
|---|---|
| **What it does** | screens every command and tool call your agent tries, **before it runs**, and answers allow / review / deny with reasons |
| **Where it decides** | on your machine. No account, no control plane, nothing sent anywhere for a verdict |
| **How it starts** | you choose: monitor records everything and blocks nothing (the person's command); enforce refuses what it denies. Pro's host layer installs observing |
| **What it costs to try** | nothing. InnerWarden Community is Apache-2.0 |
| **How you know it works** | `./scripts/verify-install.sh` sends real commands through it and reads the verdicts |

---

## What InnerWarden is

Your agent has a shell. That is the point of it, and it is also the exposure. It
can be prompt-injected by a file it reads or a page it fetches, and it can simply
be wrong about a path.

InnerWarden screens what the agent tries **before it runs** and returns
**allow**, **review** or **deny**, with the reasons. Claude Code is covered by a
pre-execution hook on its Bash and file-tool calls and, since Community 1.6.13,
on its read tools (`Read`, `Grep`, `Glob`). OpenClaw's own `exec`,
`process`, `write`, `edit` and `apply_patch` are screened by a plugin on its
`before_tool_call` hook since Community 1.6.11 (OpenClaw 2026.9.7 or newer),
and its MCP servers through the proxy. Since Community 1.6.15 Codex CLI,
Gemini CLI and Hermes Agent are screened through their own pre-tool hooks
(their shell commands, changes to privileged files and, for Gemini and
Hermes, reads of secrets), beside the proxy on Codex's and Gemini's MCP
servers. Since Community 1.6.16 Cursor is screened through its own hooks
(its shell commands, the command lines and paths in its MCP calls, and its
reads of secrets; not its file edits) and the Antigravity CLI through its
own hook (its shell commands, file changes and reads; not its MCP servers).
For Goose the guard wraps its MCP servers, which screens calls to those
servers and not its built-in extensions. The proxy also screens what servers
send back and list (since 1.6.13), and in its blocking modes holds a tool
whose definition changed until the person approves it (since 1.6.15).
`innerwarden agents list` names the mechanism it used. The verdict is
computed on your machine: no command is sent anywhere for a judgement, there is
no account, and no service has to be reachable for the guard to work.

| | protects | platforms |
|---|---|---|
| **InnerWarden Community** (free, Apache-2.0) | the agent: commands and tool calls | Linux, macOS; Windows experimental |
| **InnerWarden Pro** (paid, per protected agent) | the host underneath: its own sensor, detectors, correlation, response, and the kernel Execution Gate, Secret Read Guard and DNS Guard; since Pro 0.17.22 also the System Files, Connect, Workspace and Signal Guards around the agent | Linux |
| **Enterprise** | Pro for fleets, scoped with InnerWarden | as Pro |

Pro adds its own tools beside the same `innerwarden` command. Adding a licence
extends what it can do without changing anything you already learned.

---

## In Claude Code: add it as a plugin

```
/plugin install innerwarden --marketplace InnerWarden/innerwarden-skill
```

Then ask Claude to protect your agents. The plugin carries this skill, so Claude
reads the install procedure from here, asks you for what only you can supply,
installs InnerWarden, and proves the guard is screening before it tells you it
is done. The plugin itself adds no hook: the hook is the one
`innerwarden agents connect` writes, so `innerwarden status` sees it, and
disabling the plugin does not remove the guard. Updates: `/plugin update
innerwarden@innerwarden`.

On Claude Code before 2.1.275, add the marketplace first:
`/plugin marketplace add InnerWarden/innerwarden-skill`, then
`/plugin install innerwarden@innerwarden`.

---

## If you would rather type it yourself

```sh
curl -fsSL https://innerwarden.com/free | sh     # signed binary, no root, ~/.local/bin
innerwarden agents connect --all --monitor
#   ^ now RESTART your agent: the hook is read at agent startup
./scripts/verify-install.sh                      # wiring; it prints a token for the last step
./scripts/verify-install.sh --proof <token>      # after the agent itself ran the token: the proof
```

On Windows, `irm https://innerwarden.com/free.ps1 | iex`.

`npm install -g innerwarden` is the other supported channel and adds npm
provenance, but on Linux it often needs `sudo`: npm's prefix is root-owned on a
distro-packaged Node, so it fails with EACCES before InnerWarden is reached.
InnerWarden itself never needs root.

With an InnerWarden Pro licence (the `license.txt` attached to the purchase
email), on Linux:

```sh
curl -fsSL https://innerwarden.com/install | sudo bash -s -- --license=/path/to/license.txt
```

The `=` is required. `--license /path` with a space is rejected on purpose, so a
mistyped flag cannot quietly leave you on the free tier.

---

## The verification script is the point

Most failed evaluations of this product are the same failure: the CLI installs,
every command exits 0, and **no agent was ever wired**, so nothing is being
screened. It looks installed. It is not protecting anything.

```sh
./scripts/verify-install.sh
```

It does not check that files exist. It sends real commands through the guard and
reads the verdicts. It checks a dangerous command is denied **and** an ordinary
one is allowed, because a guard that refuses everything would pass a one-sided
test. Counting recorded decisions would be reading its own test calls and your
hand-run checks, so it does not: the last step is a one-off token that the
restarted agent itself runs, found in the guard's record on the agent's own
channel. Whatever it cannot demonstrate, it says so and prints the command that
fixes it.

```
== 3. is any agent actually wired to it ==
  FAIL  1 agent(s) found on this machine and NONE of them are wired
        The guard is installed and judging correctly, and your agent is not
        sending it anything. This is the state an evaluation mistakes for
        'it does not work'.
        The PERSON runs this, in their own terminal (an AI agent cannot: ...):
          innerwarden agents connect <agent> --monitor
        or, to enforce from the start (an agent may run this one, once the
        person has chosen it):
          innerwarden agents connect <agent>
        with <agent> one of the names listed below. Then RESTART the agent.
```

Exit codes: `0` confirmed (wiring, or screening with `--proof`), `1` installed
but nothing reaching it, `2` not installed, `3` installed but judging wrongly.

---

## Contents

| file | for |
|---|---|
| [`SKILL.md`](SKILL.md) | the agent: the full install and verify procedure |
| [`AGENTS.md`](AGENTS.md) | the same, under the filename most agents look for |
| [`scripts/verify-install.sh`](scripts/verify-install.sh) | proving the guard is live |
| [`docs/what-it-does.md`](docs/what-it-does.md) | a human deciding whether to run it |
| [`docs/platforms.md`](docs/platforms.md) | what runs where, and the kernel requirements |
| [`docs/protecting-a-remote-agent.md`](docs/protecting-a-remote-agent.md) | agents in the cloud, in containers, or in CI |
| [`docs/pro-on-a-server.md`](docs/pro-on-a-server.md) | installing InnerWarden Pro on someone's server, and its dashboard |
| [`docs/managing-community.md`](docs/managing-community.md) | running the free guard day to day |
| [`docs/managing-pro.md`](docs/managing-pro.md) | running a Pro host day to day: licence, dashboard, responder, kernel controls, upgrade |
| [`docs/evaluating-a-pilot.md`](docs/evaluating-a-pilot.md) | proving each layer works, for whoever decides |
| [`docs/openclaw.md`](docs/openclaw.md) | what is screened for OpenClaw (its own tools through a plugin, its MCP servers through the proxy) and the plugin's limits |
| [`clawhub/innerwarden-security/`](clawhub/innerwarden-security/SKILL.md) | the same skill, shaped for OpenClaw and published on ClawHub |
| [`.claude-plugin/`](.claude-plugin/plugin.json) | the Claude Code plugin and its marketplace: this skill, installable with `/plugin install` |

---

## Links

- Product and pricing: <https://innerwarden.com>
- Documentation: <https://innerwarden.com/docs/install-and-first-run>
- Community source (Apache-2.0): <https://github.com/InnerWarden/inner-warden>
- Signed releases: <https://github.com/InnerWarden/innerwarden-releases/releases>

InnerWarden Pro is a paid, source-available product and is not open source; its
software is released under the name InnerWarden Active Defence. InnerWarden
Community is Apache-2.0 and its source is linked above.

---

## Licence

The contents of this repository are Apache-2.0. See [LICENSE](LICENSE).
