# SceneView Claude Code marketplace

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin marketplace for
[SceneView](https://github.com/sceneview/sceneview), the open-source 3D & AR SDK for Android
(Jetpack Compose) and the web. SceneView for SwiftUI, Flutter and React Native reached end of life
at 4.68.0 ([DEPRECATION.md](https://github.com/sceneview/sceneview/blob/main/DEPRECATION.md)), so
this marketplace no longer ships the Apple skill.

SceneView supports every AI assistant at the same level; this repository is the Claude Code
packaging. The equivalent setup for Codex, Gemini CLI, Cursor, Copilot and others is on
[AI-assisted development](https://sceneview.dev/docs/ai-development/).

## Install

```
/plugin marketplace add sceneview/claude-marketplace
/plugin install sceneview@sceneview
```

## Plugins

| Plugin | For | Contents |
|---|---|---|
| [`sceneview`](plugins/sceneview) | Anyone building an app with SceneView | The two SceneView skills (`sceneview` for Android, `sceneview-web`) and the hosted SceneView MCP server |
| [`sceneview-contrib`](plugins/sceneview-contrib) | Contributors to the SDK repository | Maintainer commands (review, test, version bump, release) and cross-platform parity reminder hooks |

Up to 4.0.16, the `sceneview` plugin carried the maintainer commands as `/sceneview:*`; they
moved to `sceneview-contrib` as `/sceneview-contrib:*`.

## How this marketplace is structured

The `sceneview` plugin carries two skills and the address of the hosted SceneView MCP server
(`plugins/sceneview/.mcp.json`). The skills are copies of [`agents/`](https://github.com/sceneview/sceneview/tree/main/agents) in
the SDK repository, the same source the Codex plugin reads.

## Keeping it in sync

The `sceneview` plugin version is the SDK release its skills describe (`VERSION_NAME` in the
SDK's `gradle.properties`), and its skills track `agents/` on the SDK's `main` branch:

```bash
bash scripts/sync-plugin-versions.sh         # report
bash scripts/sync-plugin-versions.sh --fix   # bump the versions and refresh the skill copies
```

CI runs the report on every push and weekly.

Claude Code updates an installed plugin only when its version changes. When the skills change
between two SDK releases, `--fix` adds a revision: `4.83.1+1`, then `4.83.1+2`. The next SDK
release drops it.

## Validate

```bash
claude plugin validate .
claude plugin validate plugins/sceneview
claude plugin validate plugins/sceneview-contrib
```

## License

Apache-2.0 (see [`LICENSE`](LICENSE)).
