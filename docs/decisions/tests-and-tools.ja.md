# Test and tool decisions

> English: [tests-and-tools.md](tests-and-tools.md)

このリポジトリのテストの道具について、今の規則を書く。

## bail.mjs's signal path

- `tools/mutation/bail.mjs` は共有ファイル。このファイルとそのテストは、シグナルを受けたときの動きも含めて、[channel-volume-core](https://github.com/semnil/channel-volume-core) で変更する (`AGENTS.md` の「Shared files」)。

## The screenshot check

- スクリーンショットは `docs/screenshots/` で追跡し、リポジトリに入れた書体 (`tools/fonts/`) で描く。`test.js` と、CI で走る `gen_screenshots.py --check` が、画像を生成器が描くものに合わせて保つ。
- 何を画像に数えるかは、`gen_screenshots.py --check`・`test.js`・`test-screenshots.py` で 1 つの規則にしている。
