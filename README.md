# Mergepond for coding agents

Let Claude Code, Codex, OpenCode, Antigravity and other coding agents set up and manage their own git worktrees with [Mergepond](https://mergepond.dev). One tool call makes a branch for the task, checks it out in its own folder and runs the repository's setup recipe (copy `.env` files, link `node_modules`, install). The worktree shows on Mergepond's worktree board, marked working, ready for review or done.

Everything here runs on `pond`, the command line tool that comes with Mergepond. The `pond wt` commands need the Mergepond release after 1.2; the MCP server and the hooks work with earlier versions too. Mergepond doesn't need to be running. On a machine you reach over SSH, Mergepond installs `pond` the first time it connects. On any other Linux machine (x86_64 or ARM), install `pond` on its own:

```
curl -fsSL https://api.mergepond.dev/pond/install.sh | sh
```

It puts `pond` in `~/.local/bin`, checks the download's checksum, and upgrades when run again. On Debian and Ubuntu you can use apt instead, which keeps it up to date: see [Install pond with apt](https://mergepond.dev/docs/coding-agents#install-pond-with-apt), then `sudo apt install pond`. To put `pond` on your `PATH` on a Mac, choose **Mergepond › Set up pond and coding agents…** (**Install command line tool…** before 1.4).

The Claude Code plugin finds `pond` on your `PATH`, then in `~/.local/bin` and `~/.mergepond/bin` (where Mergepond links it on SSH hosts), then inside Mergepond.app. The other plugins below look on your `PATH`, then inside Mergepond.app. The OpenCode and Antigravity hooks need the Mergepond release after 1.4.

## What is Mergepond?

[Mergepond](https://mergepond.dev) is a Git client for the Mac. It keeps all your worktrees, projects and SSH machines in one window:

- **Worktrees:** every worktree of a repository on one board, with branch, changes, ahead and behind, and what its agent is doing.
- **Workspaces:** group repositories by client or project, each with its own commit identity.
- **Remote repositories:** open a repository on a machine you SSH into and use it like a local one. Mergepond uses your SSH login and opens no ports.
- **The everyday Git work:** staging, committing, history, branches, stashes, merges and conflicts, with undo.

Mergepond is free for local repositories. [Download it](https://mergepond.dev) or install it with Homebrew:

```
brew install --cask webb-ventures/tap/mergepond
```

This repository holds what coding agents need to use it. For a step-by-step setup, see the [walkthrough](https://mergepond.dev/guides/coding-agents-plugin); every setting and tool is in the [reference](https://mergepond.dev/docs/coding-agents).

## Claude Code

```
/plugin marketplace add Webb-Ventures/mergepond-plugins
/plugin install mergepond@mergepond
```

The plugin adds:

- the `mergepond` MCP server,
- a skill telling Claude when and how to use a worktree,
- hooks that mark Claude's worktrees "working" when you send a message and "review" when it stops.

## Codex

```
codex mcp add mergepond -- pond mcp
```

Then add [`codex/AGENTS.md`](codex/AGENTS.md) to your `AGENTS.md` (in the repository or `~/.codex/AGENTS.md`). See [`codex/config.toml`](codex/config.toml) for a longer tool timeout, so a big install finishes in one call, and an optional `notify` hook that marks worktrees for review at the end of each turn.

## OpenCode

```
opencode mcp add mergepond --global -- pond mcp
```

Then copy [`opencode/mergepond.js`](opencode/mergepond.js) to `~/.config/opencode/plugins/` and [`opencode/skills/worktrees`](opencode/skills/worktrees) to `~/.config/opencode/skills/` (or a repository's `.opencode/plugins/` and `.opencode/skills/`). The plugin marks OpenCode's worktrees "working" when you send a message and "review" when it finishes; the skill tells it when and how to use a worktree.

## Antigravity

Install the plugin in [`antigravity/mergepond`](antigravity/mergepond) with the Antigravity CLI:

```
git clone https://github.com/Webb-Ventures/mergepond-plugins
cd mergepond-plugins
agy plugin install "$PWD/antigravity/mergepond"
```

If you already have a clone, run the last line from inside it. `agy plugin install` needs a path to the plugin's folder that exists from where you run it; otherwise it fails with `install target must be a directory`.

It adds the `mergepond` MCP server, the worktrees skill, and hooks that mark Antigravity's worktrees "working" when you send a message and "review" once it's idle. In a repository where you haven't chosen how agents use worktrees, the first message of a conversation reminds it to ask you.

## Other agents

Register `pond mcp` as a stdio MCP server, or have the agent run `pond` in a shell. `pond help` lists the commands, and `pond wt` the worktree commands.

## Updating

Run `pond update` to bring every installed plugin up to the latest version on `main`:

```
$ pond update
Fetching the latest plugins from https://github.com/Webb-Ventures/mergepond-plugins…
Claude Code (~/.claude): updated, 1.0.6 → 1.0.7. Restart Claude Code to load it.
Antigravity: 1.0.0, up to date.
OpenCode: not installed.
Codex (~/.codex/AGENTS.md): up to date.
```

- **Claude Code**: runs `claude plugin marketplace update mergepond` and `claude plugin update mergepond@mergepond` in `~/.claude`, in every `~/.claude-*` config folder, and in `$CLAUDE_CONFIG_DIR`.
- **Antigravity**: reinstalls `antigravity/mergepond` with `agy plugin install`.
- **OpenCode**: rewrites `~/.config/opencode/plugins/mergepond.js` and the worktrees skill.
- **Codex**: replaces the `## Worktrees (Mergepond)` section of `~/.codex/AGENTS.md` and leaves the rest of the file alone.

Agents without the plugin are skipped. Set them up first, as above. `pond update --check` only reports what's out of date. `--force` reinstalls anyway, and `--from <folder or URL>` reads the plugins from a local clone or a fork. `pond update` needs a `pond` newer than 1.4.2. With an older one, update Mergepond, or run `/plugin marketplace update mergepond` in Claude Code.

## Is the agent meant to use a worktree?

That's up to you, per repository. The first time an agent works in a repository, it asks whether it should:

- **always** work in a new worktree,
- only use one **when asked**, or
- **ask** before each task.

It also asks once where your worktrees should live, such as `~/worktrees` (each goes in `<folder>/<repo>/<branch>`), for this repository or for every repository. Until you've chosen, agents won't make a worktree: Mergepond doesn't put them in its default spot (`../<repo>.worktrees/`) unless you say so. Set it yourself with `pond wt policy --parent ~/worktrees`, adding `--everywhere` for every repository.

Your answers are saved in the repository's `.mergepond.local.toml`, or for every repository in `~/.config/mergepond/config.toml`. Change them with `pond wt policy always`, `pond wt policy when-asked`, `pond wt policy ask` or `pond wt policy clear` (and `pond wt policy --parent <folder>` or `--clear-location`), or in Mergepond's worktree settings.

## Tools

| Tool | What it does |
| --- | --- |
| `worktree_policy` | Whether to use a worktree in this repository, where worktrees go, and what to do. With `isolation`, `parent` or `location` (plus `everywhere`), saves the user's answer. |
| `create_worktree` | Start a task: a new branch named for the `task`, its `kind` (feat, bug, chore), `scope` and Linear `issue`, such as `feat/payments/wv-12-add-transfers` (or a given `branch`, or a `pr`), in a new folder that nests on each `/`, set up by the recipe and marked working. Returns the folder and each setup step's result. |
| `list_worktrees` | Every worktree: branch, folder, changes, ahead and behind, merged, on the remote, and what agents said. |
| `worktree_status` | One worktree, with setup progress. `wait_seconds` waits for setup to finish. |
| `mark_worktree` | `working`, `review` or `done`, with a note, for the board. |

Agents can't remove worktrees. You do that on the board, or with `pond wt remove <branch>`, which refuses a worktree with uncommitted changes or unpushed commits unless you add `--force`.

## Project settings

Mergepond and `pond` read two files at the top of the repository:

- `.mergepond.toml` is committed and shared with your team.
- `.mergepond.local.toml` is yours. Mergepond keeps it out of Git (through `.git/info/exclude`).

A setting in your local file wins over the team's. Anything neither file sets comes from Mergepond's settings.

For every repository, put the folder in `~/.config/mergepond/config.toml` (or under `$XDG_CONFIG_HOME`). It only takes `[worktrees]`, and a repository's own files win over it:

```toml
[worktrees]
parent = "~/worktrees"
```

```toml
workspace = "Acme"                     # the Mergepond workspace this repository belongs to
identity = "Work"                      # the identity profile to commit as, by name

[worktrees]
parent = "~/worktrees"                 # every worktree in ~/worktrees/<repo>/<branch>
# location = "../<repo>.worktrees/<branch>"   # or a full pattern; wins over parent

[setup]
copy = [".env", ".env.local"]          # files that aren't in Git, copied from the main folder
link = ["node_modules"]                # folders shared through a symlink
run = ["pnpm install"]                 # commands run in the new folder, in order

[agents]
isolation = "always"                   # always, when-asked or ask
branch = "<kind>/<scope>/<task>"       # feat/payments/wv-12-add-transfers, bug/fix-login; also <issue>, <agent>
```

The team file may only name an identity profile. To spell out a name and email, use your local file:

```toml
[identity]
name = "Ada Lovelace"
email = "ada@example.com"
```

Mergepond's worktree settings save to `.mergepond.local.toml`, or to `.mergepond.toml` with **Share with the team** turned on.

## Releasing

A new plugin version is a `version` bump in `mergepond/.claude-plugin/plugin.json`, merged to `main`. Claude Code installs from `main`, so it's out as soon as it merges, and `pond update` picks up every plugin from `main` too. The Antigravity plugin's version is in `antigravity/mergepond/plugin.json`, and the OpenCode plugin's on the first line of `opencode/mergepond.js`. The three copies of the worktrees skill (`mergepond/`, `antigravity/mergepond/` and `opencode/`) must match; CI checks.

The Mergepond app bundles copies of `plugin.json`, `codex/AGENTS.md`, the Antigravity plugin and the OpenCode plugin for its **Set up pond and coding agents** sheet. Their versions are the ones the app installs and updates to. When any of them changes on `main`, the `sync-mergepond` workflow opens a pull request into Mergepond's `staging` with the new copies, or updates the one already open. Users get them with the next Mergepond release. Run it by hand from the Actions tab.

The workflow needs a `MERGEPOND_SYNC_TOKEN` secret: a fine-grained personal access token (or GitHub App token) for Webb-Ventures/mergepond with **Contents** and **Pull requests** set to read and write. It pushes the `sync/mergepond-plugin` branch with that token rather than this repository's own, so Mergepond's required checks run on the pull request.

## Licence

This repository is under the [MIT licence](LICENSE). Mergepond and `pond` are proprietary software from Webb Ventures. `pond` comes free with Mergepond.
