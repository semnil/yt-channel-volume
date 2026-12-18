# Rendition loudness decisions

> 日本語版: [rendition-loudness.ja.md](rendition-loudness.ja.md)

The current rules about which audio rendition's level the extension takes as the Loudness, and what a stored gain is held against. The rules are also in [design.md](../design.md), "The level of the rendition the player plays" and "A stored gain is held against the base rendition".

## The level comes from the rendition playing

- Six points:
  1. The Loudness is the `cont.` level of the player's stats-for-nerds volume line. Where the line cannot be read, the answer falls back to the response, with Stable Volume (DRC) taken from the player's setting, then from the player's entry in localStorage, and as on where neither answers.
  2. A stream on air is handled at the level before Stable Volume: a stored gain plays there as it is. A stream on air has neither a `loudnessDb` nor a Stable Volume rendition.
  3. A channel and type has one stored gain, held against the plain rendition and carried to the rendition playing by a ratio. It does not have one gain for each rendition.
  4. A gain stored without the mark is not carried over. It plays as it was stored.
  5. A manual gain saved on a stream on air, where the plain rendition's level is not known, is stored without the mark. A gain chosen on air therefore plays as it is on the archive as well, with Stable Volume on or off.
  6. The player names its level rounded to 0.1 dB. Where the renditions whose level rounds to the one named all carry one `loudnessDb`, that `loudnessDb` is taken in place of the rounded level; where they differ, the level the player names stands.
- A gain is held to 0–6 before it is sent to be stored, and the worker takes 0–6 only.

## A gain saved on air keeps playing as it is on the archive

- A manual gain saved on a stream on air plays as it is on the archive (point 5 above).
- How close a stream's level on air is to its archive's level before Stable Volume is not known, and it changes from one broadcast to the next. The extension does not adjust the gain for the difference, so an archive can play louder or quieter than the stream did at the same gain.
