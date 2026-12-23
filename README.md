# updater-ai-plugin

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-ai-plugin?label=version&color=blue)](https://github.com/SemRels/updater-ai-plugin/releases/latest)
[![CI](https://github.com/SemRels/updater-ai-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-ai-plugin/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-ai-plugin)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-ai-plugin/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-ai-plugin)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-ai-plugin)](https://api.reuse.software/info/github.com/SemRels/updater-ai-plugin)

Updates the version fields of AI agent tooling artifacts: Claude Code plugins
and marketplaces, GitHub Copilot / Agent Plugins, Codex plugins, Gemini CLI
extensions, Agent Skills (`SKILL.md`) and custom agents / prompt files.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-ai-plugin`. Semrel starts the binary and talks to it
over the semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the
binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

Edits are surgical: only the bytes of the version value change. JSON key order,
indentation, line endings, YAML frontmatter comments and quoting, and the
Markdown body are preserved byte-for-byte. MCP `server.json` files are out of
scope; use [`@semrel/updater-mcp`](https://github.com/SemRels/updater-mcp) for
those.

## Installation

```sh
semrel plugin install @semrel/updater-ai-plugin
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-ai-plugin/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-ai-plugin:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-ai-plugin:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-ai-plugin/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

With no arguments the plugin auto-detects every supported artifact below the
repository root and updates the versions it finds:

```yaml
plugins:
  - uses: "@semrel/updater-ai-plugin"
    phase: pre-tag
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment semrel
runs in (for example in your CI environment). `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `formats` | `SEMREL_PLUGIN_FORMATS` | Optional | Formats to auto-detect: `auto` / `all`, `none` (only `files`), or a list of format names. | `auto` |
| `files` | `SEMREL_PLUGIN_FILES` | Optional | Extra files as a YAML/JSON list of `{path, format}`; `path` is a glob (`**` supported). Overrides the detected format for matching files. | unset |
| `plugins` | `SEMREL_PLUGIN_PLUGINS` | Optional | Names or globs of marketplace plugin entries to update. | all local entries |
| `insert_missing` | `SEMREL_PLUGIN_INSERT_MISSING` | Optional | Insert a version field when it is missing. | `false` |
| `optional` | `SEMREL_PLUGIN_OPTIONAL` | Optional | Downgrade "nothing found", unmatched `files` globs and unversioned explicit files to warnings. | `false` |
| `exclude` | `SEMREL_PLUGIN_EXCLUDE` | Optional | Globs of files that are never updated. | unset |
| `root` | `SEMREL_PLUGIN_ROOT` | Optional | Directory to scan; base for `files` and `exclude` globs. | `.` |

List options accept comma, semicolon or newline separated strings, JSON arrays
(`'["a", "b"]'`) and YAML block scalars. semrel stringifies native YAML lists
and maps, so pass `files` as a block scalar (`|`) as shown below.

## Release context used

| Field | Description |
| --- | --- |
| version | Resolved release version for the current run. |
| tag prefix | Stripped from the version if present (otherwise a leading `v` is stripped). |
| dry-run | Whether semrel is running in dry-run mode. |

## Supported formats

All formats are auto-detected by path (directories `.git`, `node_modules`,
`vendor`, `.venv`, `venv`, `__pycache__` and `testdata` are skipped). Each
format can be selected or disabled through `formats`.

| Format | Auto-detected files | Updated fields |
| --- | --- | --- |
| `claude-plugin` | `**/.claude-plugin/plugin.json` | `version` |
| `claude-marketplace` | `**/.claude-plugin/marketplace.json` | `version`, `metadata.version` (if present) and `plugins[].version` of entries with a local (relative path string) `source` |
| `copilot-plugin` | `**/.github/plugin/plugin.json`, `**/.plugin/plugin.json` | `version` |
| `copilot-marketplace` | `**/.github/plugin/marketplace.json`, `**/.plugin/marketplace.json` | same as `claude-marketplace` |
| `agent-plugin` | any `plugin.json` whose `$schema` starts with `https://agent-plugins.org/schemas/` | `version` |
| `codex-plugin` | `**/.codex-plugin/plugin.json` | `version` |
| `gemini-extension` | `**/gemini-extension.json` | `version` |
| `skill` | `**/SKILL.md` | YAML frontmatter `version` and/or `metadata.version` |
| `custom-agent` | `**/*.agent.md`, `**/*.prompt.md`, `**/*.chatmode.md` | YAML frontmatter `version` and/or `metadata.version` |

Rules:

- Fields are only updated when they already exist. With `insert_missing: "true"`
  a missing version is inserted: JSON manifests get `"version"` directly after
  `"name"` (same indentation and line endings); Markdown frontmatter gets
  `metadata.version` (the [Agent Skills
  spec](https://agentskills.io/specification) has no top-level `version`,
  `metadata` is the designated place for extra keys).
- Marketplace plugin entries are never inserted, and entries with remote sources
  (`{"source": "github", ...}`, `url`, `git-subdir`, `npm`, ...) are left alone
  because they are versioned elsewhere.
- Auto-detected files without any version field are skipped with a note on
  stderr. Files listed in `files` must contain a version field (or
  `insert_missing` must be enabled) unless `optional` is set.
- If no versioned artifact is found at all the plugin fails, unless
  `optional: "true"`.
- All edits are computed and verified before anything is written; files are
  replaced atomically and keep their permissions.

## Example behavior

Only update Claude Code artifacts and a single plugin of the marketplace:

```yaml
plugins:
  - uses: "@semrel/updater-ai-plugin"
    phase: pre-tag
    args:
      formats: "claude-plugin, claude-marketplace"
      plugins: "my-plugin"
```

Version Agent Skills, inserting `metadata.version` where it is missing:

```yaml
plugins:
  - uses: "@semrel/updater-ai-plugin"
    phase: pre-tag
    args:
      formats: "skill"
      insert_missing: "true"
```

```markdown
---
name: pdf-processing
description: Extract text and tables from PDF files.
metadata:
  version: "1.4.0"
  author: example-org
---
```

Disable auto-detection and list files with an explicit format (useful for
non-standard locations):

```yaml
plugins:
  - uses: "@semrel/updater-ai-plugin"
    phase: pre-tag
    args:
      formats: "none"
      files: |
        - path: "dist/manifest/plugin.json"
          format: claude-plugin
        - path: "prompts/**/*.md"
          format: custom-agent
```

### Dry-run

In dry-run mode nothing is written. The plugin returns a unified diff in
`report.output` and a machine-readable summary in `report.summary_json`;
human-readable logs go to stderr:

```text
stderr: [dry-run] updater-ai-plugin: would update .claude-plugin/plugin.json [claude-plugin] (version) to version 1.3.0
output: --- a/.claude-plugin/plugin.json
output: +++ b/.claude-plugin/plugin.json
output: @@ -1,5 +1,5 @@
output:  {
output:    "name": "my-plugin",
output: -  "version": "1.2.0",
output: +  "version": "1.3.0",
output:    "description": "Example plugin"
output:  }
summary_json: {"files":[".claude-plugin/plugin.json"],"version":"1.3.0"}
```

Outside dry-run the updated paths are returned in `updated_files` (and listed
in `report.output`, one per line), so they can be committed by a later plugin.

Try the plugin manually with `semrel plugin call`:

```bash
semrel plugin call updater-ai-plugin --phase pre-tag --version 1.3.0 \
  --arg formats=claude-plugin --dry-run
```

## Protocol

The plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and serves `FilesUpdaterPlugin.UpdateFiles`. It requires a
semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
`SEMREL_*` environment/stdout/exit-code protocol is no longer supported:
running the binary directly prints a hint and exits with code 2. Use
`plugin --version` to print the plugin version. `SEMREL_PLUGIN_*` environment
variables remain a valid source for the options above.

## Future work

- Codex marketplaces (`.agents/plugins/marketplace.json`) and bare root
  `marketplace.json` files: no verified version field yet.
- OpenAI / ChatGPT Apps manifests: no well-defined version field in the
  published spec.
- MCP `server.json`: handled by
  [`@semrel/updater-mcp`](https://github.com/SemRels/updater-mcp).

## Local development

```bash
go build ./...
go test ./...
go test ./internal/plugin -run TestGolden -update   # regenerate golden files
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-ai-plugin/
