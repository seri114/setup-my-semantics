# setup-my-semantics

[my-semantics](https://github.com/sonesuke/my-semantics) 流の開発を T3 Code のスレで回すためのセットアップスキルです。

役割と Issue・PR の書き方の正本は my-semantics にあり、このリポジトリは T3 Code での実現（配置・合図・スコープ）だけを持ちます。

- 起票スレ: 困りごとを Issue にし、要件の中身を人と詰める
- Requestor スレ: スコープ内の Issue の構造を整え、Ready になったら子に実装させる
- PM スレ: 一歩ごとに決まりを見張り、破れを Requestor スレに手当てとして送る

規約は [SKILL.md](./SKILL.md) にあります。

## 使い方

T3 Code のスレで `/setup-my-semantics [対象プロジェクトのパス] [起票スレの題]` と入力します。スレを立てる前に構成を見せて承認を求めます。

## インストール

T3 Code の glm-acp-agent は `~/.claude/skills/<name>/SKILL.md` からコマンドを読み、シンボリックリンクは読み飛ばします。そのため、直接 clone します。

```sh
git clone https://github.com/seri114/setup-my-semantics ~/.claude/skills/setup-my-semantics
```

`.agents/skills/` を読むエージェントで使うときは、`~/.agents/skills/setup-my-semantics` からリンクします。

## my-semantics を読めるようにする

対象プロジェクトが my-semantics 以外のとき、スキルはそのプロジェクトの `trackedFolders` に my-semantics のチェックアウトを足します。my-semantics を T3 のプロジェクトとして登録しておいてください。
