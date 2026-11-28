# OMP next-prompt extension

> **Retired.** OMP 19 predicts the next prompt itself: the `composer.predictions` setting, on by default, shows a prediction as ghost text in the empty composer, and Tab or Right Arrow inserts it. This extension duplicates that feature and conflicts with it. It sends a second prediction request per turn, and its Right Arrow handler inserts its own suggestion while the composer shows OMP's. Uninstall it with `omp plugin uninstall @crazycoder/omp-next-prompt-extension`.

A native [Oh My Pi](https://omp.sh) extension that predicts the next instruction a user is likely to enter after a completed agent response.

The extension waits for a terminal `agent_end`, skips automatic continuations and queued follow-ups, asks a configurable low-cost model for one short suggestion, and renders it below the editor, as inline ghost text, or in both places.

```text
↳ next: run the focused tests  (Alt+/ to accept)
```

The render modes are:

- `widget` (default): the line below the editor
- `ghost`: dim inline text after the editor cursor
- `both`: the widget and inline ghost together

- **Alt+/** or **Right Arrow** inserts any visible suggestion into the empty editor without submitting it.
- Focus, mouse, modifier, and other navigation input leaves the suggestion visible.
- Typing or pasting dismisses the suggestion and aborts any in-flight request.
- Deleting the prompt back to empty re-shows the cached suggestion after two seconds without another model request, including after repeated Backspace input.
- Suggestions are disabled in headless sessions and while OMP will continue automatically.

## Install

Requires OMP 19.2.1 or later. Clone the repository into OMP's user extension directory:

```bash
git clone --branch main https://github.com/CrazyCoder/omp-next-prompt-extension \
  ~/.omp/agent/extensions/next-prompt
```

OMP discovers the directory's `index.ts` automatically. Restart existing sessions after installation or updates.

To track the latest `main` revision:

```bash
git -C ~/.omp/agent/extensions/next-prompt pull --ff-only origin main
```

## Usage

Suggestions start enabled, use OMP's `@smol` model, and render as a widget by default.

```text
/suggestions on
/suggestions off
/suggestions status
/suggestions model
/suggestions model slow
/suggestions model current
/suggestions model anthropic/claude-sonnet-4-6
/suggestions model reset
/suggestions mode
/suggestions mode widget
/suggestions mode ghost
/suggestions mode both
```

`/suggestions status` includes the last outcome, such as a shown suggestion, an intentional skip, unusable model output, timeout, or failure.

`/suggestions mode` shows or changes the render mode. Changes are saved in OMP's plug-in settings and apply to future sessions. The extension registers one wrapper around OMP's native autocomplete provider, so mode changes preserve built-in slash-command and file completion.

The model and render mode can also be selected at startup:

```bash
omp --suggestions-model @slow --suggestions-render-mode ghost
```

The equivalent environment variables are `OMP_SUGGESTIONS_MODEL` and `OMP_SUGGESTIONS_RENDER_MODE`. The model uses the CLI flag first, then its environment variable, then `@smol`. The render mode uses the CLI flag first, then its environment variable, then the saved plug-in setting, then `widget`.

Each eligible completed response, including the first user exchange, adds one model request. Output is filtered to one useful 2–12 word instruction and capped at 100 characters.

## Develop

Requires [Bun](https://bun.sh):

```bash
bun install --frozen-lockfile
bun test
bun run typecheck
bun run verify:package
```

## License

MIT
