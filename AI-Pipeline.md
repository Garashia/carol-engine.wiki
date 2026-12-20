## Gemini → ChatGPT → Claude を手動で一巡する

ここでは「結晶を1個追加し、二重取得が起きないか調べる」という仕事を3人分、自分で順番に試します。`--manual` では Carol は外部 AI を起動しません。AI を使う手順はページの最後にあります。

| 順番 | 標準の担当 | この実習で残すもの |
| --- | --- | --- |
| 1　Gemini | 配置と見た目 | 結晶を追加したシーンと変更点 |
| 2　ChatGPT | ゲーム処理 | 取得処理の確認結果。必要に応じて修正 |
| 3　Claude | 独立レビュー | 再現手順、観察結果、未確認事項。初回はゲームを編集できません |

### 1　開始地点を作る

`./carol new` で作った新しいフォルダでは、最初に以下を実行します。Git のユーザー名とメールアドレスを設定しておいてください。すでにコミットがあるプロジェクトでは初期化を省きます。

```sh
git init -b main
git add .gitignore Makefile README.md src docs examples tests web
git commit -m "Start Moon Run"
```

`git status --short` が空で、`.carol/` が Git の管理外になっている状態で始めます。以下のコマンドは、すべて **元のプロジェクト直下** で実行します。

### 2　役割を決め、実際に渡す指示を読む

```sh
./carol ai role gemini '足場の上に結晶を1個配置する'
./carol ai role chatgpt '結晶の重複取得を防ぐ処理を確認し、必要なら直す'
./carol ai role claude '取得、落下、リスタート時の挙動を独立に検証する'
./carol ai scope gemini web/scene.json
./carol ai scope chatgpt web/game.js web/engine.js
task='結晶を1個増やし、1個につき1回だけ加点する'
./carol ai plan "$task"
./carol ai project claude "$task"
./carol ai run "$task" --manual
./carol ai status
```

`plan` で全体の役割を、`project` で特定の担当に渡す初回の指示を確認できます。役割や編集範囲はジョブ開始時に固定されます。

### 3　1工程ずつ引き渡す

`ai status` の **worktree** を開きます。ここが今回の担当の作業場所です。**checkout** は Carol がコミットを組み立てる場所なので、そのままにします。

1. **Gemini 役**　`worktree/web/scene.json` で既存の `shard` を複製し、重複しない ID と新しい座標を指定します。`worktree` 直下の `REPORT.md` に変更点と未確認事項を書きます。
2. 下の3コマンドを実行します。新しい `worktree` に変更済みのシーンがあることを確認します。
3. **ChatGPT 役**　取得済みの結晶が再び加点される経路を調べます。修正不要なら、その根拠だけを新しい `REPORT.md` に書いて同じ3コマンドを実行します。
4. **Claude 役**　先行報告を見ずに確認します。ゲームには手を加えず、最後の `REPORT.md` に結果を書き、`./carol ai resume --manual` と `./carol ai status` を実行します。完了後は `ai prompt` は不要です。

```sh
./carol ai resume --manual
./carol ai status
./carol ai prompt
```

**報告の例**　1件 16 KiB 以内で、実際に確認したことだけを記録します。

```text
変更　新しい結晶の ID と座標を記入
確認　実行した操作、期待した結果、観察した結果を記入
未確認　例として、タッチ操作での再現は未確認
```

`phase` が `done` なら専用ブランチに3コミットが残ります。元のブランチへの取り込みは手動です。下の `1234` は `status` の実際のジョブ ID に置き換えます。

```sh
git diff --stat carol/ai-1234~3..carol/ai-1234
git diff carol/ai-1234~3..carol/ai-1234 -- web/
```

### 外部 AI に任せる場合

別のジョブで、認証済みの Antigravity CLI（Gemini を選択）、Codex CLI、Claude Code を使います。`./carol doctor` で実行ファイルの場所を確認できます。従来の Gemini CLI は `export CAROL_GEMINI_CLI=gemini` で選べます。

```sh
./carol ai run '結晶の取得時に短い光の演出を加える' --live --revise
```

- `--live` は外部サービスに指示やコードを送信でき、利用枠や料金が発生し得ます。通常は3回の呼び出しです。
- `--revise` は Claude が初回報告を残した後、別の作業場所で修正する工程を1回追加します。コミット数は3件です。
- `--push` を付けると各工程のコード、報告、親コミットを `origin` に送ります。公開リポジトリでは報告も読めるようになります。ゲームの配信は [ゲームを公開する](https://github.com/Garashia/carol-engine/wiki/Publishing) を参照してください。

[実行条件、失敗時の再開、マージ手順](https://github.com/Garashia/carol-engine/blob/main/docs/pipeline.md)

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki)　·　[次へ　履歴を選んで渡す](https://github.com/Garashia/carol-engine/wiki/AI-Memory)