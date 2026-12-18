# SceneView plugin for Claude Code

Build 3D and AR apps with [SceneView](https://github.com/sceneview/sceneview), the open-source
3D & AR SDK for Android (Jetpack Compose) and the web.

This plugin carries the same Android and web skills that SceneView ships for every
other assistant (Codex, Gemini CLI, Cursor, Copilot and others): see
[AI-assisted development](https://sceneview.dev/docs/ai-development/) for the equivalent setup
in each tool.

## What you get

- **Two skills**, loaded when the task matches:
  - `sceneview`: Android, Jetpack Compose + Filament + ARCore, and Compose Multiplatform desktop
  - `sceneview-web`: Filament.js (WebGL2/WASM) + WebXR in the browser

  Each one carries the API contract, compilable recipes, a cheatsheet and a migration guide.

## Install

```
/plugin marketplace add sceneview/claude-marketplace
/plugin install sceneview@sceneview
```

Then ask for what you want to build, for example *"a Compose screen that loads a .glb with an
orbit camera"* or *"place this model on a detected plane with ARCore"*.

## MCP server

The plugin connects Claude to the hosted SceneView MCP server at
`https://mcp.sceneview.dev/mcp` (Streamable HTTP, no sign-in). It works in Claude Code, Cowork
and claude.ai chat. Its tools return compilable samples, validate SceneView code, search the
API reference and the migration guides, search free models and preview them in 3D. Every tool is free; all but `generate_3d_model` are read-only.
The same server also ships as the [`sceneview-mcp`](https://www.npmjs.com/package/sceneview-mcp)
npm package if you prefer to run it locally; see
[AI-assisted development](https://sceneview.dev/docs/ai-development/).

## Example prompts

- "Write a Jetpack Compose screen that loads `helmet.glb` with an orbit camera and soft shadows."
- "Place this model on a detected floor with ARCore, and let the user drag and rotate it."
- "Embed a SceneView viewer on my web page that opens the model in AR on phones."
- "Migrate this SceneView 2.x `ArSceneView` code to the current Compose API."

## Privacy

The skills run locally and send nothing anywhere. When Claude calls the MCP server, the request
(the tool name and its arguments, such as a sample name or a snippet of your code to validate)
goes to `mcp.sceneview.dev`, a Cloudflare Worker run by the SceneView maintainers. The server
has no accounts, stores no request content and sends no telemetry; Cloudflare keeps standard
request logs. A few tools reach public third parties on your behalf: `search_models` queries
Sketchfab, the Android docs tools fetch developer.android.com, and `generate_3d_model` sends your
prompt to the generation service you choose, with your own key (its parametric mode runs with
no network). Full policy: [sceneview.dev/privacy](https://sceneview.dev/privacy). Questions:
hello@sceneview.dev.

## Apple, Flutter and React Native

SceneView for SwiftUI (`SceneViewSwift`), Flutter and React Native reached end of life at
**4.68.0**: published versions stay installable, with no new releases
([DEPRECATION.md](https://github.com/sceneview/sceneview/blob/main/DEPRECATION.md)). The
`sceneview-ios` skill is no longer part of this plugin; it stays in
[`agents/sceneview-ios`](https://github.com/sceneview/sceneview/tree/main/agents/sceneview-ios)
for existing apps.

## Where the skills come from

The skills are copied from [`agents/`](https://github.com/sceneview/sceneview/tree/main/agents)
in the SDK repository, the single source the Codex plugin also reads. `scripts/sync-plugin-versions.sh` in this marketplace reports any drift and
`--fix` refreshes the copies.

## Contributing to SceneView itself?

The maintainer commands (`/release`, `/version-bump`, `/review`...) live in a separate plugin,
`sceneview-contrib`, because they only make sense inside a checkout of the SDK repository.

**Upgrading from 4.0.x:** those commands and the reminder hooks used to ship in this plugin as
`/sceneview:*`. They are now `/sceneview-contrib:*`, installed with
`/plugin install sceneview-contrib@sceneview`.

## Links

- Docs: https://sceneview.dev
- API reference: https://github.com/sceneview/sceneview/blob/main/llms.txt
- Issues: https://github.com/sceneview/sceneview/issues
- Support the project: https://opencollective.com/sceneview

## License

Apache-2.0.
