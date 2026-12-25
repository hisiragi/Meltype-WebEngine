## 方針

- 状態マシン
- 代数的データ型
- 疎結合
- 関心の分離
- 純粋関数
- SSOT
- 根本原因分析
- fail-fast
- Parse, don't validate
- Structure-insensitive (Test Desiderata)
- YAGNI
- Stay in scope: プラットフォームに任せられるものは、Meltype で管理しない

## 機能を無くすとき

CONTRIBUTING.md の原則「打ち方は変えさせない」を守るための決まり。利用者から見える機能・設定・操作を無くす変更と、既定の動きを変える変更は、メンテナーの PR も含めて次に従う。

- 誤変換・判定の誤りなど、仕様どおりに動かない不具合を直して結果が変わるものは対象外。不具合の修正でも、機能・設定・操作を無くすときや、仕様の動き・設定の既定値を変えるときは対象。
- 次の 2 つは合意が要らない: 同じことをする設定へ値を引き継ぐ置き換えと、根本の不具合を直して要らなくなったワークアラウンドの設定のうち、利用者から見える動きが変わらないものの削除。
- 先に Issue でオーナー (yksr-melt) の合意を取り、PR の本文にその Issue を書く。オーナー自身の PR は、ほかのメンテナー (人間) 1 人の合意を取る。「メンテナーの判断」は合意の代わりにならない。
- Issue と PR に、影響を受ける人と移行先を書く。移行先が無いときは、そう書く。
- PR の本文に、リリースノートの「先に読んでほしいこと」に載せる下書きを書く。`docs/release-notes/<版>.md` は PR では編集せず、リリースの準備で下書きを反映する ([docs/dev/RELEASE.md](docs/dev/RELEASE.md))。
- 「必要ない」「代わりの操作がある」「外部ツールでできる」「ワークアラウンドだった」は、それだけでは合意を省く理由にならない。
- 合意できるのは人間だけ。これらの変更では、エージェントは、オーナーやメンテナーのアカウントで動いていても、合意のコメント・承認・マージをしない。
- レビューするエージェントは、機能・設定の削除や既定の動きの変更を見つけたら、承認せず、無くなるもの・影響を受ける人・合意した Issue の有無をオーナーに報告して止まる。合意の Issue があっても、承認は人間が決める。
- PR の本文に削除の記載が無くても、差分で確かめる (設定の項目・キーの操作が減っていないか、利用者から見える動きや過去の不具合のテストが減ったり弱まったりしていないか。検証が同じままのテストの移動・分割・改名は除く)。

## アンチパターン

- XY 問題
- stringly typed
- change-detector test
- 車輪の再発明

## 構成

入力の判定は `src/Meltype.Core` の `ImeHost` が行う。フロントエンドは OS の事実を `ImeEvent` で送り、返ってきた `ImeOutput` を適用する (`src/Meltype.Core/Ime/ImeProtocol.cs`)。

| フロントエンド | 場所 | Core との接続 |
| --- | --- | --- |
| Windows: Meltype IME (TSF) | `native/tip/` | アプリのプロセスに読み込まれる DLL。名前付きパイプで Meltype.exe (`src/Meltype.Windows/Tip/TipServer.cs`) に JSON を送る |
| Windows: Meltype キーボード | `src/Meltype.Windows/Keyboard/KeyboardFront.cs` | Meltype.exe の中で `ImeHost` を呼ぶ |
| macOS | `mac/Sources/MeltypeIME/InputController.swift` | `src/Meltype.Core.CApi` を NativeAOT でビルドした `libMeltypeNative.dylib` を dlopen する |
| Linux: IBus | `linux/ibus-engine-meltype` | `src/Meltype.Core.CApi` を Linux 向けにビルドした `libMeltypeNative.so` を dlopen する |
| Linux: fcitx5 | `linux/fcitx5/meltype.cpp` | `libMeltypeNative.so` を dlopen する |
| 端末 (pty) | `tui/meltype-tty` | 同じフォルダーの `libMeltypeNative.so` を dlopen する。`tui/build.sh` が同梱する |
| Android | `android/app/src/main/kotlin/app/meltype/keyboard/KeyboardService.kt`・`core/ImeJson.kt` (イベントと応答の JSON) | `src/Meltype.Core.CApi` を Android 向けにビルドした `libMeltypeNative.so` を JNI (`android/app/src/main/cpp/meltype_jni.cpp`) から呼ぶ |
| ブラウザー (Web エンジン) | `web-engine/src/meltype.js` | `src/Meltype.Web` をブラウザーの .NET (WebAssembly) でビルドして、同じページで呼ぶ |

