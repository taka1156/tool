# tool

ブラウザだけで使える自作ツールの置き場です。ビルドやインストールは不要で、各HTMLファイルを直接開いても利用できます。

- トップページ: `docs/index.html`（分類ごとのツール一覧・更新ボタン）
- 公開 URL: https://tool.taka1156.site/
  （`docs/CNAME` の独自ドメイン。canonical / OGP の URL もここから自動で決まります）

## ツール

| 分類 | 名前 | パス | 内容 |
| --- | --- | --- | --- |
| 画像系 | compress | `docs/feat/compress.html` | 画像の圧縮とフォーマット変換 |
| 画像系 | crop | `docs/feat/crop.html` | 背景透過・画像のリサイズ・フォーマット変換 |
| 画像系 | favicon | `docs/feat/favicon_gen.html` | 画像から favicon.ico・apple-touch-icon・PWAアイコン・manifest.json を一括生成 |
| 画像系 | ogp | `docs/feat/ogp_gen.html` | タイトルと背景から 1200×630 のOGP画像と meta タグを生成 |
| 画像系 | qr code | `docs/feat/qr_gen.html` | テキストやURLから、中央にロゴなどの画像を埋め込んだQRコードを作ってPNGで保存 |
| ドキュメント系 | markdown | `docs/feat/gfm_md.html` | マークダウン編集・プレビュー・PDF化 |
| ドキュメント系 | mermaid | `docs/feat/mermaid.html` | Mermaid図の編集・プレビュー・SVG/PNG保存 |
| ドキュメント系 | article memo | `docs/feat/article_memo.html` | 対話形式の質問に答えて記事メモを作成（Zenn風・Qiita風・完全自由の frontmatter）・プレビュー・Markdown入出力・質問設定のJSON書き出し |
| ドキュメント系 | arch diagram | `docs/feat/cf_diagram.html` | Cloudflare・GitHub・フレームワークのアイコンをドラッグ・フリックで並べ、線で繋いで構成図を作成。SVG / PNG / draw.io / Mermaid で書き出し |
| ドキュメント系 | desk layout | `docs/feat/desk_layout.html` | デスクの形とサイズを決めて、モニター・PC・小物の配置をドラッグで検討。URL共有・JSON・PNG（2倍）で保存 |
| プレイグラウンド系 | ts playground | `docs/feat/ts_playground.html` | TypeScript / TSX を書いて型チェック・コンパイル・サンドボックス実行（tsrs / TypeScript 7）。ファイルツリー・tsconfig.json・React 対応、URL で共有 |
| プレイグラウンド系 | shell playground | `docs/feat/shell_playground.html` | ブラウザ内の本物の Linux（unkernel / Debian・Alpine）でシェルスクリプトを書いて実行。ターミナル・vi・ShellCheck の警告表示つき |
| その他 | video speed | `docs/feat/video_speed.html` | 動画を全体・区間ごとに倍速／スロー・カット・消音して MP4 で書き出し。声の高さは保ったまま |
| その他 | wrangler config | `docs/feat/wrangler_config.html` | フォーム入力から wrangler.jsonc / wrangler.toml を生成 |
| その他 | vite plus check | `docs/feat/vite_plus_check.html` | チェックリストに答えて、Vite+ への移行が完全移行・部分的・非推奨のどれに向くかを判定 |
| その他 | prompt guard | `docs/feat/prompt_guard.html` | AIに送る前のプロンプトから個人情報・社内情報・認証情報を検出して警告・マスク |
| その他 | ai dev rules | `docs/feat/speckit_rules.html` | AI（speckit / Claude Code）向けに、言語別の品質ゲート規約とスキル（SKILL.md）・ガード（settings.json + guard.sh）をコピー・ZIP出力 |
| その他 | ai rules audit | `docs/feat/ai_rules_audit.html` | GitHubリポジトリのSkill・AGENTS.md・CLAUDE.md・CI設定を読み、開発の型が観点ごとにどう担保されているかと、穴・重複・矛盾・参照切れを可視化 |

### crop

`docs/feat/crop.html`

画像の切り抜き・リサイズ・フォーマット変換を行うツールです。

- 画像ファイルの読み込み
- アスペクト比の指定
- 回転・反転
- 出力サイズの指定
- JPEG / PNG / WebPへの変換
- 品質の調整
- 背景色の指定
- 背景透過
- 変換結果のプレビューとダウンロード

### video speed

`docs/feat/video_speed.html`

動画の速度を全体または区間ごとに変えて、MP4 に書き出すツールです。変換はブラウザ標準の WebCodecs で行い、動画は外部に送りません。

- 区間の分割・結合・境目の移動、区間ごとの倍率（0.25〜16倍）・カット・消音、元に戻す／やり直す
- 速度とカットを反映したプレビュー
- 声の高さを保ったままの速度変更
- 解像度（短辺 1080 / 720 / 480 まで）・フレームレート・画質の指定
- 入力はブラウザで再生できる形式（MP4 / MOV / WebM など）。MP4 / MOV は直接デコードするので速く、それ以外は 1 コマずつシークして処理します
- 映像は H.264、音声は AAC で書き出します。ブラウザが対応していない場合は VP9 / AV1、Opus になります
- 完成した動画は書き出しが終わるまでメモリに置くため、書き出し後のサイズが数 GB になる動画には向きません

