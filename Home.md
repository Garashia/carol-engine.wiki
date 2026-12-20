## Carol Engine 日本語ガイド

白いキツネで最初の穴を飛び越えてみましょう。次に、同じ場所で走る速さを変えてみてください。Carol では、画面の **Inspector**、Smalltalk 風の **Workspace**、ターミナルのどこからでも同じシーンを編集できます。

![Ember Vale のプレイ画面。夕暮れの森を白いキツネが走る](https://github.com/Garashia/carol-engine/blob/main/docs/ember-vale.png?raw=true)

**対象は Carol 0.2.0** です。C++17 の開発ツールとブラウザの Canvas 2D で、横スクロールゲームを作ります。サンプルの編集とプレイには AI の契約も npm も不要です。

## まず遊ぶ

Linux、macOS、Windows の WSL2 で、Git、C++17 対応コンパイラ、GNU Make を用意します。以下はターミナルで実行します。

```sh
git clone https://github.com/Garashia/carol-engine.git
cd carol-engine
make -j4
./carol check
./carol serve
```

1. `Project OK` が出たら、サーバーを起動したままブラウザで **http://127.0.0.1:4173/** を開きます。
2. **Play** を押して、**← →** で移動、**Space** でジャンプ。右端に光る門がゴールです。結晶は全8個。全部集めずにゴールすることもできます。
3. ランタンに触れてから穴に落ちてみましょう。結晶を持ったままランタンから再開できます。**Esc** で編集に戻ります。

終了はターミナルで **Ctrl+C**。ポートが使用中なら `./carol serve 5173` で起動し、表示された URL を開きます。

## 次に何を作りますか？

| やりたいこと | 試せること |
| --- | --- |
| [キツネの動きを変える](https://github.com/Garashia/carol-engine/wiki/Stage-Editor) | 速度を 176 から 220 に変え、ジャンプの違いを比べる |
| [3つのAIに仕事を渡す](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) | Gemini → ChatGPT → Claude を外部送信なしで一巡させる |
| [履歴を選んで渡す](https://github.com/Garashia/carol-engine/wiki/AI-Memory) | 失敗例を実装担当だけに伝え、レビューを独立させる |
| [5言語の拡張を試す](https://github.com/Garashia/carol-engine/wiki/Extensions) | C++・Rust・Lua で動きを変え、Python・Go で制作を補助する |
| [ゲームを公開する](https://github.com/Garashia/carol-engine/wiki/Publishing) | 単体 HTML で渡すか、GitHub Pages で配信する |

## 自分のゲームを始める

元のサンプルを残すには、編集を始める前にプロジェクト直下で次を実行します。すでに編集した場合は、その時点のシーンが複製されます。

```sh
./carol new ../moon-run
cd ../moon-run
make -j4
./carol serve
```

Git 履歴と AI の作業記録は複製されません。AI を使う場合の初期コミットは [3つのAIに仕事を渡す](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) で行います。

[ソースコード](https://github.com/Garashia/carol-engine)　·　[Canvas 2D API](https://github.com/Garashia/carol-engine/blob/main/docs/runtime.md)　·　[不具合を報告する](https://github.com/Garashia/carol-engine/issues)