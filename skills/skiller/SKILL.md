---
name: skiller
description: Manages agent skills with the `skiller` CLI. It searches registries (skills.sh, GitHub, community registry), installs skills from GitHub, GitLab, Forgejo/Gitea or any git host into the agentic workspace, organises them into nested groups, applies groups to a project's .claude/skills/, shares a project's skills with a team through .agents/skills.json, and updates or rolls back skills. Use when the user wants to find, install, update, roll back, group, remove or inspect agent skills, set up or share skills for a project, or mentions skiller, the agentic workspace, .agents/skills.json or $AGENTIC_WORKSPACE.
---

# skiller

`skiller` finds agent skills, clones them into a central workspace and makes them
groupable through symlinks. Projects receive skills via `skiller apply <group>`.
Never copy skill directories by hand.

The workspace is `$AGENTIC_WORKSPACE` (normally `/Volumes/Tools/agentic-workspace`).
Override it with `--workspace <path>` if needed.

## Workspace model

```
$AGENTIC_WORKSPACE/
├── .skiller/{config,lock,last-search}.json
├── downloads/<host>/<owner>/<repo>/       git clones (tool-owned cache)
├── installs/<name>                        flat list of all skills
└── skills/<group>/[<subgroup>/]<name>     the user's groups, symlinks only
```

- **downloads/** belongs to the tool. Never edit it: `sync --update` runs `git reset --hard`.
  Skills from one repo share a clone and one commit, so they update and roll back together.
- **installs/** is flat, one entry per name (`--as <name>@<owner>` on collisions). `adopt`
  creates real directories there (origin `local`): their only copy, so `remove --prune` loses them.
- **skills/** belongs to the user. Groups can be nested, and one skill can be in many groups.

## Common tasks

**Find and install a skill**

```sh
skiller search <query>                 # numbered results with licence
skiller info <ref>                     # preview before installing
skiller add <number|ref> --group <group>
```

Show the search results to the user and let them choose. Do not pick one yourself.
Mention any `⚠ licence?` marker, since it matters for customer projects.
Skills on other hosts (GitLab, Forgejo, …) are added by URL; search doesn't find them.

**Organise groups**

```sh
skiller link <group> <skill…>          # add a skill to another group
skiller link ios swift swiftui         # add groups as subgroups
skiller unlink <group> <skill…>        # removes the group link only
skiller list --groups
```

**Set up skills for a project** (run inside the project directory)

```sh
skiller apply <group…> --dry-run       # always first, show the result
skiller apply <group…>                 # absolute links, flat into .claude/skills/
```

`--clean` removes existing symlinks first, never real directories. `apply` lists its links
in a `# >>> skiller` block in `.gitignore`; `--no-gitignore` leaves the file alone.

**Share a project's skills with the team** (manifest `.agents/skills.json`, checked in)

```sh
skiller apply <group…> --pin           # record source + commit; links stay local
skiller apply <group…> --vendor        # copy into .agents/skills/<name>/, checked in
skiller install                        # after git clone: restore pinned skills
```

`--pin` also writes `scripts/install-skills.sh` for people without skiller.

**Update and repair**

```sh
skiller doctor [--project <dir>]       # read-only; also checks the project manifest
skiller sync                           # restore the locked commits and links
skiller sync --update                  # move all skills to the latest commit
skiller add <ref> --update             # update one repo's clone
skiller rollback <name>                # undo the last update (one step; twice = redo)
```

Applied projects follow updates without a new `apply`, because links point at `installs/`.

## Rules

- Run `--dry-run` before `apply` and `adopt`, and get the user's confirmation before the real run.
- Get the user's confirmation before `remove`, `remove --prune`, `sync --update`,
  `install --checkout` (moves a shared clone for every project) and `apply --pin`/`--vendor`
  (writes checked-in files). In customer repos, prefer `--no-gitignore` plus
  `.git/info/exclude` unless the user wants the change committed.
- `--vendor` redistributes third-party code in the project repo. Never pass
  `--allow-unknown-licence` without the user's explicit decision.
- Diagnose with `doctor`, repair with `sync`, never by hand in the workspace.
- `owner/repo` without a skill ID installs **all** skills in the repo. Ask the user first.
- To work on skiller itself, use a throwaway workspace (`skiller init /tmp/ws`, `--workspace /tmp/ws`).

All commands, options, reference formats, the manifest format and doctor findings:
[references/commands.md](references/commands.md).
