# skiller command reference

Based on skiller 0.2.3. Check `skiller --version`. If it differs, `skiller help <command>`
is authoritative.

Every workspace command accepts `-w, --workspace <path>`. Resolution order:
`--workspace` → `$AGENTIC_WORKSPACE` → nearest parent directory containing `.skiller/`.

| Command | Purpose | Key options |
|---|---|---|
| `init [<path>]` | Create the workspace skeleton | |
| `search <query…>` | Search all registries, deduplicate, number results | `--source all\|skills-sh\|github\|registry`, `-l/--limit` (20), `--json` |
| `index` | Show local registry index status | `--refresh` (~18 MB download, ~5 s), `--clear` |
| `add <ref\|number>` | Clone → `installs/` link → optional group → lock file | `--as <name>`, `-g/--group`, `--ref <branch\|tag\|sha>`, `--update` |
| `link <group> <name…>` | Add skills or groups to a group | `--as-group` (if a name is both a skill and a group) |
| `unlink <group> <name…>` | Remove from a group; the install stays | |
| `apply <group…>` | Flatten groups into `./.claude/skills/` (absolute links) | `-n/--dry-run`, `-c/--clean`, `--project <dir>`, `--no-gitignore`, `--pin`, `--vendor`, `--allow-unknown-licence` |
| `install` | Restore a project's skills from `.agents/skills.json` | `--project <dir>`, `--checkout` |
| `list` / `ls` | Installed skills | `--groups`, `--licenses`, `--json` |
| `info` / `show <name\|ref>` | Description, source, commit, previous commit, groups, contents | `--json` |
| `remove` / `rm <name…>` | Remove the install and all of its group links | `--prune` (also delete the clone; required for `local`) |
| `sync` | Lock file → actual state: check out locked commits, repair links | `--update` (latest commit, rewrites the lock file) |
| `rollback <name>` | Check out the commit before the last update | |
| `adopt [<path…>]` | Move real directories under `skills/` into `installs/`, leaving a symlink | `--as`, `--dry-run`, `--suggest` |
| `doctor` | Report inconsistencies; never changes anything | `--project <dir>`, `--json` |

## Reference formats for `add` / `info`

- `owner/repo`: **all** skills in the repo
- `owner/repo/skill-id`
- `owner/repo/skill@ref`
- `https://github.com/owner/repo/tree/main/skills/x`
- `git@github.com:owner/repo.git`
- `3`: row number from the last `search`

Other hosts (cloned over `https://<host>/<owner>/<repo>.git`; for SSH use
`git config url.<ssh>.insteadOf`):

- `https://codeberg.org/owner/repo/src/branch/main/skills/x` (Forgejo, Gitea)
- `https://gitlab.com/owner/repo/-/tree/main/skills/x` (GitLab)
- `git@codeberg.org:owner/repo.git`, `ssh://git@host/owner/repo.git`
- `codeberg.org/owner/repo/skills/x` (a dot in the first component means a host)

Projects in nested GitLab groups are refused (`nestedNamespace`): clone them and `adopt`.

## Clones, updates and rollback

- One clone per repo, one commit per clone. `add --update`, `sync --update` and `rollback`
  move the lock entries of every skill in that repo and report them.
- `add` fetches once if a skill is missing from an existing clone (freshly pushed). It stops
  on a clone with local changes.
- `sync` skips clones with local changes. Entries of one repo that disagree (old lock files)
  are reconciled onto the newest commit.
- `rollback` keeps one step only. Nothing is pinned: the next `sync --update` moves forward again.

## Project manifest `.agents/skills.json`

```json
{ "skills": {
    "swiftui-expert": { "mode": "vendor", "source": "github.com/owner/repo/skills/swiftui-expert", "commit": "…", "hash": "sha256:…" },
    "swift-testing":  { "mode": "link",   "source": "github.com/owner/repo/swift-testing-expert", "commit": "…" },
    "app-metadata":   { "mode": "local" } },
  "version": 1 }
```

- `vendor`: copy in `.agents/skills/<name>/`, relative link `.claude/skills/<name>`, both
  checked in. Symlinks leaving the skill directory are skipped and reported.
- `link`: only the entry is checked in; links stay local and ignored. `install` adds missing
  skills at the pinned commit; a clone shared with other skills moves only with `--checkout`.
- `local`: the repo's own skill in `.agents/skills/`, only linked.

The manifest arrives through pull requests, so skiller validates names, sources and commits
when reading it. A plain `apply` still works if it is unreadable.

## doctor findings

Workspace: `missingClone`, `missingSkillDirectory`, `missingInstallLink`, `wrongInstallLink`,
`brokenInstallLink`, `untrackedInstall`, `missingGroupLink`, `brokenGroupLink`,
`unreferencedDownload`, `unadoptedDirectory`, `inconsistentRepositoryCommit`, `commitMismatch`
(both fixed by `sync`).
Project: `manifestUnreadable`, `vendorModified`, `vendorMissing`, `localSkillMissing`,
`projectLinkMissing`.

## Search sources

- **registry**: local index of the community registry (~160k skills, with description and
  licence). Needs `skiller index --refresh` once, then works offline. GitHub only.
- **skills-sh**: skills.sh API with install counts, no description.
- **github**: code search for `filename:SKILL.md`. Needs a token (`GITHUB_TOKEN` → `GH_TOKEN`
  → `gh auth token`). Without one, this source is skipped with a warning.

Results are merged with Reciprocal Rank Fusion and capped at 3 results per repository.

## Typical error messages

- **Name collision**: `'x' is already installed from …`. Retry with `--as x@<owner>`.
- **Name is both skill and group**: `link` aborts. Use `--as-group` or choose the skill name.
- **Self-nesting** (`link ios ios`): rejected. Cycles between sibling groups are allowed;
  `apply` reports them and continues.
- **Old `.claude/` line in `.gitignore`**: replaced by the block if `.claude/` holds only skill
  links; otherwise kept and reported.
