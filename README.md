<!--
このファイルの正は Taskail 本体の worker/public/README.md です。
リリースのコマンドが公開リポジトリへ写すので、ここで直接直さないでください。
-->

# Taskail ローカルワーカー

[Taskail](https://github.com/take-p/taskail) のタスクを AI に依頼したときに、
**手元のマシンで `claude -p` を起動する**常駐プロセスの配布先です。

このリポジトリにあるのは配布物と取得手順だけで、ソースは本体（非公開）にあります。

## 前提

- `claude` が入っていて、サブスクでログイン済み
- Taskail の MCP サーバーが `claude mcp add` で登録済み（`/mcp` で認可まで済ませておく）
- Codex でも動かすなら `codex` が入っていること（任意。[Codex で動かす](#codex-で動かす)）
- Antigravity（Gemini）でも動かすなら `agy` が入っていること（任意。[Antigravity で動かす](#antigravity-で動かす)）
- MCP の認可は、どの CLI でも `taskail-worker login` と同じ Taskail のアカウントで行うこと（違うと Taskail のツールがすべて断られます）

**AI の実行コストは、あなた自身の Claude（Codex なら ChatGPT、Antigravity なら Google）のサブスクが負担します。**
Taskail のサーバーは Anthropic の API キーを持ちません。

## 入れかた

```sh
curl -fsSL https://raw.githubusercontent.com/take-p/taskail-worker/main/install.sh | sh
```

`~/.local/bin/taskail-worker` に入ります。Node は要りません（単一バイナリ）。
落としたものは SHA256 を照合してから置きます。入っている版は `taskail-worker --version` で分かります。

**動いているワーカーは、新しい版を自分で入れて起動し直します**（自動更新）。公開から1時間たった版を、
署名と SHA256 を確かめてから、**実行中の依頼が無いときに**差し替えます（走っている依頼は止めません）。
新しい版で起動できなければ、前の版に戻してその版を飛ばします。止めたいときは `config.json` に `"autoUpdate": false` を書きます。

手で新しい版にするときは、**ワーカーを止めてから** `taskail-worker update` を実行し、起動し直します
（署名と SHA256 を確かめてから差し替えます。ワーカーが動いている間は差し替えません）。
`update` が無い版（実行すると「使い方」が出る）は、初回だけ、ワーカーを止めて上のコマンドで入れ直してください。

### 1. ログインする

```sh
taskail-worker login
```

メールアドレスとパスワードを聞かれます。**パスワードは保存されません。**
交換して得た refresh token だけが `~/.taskail/credentials.json` に 0600 で置かれます。

### 2. `~/.taskail/config.json` を書く

マシンごとに違う情報（作業ディレクトリのパスなど）はサーバーに持たせず、ここに置きます。

```json
{
  "workerName": "MacBook",
  "mcp": {
    "server": "taskail",
    "url": "https://<Taskail のドメイン>/api/mcp"
  },
  "claude": {
    "permissionMode": "acceptEdits"
  },
  "projects": [
    { "projectId": "<Taskail のプロジェクト ID>", "path": "~/projects/myrepo" }
  ],
  "defaultPath": "~/.taskail-workspaces"
}
```

| キー | 既定 | 意味 |
| --- | --- | --- |
| `workerName` | ホスト名 | 画面に出す名前 |
| `workerId` | 自動生成 | **手で書かない。** 初回起動時に書き戻されます |
| `mcp.server` | `taskail` | `claude mcp add` で付けた名前と**必ず一致させる**。ずれると OAuth を引けず未認可になります |
| `mcp.url` | 必須 | Taskail の `<origin>/api/mcp` |
| `mcp.strict` | `true` | 他の MCP を混ぜない |
| `agent.sandbox` | `true` | AI が走らせるコマンドをサンドボックスに閉じ込めます（[下記](#サンドボックス)）。`false` のときだけ外れます。Claude・Codex・Antigravity のどれにも効きます |
| `agent.timeoutMinutes` | `60` | 1回の実行の上限（分）。`0` で無制限。Claude・Codex・Antigravity のどれにも効きます |
| `claude.permissionMode` | `acceptEdits` | **`manual` にしないこと**（ヘッドレスで必ず固まります） |
| `claude.allowedTools` | Read/Edit/Write/Glob/Grep/**WebSearch** + `mcp__<server>__*`（サンドボックスを外したときは Bash も） | **自動承認する一覧**です（使えるツールの制限ではありません）。**書くと既定が丸ごと置き換わる**ので `mcp__<server>__*` を必ず含めてください（タスクの削除 `delete_task` だけは、書いても使わせません）。`WebFetch` は既定に含みません（無人実行では、取得先のページに書かれた指示を読んでしまう経路になるため） |
| `claude.webFetch` | `false` | `true` で `WebFetch` を自動承認に足します（`claude.allowedTools` を書いているときはその一覧に足します）。取ってくる URL に情報を載せて外へ送れるようになる点に注意してください |
| `claude.allowedDomains` | `[]` | サンドボックスの中のコマンドから繋いでよいホストを足します（`"example.com"` か `"example.com:8080"`。ワイルドカード・スキーム・パス、`localhost` 以外のドットの無いホスト、1〜65535 の外や先頭が 0 のポートは起動時のエラー）。サンドボックスを外していると効きません |
| `projects[]` | 必須 | **ファイルが手元にある**プロジェクトの申告。`defaultPath` があれば空でもよい |
| `projects[].path` | 必須 | 作業ディレクトリ。**git リポジトリのルートを指すと worktree で隔離されます** |
| `projects[].sandbox` | なし（`agent.sandbox` に従う） | そのプロジェクトだけサンドボックスの有無を上書きします |
| `defaultPath` | なし | リポジトリを持たないプロジェクト用の作業ディレクトリの根。書くと申告外の依頼も引き受けます |
| `maxConcurrent` | `10` | 同時に実行する数の上限。マシンのメモリが足りなければ、これより少なく抑えます。上限に空きがあっても、マシンのメモリや CPU に余裕が無い間は次の実行を始めずに待ちます。待っている依頼は、画面の「強制実行」で先に始められます（メモリが危険な状態の間を除きます） |
| `logRetentionDays` | `14` | 生ログ（`~/.taskail/logs/`）を残す日数。`0` で消さない |
| `autoUpdate` | `true` | 新しい版を自分で入れて起動し直すか。`false` なら知らせるだけ |

`agent.sandbox` / `agent.timeoutMinutes` は以前 `claude.sandbox` / `claude.timeoutMinutes` でした。
古い名前もそのまま読むので、書き直さなくても動きます。`claude.model` は廃止しました（モデルは画面で選びます）。

**手元にファイルが無いプロジェクトを `projects[]` に書かないでください。**
他のワーカーはこの申告を見て「そちらが担当する」と判断します。

### サンドボックス

チャットやノートには依頼者以外のメンバーも書けるので、そこに仕込まれたコマンドを AI が実行してしまう
おそれがあります。既定では AI のコマンドを Claude Code のサンドボックスに閉じ込めます。

- コマンド（Bash）が書き込めるのは作業ディレクトリ（worktree）と一時ディレクトリだけ
- Claude Code の自動メモリには書き込めません（今あるメモリは読まれます。サンドボックスを外した実行では書けます）
- サンドボックスの中のコマンド（Bash）が通信できるのは Taskail の Supabase と、`claude.allowedDomains` に書いたホストだけ（Codex と Antigravity は通信を絞れないので無制限）。GitHub の公開リポジトリを clone させるなどで要るときは `github.com` を足してください。`claude.webFetch` で許した `WebFetch` には、この Bash の通信の許可リストは掛かりません
- `~/.taskail`・`~/.ssh`・`~/.aws`・`~/.config/gh`・`~/.codex`・`~/.gemini`・`~/Library/Keychains`（macOS のキーチェーン）などは読めません
- `git fetch / pull / push origin …` だけはサンドボックスの外で動きます

`pnpm install` や Docker を使うコマンドのように、そのままでは動かないものがあります。要るものは
**そのマシンの `~/.claude/settings.json`** の `permissions.allow` と `sandbox.excludedCommands` に、
引数まで書いて絞って足してください（足したコマンドはサンドボックスの外で動きます）。

### 3. 起動する

```sh
taskail-worker start
```

待機に入ります。タスクかプロジェクトのチャットで**人間が** AI をメンションすると起動します
（`@<モデル ID>` か `@sonnet` のような別名で呼びます。担当者を AI にするだけでは動きません）。

## 動きかた

- **複数の依頼を同時に実行します。** 既定は最大10件で、マシンのメモリに合わせて自動で抑えます。
  タスクごとに worktree が分かれているためで、同じタスクの依頼は並べません
- **モデルは依頼で呼ばれたものを使います。** 使えるモデルは `claude` から取って Taskail に申告し
  （起動時と、その後も定期的に）、画面の候補に出ます
- **git リポジトリのルートで動くときは、作業ブランチにコミットして origin に push します。**
  main への push と Pull Request は行いません。プロジェクトの「高度な設定」で
  「ワーカーに main へのマージと push を許可」をオンにすると、**チャットで main への反映を指示されたときだけ**、
  origin の main を取り込んで検証し、`--no-ff` のマージコミットで main に push します（force push はしません）
- **失敗してもリトライしません。** 理由をタスクチャットに書き、ステータスを「問題発生」にします
- 生の実行ログは `~/.taskail/logs/<日付>/` に残ります。**サーバーには送りません**
  （ファイルの中身が混ざるため）。既定14日で消えます
- 実行中に `claude` から届くサブスクの利用枠（5時間枠・7日枠の使用率）は Taskail に送り、画面に出します
- 実行は `claude --resume <session id>` で辿れます

### Codex で動かす

`codex` が入っているマシンでは、ワーカー専用の家（`~/.taskail/codex`）でログインすると
Codex のモデルも画面の候補に並びます。どちらで動かすかは呼んだモデルで決まります。

```sh
taskail-worker codex-login
```

ChatGPT と Taskail の MCP にログインします（あなたの `~/.codex` には触りません）。
ログインしたらワーカーを起動し直してください。

### Antigravity で動かす

`agy`（Antigravity CLI）が入っているマシンでは、ワーカー専用の家（`~/.taskail-antigravity`）でログインすると
Antigravity の Gemini 系のモデル（例: `@gemini-3.8-flash-high`）も画面の候補に並びます。
effort はモデルの ID に入っているので、`:<effort>` は付けません。

```sh
taskail-worker antigravity-login
```

`agy` が開くので、Google アカウントでサインインし、`/mcp` で Taskail の MCP を認証してから終了してください
（あなたの `~/.gemini` には触りません）。ログインしたらワーカーを起動し直してください。

## 対応プラットフォーム

| | |
| --- | --- |
| macOS | Apple Silicon のみ。**Intel Mac は非対応** |
| Linux | arm64 / x64。**`libatomic1` が要ります**（`sudo apt install libatomic1`）。Claude Code のサンドボックスに **`bubblewrap` と `socat`** も要ります（`sudo apt install bubblewrap socat`。無いと AI の実行がすべて失敗します）。Windows は WSL2 の中で linux-x64 を使ってください |

macOS のバイナリは ad-hoc 署名のみで公証していないため、Gatekeeper の警告が出ます。

## インストーラーの環境変数

| | |
| --- | --- |
| `TASKAIL_INSTALL_DIR` | 置き場所（既定 `~/.local/bin`）。sudo が要る場所なら sudo 付きで実行 |
| `TASKAIL_VERSION` | 版の固定（既定 `latest`）。例: `worker-v0.1.0` |

## ワーカーの環境変数

| | |
| --- | --- |
| `SUPABASE_URL` / `SUPABASE_ANON_KEY` | 接続先。バイナリに焼き込んだ既定値を上書きします（自分で Taskail を立てた場合） |
| `TASKAIL_HOME` | 設定・資格情報・ログの置き場所（既定 `~/.taskail`）。1台で複数立てるときに分けます |
