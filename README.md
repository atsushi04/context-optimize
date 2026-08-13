# context-optimize

Claude Code のセッション開始時に消費されるトークンを、対話形式で最適化するプラグインです。

一方的に削除するのではなく、**可視化 → 提案 → 判断 → 実施** の4ステップで安全に最適化します。

---

## こんなときに使う

- Claude Code を起動するたびにトークンをたくさん消費している気がする
- インストールしたプラグインが増えすぎて、どれが使われているかわからない
- エージェント定義ファイルや CLAUDE.md が肥大化してきた
- コンテキストウィンドウを整理したいけど、何を消してよいか判断できない

## デモ

```
あなた: context整理して

Claude: /context の結果を確認するね！

📊 現在のコンテキスト使用状況
---
Skills:        12,450 tokens  ← ここが大きい
Custom Agents:  2,100 tokens
Memory files:   1,800 tokens
System tools:   3,200 tokens（操作不可）
---

削減候補を整理したよ：

🟢 削除推奨
  - example-skills プラグイン（document-skillsと内容が重複）→ -2.5k
  - write-article エージェント（使用形跡なし）→ -0.8k

🟡 要判断
  - frontend-design プラグイン（最後に使ったのはいつ？）

🔵 保持
  - superpowers（コアスキル）
  - memory files（CLAUDE.md）

どれを削除する？
```

---

## インストール

### これは何のツール？（最初に）

context-optimizeは **Claude Code** というツール専用のプラグインです。ブラウザやスマホアプリで使う普通のClaude（claude.aiのチャット画面）とは別物なので、まずここを間違えないようにしてください。

- ❌ claude.ai のチャット画面 → context-optimizeは**使えません**
- ✅ Claude Code（ターミナルアプリ・デスクトップアプリ・VS Code拡張・JetBrains拡張・Web版のどれでもOK）→ 使えます

「自分が使ってるのはどっち？」がわからない場合は、下の「Claude Codeをまだ使ったことがない方」から順番に進めてください。

### すでにClaude Codeを使っている方（最短ルート）

Claude Codeのセッション内（`>` の入力欄がある対話画面）で、以下の2行を1行ずつ入力してEnterを押すだけです。**ターミナルに直接打つのではなく、`claude` で開いた対話画面に入力してください。**

```
/plugin marketplace add atsushi04/context-optimize
/plugin install context-optimize@context-optimize
```

インストール後に `Run /reload-plugins to activate.` と表示されたら `/reload-plugins` を実行してください。あとは「context整理して」と話しかけるだけです。

### Claude Codeをまだ使ったことがない方向け・詳しい手順

**Step 0. 契約プランを確認する**

Claude Codeを使うには、Claude Pro / Max / Team / Enterprise のいずれかの契約、またはAnthropic ConsoleのAPIキーが必要です。無料プランでは使えません。

**Step 1. ターミナルを開く**

- Mac: 「ターミナル」または「Terminal」アプリを開く（Launchpadやスポットライト検索`⌘+Space`で「ターミナル」と検索）
- Windows: 「PowerShell」を開く（スタートメニューで「PowerShell」と検索）

「ターミナル？何それ」という場合は、Mac・Windowsどちらも標準搭載されている黒い（または白い）文字だけの画面のアプリです。ここにコマンドを1行ずつ入力していきます。

**Step 2. Claude Code本体をインストールする**

開いたターミナルに、以下のどれか1つをコピペしてEnterを押してください（Macなら1つ目、Windowsなら2つ目がおすすめ）。

```bash
# Mac / Linux
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows（PowerShell）
irm https://claude.ai/install.ps1 | iex
```

Node.jsが既に入っている環境なら、npm経由でも入れられます:

```bash
npm install -g @anthropic-ai/claude-code
```

インストールが終わったら、同じターミナルで以下を打って確認してください。バージョン番号が表示されればOKです。

```bash
claude --version
```

