# Loudness decisions

> 日本語版: [loudness.ja.md](loudness.ja.md)

The current rules about the loudness the extension shows for live streams and their archives, and about how Auto follows a stream on air. The rules are also in [design.md](../design.md), "The level of the rendition the player plays" and "A live stream's own level". Which rendition's level is taken, and what a stored gain is held against, are in [rendition-loudness.md](rendition-loudness.md).

## A loudness shown for a live archive is the value YouTube computed

- The level the extension shows for a live stream or an archive is one YouTube has computed for the audio, not a provisional or a stray value, and showing it is not a defect.
- For a video or an archive the extension takes a level from the player's volume line only where the line names `cont.`. A stream on air names no `cont.`, so no level is taken from it there; what a stream on air plays is in "The live follow stays whether or not the player names a live level" below.
- The player names `cont.` only for audio whose loudness YouTube has computed, which the response then carries as `loudnessDb`, or as the `perceptualLoudnessDb` and `loudnessTargetLkfs` that stand in for it ([design.md](../design.md), "`perceptualLoudnessDb` is read as an absolute level").
- The `playing` answer and the Loudness in the popup are not stopped on `isLiveContent`. A processed archive is `isLiveContent=true` as well, and its Loudness, Auto's gain and Auto's save work as for a video.

## Auto follows a stream on air every second

- With Auto on, a stream on air is asked for its level every second, and the gain played is the one the level asks for, up or down at once.
- That nothing slows Auto's follow is a rule for every extension that takes the shared files, written in [channel-volume-core](https://github.com/semnil/channel-volume-core), `docs/decisions/auto.md`.

## The live follow stays whether or not the player names a live level

- On a stream on air the player's volume line does not always name `live.`. The code looks for a level either way: the bridge reads the level, Auto asks for it every second on a stream on air, and the live save is in place, so a level the line names is followed (one at or below `LEVEL_FLOOR_LKFS` counts as none: [design.md](../design.md), "A live stream's own level").
- With no level named, the saved gain plays ([design.md](../design.md), "A live stream's own level").
- The asking goes on while no level is named: the 1 s follow of `content.js` and the 250 ms looks of `page-bridge.js`.
- The documents say what the extension does where a level is named and where none is, and do not say which of the two holds now.
