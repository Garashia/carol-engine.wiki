[English guide](https://github.com/Garashia/carol-engine/blob/main/docs/extensions.md) · **日本語** · [日本語 Wiki 目次](https://github.com/Garashia/carol-engine/wiki/Japanese) · [日本語マニュアル](https://github.com/Garashia/carol-engine/blob/main/docs/ja/extensions.md)

## キツネの動きを変える拡張と、制作を助けるツール

最初は1つずつ試すと、どの変更がプレイ感に効いたかを確かめやすくなります。以下はすべてプロジェクト直下で実行します。`./carol doctor` で関連コマンドの場所を調べられます。

| 目的 | 言語 | 実行場所 | 用意するもの |
| --- | --- | --- | --- |
| 結晶を拾ったら加速 | [C++](https://github.com/Garashia/carol-engine/blob/main/examples/cpp/dash.cpp) | ブラウザで WebAssembly | wasm32 対応の clang++ と wasm-ld |
| 落下をゆっくりにする | [Rust](https://github.com/Garashia/carol-engine/blob/main/examples/rust/feather.rs) | ブラウザで WebAssembly | rustc と wasm32-unknown-unknown |
| ジャンプを高くする | [Lua](https://github.com/Garashia/carol-engine/blob/main/examples/lua/moon.lua) | ブラウザで Fengari Web | Fengari Web の配布ファイル |
| 色の候補を生成 | [Python](https://github.com/Garashia/carol-engine/blob/main/examples/python/palette.py) | 開発機 | Python 3 |
| シーンの構造を検査 | [Go](https://github.com/Garashia/carol-engine/blob/main/examples/go/check.go) | 開発機 | Go |

### 1　Python で配色を試す

```sh
./carol ext run python examples/python/palette.py --steps 4
```

4段階の色が RGBA の JSON として出力されます。ゲームには自動適用されないため、色を選んで描画コードに使えます。Go を使う場合は次のコマンドで、シーン内の ID 重複や寸法などを調べられます。

```sh
./carol ext run go examples/go/check.go web/scene.json
```

### 2　C++ で結晶を拾った後の速さを変える

```sh
./carol ext build cpp examples/cpp/dash.cpp
./carol ext list
./carol ext check
```

`dash.wasm` が登録されたら、エディターを再読み込みして **Play**。結晶を拾う前と1個拾った後で走り比べます。サンプルは1個以上持つと速度上限を25%上げます。初期値 176 なら 220 です。

```sh
./carol ext remove dash.wasm
```

もう一度再読み込みすると拡張なしの挙動に戻ります。削除対象は登録と生成物で、元の C++ ファイルは残ります。

### 3　Rust と Lua でも試す

Rust 版は落下中の重力を70%にします。rustup で管理している場合は、初回に `rustup target add wasm32-unknown-unknown` を実行してください。

```sh
./carol ext build rust examples/rust/feather.rs
./carol ext list
```

Lua 版はジャンプ力を15%上げます。初回に以下のように Fengari Web を導入します。npm で配布元からパッケージを取得する操作が含まれます。

```sh
npm install --no-save --ignore-scripts fengari-web@0.1.4
./carol ext build lua examples/lua/moon.lua
./carol ext check
```

すでにランタイムを持っている場合は `./carol ext build lua examples/lua/moon.lua /path/to/fengari-web.js` と指定できます。再配布時はランタイムと依存パッケージのライセンス表記も確認してください。

### 自分で拡張を書くとき

各拡張は物理演算の直前に `web/plugins/manifest.json` の順番で呼ばれます。速度上限、ジャンプ力、重力は毎ステップで基本値に戻るため、効果を継続したい間は毎回設定します。

- **C++ / Rust**　`carol_tick(dt)` を公開し、`env.carol_get` と `env.carol_set` で値をやり取りします。`dt` は秒単位です。
- **Lua**　`return function(frame, dt) ... end` の形で更新処理を返します。
- **素材やプラグインを含めて配るとき**　`./carol build` を使い、`dist/` の内容を確認します。制作中の Python・Go スクリプトはゲームには入りません。

[全コマンドと WebAssembly の項目番号](https://github.com/Garashia/carol-engine/blob/main/docs/ja/extensions.md)　·　[ゲームループと物理演算](https://github.com/Garashia/carol-engine/blob/main/docs/ja/runtime.md)

---

[最初の起動](https://github.com/Garashia/carol-engine/wiki/Japanese)　·　[次へ　ゲームを公開する](https://github.com/Garashia/carol-engine/wiki/Publishing)