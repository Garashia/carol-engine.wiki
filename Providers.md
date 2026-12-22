[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/providers.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/providers.md)

## ローカル LLM とクラウド API をつなぐ

Carol 0.4.0 では、モデルに名前を付けておき、ジョブごとに役割を決められます。接続先は C++ の開発ツールが管理します。公開するゲームに API キーは必要ありません。

[各サーバーの起動方法、モデルの選び方、認証とトラブル対処](https://github.com/Garashia/carol-engine/blob/main/docs/ja/providers.md)

### 1　自分の PC で1モデルだけ使う

例では Ollama と curl を使います。サーバーを手動で立ち上げる場合は別のターミナルで `OLLAMA_NO_CLOUD=1 ollama serve` を実行します。起動済みなら [サーバー側の設定](https://docs.ollama.com/faq) を確認してください。

```sh
ollama list
./carol ai provider add local-fox ollama qwen2.5-coder:7b
./carol ai provider list
./carol ai provider test local-fox
```

`qwen2.5-coder:7b` は例です。実際に導入済みのチャットモデル名に置き換えます。`test` は短い固定文だけを送り、接続を試します。実際に推論が行われます。

[Git の初期設定](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline) を済ませてから、作業ツリーに未コミットの変更がない状態で実行します。

```sh
./carol ai run 'ランタンの効果を調整する' --local-only --stages 1 --manual
./carol ai assign local-fox edit 'camp の activate に fox の jump を460にする動作を追加する'
./carol ai prompt
```

送信内容を確認し、実行する場合は次の2行に進みます。

```sh
./carol ai resume --live
./carol ai status
```

結果は専用の Git ブランチに残ります。`--local-only` で Carol のモデル接続をループバックに限定できます。サーバーがクラウドに中継するかはサーバー側の設定で決まります。Git への `--push` は別の指定です。

### 2　使いたいサーバーを選ぶ

HTTP サーバーが OpenAI 互換の Chat Completions に対応していれば `openai-local` で接続できます。表は設定例です。

| サーバー | ドライバー | ベース URL |
| --- | --- | --- |
| Ollama | `ollama` | `http://127.0.0.1:11434` |
| LM Studio | `openai-local` | `http://127.0.0.1:1234/v1` |
| llama.cpp | `openai-local` | `http://127.0.0.1:8080/v1` |
| vLLM | `openai-local` | `http://127.0.0.1:8000/v1` |
| MLX LM | `openai-local` | `http://127.0.0.1:8081/v1` |
| Docker Model Runner | `openai-local` | `http://127.0.0.1:12434/engines/v1` |

例えば、llama.cpp で `moon` という別名のモデルを起動した場合です。

```sh
./carol ai provider add cpp-local openai-local moon --base http://127.0.0.1:8080/v1
```

### 3　コーディングアプリを使わずに API を登録する

モデル ID は各サービスのアカウントで利用できるものを選びます。下の変数にはモデル ID を設定してください。秘密鍵は別の環境変数から読み込みます。

```sh
./carol ai provider add gpt-api openai "$GPT_MODEL"
./carol ai provider add gemini-api gemini "$GEMINI_MODEL"
./carol ai provider add claude-api anthropic "$CLAUDE_MODEL"
```

| 登録名 | API | キーの環境変数 |
| --- | --- | --- |
| `gpt-api` | OpenAI Responses | `OPENAI_API_KEY` |
| `gemini-api` | Gemini generateContent | `GEMINI_API_KEY` |
| `claude-api` | Claude Messages | `ANTHROPIC_API_KEY` |

設定先は `.carol/providers.json` です。キー本体をここやシーンに書かないでください。クラウドの `provider test` や `--live` には課金や利用枠の消費が伴う場合があります。Mistral などの HTTPS 互換 API は [接続ガイド](https://github.com/Garashia/carol-engine/blob/main/docs/ja/providers.md) の `openai-compatible` を参照してください。

### どこまで任せられるか

HTTP 接続では、依頼や担当用メモと `web/scene.json` を送信します。分担案、[シーンの部分編集](https://github.com/Garashia/carol-engine/wiki/Behaviors)、読み取り専用レビューを依頼できます。HTTP モデルはソースの実行やコマンド操作を行えません。

ソースも調べたい場合は、組み込み名 `chatgpt`（Codex CLI）、`gemini`（Antigravity CLI または Gemini CLI）、`claude`（Claude Code）を使えます。ローカル限定を外したジョブでは、API とこれらの CLI を順番に組み合わせられます。

[分担と交代](https://github.com/Garashia/carol-engine/wiki/AI-Pipeline)　·　[履歴を選んで渡す](https://github.com/Garashia/carol-engine/wiki/AI-Memory)　·　[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)