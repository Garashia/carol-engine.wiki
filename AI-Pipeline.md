## 仕事を見てから次の担当を決める

Carol 0.3.0 の新しいジョブでは、Gemini・ChatGPT・Claude の役割も順番も未定です。3者が各1工程を担当します。全員が編集でき、誰からでも独立レビューを始められます。0.2 で開始済みのジョブは元の分担を引き継ぎます。

| 決め方 | 使うコマンド |
| --- | --- |
| 結果を見て1工程ずつ指名する | `ai run` の後に `ai assign` |
| 最初の AI に分担案を頼む | `--lead` を付けて開始し、`ai proposal` で確認 |
| 決まっている工程だけ並べる | `--step AI名 editまたはreview '作業内容'` を1〜3回指定 |

### 1　開始地点を作る

`./carol new` で作った新しいフォルダでは、最初に以下を実行します。Git のユーザー名とメールアドレスを設定しておいてください。すでにコミットがあるプロジェクトでは初期化を省きます。

```sh
git init -b main
git add .gitignore Makefile README.md src docs examples tests web
git commit -m "Start Moon Run"
```

`git status --short` が空で、`.carol/` が Git の管理外になっている状態で始めます。以下のコマンドは、すべて **元のプロジェクト直下** で実行します。

### 2　最初の1工程を選ぶ

ここでは、手動で「ランタンから復帰しても結晶が残るか」を検証します。`--manual` なら外部 AI を呼び出さずに試せます。

```sh
./carol ai run '落下しても取得済みの結晶を保持する' --manual
./carol ai status
```

`phase` が `unassigned` なら指名待ちです。今回は Claude に先に検証を頼む例です。`review` ではゲームを変更できません。編集も任せるなら `edit` を選びます。

```sh
./carol ai assign claude review 'ランタン通過前後で結晶数を記録する'
./carol ai prompt
./carol ai status
./carol playtest checkpoint --json
```

プレイテストには Node.js 22 以降が必要です。標準の Ember Vale では、落下直前の `scoreBeforeFall` と復帰後の `score` がどちらも 4 なら結晶が残っています。結果の読み方は [プレイテストの仕様](https://github.com/Garashia/carol-engine/blob/main/docs/playtest.md) を参照してください。

### 3　結果を報告し、次の仕事を決める

`ai status` の **worktree** が担当者の作業場所です。直下に **REPORT.md** を作り、変更点、実際に試した操作と結果、未確認事項を16 KiB以内で書きます。**checkout** は Carol がコミットを管理する場所なので直接編集しません。

```sh
./carol ai resume --manual
./carol ai status
```

次の指名は結果を読んでから決めます。例えば以下のどちらか1つを実行します。

- 結晶が消えた場合は `./carol ai assign gemini edit '復帰時に結晶数がリセットされる原因を調べて直す'`
- 結晶が残った場合は `./carol ai assign chatgpt review '最初から遊び直した場合に取得数がゼロに戻るか調べる'`

新しい `worktree` を確認し、作業・報告・再開を繰り返します。3工程目は残る1者に内容を指定します。先行する担当の報告は自動で渡りません。[必要な履歴だけ渡す](https://github.com/Garashia/carol-engine/wiki/AI-Memory) ことができます。

**途中で気が変わったら**　`manual` や `failed` で停止中に `ai assign` で指名し直せます。前の作業場所は残り、新担当は最後に確定したゲームから始めます。完了済みの担当は再指名できません。

`phase` が `done` なら専用ブランチに3コミットが残ります。元のブランチへの取り込みは手動です。下の `1234` は `status` の実際のジョブ ID に置き換えます。

```sh
git diff --stat carol/ai-1234~3..carol/ai-1234
git diff carol/ai-1234~3..carol/ai-1234 -- web/
```

### 最初の AI に相談する場合

ここからは別ジョブの例です。`--live` は外部サービスに指示やコードを送り、利用枠の消費や課金につながることがあります。認証済みの Antigravity CLI（Gemini）、Codex CLI（ChatGPT）、Claude Code を使います。`./carol doctor` で場所を確認できます。従来の Gemini CLI は `export CAROL_GEMINI_CLI=gemini` で選べます。

```sh
./carol ai run '最後の結晶を拾ったときに門を光らせる' --lead gemini --live --pause
./carol ai proposal
```

計画担当はゲームと共有情報を読み、`PLAN.txt` に1〜3工程を提案します。計画は実作業の3工程に含めません。計画を立てた AI 自身も作業できます。`proposed` で一度停止します。

- **採用**　`./carol ai approve` で最初の担当の作業場所を準備します。
- **変更**　`./carol ai assign chatgpt edit 'まず門の発光だけを作る'` のように指名すると案を破棄します。

どちらも準備までです。`./carol ai prompt` を読んでから `./carol ai resume --live` で開始します。

- `--pause` は事前に次の担当が決まっていても工程間で止めます。
- `--revise` は各レビューの初回報告を保存した後で、同じ AI に修正を任せます。
- `ai role` で保存した役割は `@saved` を指定したときだけ使用します。メモと編集範囲はジョブ開始時に固定されます。
- `--push` を付けると各工程のコード、報告、親コミットを `origin` に送ります。公開リポジトリでは報告も読めるようになります。ゲームの配信は [ゲームを公開する](https://github.com/Garashia/carol-engine/wiki/Publishing) を参照してください。

[実行条件、失敗時の再開、マージ手順](https://github.com/Garashia/carol-engine/blob/main/docs/pipeline.md)

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki)　·　[次へ　履歴を選んで渡す](https://github.com/Garashia/carol-engine/wiki/AI-Memory)