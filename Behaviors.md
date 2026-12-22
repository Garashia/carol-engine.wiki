[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/behaviors.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/behaviors.md)

## ランタンを通るとジャンプが高くなる

Carol 0.4.0 では、仕掛けを動かす物体に、いつ、どの対象に、何が起きるかを書きます。実行中に AI を呼び出す必要はありません。

### エディターから試す

1. `./carol serve` で起動し、**Scene** で `camp` を検索して **Waystone** を選びます。
2. **Inspector → On activate → Add action** で **Jump** を追加します。標準の対象は `fox`、値は `460` です。
3. **Score ≥** を `4` にすると、結晶を4個以上持ってランタンを通ったときだけジャンプ力が上がります。
4. **Play** で前後の高さを比べます。**Esc** で戻り、残したい変更は **Save** で保存します。

### 端末から試す

下の例では最初のコマンドで現在のルールを読み、次のコマンドで既存の演出をジャンプの仕掛けに置き換えます。エディターを開いているときは、先に未保存の作業を保存し、実行後に再読み込みしてください。

```sh
./carol scene get camp
./carol scene on camp activate '[{"target":"fox","jump":460,"minScore":4}]'
./carol check
```

標準の青い光と音に戻す場合は、次を実行します。

```sh
./carol scene on camp activate '[{"burst":"#74c5ff"},{"tone":990,"minScore":4}]'
```

### 結晶をスイッチにして門を出す

`gate` を最初は無効にして、`shard8` 取得時に有効にします。条件は8番の結晶に触れることです。取得した合計数は問いません。

```sh
./carol scene patch '[{"id":"gate","enabled":false},{"id":"shard8","on":{"collect":[{"target":"gate","enabled":true},{"target":"gate","burst":"#ffe278"}]}}]'
./carol playtest win
```

`scene patch` の末尾に `--dry-run` を付けると保存前に結果を確認できます。変更できない項目が1つでもあれば全件を取り消します。`playtest` は Node.js 22 以降で動きます。

| きっかけ | イベント名 |
| --- | --- |
| 結晶を取る、ランタンに触れる | `collect`、`activate` |
| 足場に着地する、トゲに当たる | `land`、`hit` |
| プレイヤーが復帰する、門に入る | `respawn`、`enter` |

1イベントにつき1～8個のアクションを順番に実行します。`burst` は粒子、`tone` は音、`enabled` は表示と衝突、`speed` と `jump` はプレイヤーの動きを変えます。

[全アクションと数値範囲](https://github.com/Garashia/carol-engine/blob/main/docs/ja/behaviors.md)　·　[htmx から取り入れた考え方](https://github.com/Garashia/carol-engine/blob/main/docs/ja/design.md)　·　[プレイテスト](https://github.com/Garashia/carol-engine/wiki/Playtest)　·　[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)