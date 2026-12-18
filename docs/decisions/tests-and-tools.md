# Test and tool decisions

> 日本語版: [tests-and-tools.ja.md](tests-and-tools.ja.md)

The current rules about this repository's test tooling.

## bail.mjs's signal path

- `tools/mutation/bail.mjs` is a shared file. It and its tests, including what it does when a signal reaches it, are changed in [channel-volume-core](https://github.com/semnil/channel-volume-core) (`AGENTS.md`, "Shared files").

## The screenshot check

- The screenshots are tracked under `docs/screenshots/` and drawn with a font the repository carries (`tools/fonts/`). `test.js` and `gen_screenshots.py --check` in CI hold them to what the generator draws.
- What counts as an image is one rule in `gen_screenshots.py --check`, `test.js` and `test-screenshots.py`.
