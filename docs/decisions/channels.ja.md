# Channel decisions

> English: [channels.md](channels.md)

保存済みのチャンネルの意味、チャンネルの見分け方、動画の種別の決め方について、今の規則を書く。拡張機能の設計の規則の全部は [design.ja.md](../design.ja.md) の「Key design decisions」にある。

## A deleted channel is an unconfigured channel

- Saved Channels からチャンネルを削除すると、そのチャンネルのゲインと個別の Auto のフラグが消える。それ以降、そのチャンネルは何も設定していないチャンネルと同じになる。その種別で「全チャンネルのLUFS自動適用」が ON なら、そのチャンネルはその既定値に従い、Auto がゲインをもう一度保存すると、行が一覧に戻る。これは仕様どおりの動きで、不具合ではない。削除したチャンネルを開いているタブが何を再生するかは、[gain-change-and-save.ja.md](../gain-change-and-save.ja.md) の「設定画面: 行の削除と全削除」にある。
- 行が戻るのは、Auto が適用したゲインを、そのチャンネル自身のエントリー (一覧が描くエントリー) に保存するため。

## The channel is identified by its UC id alone

- `detectChannel()` は UC の形の ID だけを返し、無ければ何も返さない。ページの `/@handle` のリンクは、チャンネルを見分ける値として使わない。
- ID の形だけを見て、`@handle` のエントリーを UC のエントリーへ移すことはしない。`@handle` のエントリーが UC のエントリーになる道は 1 つだけで、名前が bridge の `author` と一致する、行き先の無い `@handle` のエントリーの取り込みがそれにあたる。
- 詳しくは [design.ja.md](../design.ja.md) の「One channel ID form」「Channel ID formats」「Storage migration」にある。

## The video type comes from isLiveContent alone

- 種別は `isLiveContent ? 'live' : 'video'` で決め、応答に `loudnessDb` があるかどうかは使わない。
- プレミア公開は `isLiveContent=false` で、動画として扱う。配信のアーカイブは `isLiveContent=true` で、`loudnessDb` があってもなくても live として扱う。
- この規則は [design.ja.md](../design.ja.md) の「Saved per channel × type」にもある。