### wrangler config

`docs/feat/wrangler_config.html`

Cloudflare Workersの設定を入力し、`wrangler.jsonc` または `wrangler.toml` を生成するツールです。

#### 生成できる項目

- 基本設定: `name`、`main`、`compatibility_date`、`compatibility_flags`、`account_id`、`workers_dev`
- `vars`（文字列形式の環境変数）
- Routes（`pattern`、任意の`zone_name`）とCron Triggers
- KV、D1、R2のバインディング
- Workers Assets（`directory`、`binding`、`not_found_handling`、`run_worker_first`）
- Observability: Logs / Tracesの有効化、サンプリング率、保存設定。LogsではInvocation Logsも設定できます
- `wrangler.jsonc` / `wrangler.toml`の生成、コピー。対応環境ではダウンロード

#### 手動で追加する項目

このツールはWrangler設定全体を網羅していません。必要な項目は生成後の設定ファイルに追加し、プロジェクトに合わせて確認してください。

- Secrets: `vars`に秘密情報を入れず、`wrangler secret`や`.dev.vars`などで管理してください
- Durable Objectsのバインディングとライフサイクル設定（`migrations` / `exports`）
- Queue、Service Binding、Workflow、Hyperdriveなど、このツールに入力欄がないBindings
- `build`、`dev`、`limits`、`placement`などの追加のWrangler設定
- `zone_id`やCustom Domainなど、Routesの追加オプション

### article memo

`docs/feat/article_memo.html`

質問に順番に答えて、記事を書く前の「記事メモ」を作るウィザードです。最初に形式を選びます。