変換エンジンは Core が別プロセスで実行する。Mozc は `mozc_server` (Mozc に `native/mozc/mozc.patch` を当ててビルドしたもの。Core の `src/Meltype.Core/Conversion/Engines/MozcServer.cs` が Mozc の IPC で Mozc の命令を送る)、Zenzai は llama.cpp の `llama-server`。Android だけは Mozc をアプリのプロセスで実行し、1 行の要求 (`src/Meltype.Core/Conversion/Engines/LineMozcEngine.cs`) に JNI のコールバック (`core/CoreMozcCallbacks.kt`) で応答する。ブラウザーも Mozc を同じページで (WebAssembly にして) 実行し、同じ 1 行の要求を JS の関数で答える。

`src/Meltype.Core` の namespace は `Ime` → `Composition` → `Conversion` (と `Conversion.Utility`・`Conversion.Engines`) → `Detection`・`Learning`・`Dictionary`・`Notation`・`Rewriting` → `Libraries.Chars`・`Libraries.Lexicon`・`Libraries.CodeText` の向きにだけ参照する。`Detection`・`Learning`・`Dictionary`・`Notation`・`Rewriting` どうしと、`Libraries` の中どうしは参照しない。どこからでも使えるのは `Config`・`Input`・`Diagnostics`。 `ClipboardHistory` は入力の判定・変換から独立し、`Config`・`Diagnostics` だけを参照する。

`CompositionController` はイベントの入口だけを担当し、キー・変換・確定・表示を別の class に分離する。

## 暗黙知

