# Documentation decisions

> English: [documentation.md](documentation.md)

このリポジトリの文書の言語と名前について、今の規則を書く。ほかの決まりごとは `AGENTS.md` の「Conventions」にある。

## Exceptions to the English and Japanese pairs

- [design.md](../design.md) の「Showing an invalidated context」は、`reloadPageNeeded` の日本語の文言を引用している (`(ja: 「…」)`)。この引用は日本語のままにする。
- `PRIVACY_POLICY_JA.md` は今の名前のままにし、ほかの対が使う `<name>.ja.md` の形に改名しない。
- `tools/mutation/equivalents.md` には日本語版が無い。これは共有の掃引 (ソースの 1 か所を壊した版を作り、テストが落ちるかを見る道具) を取る拡張機能の全体の規則で、[channel-volume-core](https://github.com/semnil/channel-volume-core) の `docs/decisions/documentation.md` に書いてある。