うまくいかない場合は、[公式インストールガイド](https://docs.anthropic.com/en/docs/claude-code/quickstart)を確認してください。

**Step 3. Claude Codeを起動する**

context-optimizeは、普段使っているどのプロジェクトのディレクトリでもそのまま使えます。新しいワークスペースを作る必要はありません。

```bash
cd ~/your-project
claude
```

初回はログインを求められるので、画面の指示に従ってブラウザでログインしてください。ログインが終わると、ターミナルの中に対話画面（Claude Codeのセッション）が開きます。**これ以降のコマンドは、このターミナルではなく、この対話画面の中に入力します。**

> 💡 デスクトップアプリ / VS Code拡張 / JetBrains拡張 / Web版を使う場合も、Claude Codeのセッションが開いたら操作は同じです。以降の手順の「対話画面に入力する」を、そのまま自分が使っている画面に読み替えてください。

**Step 4. context-optimizeをインストールする**

開いた対話画面（プロンプトに `>` のような入力欄がある画面）に、以下を1行ずつ入力してEnterを押してください。

```
/plugin marketplace add atsushi04/context-optimize
```

完了したら、続けて：

```
/plugin install context-optimize@context-optimize
```

`Run /reload-plugins to activate.` と表示された場合は `/reload-plugins` を実行してください。

**Step 5. 使ってみる**

同じ対話画面で:

```
context整理して
```

### 他のインストール方法（プラグインシステムを使わない場合）

チームで共有せず、自分のグローバル設定にだけ軽く置きたい場合はこちら。

```bash
mkdir -p ~/.claude/skills/context-optimize
curl -o ~/.claude/skills/context-optimize/SKILL.md \
  https://raw.githubusercontent.com/atsushi04/context-optimize/main/skills/context-optimize/SKILL.md
```

Claude Codeを再起動すれば、通常のスキルとして認識されます（プラグインのマーケットプレイス登録は不要です）。

リポジトリをまるごと手元に置いておきたい場合は、cloneしてローカルパスをマーケットプレイスとして追加することもできます（対話画面内で実行）。

```bash
git clone https://github.com/atsushi04/context-optimize.git
```

```
/plugin marketplace add ./context-optimize
/plugin install context-optimize@context-optimize
```

### つまずきやすいポイント

- **`claude: command not found` と出る** → Step 2のインストールが完了していないか、ターミナルを再起動していない可能性があります。ターミナルを一度閉じて開き直してから`claude --version`を試してください
- **`/plugin`と打ってもコマンドとして認識されない** → ターミナルに直接打っていませんか？ `claude`と打ってセッションを開始した**後**の対話画面に入力してください
- **claude.aiのチャット画面で試している** → context-optimizeはそこでは動きません。上記のClaude Codeを別途インストールしてください
- **`/context` コマンド自体が使えない** → お使いのClaude Codeのバージョンが古い可能性があります。`claude --version`で確認し、`npm install -g @anthropic-ai/claude-code@latest` 等で更新してください

---

## 使い方

Claude Code のチャットで以下のフレーズを入力するだけ：

```
context整理して
```

```
トークン最適化して
```

```
使っていないプラグイン削除して
```

```
context optimize
```

---

## ワークフロー

```
Step 1: 現状可視化
  → /context コマンドで各カテゴリのトークン消費を確認

Step 2: 改善点の提案
  → 削除推奨・要判断・保持 に分類して提示

Step 3: ユーザー判断
  → 何を削除するか確認を取る（ここで止まる）

Step 4: 最適化実施
  → 承認されたものだけ実行
```

**ポイント：確認なしに何も削除しません。**

---

## 削減効果の目安

| 対応 | 削減トークン（目安） |
|:----|:----------------|
| 重複プラグイン削除（1プラグイン） | 2〜3k |
| 未使用プラグイン10個削除 | 3〜5k |
| Custom Agents削除（6ファイル） | 1〜2k |
| CLAUDE.md 更新履歴削除 | 0.3〜0.5k |

---

## 注意事項

- プラグイン削除後は **Claude Code の再起動が必要**（同セッション内では反映されない）
- 削除したプラグインは `claude plugin install <plugin-name>@<marketplace-name>`（または `/plugin install`）で再インストールして復元できます
- CLAUDE.md の変更は git で管理されているため、削除しても git 履歴から復元可能です

---

## プラグイン構成

```
context-optimize/
├── .claude-plugin/
│   ├── plugin.json           # プラグインマニフェスト
│   └── marketplace.json      # マーケットプレイス定義
├── skills/
│   └── context-optimize/
│       └── SKILL.md          # スキル定義
├── README.md
└── LICENSE
```

---

## ライセンス

MIT License
