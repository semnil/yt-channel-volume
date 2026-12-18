# Extension context decisions

> English: [extension-context.md](extension-context.md)

拡張機能の再読み込みで `chrome.runtime` から切り離された content script (ページに差し込まれて動くスクリプト) について、今の規則を書く。この規則は [design.ja.md](../design.ja.md) の「Showing an invalidated context」にもある。

## An invalidated context is shown, not detected

- popup からタブへのメッセージが拒否されたとき、popup は「チャンネル未検出」の代わりに `reloadPageNeeded` (「拡張機能と接続できません。ページを再読み込みしてください (F5)」) を表示する。
- `content.js` は、`chrome.*` を使う直前にコンテキストを確かめる (`isContextValid()`) だけで、自分が切り離されたことをタイマーで調べにいかない。Chrome は content script にそのためのイベントを渡さないので、`content.js` は、次に `chrome.*` を使うまで切り離されたことに気付かない。
- `content.js` を切り離すのは、この拡張機能自身の再読み込み。別の拡張機能を再読み込みしても、切り離されない。
- この状態のタブは、再読み込みの前に適用したゲインで鳴り続け、その表示も残る。音声の経路とオーバーレイは `chrome.*` に頼らないため。この状態の見分け方は [design.ja.md](../design.ja.md) の「Showing an invalidated context」にある。
