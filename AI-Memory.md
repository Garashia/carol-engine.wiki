[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/memory.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/memory.md)

## コードは引き継ぎ、判断の履歴は選んで渡す

例として「最後の結晶で音を1回だけ鳴らす」という仕様を全員に渡し、以前の二重再生の原因は ChatGPT が編集するときだけ知らせます。以下の例は AI の起動前に試せます。

```sh
./carol ai memory set vision '夜の森で結晶を集める'
./carol ai memory set rules '最後の結晶でクリア音を1回だけ鳴らす'
./carol ai memory add task gemini '結晶の輪郭を白くする'
./carol ai memory add failure chatgpt '以前の試作では接触中に毎フレーム音が鳴った'
./carol ai memory add decision all '取得済みの ID を記録する方針を採用した'
./carol ai memory list
```

### 同じ AI の編集と独立レビューを比べる

```sh
task='最後の結晶の演出を点検する'
./carol ai project chatgpt "$task"
./carol ai project chatgpt "$task" --review
./carol ai project gemini "$task" --review
```

| 情報 | ChatGPT 編集 | ChatGPT 独立レビュー | Gemini 独立レビュー | 分担案を作る AI |
| --- | :---: | :---: | :---: | :---: |
| クリア音は1回という仕様 | ○ | ○ | ○ | ○ |
| 結晶の輪郭を白くする作業 | — | — | ○ | — |
| 二重再生の失敗例 | ○ | — | — | — |
| 全員宛ての設計判断 | ○ | — | — | — |
| 前の担当の報告全文 | — | — | — | — |

保存した情報から担当に必要な部分を取り出す処理を **射影** と呼びます。Carol 0.4.0 では、どの AI でも `review` のときは `decision` と `failure` を省きます。計画担当の `--lead` には共有仕様と全員宛ての `task`・`interface` を渡します。共通の依頼文に原因を書けば、そこからは伝わります。

メモと編集範囲はジョブの開始時点で固定します。担当を入れ替えても、個別メモは元の宛先に残ります。`ai project` は次のジョブに使う設定のプレビューです。進行中の指示は `./carol ai prompt` で確認します。

- **共有仕様**　`vision`、`rules`、`interfaces` は `set` で上書きします。空にする例は `./carol ai memory clear rules` です。
- **個別メモ**　`task`、`interface`、`decision`、`failure` に宛先を付けます。組み込みの AI 名に加え、ローカル LLM やクラウド API の登録名も指定できます。`list` に出る番号を指定して `./carol ai memory remove 2` のように削除します。実習用メモも削除まで残ります。
- **編集範囲**　`./carol ai scope gemini web/scene.json web/assets/` はそのファイルとフォルダ配下の変更を受け付けます。`./carol ai scope gemini --reset` で既定に戻せます。読み取れるゲームの範囲は共通です。

### 履歴を1件だけ開示する

HTTP 接続のモデルは自分から履歴を要求できません。コーディング CLI や手動の担当が作業場所の直下に `REQUEST.txt` を置くと、Carol は `waiting` で停止します。要請は各担当の初回に1回、4 KiB 以内です。独立レビューの担当は先に独立した見立てを残すため、同時に `REPORT.md` も提出します。

**1.** 元のプロジェクトで要請と候補を確認します。`1234` はジョブ ID の例です。

```sh
./carol ai status
./carol ai request
./carol ai history
./carol ai history 1234
./carol ai history 1234 gemini.md
```

**2.** 次の表から1つだけ選びます。既に保存された報告だけを指定できます。ここでは外部 AI は起動しません。

| 判断 | コマンド |
| --- | --- |
| 今回の Gemini の報告を渡す | `./carol ai provide current gemini.md` |
| 過去のジョブの ChatGPT の報告を渡す | `./carol ai provide 1234 chatgpt.md` |
| 追加の情報を渡さない | `./carol ai deny` |

**3.** `./carol ai prompt` で内容を確認します。手動なら `ai status` の最新の `worktree` で報告を仕上げてから `./carol ai resume --manual`。自動なら `./carol ai resume --live`。開始時に `--push` を付けたときだけ再開時にも付けます。

レビュー担当は新しい作業場所で自分の初回報告と回答を読みます。開始時に `--revise` を指定した場合だけゲームを修正でき、その AI 宛てと全員宛ての決定・失敗例も参照します。

### 記録はどこに残る？

| 保存先 | 中身 |
| --- | --- |
| `.carol/memory/` | 次のジョブに使うローカル設定とメモ |
| `.carol/history/ID/` | 依頼、指示、報告、開示の要請と回答、状態。外部 AI との会話全文は含みません |
| `handoff/ID/` | 専用ブランチでコミットされる報告。レビューの追加工程があれば `AI名-review.md` に初回の見立てを保存します |

各担当の作業場所には、Git 管理下の `web/` と `extensions/` を履歴1件の別リポジトリとして用意します。**OS のアクセス権は変わりません。** 外部 CLI の権限を確認し、秘密情報を入れないでください。

[メモの種別・上限・保存形式](https://github.com/Garashia/carol-engine/blob/main/docs/ja/memory.md)　·　[停止時の対処と再開](https://github.com/Garashia/carol-engine/blob/main/docs/ja/pipeline.md)

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)　·　[次へ　5言語の拡張を試す](https://github.com/Garashia/carol-engine/wiki/Extensions)