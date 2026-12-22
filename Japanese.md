[English](https://github.com/Garashia/carol-engine/wiki) · **日本語**

[日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/README.md) · [入門編](https://github.com/Garashia/carol-engine/blob/main/docs/ja/getting-started.md) · [CLI リファレンス](https://github.com/Garashia/carol-engine/blob/main/docs/ja/cli.md)

## Carol Engine 日本語ガイド

白いキツネで最初の穴を飛び越えてみましょう。次に、同じ場所で走る速さを変えてみてください。Carol では、画面の **Inspector**、Smalltalk 風の **Workspace**、ターミナルのどこからでも同じシーンを編集できます。

![Ember Vale のプレイ画面。夕暮れの森を白いキツネが走る](https://github.com/Garashia/carol-engine/blob/main/docs/ember-vale.png?raw=true)

**対象は Carol 0.4.0** です。C++17 の開発ツールとブラウザの Canvas 2D で、横スクロールゲームを作ります。サンプルの編集とプレイには AI の契約も npm も不要です。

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

## 物体に仕掛けを付ける

ランタンを通るとキツネが高く跳べるようにしてみましょう。**Scene** でランタン（`camp`）を選び、**Inspector → On activate → Add action** から **Jump** を追加します。対象は `fox`、値は `460` にします。

「いつ」「どの物体に」「何をするか」を、きっかけになるランタンにまとめて書けます。プレイ中はブラウザの中で動きます。

[仕掛けの作り方を画面とコマンドで試す](https://github.com/Garashia/carol-engine/wiki/Behaviors)　·　[設計の考え方と調査資料](https://github.com/Garashia/carol-engine/blob/main/docs/ja/design.md)

## AI と一緒に作るときは

[ローカル LLM とクラウド API](https://github.com/Garashia/carol-engine/wiki/Providers)、コーディング用 CLI を組み合わせられます。役割と順番は未定で始まり、`--stages 1` で1モデルだけでも完結します。1工程ずつ自分で指名するか、最初の AI に分担案を頼みます。**AI Pipeline** で候補を選ぶと、編集と独立レビューの指名例をコピーできます。

```sh
./carol ai plan '落下しても結晶を保持する'
./carol playtest checkpoint --json
```

上の2行は外部 AI を呼び出しません。1行目で未割り当ての状態を確認し、2行目でランタンからの復帰を検証します。プレイテストには Node.js 22 以降が必要です。

## 次に何を作りますか？

| やりたいこと | 試せること |
| --- | --- |
| [キツネの動きを変える](https://github.com/Garashia/carol-engine/wiki/Stage-Editor) | 速度を 176 から 220 に変え、ジャンプの違いを比べる |
| [物体に仕掛けを付ける](https://github.com/Garashia/carol-engine/wiki/Behaviors) | 特定の結晶を拾うと門が現れるようにする |
| [プレイテストを実行する](https://github.com/Garashia/carol-engine/wiki/Playtest) | 落下とゴールを再現して、結晶数や死亡回数を確認する |
| [ローカル LLM と API をつなぐ](https://github.com/Garashia/carol-engine/wiki/Providers) | Ollama や LM Studio、GPT・Gemini・Claude の API を登録する |
| [担当を決める・交代する](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) | 実行結果を見てから次の仕事を決める。最初の AI に相談する |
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

Git 履歴と AI の作業記録は複製されません。AI を使う場合は [分担ガイドの最初の手順](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) に沿って初期コミットを作ります。

[ソースコード](https://github.com/Garashia/carol-engine)　·　[Canvas 2D API](https://github.com/Garashia/carol-engine/blob/main/docs/ja/runtime.md)　·　[不具合を報告する](https://github.com/Garashia/carol-engine/issues)