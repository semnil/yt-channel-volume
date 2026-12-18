# Loudness decisions

> English: [loudness.md](loudness.md)

ライブ配信とそのアーカイブで拡張機能が表示する loudness (音の大きさの値) と、配信中の配信への Auto の追従について、今の規則を書く。この規則は [design.ja.md](../design.ja.md) の「The level of the rendition the player plays」と「A live stream's own level」にもある。どの音声 (rendition) の値を取るかと、保存したゲインの基準は、[rendition-loudness.ja.md](rendition-loudness.ja.md) にある。

## A loudness shown for a live archive is the value YouTube computed

- ライブ配信やアーカイブで拡張機能が表示する値は、YouTube がその音声について計算した値で、暫定の値でも紛れ込んだ値でもない。表示することは不具合ではない。
- 動画とアーカイブで、拡張機能がプレーヤーの音量の行から値を取るのは、その行に `cont.` があるときだけ。配信中の配信の行には `cont.` が無いので、そこから値は取らない。配信中の配信が何で再生されるかは、下の「The live follow stays whether or not the player names a live level」にある。
- プレーヤーが `cont.` を出すのは、YouTube が loudness を計算し終えた音声だけ。そのとき応答に `loudnessDb` か、その代わりになる `perceptualLoudnessDb` と `loudnessTargetLkfs` ([design.ja.md](../design.ja.md) の「`perceptualLoudnessDb` is read as an absolute level」) がある。
- `playing` の答えと popup の Loudness は、`isLiveContent` を見て止めることはしない。処理が済んだアーカイブも `isLiveContent=true` で、その Loudness と、Auto のゲインと保存は、動画と同じに働く。

## Auto follows a stream on air every second

- Auto が ON のとき、配信中の配信には 1 秒ごとに値を問い合わせ、その値が求めるゲインを、上げるときも下げるときもすぐに再生する。
- Auto の追従を遅らせる仕組みを置かないことは、共有ファイルを取る拡張機能の全体の規則で、[channel-volume-core](https://github.com/semnil/channel-volume-core) の `docs/decisions/auto.md` に書いてある。

## The live follow stays whether or not the player names a live level

- 配信中の配信で、プレーヤーの音量の行はいつも `live.` を出すとは限らない。コードは、どちらの場合も値を探す。bridge は値を読み、Auto は配信中の配信に 1 秒ごとに値を問い合わせ、ライブの保存の判定もあるので、行が値を出せば追従する (`LEVEL_FLOOR_LKFS` 以下の値は、無いものとして数える。[design.ja.md](../design.ja.md) の「A live stream's own level」)。
- 値が出ないときは、保存済みのゲインで再生する ([design.ja.md](../design.ja.md) の「A live stream's own level」)。
- 値が出ない間も、問い合わせは続く (`content.js` の 1 秒ごとの追従と、`page-bridge.js` の 250 ms ごとの確認)。
- 文書は、値が出るときと出ないときに拡張機能が何をするかを書き、今がどちらであるかは書かない。
