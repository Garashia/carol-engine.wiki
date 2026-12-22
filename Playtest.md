[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/playtest.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/playtest.md)

## 落下とゴールをコマンドで再現する

白いキツネが結晶を4個集めた直後に落ちたとき、復帰後も4個持っているでしょうか。Carol 0.3.0 の `playtest` では、付属ゲーム **Ember Vale** に同じタイミングで移動とジャンプの入力を送り、結果を確認できます。

### まず2つのシナリオを試す

Node.js 22 以降を用意して、プロジェクト直下で実行します。ブラウザーと AI は起動しません。

```sh
./carol playtest --list
./carol playtest
```

| シナリオ | 合格条件 | 標準シーンでの実行例 |
| --- | --- | --- |
| `checkpoint` | ランタン通過後に1回落ち、`camp` で結晶4個を保持して再開 | 216フレーム、ジャンプ2回 |
| `win` | 一度も死亡せずに結晶8個すべてを集め、ゴールする | 497フレーム、ジャンプ8回 |

特定のシナリオだけを調べる場合は名前を指定します。

```sh
./carol playtest checkpoint --json
```

`passed` が `false` なら、`results` 内の `expected` と `actual` を見比べます。落下前の `scoreBeforeFall` がすでに3なら、まず拾えなかった結晶と移動経路を調べます。落下前が4で復帰後の `score` だけ減っている場合は、復帰処理を調べます。

### AI の担当を交代する前に試す

`./carol ai status` の `checkout` が `.carol/ai-1234` だった場合の例です。実際のパスに置き換えてください。

**シーンだけを試す**　元のプロジェクトのゲームコードで、確定済みのシーンを読み込みます。

```sh
./carol playtest checkpoint --scene .carol/ai-1234/web/scene.json --json
```

**変更したコードも試す**　下の1行目で先に差分を確認します。実行してよいコードだと確認できたら、2行目でその作業ツリーのゲームとテストを実行します。

```sh
git diff HEAD carol/ai-1234 -- web/
(cd .carol/ai-1234 && ../../carol playtest --json)
```

結果を確認したら [次の担当を指名する](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) か、`--pause` で止めた工程を再開します。テスト結果だけで自動的に担当が変わることはありません。

### 判定の範囲

- 終了コードは成功が `0`、期待値との不一致が `1`、引数やシーンの読み込みエラーが `2` です。
- 入力は標準ステージ用です。足場や結晶を動かすと、遊べるシーンでも失敗する場合があります。ジャンプ位置と期待値は [tests/playtest.mjs](https://github.com/Garashia/carol-engine/blob/main/tests/playtest.mjs) で調整します。
- 実際の描画、音、プラグイン、端末の操作感は検証しません。`./carol serve` を起動し、[エディター](https://github.com/Garashia/carol-engine/wiki/Stage-Editor) の **Play** で確認してください。

[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)　·　[プレイテストの仕様](https://github.com/Garashia/carol-engine/blob/main/docs/ja/playtest.md)　·　[AI の分担と交代](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline)