# Contribution screenshots

Fixture-only screenshots for the transcript/Mermaid and Terminal-control pull
requests from `liodali/athas`. This branch holds PR illustrations only; it is not
part of the source changes proposed upstream.

Baseline: `athasdev/athas` main at `abecc0818` (GPUI 0.3.16).
Captures use the repository's existing headless macOS harnesses, not a live user
window, a live agent, or a terminal interaction.

- `terminal-before.png` / `terminal-after.png`: `athas_snapshot`, dark `project`
  scene, 1280 × 820 logical pixels, 10 frames. The after image adds the Terminal
  icon at the bottom of the activity bar. These images do not verify clicking it.
- `mermaid-before.png` / `mermaid-after.png`: `ai_snapshot`, dark `session` scene,
  1280 × 980 logical pixels, 30 frames, with a synthetic project at
  `/tmp/athas-pr-fixture` and the same transcript fixture on both sides:

````json
{"entries":[{"type":"user","text":"Show the request flow as a diagram."},{"type":"agent","text":"### Request flow\n\n```mermaid\nflowchart LR\n    A[Request] --> B[Validate]\n    B --> C[Handle request]\n    C --> D[Response]\n```\n\n### Invalid input keeps its source\n\n```mermaid\nthis is not a diagram\n```"}]}
````

The fixture was passed through `ATHAS_AGENT_FIXTURE`; the project through
`ATHAS_SNAPSHOT_PROJECT`. Invalid Mermaid remains a code block in the after image.