- Mac・Linux 版の Core は NativeAOT で動作し、テストは JIT で動作する。reflection に依存するコードはテストが通っても配布版で動作しないので、JSON はソース生成の `JsonSerializerContext` (`CoreJsonContext` など) で読み書きする。
- キーを処理するスレッドでは待機せず、I/O もしない。時間のかかる処理はバックグラウンドのスレッドで実行し、キーの処理では結果を即座に返す。`ImeHost` は 1 つのスレッドから呼ぶ前提で排他制御しない。
- Meltype IME の DLL (`native/tip/`) は、読み込んだアプリのプロセスで、そのアプリと同じ権限で動く。管理者として動くアプリに読み込まれた場合も同じ。DLL からはプロセス・シェル・ファイルダイアログ・URL を開かず、言語バーと候補ウィンドウには、その権限で動いても外へ抜けられない操作 (入力モードの切り替え・候補の選択など) だけを置く。設定画面などを開く操作は Meltype.exe 側で行う。
- 設定と学習データは、前の版が書いたファイルも読む。前の版にあった設定の値は今の値に変換し、前の版が誤って学習したものは読み込むときに破棄する。設定や機能を無くすときは「機能を無くすとき」に従う。
- Windows の 2 つのフロントエンドは、Meltype.exe の `CompositionService` を共有する。Meltype IME でも、入力モードの表示 (`ModeIndicatorWindow`) は Meltype.exe が出し、DLL が読めない入力欄の情報 (UI Automation の要素) は Meltype.exe の `FocusInspector` が読む。変換中の表示と候補の一覧は別実装で、Meltype キーボードは `CompositionWindow`、Meltype IME は DLL の `native/tip/impl/src/tip/candidates/` が描画するので、見た目を変更するときは両方を修正する。
- 短縮読み (`SHORTENED`) の語と、カタカナを英語にする候補 (りなっくす → Linux) は、ライブ変換で出さず、Space の候補にだけ出す。Mozc に渡す語から `SHORTENED` の読みと英字の語を除き (`native/mozc/make-meltype-dictionary.py`・`UserDictionary.cs`)、ライブ変換はかなで打った文節の英字の候補を除く (`LiveConversion.cs`)。
- ほかの PR に依存する変更は、依存先の PR のブランチに向けた PR にする。依存先をマージすると、GitHub がそのブランチを削除し、base を main に付け替える。
- 変換・判定のエッジケース
  - 日英の区切りが 2 通り以上ある: `bottoshuuseisita` → botと修正した / ボット修正した
  - 文脈依存: `nijigadeta` → 虹が出た / (AI に) 自我出た
  - `tone` / `soretone`
  - `dottonetto` / `dottonet`
  - 大分 → だいぶ / だいぶん / おおいた
  - Mozc が文節の区切りを誤り、Zenzai が正しい: `majidenodoitai` → マジで喉痛い / `genteigachakiterujan` → 限定ガチャ来てるじゃん
  - Zenzai のハルシネーション: `suiikirokujou` → 水域測定値上 (#3007)
- 辞書の `*.generated.txt` は手で編集せず、先頭のコメントに書いてある生成元のスクリプトを実行して作り直す。

## Issue に取り組むとき

- 実装する前に、Issue の困りごとが今の main で残っているかを確かめる。解決済み・既存の機能で足りるときは、実装せず、理由をコメントして Issue を閉じる。追加する価値が無いと考えたときは、実装せず、理由をコメントし、閉じるかはオーナーが決める。
- 機能・設定を追加する要望は、たいてい追加せずに解決できる。
- 新しい仕組み (bot・設定など) を作る前に、既存の仕組みで解決できないか検討する。

## コードを書くとき

- シンプルさを何よりも優先する。
- 分岐・状態・ルールは追加せず、既存のものを削減して解決する。追加するのは削減で解決できないときだけにする。ルールを追加するなら、リンター (`.editorconfig` の `dotnet_diagnostic`) で強制できるものはリンターで設定する。
- 挙動を変えるために、症状の出た入力の形 (英字だけ・読みがすべてひらがな・文節が 2 つ以上) を並べた条件の `if` を足さない。その入力で誤った結果を出している処理を直す。
- 同じ機能に複数の経路を作らない。
- 不具合の原因のある構造の整理は、利用者から見える動きを変えず、1 つの機能の中ならそのまま PR にしてよい。
- 新しいソースファイルの先頭にライセンスと著作権を入れる。著作権の名前は、誰が書いても `Meltype Contributors` にする。

```
// SPDX-License-Identifier: GPL-3.0-or-later
// Copyright (C) 2026 Meltype Contributors
```

### コメント

既存のコメントがこの決まりに合っていなければ、模倣せずにこの決まりで書く。

コードから読めないことは、必ずコメントに書く。数値・分岐・順序には、たいてい読めないことがある (なぜその値か・どの入力のためか)。

- ファイルに決まりを入れるときは、そのファイルのコメントに理由も書く。
- ワークアラウンドには `ワークアラウンド:` を付ける。利用者から見える設定や機能は、ワークアラウンドでも、無くすときは「機能を無くすとき」に従う。
- コードを削除したら、そのコードに言及したコメントも削除する。「〜はもう無い」とだけ書いたコメントに置き換えない。
- Issue 番号は、不具合を修正したコードにだけ書く。機能を追加したコードには書かない。

### OS ごとのコード

OS 間の差分はできるだけ作らない。差分をなくすときは足りない OS に足す (その OS の標準の機能で同じ使い方ができるなら、足さなくてよい)。ある OS から機能を無くしてそろえるのは、機能の削除として扱う。

`src/Meltype.Windows`・`src/Meltype.Core.CApi` (Core を C の関数で公開する層)・`native/tip/`・`mac/`・`linux/`・`android/` はプラットフォーム層で、OS の事実を読む・結果を書く・画面を描画するだけにする。

- 機能の判定と処理は、1 つの OS でしか使わない機能も `src/Meltype.Core` に書く。プラットフォーム層からは呼ぶだけにする
- OS の API を呼ぶ機能は、Core でビルドできれば (P/Invoke・COM の関数表を直接呼ぶ。NativeAOT で動作する) Core に置く。機能のフォルダーに OS の名前を付けて並べ (`NowPlaying/WindowsMediaSession.cs`)、`OperatingSystem.IsWindows()` などで選択する。Windows の API には `[SupportedOSPlatform("windows")]` を付ける
- WinForms・組み込みの COM (`[ComImport]`) を使うものは、プラットフォーム層に置く
- 英単語の判定は全 OS で同梱の一覧 (`english-words.generated.txt`) だけ (#1508)
- 設定・辞書・学習データと変換エンジンは、どの OS も `MeltypeRuntime` で生成する
- 変換エンジンは全 OS で Mozc と Zenzai だけ (#1740)

## ビルドとテスト

```bash
dotnet build Meltype.sln

# コアのテスト（Linux / macOS / Windows どれでも。xUnit）
dotnet test --project src/Meltype.Core.Tests
dotnet test --project src/Meltype.Core.Tests --filter-class '*TypingKeysTests' # クラスの名前で絞る (--filter-method でメソッドの名前)
MELTYPE_MOZC="$PWD/native/mozc/bin/linux/mozc_server" dotnet test --project src/Meltype.Core.Tests --filter-class '*ConversionCaseTests' # Mozc の変換の例 (MELTYPE_MOZC が無いと skip)

# Windows 専用のテストも含めたすべてのテスト（Windows）
dotnet test --solution Meltype.sln

# 調査・計測の CLI（src/Meltype.Core.DevTools。Windows 専用のものは src/Meltype.Windows.DevTools）
dotnet run --project src/Meltype.Core.DevTools -- --eval # 品質テスト（正解率と外れた例）
dotnet run --project src/Meltype.Core.DevTools -- --repro kyouhagoogle enter # 打ったときの表示と確定結果
dotnet run --project src/Meltype.Core.DevTools -- --repro 26niti space --learn "niti → （日）" # 先に学習させてから打つ
dotnet run --project src/Meltype.Core.DevTools -- --segments kyouhagoogle # 単位と英日区間分け
dotnet run --project src/Meltype.Core.DevTools -- --version

# 作業ツリーをビルドして手元に入れる (Linux は .deb・.rpm を作って apt・dnf で入れる)
linux/build-cli.sh --install
mac/build-cli.sh --install

# 辞書を変更したとき (dictionaries/words/ と dictionaries/special/ の語の辞書の形式のファイルは WordDictionaryTests、dictionaries/special/ のほかのファイルは check-dictionaries.ts が検査する)
node tools/check-dictionaries.ts
dotnet test --project src/Meltype.Core.Tests --filter-class '*WordDictionaryTests'
```

`--repro`・`--perf` など打って変換するコマンドは `mozc_server` を使う。`node tools/fetch-mozc.ts` で取得するか、環境変数 `MELTYPE_MOZC` で指定する。`mozc.patch`・`MOZC_COMMIT` を変えたときと、`dictionaries/words/` の変更を手元の Mozc の変換で確かめるとき (`dictionaries/words/` の変更は公開版の `mozc_server` (`mozc.data`) には入っていない) は、`native/mozc/build-mozc.sh` でビルドしたものを指定する。判定だけで打つならコマンドの前に `--judge-only` を付ける。`--repro` は、`MELTYPE_ZENZAI_SERVER` (llama-server) と `MELTYPE_ZENZAI_MODEL` (zenz の .gguf) も指定すると、Zenzai も使って打った結果を `zenzai` に出力する。どちらもリリースに同梱の `zenzai/` にある。

その他のフラグ（`--perf`・`--accuracy`・`--henkan` など）は `src/Meltype.Core.DevTools/Program.cs` のコメントを参照する。

変更の前と後の比較:

- 性能: main とブランチで `--perf` を交互に 2 回ずつ動かし、`--perf-compare` の表を PR に貼る ([src/Meltype.Core.DevTools/PERFORMANCE.md](src/Meltype.Core.DevTools/PERFORMANCE.md))
- 精度: チェック「精度の比較」が、品質テスト・よく使う語の判定を `--accuracy` で main と比べる。手元での比べ方は [docs/dev/DEVELOPMENT.md](docs/dev/DEVELOPMENT.md#精度の比較)

## 作業前の準備

```bash
mise install
```

失敗したら飛ばさずに、直してから作業を始める。


## 作業後の確認

この変更で使わなくなったコードを削除する。

```bash
# フォーマットを修正する（CI は --verify-no-changes で同じ検査をする）
dotnet format whitespace --folder

# JavaScript・TypeScript のフォーマット (CI は biome format で同じ検査をする) と型検査
pnpm run format
pnpm run typecheck

# 静的解析（CI は警告が 1 件でもあれば失敗する。EnableWindowsTargeting で Linux / macOS でも Windows 版を検査できる）
dotnet build Meltype.sln -c Release -p:AnalysisLevel=latest-recommended -p:TreatWarningsAsErrors=true -p:EnableWindowsTargeting=true

# ソースファイルの先頭のライセンス・著作権の表記
node tools/check-license-headers.ts

# Meltype IME の impl (native/tip/impl・Rust) を変更したとき。Linux でも Windows のターゲットを検査できる (CI は lint.yml の rust)
# Rust の版 (rust-toolchain.toml) とビルドの設定 (.cargo/config.toml) は作業ディレクトリから探すので、そのフォルダーで実行する
cd native/tip/impl && cargo fmt && cargo clippy --all-targets --target x86_64-pc-windows-msvc -- -D warnings && cargo test
```

## 判定・変換を修正するとき

- 報告された入力は症状の 1 例。原因を特定し、同じ原因で起きる入力をまとめて修正する。
- 辞書には、今の実装で正しく判定される語も追加する。
- 条件を過剰に一般化しない。`i18n`・`p2p` を英語にするために「英字 + 数字 + 英字」を英語と判定したら、`huusoku6me-toru` が `ふうそku6meーとる` になった。

## テストと CI

仕様と過去のバグはテストに書く。仕様のテストは、実装の前に設計の段階で書く。実装した後に、実装の結果をそのまま期待値にしたテスト (change-detector test) を書かない。

CI は、前提 (署名の鍵などのシークレット) が無くて手順を実行できないときも、手順をスキップせずに失敗にする。

`mac` のワークフローは、macOS のランナーが足りずに Timeout で失敗することがよくある。

PR では、CI が `src/Meltype.Core.Tests`・`src/Meltype.Windows.Tests` のテスト、チェック「報告の再現」、チェック「精度の比較」を実行する。「精度の比較」は Core 等を変更した PR とマージキューで、精度の例 (`--accuracy`) を統合結果のベースと比較し、期待のある例が新しく外れたら失敗にする。変更調査や必要な辞書検査の失敗も必須チェックを失敗にする。結果が変わった例は Summary に出力し、全件は Artifacts の `accuracy` の `changes.tsv` にある。

Windows の必須チェック `test` はダミー配布物でのインストール・更新・アンインストールと登録用スクリプトも、PR・マージキューで確かめる。

次のジョブは PR では実行されない。PR の変更がこれらに影響するなら、PR のブランチで `gh workflow run <ワークフロー> --ref <ブランチ>` を手動で実行して検証する。

- `windows` の `mozc`・`package`
- `linux` の `app` の `.deb` の作成・`rpm` (`rpm-el9` を含む)・`pacman`・`flatpak`
- `mac` の署名・公証
- `android-preview` (Android のビルド。手動実行だけ)

`nix` (Nix の flake のビルド) は、Core・設定アプリ・辞書を変えた PR では走らず、main への push で走る。NuGet の PackageReference を変えると main の `nix` が失敗するので、Nix があれば同じ PR で [nix/AGENTS.md](nix/AGENTS.md) の手順で `deps.json` を作り直す。Nix が無ければ作り直さずに出してよい (main で失敗したら、Nix を使う人が直す)。

判定・変換のコードを変更したときと、辞書に足した語がほかの語や英日の区切りと競合するとき (`saiseiseiwo` が `再生性を` になる) は、次をテストに追加する。

- 報告された例
- 偽陽性になりそうな似た入力（`midi` を英語にする修正 (#1122) に対して `midika` → `身近` (#1179) など）

報告された例は `src/Meltype.Core.Tests/Typing/ConversionCases/` に、この PR で直した挙動の名前の新しい TSV を作り、`打ったもの<Tab>期待する結果` の形で書く (既存の TSV に足すと、ほかの PR とコンフリクトする。[src/Meltype.Core.Tests/AGENTS.md](src/Meltype.Core.Tests/AGENTS.md#tsv-の例の足し方))。

競合の無い語を辞書に足すだけの PR では、テストを足さず、PR の本文の「期待する打鍵と変換」に例を書く (チェック「報告の再現」が確かめる)。

PR の実装で満たせない変換の期待は `*.skip.tsv` に置く。ほかのテストでは、満たせない期待をテストにしない。残すならコメントに書く。

テストを通すために実装を曲げない。既存のテストのケースが仕様として説明できないなら、実装を合わせずにテストを修正し、PR にそう書く。ただし、利用者から見える動き・過去に直した不具合のテストは、消したり期待を変えたりする前に、Issue で「機能を無くすとき」の合意を取る。

## PR の「期待する打鍵と変換」

`打ったもの → 期待する結果` の行を、チェック「報告の再現」が PR のコードと Mozc で検証する。`Fixes` で閉じる Issue の報告例と、変更した条件に該当する語を書く。main で既に通る例 (リグレッションの検出用) も含める。期待する結果は Mozc で変換した結果を書く (`--judge-only --repro` が出す、かなのままの結果は書かない)。

```
- midi → midi
- midika → 身近
- kyouhagoogle → 今日はgoogle
- きょうは → 今日は
```

英字の入力は打つキーとして扱い、Enter で確定した結果か Space で変換した結果が期待と完全一致すれば通る。かなの入力は読みとして扱い、変換の候補に期待が含まれれば通る。

`→`・`->` を含む行はすべて例として読まれる。補足を同じ行に書くと期待に混入するので、別の行に書く。

## 設定

設定は最小限にする。同じことをする設定を足すときは、同じ PR で古い設定の値を新しい設定に移し、古い設定を削除する。無くすときは「機能を無くすとき」に従う。

全員が ON にして困るケースがない機能は、設定にせず常に ON にする。慣れた操作が変わる機能は、困るケースがあるものとして扱い、設定にして、既定は今の動きにする。

設定はユーザーの好みであって、判別を省略する理由にはならない。

## 守ること

- PR は [テンプレート](.github/PULL_REQUEST_TEMPLATE.md) どおりに書く。
- PR のタイトルの先頭に、変更した場所のタグを付ける（`Core/Composition:`・`native/tip:`・`packaging:`・`bot:` など）。
- AI を使ったことを PR に書く。テンプレートの「AI を使った」にチェックを入れ、使った部分を書く。
- Issue・PR の本文・コメントと文書は日本語で書く。
- PR に関係する箇所の文書が古ければ、利用者向けでも開発者向けでも更新する。利用者向けの文書（ルートの `README.md`・`SECURITY.md` と `docs/*.md`）は常時メンテ対象で、挙動を変更する PR では影響する箇所を探して同じ PR で更新する。
- 利用者が知る必要がないことを利用者向けの文書に書かない。
- 機能実装・枠組みの変更・状態や設定の追加は、先に Issue で相談する。メンテナー (GitHub の `OWNER`・`MEMBER`・`COLLABORATOR`) の PR は除く。

## ほかの文書

配布用のパッケージを作成する・Windows にインストールして検証するときは [docs/dev/DEVELOPMENT.md](docs/dev/DEVELOPMENT.md) を読む。
機能を追加・削除するか判断するときは [CONTRIBUTING.md](CONTRIBUTING.md) の「運営の方針」、PR を出すときは「Pull Request を送る場合」を読む。
画面・Web サイト・画像の色を変更するときは、先に [docs/dev/VISUAL_DESIGN.md](docs/dev/VISUAL_DESIGN.md) を読み、変更した色を同じ PR で更新する。
`native/tip/`・`src/Meltype.Windows/Tip/` を変更するときは、先に [docs/dev/TSF_DESIGN.md](docs/dev/TSF_DESIGN.md) を読む。
コード入力 (`src/Meltype.Core/Ime/LineContext.cs`・`src/Meltype.Core/Libraries/CodeText/`・`CodeLines` のコードの行の判定) を変更するときは、先に [docs/dev/CODE_INPUT.md](docs/dev/CODE_INPUT.md) を読み、変更した仕様を同じ PR で更新する。
テキスト入力の開始・終了で入力モードを変える処理 (ゲームのチャット欄の判定・アプリに通した Esc で英数に戻す処理) を変更するときは、先に [docs/dev/TEXT_ENTRY.md](docs/dev/TEXT_ENTRY.md) を読み、変更した仕様を同じ PR で更新する。

## AGENTS.md の書き方

このリポジトリ固有のルールと、エージェントが知らない知識だけを書く。エージェントが知っている一般知識は書かない。
