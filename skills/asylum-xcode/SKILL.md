---
name: asylum-xcode
description: Build, test and drive iOS/macOS apps and Swift packages from an Asylum container through XcodeBuildMCP running on the macOS host (host-mcp kit). Use when running in Asylum (ASYLUM_AGENT is set) and a task needs xcodebuild, swift build/test, the iOS Simulator, screenshots or UI taps, when it needs Apple API documentation, HIG or sample code (Cupertino MCP), or when the xcodebuild or cupertino MCP tools are missing.
---

# Xcode from Asylum

Xcode, the Swift toolchain and the Simulator exist only on the macOS host. Asylum's
`host-mcp` kit starts the MCP servers there and hands them to Claude at launch
(`--mcp-config`, stdio via `asylum-mcp <name>`):

- `xcodebuild` (tools `mcp__xcodebuild__…`): XcodeBuildMCP, wrapped by xcsift.
- `cupertino` (tools `mcp__cupertino__…`): Apple docs, HIG, sample code, Swift Evolution.
  Use it instead of guessing APIs from memory.

The server runs in the project directory on the host. Paths are the same on host and
container, so pass absolute paths unchanged.

## Build and test

- Set session defaults once (`session_set_defaults`: `workspacePath` or `projectPath`,
  `scheme`, `simulatorName` from `list_sims`), then call `build_sim`, `test_sim`,
  `build_run_sim` without repeating them. Prefer `build_run_sim` for "build and run".
- Swift packages: `swift_package_build`, `swift_package_test` (with `filter` for a subset).
- Build and test results only report the overall status. For errors with file:line,
  test counts and (with `warnings: true`) warnings, pass the reported `buildLogPath` to
  `xcsift_parse_build_log`.
- Which tools exist depends on `enabledWorkflows` in the project's
  `.xcodebuildmcp/config.yaml` (e.g. `simulator`, `ui-automation`, `swift-package`).

## When tools are missing

`claude mcp list` does not show these servers; check for the `mcp__xcodebuild__` tools instead.

- No `xcodebuild`/`cupertino` tools at all: the session was not started by Asylum, or the
  project is missing from the server's `projects` allowlist in the host's
  `~/.asylum/config.yaml` (`/mcp` in Claude shows the server as failed). Only the user
  can change that file.
- A tool is missing (e.g. no `swift_package_test`): its workflow is not enabled. Ask the user.
- After any change, the user must start a new session: servers load only at launch.

## Rules

- Don't install Xcode, Swift, simctl, idb or XcodeBuildMCP in the container, and don't call
  `xcodebuild`, `xcrun` or `swift` there.
- Don't edit `.xcodebuildmcp/config.yaml`. If a needed workflow is missing, ask the user.
- Don't register these servers yourself (`claude mcp add`, `.mcp.json`) or start proxies.
- Signing for devices is not available. Use the Simulator.

Host setup (config, allowlist, security): [references/host-setup.md](references/host-setup.md)
