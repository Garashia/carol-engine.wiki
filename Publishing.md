[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/publish.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/publish.md)

## 作ったゲームを人に渡す

**エンジンの公開と、ゲームの配信は別々に選べます。** 友人にサンプルを1本渡す場合、ゲーム専用の GitHub リポジトリを用意する必要はありません。

| 目的 | コマンド | 結果 |
| --- | --- | --- |
| 標準ゲームを1ファイルで渡す | `./carol pack` | `build/Carol-Game.html` と編集用の `build/Carol-Studio.html` |
| 素材や拡張込みで書き出す | `./carol build` | 配信用フォルダ `dist/` |
| 配信版を手元で遊ぶ | `./carol preview` | 再ビルドして http://127.0.0.1:4174/ で起動 |
| GitHub に送るファイルを確認 | `./carol publish PLAYER/ember-vale` | ローカルでビルドし、送信予定の一覧を表示 |

### 1　まず手元で遊ぶ

エディターで **Save** した後、プロジェクト直下で実行します。

```sh
./carol check
./carol preview
```

- [ ] 最初の足場からジャンプでき、右端の門までたどり着ける。
- [ ] ランタンを通過して落下すると、結晶を保持したまま再開する。
- [ ] 素材や追加した動作がエディターと同じように表示・再生される。
- [ ] 配布する JavaScript、JSON、素材、プラグインに秘密情報や非公開の制作データがない。

確認が済んだら **Ctrl+C** で終了します。`dist/` はビルド時に置き換わるため、修正は `web/` 側で行います。独自素材は `web/assets/`、追加モジュールは `web/modules/` に置きます。

### 2　GitHub Pages で配信する場合

以下の `PLAYER` は実際の GitHub ユーザー名か管理する組織名、`ember-vale` は**新規のゲーム配信用リポジトリ名**に置き換えます。エンジンや既存のゲーム開発用リポジトリは指定しません。

```sh
./carol publish PLAYER/ember-vale
```

`DRY RUN` と送信予定の一覧を確認します。この段階では GitHub には接続しません。実際の公開には Git 2.28 以降と GitHub CLI、対象アカウントでのリポジトリ作成・書き込み・Pages 設定権限が必要です。

```sh
gh auth login --hostname github.com
gh auth status
```

**次のコマンドは確認画面を挟まず公開します。** 配信物にはゲームのコード、シーン、素材やプラグインが含まれます。開発用の Git 履歴と AI の引き継ぎメモは送信されません。

```sh
./carol publish PLAYER/ember-vale --public
```

新しい公開リポジトリに配信物と管理用の `.carol-pages` が送られます。表示された URL を開き、スマートフォンでも移動とジャンプを試しましょう。反映待ちの場合は配信先の **Actions** と **Settings → Pages** を確認します。

### 3　次のバージョンに更新する

Carol で公開済みの配信先を更新する例です。まず `--public` なしで対象を確認し、その後で更新します。

```sh
./carol publish PLAYER/ember-vale
./carol publish PLAYER/ember-vale --public --update
```

前回の配信物から削除したファイルは、更新後の最新版からも消えます。Git の過去の履歴には残ります。初回公開が途中で止まった場合は、リポジトリの有無と配信済みの内容を確認してから [更新と復旧の手順](https://github.com/Garashia/carol-engine/blob/main/docs/ja/publish.md) を開いてください。

### よくあるつまずき

| 症状 | 確認すること |
| --- | --- |
| HTML を開いてもゲームが始まらない | `dist/index.html` は `./carol preview` で配信します。直接開く場合は標準構成の `Carol-Game.html` を使います。 |
| `pack` で素材や拡張のエラー | 標準構成専用のため、`build` でフォルダごと書き出します。 |
| AI のブランチは更新されたのにゲームが変わらない | `ai run --push` は開発ブランチを更新します。採用する変更を取り込んだプロジェクトから、改めてゲームを配信します。 |

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)　·　[もう一度ステージを編集する](https://github.com/Garashia/carol-engine/wiki/Stage-Editor)