- Zenn 風: [zenn-writing-environment の記事テンプレート](https://github.com/taka1156/zenn-writing-environment/blob/master/template/article.md) に沿った frontmatter（type / topics / emoji / title / published）
- Qiita 風: title / tags（最大 5 つ）/ private などの frontmatter
- 完全自由: キーと型を自分で決めます。初期値は brite サンプルと同じ構成（title / thumbnail / category / tags / created_at / updated_at）。型はテキスト・URL・数値・日付・日時（+09:00 などの TZ 付きで書き出し）・真偽・リスト・絵文字（単一・複数）

- 全15問のウィザード（Q番号・進捗バー・記入済み / スキップ / 未記入の件数）
- 深掘り質問のボタンで回答欄に問いを差し込み
- 質問のスキップと、未記入の項目だけを順に巡回するモード
- 記事の形のプレビューと Markdown 表示（見出しをクリックでその質問へ）
- Markdown のコピー・.md ダウンロード（ガイドコメントを残すか選択可）
- .md のインポート（ファイル選択・ドラッグ&ドロップ・貼り付け）。未記入の項目から順番に質問し、テンプレート外の見出しは保持
- 質問設定の JSON 書き出し。定義は `docs/feat/article_memo.questions.schema.json`（JSON Schema）に従う
- 質問設定の JSON 読み込み（形式・frontmatter の項目・本文の質問と見出し）。本文の項目は `group: "本文"` と `heading` を持つ質問
- AI 用プロンプトのコピー。この Schema を埋め込んだ、質問設定を AI に作らせるためのプロンプトを得られます

### ai dev rules

`docs/feat/speckit_rules.html`

AI（speckit / Claude Code）向けの開発ルールを作るツールです。speckit の constitution に貼る言語別の「品質ゲート」と、Claude Code 用のスキル・ガードをまとめて出力します。

- 出力の言語を日本語 / English で切り替え（speckit 規約・スキル・CLAUDE.md・guard.sh のすべてに反映。画面の文言は日本語のまま）
- タブで「speckit 規約」と「汎用スキル・ガード」を切り替え（言語の選択は共通。`#speckit` / `#skills` で開くタブを指定可）。汎用スキルだけ使うときは言語の選択は不要

- 言語: TS（pnpm）/ TS（Vite+）/ Go / Python / Rust（複数選択で言語ごとの節を続けて出力）
- 項目: Lint・フォーマッター・型チェック・テスト・E2E（E2E の対象は Web UI / HTTP API / CLI から選択）
- コマンド一覧の表（確認コマンド・自動修正コマンド）、MUST / SHOULD 付きのルール、設定ファイルの例
- カバレッジの下限、共通ルール（CI・マージ条件）、speckit への指示文の有無を指定
- 汎用スキル: ユニットテスト（C1+C2）・結合テスト（入出力の境界と異常系）・E2E（spec の受け入れシナリオ）・コミット（feat / fix / refactor / test / chore）・レビュー（must / want / imo / nits / info / ask）
- `CLAUDE.md`: 選んだ言語の品質ゲートのコマンド（常に守らせるもの）と、スキル・ガードの使い分け
- ガード: `.claude/settings.json`（`permissions.deny` + PreToolUse フックの登録）と `.claude/hooks/guard.sh` を生成。削除・Git の破壊的な操作（`--no-verify` を含む）・システム / グローバルのインストール・.env の読み取りは共通、依存の追加・更新は選んだ言語のコマンド（pnpm / vp / go / uv / cargo）に差し替え。lockfile どおりのインストール（`pnpm install` / `vp install` / `uv sync` など）は許可
- スキル・CLAUDE.md・ガードは個別にコピー・ダウンロード、または `CLAUDE.md` と `.claude/` 以下の構成のまま ZIP で一括ダウンロード

### ai rules audit

`docs/feat/ai_rules_audit.html`

リポジトリの Skill と `AGENTS.md` / `CLAUDE.md` を読み、開発の「型」が 14 の観点（SPEC・設計・実装規約・lint/型・テスト・レビュー・セキュリティ・ガード・Git/PR・インフラ・依存・運用・ドキュメント・AIエージェント運用）に、どの担保方法（常時ルール / Skill の手順 / 決定論的ゲート / 人間承認）で効いているかを出す診断ツールです。全部埋めるのが目的ではなく、抜けに気づくための地図です。

- 入力: GitHub の公開リポジトリの URL（ブランチ・タグ・SHA の URL も可）、またはフォルダのドロップ（ブラウザ内だけで解析し、外部へ送信しない。private リポジトリはこちら）
- GitHub 入力では、未認証の GitHub API（60回/時）を 2〜数回使い、対象ファイルだけを raw で取得します。上限に当たったら回復時刻を出して止まります。このツールだけ、CSP で `api.github.com` と `raw.githubusercontent.com` への接続を許可しています（取得のみ）
- 解析対象（allowlist）: `AGENTS.md` / `CLAUDE.md`（入れ子・`@import` を辿る）、`.claude/skills/*/SKILL.md`・`.agents/skills/*/SKILL.md`・`skills/*/SKILL.md`、`.claude/commands`・`.claude/agents`、`.claude/settings.json`（hooks・権限）、`.github/workflows`・`.github/actions/*/action.yml`（composite action）、`package.json`（scripts）、Biome・ESLint・Prettier・tsconfig、Renovate（`renovate.json`・`renovate.jsonc`・`renovate.json5`、`.github/`・`.gitlab/` 配下、`.renovaterc*`、ルートの `package.json` の `renovate`）・Dependabot、lefthook・husky、PR テンプレート、hooks・lefthook・husky が呼ぶリポジトリ内のスクリプト。`.env` や鍵ファイルは読みません。ファイル数・サイズに上限があり、超えた分は画面に出します
- 指摘（重要度順）: 矛盾（排他ツールの併用、必須/任意・禁止/推奨の食い違い）→ 参照切れ（scripts にないコマンド、存在しない Skill、切れた `@import`・ADR リンク、hooks が呼ぶ存在しないスクリプト）→ 重複候補（文字 3-gram の類似度。断定しない）→ 穴（観点がない・ルールだけでゲートがない）。意図的にやらないものは理由付きで非表示にできます
- Renovate・Dependabot の設定は「依存関係・更新」に入ります。中身にセキュリティ寄りの設定（Renovate の `vulnerabilityAlerts`・`osvVulnerabilityAlerts: true`・`minimumReleaseAge`・`security:` プリセット、Dependabot の `cooldown`・`applies-to: security-updates`）があるときだけ「セキュリティ」にも入ります。Dependabot のセキュリティアップデートや Renovate の既定の脆弱性アラートはリポジトリ設定側で決まるため、ファイルからは判定しません
- 穴の指摘には「塞ぎ方」が付きます。観点ごとに決めた手順（AGENTS.md / CLAUDE.md に書く文例、`.claude/settings.json` の permissions、CI のジョブ、Renovate・Dependabot の設定、PR テンプレートなど）を、リポジトリのパッケージマネージャー・CI・既存ファイルに合わせて出し分けます。文例はコピーして貼れます。GitHub のブランチ保護など、リポジトリ設定で決まるものはその旨を書きます
- 判定はすべて決定的（パス・frontmatter・見出し・設定キー・コマンド名・日英キーワード辞書）。言い換えの重複や意味的な矛盾は拾いません。各エントリに分類の根拠を出します
- 結果は lz-string で圧縮して URL（`#d=`）に載せて共有できます（ファイル本文は含めない。非表示にした指摘も残る）。8,000 文字を超えるときは結果 JSON のダウンロードに切り替え、「結果JSONを開く」で再表示します
- 解析コアは HTML 内の `CORE:BEGIN`〜`CORE:END` に純粋関数としてまとめています（入力は path → 本文、出力は version 付きの JSON）
- 「サンプルで試す」で、矛盾・参照切れ・重複が出るように仕込んだ例を表示します

### prompt guard

`docs/feat/prompt_guard.html`

AI に貼り付ける前の文章から、個人情報・社内情報・認証情報っぽいものを検出して警告するツールです。ルールベース（正規表現＋検証）で、入力はブラウザ内だけで処理し、本文は保存しません。

- 検出対象: 秘密鍵・APIキー・パスワード / マイナンバー・クレジットカード・口座番号・メール・電話・郵便番号・住所・氏名・生年月日 / 機密ラベル・未公開の示唆・社員番号・社内URL・プライベートIP・業績や人事の金額
- 検証: クレカは Luhn ＋ ブランド（IIN・桁数）、マイナンバーはチェックデジット、電話番号は日本の番号体系（携帯 / IP / フリーダイヤル / 固定）
- 重大・要確認・参考の 3 段階でハイライトし、全体を 4 段階で判定
- 社内辞書（会社名・プロジェクト名など）。辞書だけ localStorage に保存
- マスク済みテキスト（`[EMAIL_1]` 形式。同じ文字列は同じ番号）のコピー
- ロジック説明タブ: 処理の流れ・検証ロジック・全ルールの正規表現（ルール定義から自動生成）。正規表現リストを JSON でコピー可能

### ts playground

`docs/feat/ts_playground.html`

TypeScript の Playground です。型チェックとコンパイルは [tsrs](https://github.com/oxc-project/tsrs)（TypeScript 7 の Rust 移植）の WebAssembly 版を Web Worker で動かし、ブラウザ内だけで行います。エディターは Monaco Editor です。

- 型エラーはエディターの波線と「エラー」タブに表示（tsrs の診断を Monaco のマーカーに変換。Monaco 内蔵の TS は補完・ホバー用）。ファイルのタブにもエラー件数を表示
- ファイルツリー（「☰」で表示 / 非表示）: ファイル・フォルダーの作成、名前の変更・移動（ダブルクリック / F2。パスごと書き換えると移動。フォルダーは中身ごと）、ドラッグ＆ドロップで移動、削除（Delete / ⌘⌫。フォルダーは中身ごと）、複製、パスのコピー、折りたたみ。右クリック（「⋯」）メニューとキーボード（↑↓←→ / Enter / Shift+F10）にも対応。ツリーとタブは、tsrs の仮想ファイル・Monaco のモデルと同じファイル一覧を直接操作する。空のフォルダーと折りたたみ状態も保存
- 複数ファイル: `.ts` / `.tsx` / `.mts` / `.d.ts`。実行の起点は名前で決まる（`index.ts(x)` → なければ `main.ts(x)` → なければ最初のファイル。同名が複数ならルートに近いほう。本家 Playground v2 と同じく選ぶ UI はない）。そこから `import` をたどって実行（`./util` / `./util.ts` / `./util.js` のどれでも可）。各ファイルを data: URL のモジュールにして指定子を書き換える方式で、循環 import は実行できない（型チェックは可）
- tsconfig.json（固定）: ルートに常に置き、削除・名前の変更はできない。型チェック・コンパイルはすべて `tsc -p tsconfig.json`（target / strict などもここで指定。ツールバーには設定を置かない）。コメント・末尾カンマ可。`paths` は実行時の import にも効く。実行のために `outDir` / `rootDir` / `noEmit: false` を上書きし、`module` が CommonJS などなら `esnext`、`allowImportingTsExtensions` があれば `rewriteRelativeImportExtensions` を付ける。既定のままの tsconfig.json は共有 URL に入れない（開いたときに足す）
- React（JSX）: tsrs の `jsx: react-jsx` でコンパイルし、`react` / `react/jsx-runtime` / `react-dom` / `react-dom/client` を import できる（React 19 の CommonJS development ビルドを `docs/vendor/` から読み、実行環境の中で評価。警告もコンソールに出る）。型定義（@types/react / @types/react-dom）は tsrs の仮想ファイルの `node_modules/@types` と Monaco に入れる。DOM モードのプレビューには `<div id="root">` がある
- 「▶ 実行」（Ctrl / ⌘ + Enter）で、コンパイル後の JS を隔離環境で実行。実行先は 2 つ
  - **Worker（既定）**: data: URL の Module Worker で実行。オリジンは `null` で、このサイトの保存データ・ページ・外部には届かない。無限ループや重い処理で 2 秒以上応答がなければ `terminate()` で必ず止める。DOM は使えない（型チェックも `webworker` の型定義で行うので、`document` は型エラーになる）
  - **DOM（iframe）**: `sandbox="allow-scripts"` の iframe（srcdoc）で実行し、DOM の変更はプレビュー欄に出る。固まったら iframe を消して止めるが、効くのは iframe を別プロセスで動かすブラウザ（PC の Chrome など）だけ
  - どちらも console の出力はコンソール欄に出て、外部への通信は CSP でブロックされる。スタックトレースは `main.js:行:列`（コンパイル後の JS）で表示
- 実行先の説明はツールバー下のバー（帯）に表示。「×」で閉じられ（閉じた状態は保存）、ヘルプタブの「帯を再表示」で戻せる。ヘルプタブ: 実行先の違い・隔離環境でできること / できないこと・データの扱い・推奨ブラウザ（PC の Chrome）
- 仕切りのドラッグ（タッチ・矢印キーも可）で、エディターと右側の幅、プレビューとコンソールの高さを変更。サイズは保存され、ダブルクリックで元に戻る
- コンパイル後の JS の表示・コピー。コードが動くのは「▶ 実行」を押したときだけ（自動実行はない。共有リンクを開いただけでは動かない）
- `?code=<lz-string で圧縮したコード>`（main.ts 1 つだけのとき）/ `?files=<ファイル名・中身を lz-string で圧縮した JSON>` で共有（「共有」ボタンで URL をコピー。編集中も URL を更新。DOM モードなら `&run=dom` も付く）。公式 Playground の `#code/…` 形式も開けます
- サンプル: TypeScript（1 ファイル）・複数ファイル（import）・React（JSX）・React Todo アプリ（useReducer・コンポーネント分割・paths・ダブルクリックで編集・フィルター）・Lava Lamp（WebGL のメタボール。シェーダー・WebGL の下ごしらえ・配色をファイルに分割。クリックで配色を変更）。読み込み直後の「元に戻す」で前のファイルに戻せる
- 実行するモジュールは data: URL で読み込むので、このツールだけ CSP の `script-src` に `data:` を足している（`<meta name="tool:csp">`）
- `file://` ではワーカーが動かないので、公開 URL か `python3 -m http.server` で開きます

### shell playground

`docs/feat/shell_playground.html`

シェルスクリプトの Playground です。[unkernel](https://github.com/pithings/unkernel)（Linux 7.3 を WebAssembly にしたもの）をページ内で起動し、Debian 13 の bash（既定）か Alpine Linux 3.24 のシェル（ash + BusyBox）をそのまま使います。サーバーは使わず、書いた内容は外部に送られません。

- エディター（Monaco Editor）に Shiki のシェル用ハイライト（VS Code と同じ TextMate 文法。`@shikijs/monaco` で Monaco に接続）。Shiki は npm の配布物を `docs/vendor/` に置き、import map で読み込む
- ターミナル（xterm.js）は Linux の pty につながっていて、vi・top・Ctrl+C・Tab 補完が使える。よく使うコマンドをボタンで入力できる
- エディターのファイルは、起動時と編集のたびに（0.4 秒待って）Linux の `/home/user` に自動で書き出す。ターミナルから `sh ./ファイル名` や `cat` でそのまま使える。同期は「エディター → Linux」の一方向で、ターミナルでの変更はエディターに戻らない（同じファイルをエディターで書き換えると上書き）
- 「▶ 実行」（Ctrl / ⌘ + Enter）で、書き出しを済ませてから、開いているファイルを実行（Debian は `bash ./ファイル名`、Alpine・BusyBox は `sh ./ファイル名`）
- ShellCheck 0.11.0（公式の aarch64 静的バイナリ）を Linux の中で動かし、`-f json1` の結果を Monaco のマーカー（波線）と「問題」タブに出す。指摘をクリックで該当行へ。SC 番号から ShellCheck の wiki に飛べる
- 環境: Debian 13.7（既定。bash、ユーザー `user`、`sudo` 可）/ Alpine 3.24（ash、ユーザー `user`、`sudo` 可）/ BusyBox 最小（root）。以前の既定（Alpine）が保存されている人も一度だけ Debian に切り替わる（`distroV: 2`）。メモリ 512 MB。Linux 側のファイルはメモリ上にあり、状態はタブを離れたときに保存する（下の「中断と再開」）
- 中断と再開: タブが隠れたら SDK の `snapshot({ commit, hold })` でマシンの状態を IndexedDB（`webtools:shell_playground` の `snapshots`、環境ごとに 1 つ）に保存して一時停止し、見えたら続ける。次に開いたときは `createKernel({ restore })` で再開し、シェルは `detachable` で開いておいて `attach()` し直す（ディレクトリ・変数・ファイルが残り、ShellCheck の読み込みも省く）。カーネル・イメージのパスが変わったら使わない。「↺ 再起動」で消して新しく起動
- ファイルの追加・名前の変更（ダブルクリック）・削除。ファイル・環境・幅・帯の状態は `webtools:shell_playground` に保存
- ヘルプタブ: しくみの図、使えるコマンドの分類別の例、使えないもの（`!!`・bash・systemctl・ネットワークなど）と代わりの方法
- サンプル: はじめての sh・パイプとリダイレクト・関数と引数・ログ集計（awk・sort）・ShellCheck の練習
- 読み込むもの: unkernel.wasm（13 MB）・ShellCheck（gzip で 12 MB。シェルが使えるようになった後に読み込む）と、Debian のイメージ（78 MB。URL を渡して必要な部分だけ Range リクエストで読む。サーバーの Range 対応が必要）か Alpine のイメージ（4 MB。まとめて読む）。WebAssembly の JSPI が要るので、PC の Chrome / Edge（137 以降）向け
- unkernel（カーネルは GPL-2.0）・ShellCheck（GPL-3.0）・Alpine のイメージ（BusyBox など GPL-2.0 を含む）・Debian のイメージ（bash・coreutils など GPL-3.0 を中心に GPL-2.0・LGPL など。151 パッケージの一覧は NOTICE.md）は許可リスト外のライセンスで、了承を得て入れている（出典と中身は各フォルダの NOTICE.md）

### desk layout

`docs/feat/desk_layout.html`

デスクの上の配置を考えるためのツールです（タイトルは「デスク配置プランナー」。もとは [taka1156/desktop-layout-planner](https://github.com/taka1156/desktop-layout-planner) の `dlp.html`）。

- デスクの形: I字 / L字（コーナーの向き）と、幅・奥行き（cm）
- アイテム: モニター・ノートPC・デスクトップ本体と、名前とサイズを決めるカスタムアイテム
- 配置: ドラッグで移動、グリッドへの吸着（間隔を選択）、回転（90° ボタン・任意の角度）、サイズ・名前の変更、複製・削除
- レイヤー: アーム / デスク上 / 棚 / 床。個別表示（1 レイヤーだけ）と統合表示、重なり順、一覧のドラッグで並べ替え
- 保存・共有: 配置はこのブラウザに自動保存（`webtools:desk_layout`）。状態を lz-string で圧縮して URL の `#!…` に入れる URL 共有（開いたときは共有 URL → 自動保存 → 初期配置の順に読む）、JSON の書き出し・取り込み（図面へのドロップも可）、PNG（表示サイズの 2 倍・今のテーマの色。選択中のハイライトは入れない）
- 「図面だけ表示」（`?view=hidden`）で設定を隠して図面を大きく表示
- テーマ（自動 / ライト / ダーク）で図面の色も切り替わる。使い方ツアーあり
- アイテムの ID はランダムな 8 文字。共有 URL に重複した ID があれば読み込み時に振り直す（以前の連番 ID では、削除後に共有 URL を開いて追加すると ID が重複し、1 つ選ぶと 2 つ選択される・別のアイテムが編集されることがあった）

### arch diagram

`docs/feat/cf_diagram.html`

Cloudflare・GitHub・フレームワークのアイコンを並べて線で繋ぎ、構成図を描くエディターです（タイトルは「構成図エディター」。最初は Cloudflare 専用だったので、ファイル名・URL は `cf_diagram` のまま）。スマホでも操作できます。

- アイコン: Cloudflare 60 種（コンピュート・ストレージ・AI・ネットワーク・セキュリティ・Zero Trust・観測）、GitHub 16 種（GitHub・Actions・Pages・Repository・Pull Request・Issues・Projects・Codespaces・Copilot など）、ロゴ 33 種（フロントエンド・ツール: Next.js・Nuxt・React・Vue.js・Svelte・Solid・Lit・Web Components・Vite・Vitest・Storybook・Hono / AI・エージェント: Claude・Claude Code・Anthropic・MCP・Gemini / 言語・ランタイム: TypeScript・JavaScript・Node.js・Deno・Bun / パッケージ・ドキュメント: npm・pnpm・Yarn・Renovate・Markdown・Mermaid・draw.io / Web 標準: HTML5・CSS・PWA・WebAssembly）、Octicons すべて（408 種。パレット下の「Octicons（すべて）」を開くか、名前・キーワードで検索すると出る。スマホは検索のみ）、汎用 8 種（ユーザー・ブラウザ・サーバーなど。このツールで描いたもの）。名前で絞り込み
- 置き方: パレットからキャンバスへドラッグ。タップ（クリック）や素早いフリックでも画面中央に追加
- 繋ぎ方: 選んだアイコンの右の ＋ を別のアイコンまでドラッグ。または「🔗 接続」をオンにして 2 つを順にタップ
- 線: ラベル・実線 / 破線・矢印（→ / ↔ / なし）・直線 / カギ線・向きの反転
- アイコンの大きさ: 1 つずつ「小 / 中 / 大 / 特大」を選べる。設定で新しく置くアイコンの大きさを決められ、「すべてに適用」で今あるアイコンをまとめて変えられる（draw.io の書き出しにも反映）
- 枠: グループを囲む枠（見出し・色・塗り）。枠を動かすと中のアイコンも一緒に動く。右下の角で大きさを変更
- テキスト、移動（ドラッグ・矢印キー）、グリッド吸着、複製（Ctrl+D）、削除（Delete）、元に戻す / やり直す（Ctrl+Z / Ctrl+Shift+Z）
- 画面: 何もないところをドラッグで移動、2 本指・Ctrl+ホイールで拡大縮小、「全体」で全体表示
- アイコンの色: Cloudflare・汎用・GitHub（Actions / Pages）で別々に指定。ロゴ（GitHub・フレームワーク）は色を変えない（各ブランドの色。黒のロゴはダーク表示では白）
- 書き出し: SVG / PNG（2 倍）/ draw.io ファイル（.drawio。アイコンは色付きで埋め込み）/ Mermaid（コピー。枠は subgraph）/ JSON（保存・読み込み。キャンバスへのドロップでも開ける）
- draw.io 用アイコンライブラリ（.xml。draw.io の「ファイル → ライブラリを開く」）と、アイコンの URL 一覧（Markdown。Claude などに渡して draw.io の図を描かせる用）も出せる
- 「ℹ️ アイコンのライセンス」タブ: 使っている素材ごとの配布元・ライセンス・扱い、商標の注意、書き出した図を使うときの注意、ライセンス文へのリンク（`#about` で直接開ける。パレット下の出典表示からも開ける）
- 図はこのブラウザの localStorage（`webtools:cf_diagram`）に自動保存
- 書き出しは同じサイトからアイコンを `fetch` するので、`file://` で開いた場合は書き出せない（表示はできる）

#### アイコンのライセンス

- アイコンは [cloudflare/cloudflare-docs](https://github.com/cloudflare/cloudflare-docs/tree/63684d34f7e1c5d0b464535441cbd6bc2d7d11a2/src/icons) の `src/icons/*.svg` から 60 個を**無加工で**コピーし、`docs/vendor/cloudflare-icons/2026-12-03-63684d3/` に置いています（ライセンス文 `LICENSE` と出典・注意書き `NOTICE.md` を同梱）
- ライセンスは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（著作者: Cloudflare, Inc. and contributors）。表示時に SVG フィルターで色を付けるので、書き出した図のアイコンは色を変えた改変物です。書き出す図には出典（`Icons: Cloudflare Developer Documentation (CC BY 4.0), recolored`）を入れられます（既定でオン）
- Cloudflare および各製品の名称・ロゴは Cloudflare, Inc. の商標です。CC BY 4.0 は商標を使う権利を与えないため、アイコンは構成図の中で Cloudflare の製品を指し示すためだけに使います（[商標のガイドライン](https://www.cloudflare.com/trademark/)）。このツールは Cloudflare, Inc. とは関係がなく、承認・後援を受けたものではありません
- npm 配布がない素材なので `tool.py vendor add` は使わず、台帳（`vendor.json`）に `kind: "icon"` で手で登録しています（ライセンスページの「アイコン」に表示）
- GitHub のアイコンは [Octicons](https://github.com/primer/octicons)（`@primer/octicons@19.43.0`、MIT、Copyright (c) GitHub Inc.）の全アイコン（24px 版。ないものは 16px 版）を `tool.py vendor add` で無加工のまま `docs/vendor/octicons/19.43.0/` に置いています
- `mark-github` / `logo-github` / `logo-gist` は GitHub のロゴです。GitHub のロゴは色の変更を含む改変が禁止されているため（[GitHub Logos and Usage](https://github.com/logos)）、このツールではロゴにだけ色を付けず、黒（ダーク表示では白）で表示・書き出しします。Actions / Pages のアイコンはロゴではないので色を変えられます
- フレームワーク・ツールのロゴは [Simple Icons](https://simpleicons.org)（`simple-icons@16.39.0`、CC0 1.0。Storybook・JavaScript・Deno のアイコンは MIT）から 33 個を `tool.py vendor add` で無加工のまま `docs/vendor/simple-icons/16.39.0/` に置いています（`DISCLAIMER.md` と、アイコンごとのライセンスを書いた `NOTICE.md` を同梱）。**Vue.js のロゴだけは [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**（[vuejs/art](https://github.com/vuejs/art)。表示・非営利・継承）で、Vue.js のロゴを含む図は営利目的で使えず、配布するときは同じライセンスになります（2026-12-04 了承）。Yarn のロゴも [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（[yarnpkg/assets](https://github.com/yarnpkg/assets)）で、出典の表示が必要です（2026-12-05 了承）。ロゴは各ブランドの色のまま表示し、色は変えません（黒のロゴだけダーク表示で白）。名称・ロゴは各社・各プロジェクトの商標で、使うときは各ブランドのガイドラインに従います
- 書き出す図の出典は、使っている素材のぶんだけ入ります（例: `Icons: Cloudflare Developer Documentation (CC BY 4.0, recolored) / GitHub Octicons (MIT) / Simple Icons (CC0)`。Vue.js や Yarn のロゴを使うと `Vue.js logo: vuejs/art (CC BY-NC-SA 4.0)`・`Yarn logo: yarnpkg/assets (CC BY 4.0)` も入る。1 素材 1 行）

## Claude に頼むとき

このリポジトリで作業している Claude（claude.ai でリポジトリを繋いだ会話、または Claude Code）は、`.claude/skills/` のスキルを使います。

| 言い方の例 | スキル | やること |
| --- | --- | --- |
| 「この HTML を tool に入れて」 | `tool-publish` | 崩れ修正 → 説明・名前付け → 一覧更新 → README 追記 → push |
| 「〜するツールを作って」 | `tool-style` | デザイン規約とテンプレートに沿って新規作成 |
| 「さっきの処理をツールにして」 | `tool-from-chat` | 会話内容をツール化して登録まで |
| 「〜ライブラリを使いたい」「〜を最新版に上げて」 | `tool-vendor` | ライセンス確認 → `docs/vendor/` に配置・台帳登録 → ライセンスページ再生成 |

新しい会話では最初に「taka1156/tool リポジトリで作業して」と伝えるとスキルが効きます。

## 構成

```text
.
├── docs/                      # 公開フォルダ（ここだけを公開する）
│   ├── index.html             # ツール一覧（一覧部分は自動生成）
│   ├── CNAME                  # 独自ドメイン
│   ├── licenses.html          # 使用ライブラリ・フォントとライセンスの一覧（一覧部分は自動生成）
│   ├── assets/                # favicon.ico / apple-touch-icon.png / ogp.png
│   ├── vendor/                # 外部ライブラリ・フォント・アイコン（配布物をそのまま。LICENSE 同梱。台帳は vendor.json）
│   └── feat/                  # 各ツールの HTML（公開 URL は /feat/NAME.html）
├── scripts/tool.py            # 取り込み・崩れチェック・メタ情報・一覧生成
├── .claude/skills/            # tool-style / tool-publish / tool-from-chat / tool-vendor
└── .github/workflows/         # push 時に一覧を再生成
```

## 仕組み

- ツール = `docs/feat/` 直下の `*.html`。一覧の情報は各ツールの `<head>` から読みます

  ```html
  <meta name="description" content="一覧に出る説明">
  <title>OGP画像ジェネレーター</title>
  <meta name="tool:name" content="ogp">
  <meta name="tool:category" content="画像系">
  <meta name="tool:date" content="2026-10-17">
  ```

- `docs/index.html` の `// TOOLS:BEGIN`〜`// TOOLS:END` は自動生成です。手で編集しません（分類ごとに見出しを付け、その中は新しい順。分類の種類と表示順は `scripts/tool.py` の `CATEGORIES`）
- 外部ライブラリ・フォントは `docs/vendor/` に置き、台帳 `docs/vendor/vendor.json` に登録します（`tool.py vendor add`）。`docs/licenses.html` の `LICENSES:BEGIN`〜`LICENSES:END` は台帳と各ツールの参照から自動生成です（使っているツールも自動判定）
- 全ページの `<!-- tool:head -->` ブロック（canonical・アイコン・OGP）も自動生成です。og:title は「title | tool」、og:description は description から作られます
- 各ツールのフッターに「← 一覧に戻る」ボタン、一覧ページに「更新」ボタン（キャッシュを避けて再読み込み）があります
- master に `docs/**/*.html` が push されると、GitHub Actions が一覧を再生成します（GitHub の画面から HTML を直接アップロードしても載ります）

## 手でやる場合

```bash
python3 scripts/tool.py add ~/Downloads/foo.html foo   # docs/feat/foo.html として取り込む
python3 scripts/tool.py new foo                        # またはテンプレートから新規作成
python3 scripts/tool.py lint foo --fix --backlink      # 崩れチェック・修正（全ツールは --all）
python3 scripts/tool.py meta foo --name foo --desc "…" --category 画像系 --date
python3 scripts/tool.py build                          # 一覧を再生成
python3 scripts/tool.py list                           # 一覧を表示
python3 scripts/tool.py vendor add marked@12.0.2 --file marked.min.js   # ライブラリを docs/vendor/ に追加
python3 scripts/tool.py vendor list | check            # 台帳の一覧・確認
```

## 注意点

- 画像処理と設定ファイル生成はブラウザ内で行われます。画像や入力内容を外部サーバーへ送信する処理はありません（ai rules audit の GitHub 入力だけは、指定したリポジトリのファイルを GitHub から取得します）。
- 全ページに CSP（`<meta http-equiv="Content-Security-Policy">`）を入れ、同じドメイン以外からの読み込みや外部への通信（fetch など）をブラウザ側でも制限しています（ページ遷移による送信など、CSP で止められないものもあるため「禁止」ではなく「制限」）。`tool.py` が `<meta charset>` の直後に自動で入れます（ポリシーは `scripts/tool.py` の `CSP_POLICY`）。ツールごとに必要な分だけ `<meta name="tool:csp">` で足せます（`blob:` / `data:` / `'wasm-unsafe-eval'` のみ。外部ドメインは不可。例外は `scripts/tool.py` の `CSP_EXTRA_HOSTS` に載せた了承済みのものだけで、今は ai rules audit が GitHub から取得するための `connect-src https://api.github.com https://raw.githubusercontent.com`。例: ts playground の `script-src 'wasm-unsafe-eval' data:; worker-src blob: data:`）。開発者ツールのネットワークタブで、外部への通信がないことを確認できます。
- 外部ライブラリ・フォントは外部 CDN から読み込まず、`docs/vendor/` に置いたもの（npm 配布物を無加工・LICENSE 同梱）を同じドメインから配信しています。一覧は `docs/licenses.html`（公開 URL の `/licenses.html`）。
- `wrangler_config.html` で生成した設定値は、Cloudflare Workersのプロジェクトに合わせて内容を確認してから使用してください。
