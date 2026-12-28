# Keeping this skill current

This skill is the first thing a customer's AI agent reads about InnerWarden,
and it goes stale the day a release changes a verb, a flag, a default, what an
agent is refused, the installer, or what an agent gets screened. A stale skill
sends agents to commands that no longer exist or that the guard now refuses.

So it moves with every user-visible change, in the same round as the release:

1. `sh scripts/check-current.sh`: are the versions SKILL.md cites behind the
   latest final releases, is the ClawHub copy behind `clawhub/`, and do the
   two install prompts in README.md still match the text the site serves
   (the site is where they are edited)?
2. Check every command the docs show against the new binaries' `--help`
   (download the release asset into an empty folder and run it with a
   throwaway `HOME`). Never from memory.
3. `sh scripts/tests/install-lead-works-without-root.sh`, and
   `scripts/verify-install.sh` with the new binary in a throwaway home: no
   agent exits 1; a wired agent gives "Wiring confirmed"; `--proof` with a
   token sent through `innerwarden hook` (or, for OpenClaw, through
   `innerwarden openclaw screen`, the path its plugin uses) exits 0. Since
   Community 1.6.14 an enforcing guard refuses an agent that runs
   `innerwarden hook`, so the token step is the maintainer's at their own
   terminal (or the wired agent's own `echo`).
4. Raise `version` in `.claude-plugin/plugin.json` (Claude Code installs and
   updates the plugin by that number, so a change without a bump never reaches
   plugin users), then `claude plugin validate . --strict --profile directory`.
5. Pull request, review, merge.
6. Republish the ClawHub copy from the merge commit:

   ```sh
   npx clawhub skill publish ./clawhub/innerwarden-security --slug innerwarden-security \
     --name InnerWarden --version <x.y.z> --changelog "<what changed>" \
     --source-repo InnerWarden/innerwarden-skill --source-commit <sha> \
     --source-ref master --source-path clawhub/innerwarden-security
   ```

   Run it with `--dry-run` first. ClawHub scans a new version before it
   becomes public.

What the content must always hold: an agent never lowers its own guard
(monitor, disconnect, allow, mute, contain, disarm, uninstall are the
person's); each agent's coverage is stated exactly (for Claude Code since
Community 1.6.13, its `Read`, `Grep` and `Glob` beside its shell and file
tools; for OpenClaw since
Community 1.6.11, its own `exec`, `process`, `write`, `edit` and `apply_patch`
through the `innerwarden-guard` plugin on OpenClaw 2026.9.7 or newer, plus
calls to its MCP servers, with the plugin's limits; for Codex, Gemini and
Hermes since Community 1.6.15, and for Cursor and the Antigravity CLI since
Community 1.6.16, what their own hook screens and the tools it does not, as
`agents connect` prints it; for Goose since 1.6.16, its MCP servers and not
its built-in extensions); the hook posture (`default` or `strict`, since
1.6.16) is stated as `status` prints it; the kernel guards Pro's `arm`
sets (since 0.17.22 also the System Files, Connect, Workspace and Signal
Guards) are described as `arm` leaves them, in observe, and enforcing them
as the person's step, and since 0.17.25 `arm` moving OpenClaw's plugin from
monitor to the default posture is said before the person runs it; the
guardian model (since Pro 0.17.26) is described as `SKILL.md` section 3
describes it (what it is, the install command, on in enforce on a fresh
licensed install where the host has room, enforce with a Pro licence, Linux
only), and installing it, turning it on, moving
it to enforce and turning it off are the person's, handed over and never
run with `sudo` by the agent; InnerWarden Pro is proprietary and never
called open source; kernel enforcement is Linux only; no em dashes.
