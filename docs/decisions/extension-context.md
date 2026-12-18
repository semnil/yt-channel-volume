# Extension context decisions

> 日本語版: [extension-context.ja.md](extension-context.ja.md)

The current rules about a content script that an extension reload has cut off from `chrome.runtime`. The rule is also in [design.md](../design.md), "Showing an invalidated context".

## An invalidated context is shown, not detected

- Where the popup's message to the tab is rejected, the popup shows `reloadPageNeeded` ("Can't reach the extension. Please reload this page (F5).") in place of "Channel not detected".
- `content.js` looks at its context (`isContextValid()`) where it is about to use `chrome.*`, and does nothing on a timer to find out that it has been cut off. Chrome gives a content script no event for it, so `content.js` does not notice the cut-off until it next uses `chrome.*`.
- The reload that cuts `content.js` off is this extension's own. Reloading another extension leaves it attached.
- A tab in this state keeps playing and showing the gain applied before the reload, because the audio chain and the overlay do not depend on `chrome.*`. How to tell this state apart is in [design.md](../design.md), "Showing an invalidated context".
