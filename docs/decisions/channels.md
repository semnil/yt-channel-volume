# Channel decisions

> 日本語版: [channels.ja.md](channels.ja.md)

The current rules about what a saved channel is, how a channel is identified and how a video's type is decided. Every design rule of the extension is in [design.md](../design.md), "Key design decisions".

## A deleted channel is an unconfigured channel

- Deleting a channel from Saved Channels removes its gains and its own Auto flags, so the channel is from then on one with nothing configured. Where "Auto-apply LUFS for all channels" is on for the type, the next video of that channel follows the default, Auto applies and stores its gain, and the row comes back to the list. This is the intended behaviour, not a defect. What a tab on the deleted channel plays is in [gain-change-and-save.md](../gain-change-and-save.md), "Options page: deleting a row and clearing all".
- The row comes back because Auto stores the gain it applies in the channel's own entry, which is the entry the list draws.

## The channel is identified by its UC id alone

- `detectChannel()` returns an id in the UC form or nothing, and a `/@handle` link on the page is not taken as an identifier.
- An `@handle` entry is not moved to a UC entry on the shape of the ids alone. The one way an `@handle` entry becomes a UC entry is the adoption of an orphan `@handle` entry whose name matches the bridge's `author`.
- The details are in [design.md](../design.md), "One channel ID form", "Channel ID formats" and "Storage migration".

## The video type comes from isLiveContent alone

- The type is `isLiveContent ? 'live' : 'video'`, and whether the response carries a `loudnessDb` takes no part in it.
- A premiere is `isLiveContent=false` and is a video. A live archive is `isLiveContent=true` and is live, whether or not it carries a `loudnessDb`.
- The rule is also in [design.md](../design.md), "Saved per channel × type".
