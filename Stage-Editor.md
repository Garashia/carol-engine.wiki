[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/editor.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/editor.md)

## 最初の実験　同じ助走で、どこまで届く？

標準ステージ **Ember Vale** の同じ足場から、右を押しながらジャンプします。最初は速度だけ、次はジャンプ力だけを変えると、どの調整が効いたのかを見分けられます。

| 試行 | speed | jump | 観察するもの |
| --- | ---: | ---: | --- |
| 初期状態 | 176 | 370 | 踏み切った場所と着地した場所 |
| 走る速さを変更 | 220 | 370 | 同じ助走での着地点と止まりやすさ |
| ジャンプ力も変更 | 220 | 395 | 頭が届く高さと、足場に着地するまでの時間 |

### 1　画面から変える

1. `./carol serve` で起動し、ブラウザで **Play**。一度跳んだら **Esc** で編集に戻ります。
2. 左の **Scene** で **Snow Fox** を選びます。右の **Inspector → Movement → Speed** に `220` と入力し、Enter で確定します。
3. **Play** で同じ場所から跳びます。再生中に編集するとゲームがリセットされるため、調整のたびに **Esc** で戻ります。

### 2　Workspace で実験する

**Workspace** に次の行を貼り、範囲選択して **Do it**、または **Ctrl / ⌘ + Enter**。選択しない場合はカーソルのある1行だけが実行されます。

```text
fox speed: 220.
fox jump: 395.
fox inspect.
game play.
```

`fox` はシーンに登録された ID です。現在選択中の物体には `it inspect.` を送れます。結果は **Transcript** に出ます。**System Browser** でエンジンのクラスとメソッドを読めます。Workspace では決められたメッセージだけを実行できます。

**Esc → Save** で `web/scene.json` に保存します。**Open game** で保存済みのステージを再確認しましょう。

### 3　ターミナルで同じ結果を作る

以下は独立した操作例です。ブラウザ側に未保存の編集があれば先に保存します。

```sh
./carol scene get fox
./carol scene set fox speed 220
./carol scene set fox jump 395
./carol scene get fox
./carol check
```

`scene set` は直接ファイルを更新します。最後の取得で `speed` が 220、`jump` が 395、検査結果が `Project OK` になれば成功です。開いているエディターを再読み込みしてください。

初期の2項目だけ戻すには次を実行します。

```sh
./carol scene set fox speed 176
./carol scene set fox jump 370
```

### 4　足場を作って着地点を試す

**Scene → ＋ → Platform** で足場を追加。**G** で 16 px のグリッドに合わせ、**H** でカメラを動かし、**V** で選択に戻ります。左上が原点で、右が X の正方向、下が Y の正方向です。高さ 32 のキツネを上端 Y = 270 の床に立たせる場合、キツネの Y は 238 です。

**保存競合が出たら**、プロジェクト名のメニューで **Export scene.json** を選んで編集内容を退避します。再読み込みして差を確認し、必要な変更を反映します。シーン検査に通っても、足場に届くかはプレイで確かめてください。

[操作とショートカット](https://github.com/Garashia/carol-engine/blob/main/docs/ja/editor.md)　·　[最小シーンの JSON とゲームコード](https://github.com/Garashia/carol-engine/blob/main/docs/ja/runtime.md)

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)　·　[次へ　3つのAIに仕事を渡す](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline)