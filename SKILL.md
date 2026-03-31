---
name: context-optimize
description: Use when the user wants to reduce session start token usage, clean up unused plugins or skills, optimize context window, or asks about what's consuming context. Triggers on phrases like "context整理して", "トークン最適化して", "使っていないプラグイン削除して", "contextを削りたい", "コンテキスト最適化", "context optimize".
---

# Context Optimize

## Overview

Claude Codeのセッション開始時に消費されるトークンを、ユーザーとの対話形式で最適化するスキル。一方的に削除するのではなく、**可視化→提案→判断→実施** の4ステップで進める。

## ワークフロー

```
1. 現状可視化  →  /context コマンドで現状確認
2. 改善点提案  →  カテゴリ別に削減候補を整理して提示
3. ユーザー判断 →  削除・保持を確認してから動く
4. 最適化実施  →  承認されたものだけ実行
```

**原則：ユーザーの確認なしに何も削除しない。**

---

## Step 1: 現状可視化

`/context` コマンドの結果をユーザーに見せながら、各カテゴリの消費トークンを確認する。

着目すべきカテゴリ：

| カテゴリ | 削減ポテンシャル | 確認ポイント |
|:--------|:--------------|:-----------|
| **Skills** | 高 | 重複・未使用プラグイン |
| **Custom Agents** | 中 | 使っていないエージェント定義ファイル |
| **Memory files** | 低〜中 | CLAUDE.mdの更新履歴・冗長な記述 |
| **System tools (deferred)** | 操作不可 | 参考情報として確認のみ |

---

## Step 2: 改善点の提案

カテゴリごとに「削除候補」と「保持推奨」を分けて提示する。

### Skills（プラグイン重複チェック）

インストール済みプラグインを確認：
```bash
claude plugin list
```

重複・削減パターンの例：
- 同一内容のスキルが複数のプラグインに含まれている場合 → 片方を削除
- 単独プラグインとして存在するスキルが、別プラグインにも含まれている場合

### Custom Agents

```bash
ls ~/.claude/agents/          # グローバル
ls .claude/agents/            # プロジェクト
```

使用頻度が低いエージェント（特定スキル専用のもの）は削除候補。

### Memory files（CLAUDE.md）

削除しても安全な内容：
- `## 更新履歴` セクション（変更は git で管理されている）
- 重複している基本情報（グローバルとプロジェクト両方に同じ内容がある場合）

---

## Step 3: ユーザー判断

提案を表形式で整理し、ユーザーに確認を取る。

```
🟢 削除推奨（使用形跡なし）
🟡 要判断（たまに使う可能性あり）
🔵 保持（明らかに使っている）
```

**確認の型：**
> 「以下を削除しようと思うけど、どうする？」と聞き、承認されたものだけ実施する。

---

## Step 4: 最適化実施

### プラグインのアンインストール

```bash
claude plugin uninstall <plugin-name>
```

注意：sandbox制限でエラーになる場合は `dangerouslyDisableSandbox: true` が必要。

### スキルファイルの削除

```bash
rm ~/.claude/skills/<skill-name>/SKILL.md
rmdir ~/.claude/skills/<skill-name>
```

### エージェントファイルの削除

```bash
rm ~/.claude/agents/<agent-name>.md
```

### CLAUDE.mdのスリム化

`## 更新履歴` セクションをEditツールで削除する。

---

## 効果の目安

| 対応 | 削減トークン（目安） |
|:----|:----------------|
| 重複プラグイン削除（1プラグイン） | 2〜3k |
| 未使用プラグイン10個削除 | 3〜5k |
| Custom Agents削除（6ファイル） | 1〜2k |
| CLAUDE.md更新履歴削除 | 0.3〜0.5k |

**変更はセッション再起動後に反映される。** 同セッション内では `/context` に反映されない場合がある。

---

## 注意事項

- プラグイン削除は**アンインストール後にClaude Codeを再起動**しないと反映されない
- `dangerouslyDisableSandbox: true` が必要な操作はユーザーに一言断りを入れる
- 削除したスキル・エージェントは再インストールで復元可能
