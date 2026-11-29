# Host setup

Flow: Claude in the container → `asylum-mcp <name>` (stdio) → Asylum's host broker →
server process on the host, started in the project directory for as long as the MCP
connection lasts → Xcode/Simulator. No proxy, no open port.

## Once: install

XcodeBuildMCP (`brew install xcodebuildmcp`; check `which -a xcodebuildmcp` for an older npm
copy), xcsift (`brew install xcsift`) and Cupertino, all under `/opt/homebrew/bin`.

## Once: servers in `~/.asylum/config.yaml`

Host MCP servers are read only from this file, never from a project's `.asylum` or
`.asylum.local`, so an agent can't add or widen them.

```yaml
kits:
  host-mcp:
    servers:
      xcodebuild:
        command: ["/opt/homebrew/bin/xcsift", "mcp", "--", "/opt/homebrew/bin/xcodebuildmcp", "mcp"]
        env: {XCODEBUILDMCP_SENTRY_DISABLED: "true"}
        projects: ["/Volumes/Code/…/my-app"]
      cupertino:
        command: ["/opt/homebrew/bin/cupertino", "serve"]
        projects: ["/Volumes/Code/…/my-app"]
```

- Absolute paths, also after `--`: xcsift starts XcodeBuildMCP itself, and the broker's
  `PATH` is not guaranteed. `env` is passed on to the child.
- xcsift passes the protocol through and adds `xcsift_parse_build_log`, which reads a build
  log by host path and returns errors with file:line, test counts and warnings.
- `projects` is the allowlist. A project must be listed for each server it may use.
- Asylum passes the servers to Claude at launch (`--mcp-config`). After a change, start a
  new session.

## Per project: workflows

```sh
mkdir -p .xcodebuildmcp
cat > .xcodebuildmcp/config.yaml <<'EOF'
enabledWorkflows: ["simulator", "ui-automation"]   # app; a Swift package: ["swift-package"]
sentryDisabled: true
EOF
echo ".xcodebuildmcp/" >> .git/info/exclude   # keep it out of the repo without touching .gitignore
```

Default without config is `["simulator"]` only. An app with local packages lists all
workflows it needs; `swift-package` alone drops the simulator tools. Names are
`XCODEBUILDMCP_*` and `.xcodebuildmcp/` up to 2.7.0; from 2.7.1 the project is
MobileBuildMCP (`mobilebuildmcp`), so names may change on upgrade.

## Security

This is a hole in the sandbox. Cupertino only reads its docs index; XcodeBuildMCP runs with
the user's full rights on the host.

- The allowlist in `~/.asylum/config.yaml` decides which projects get a server; the
  agent can't change it.
- The workflow list is not a boundary: the agent can edit `.xcodebuildmcp/config.yaml`
  (mounted read-write). If `debugging` gets enabled, `debug_lldb_command` allows
  `platform shell`, i.e. arbitrary host commands. A deny rule
  (`Edit(.xcodebuildmcp/**)`, `Write(.xcodebuildmcp/**)` in `.claude/settings.local.json`)
  keeps Claude's file tools away, not its shell.
- `xcsift_parse_build_log` reads a file by host path; how far it restricts that path is
  unverified. To block it: deny `mcp__xcodebuild__xcsift_parse_build_log`.

List only trusted projects. A real boundary would need fixed actions in the broker.
