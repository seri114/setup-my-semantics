# setup-my-semantics

[my-semantics](https://github.com/sonesuke/my-semantics) 流の開発を T3 Code のスレで回すためのセットアップスキルです。

役割と Issue・PR の書き方の正本は my-semantics にあり、このリポジトリは T3 Code での実現（配置・合図・スコープ）だけを持ちます。

- 起票スレ: 困りごとを Issue にし、要件の中身を人と詰める
- Requestor スレ: スコープ内の Issue の構造を整え、Ready になったら子に実装させる
- PM スレ: 一歩ごとに決まりを見張り、破れを Requestor スレに手当てとして送る

規約は [SKILL.md](./SKILL.md) にあります。

## 実行

T3 Code のスレで `/setup-my-semantics [対象プロジェクトのパス] [起票スレの題]` と入力します。スレを立てる前に構成を見せて承認を求めます。

## 立ったスレの使い方

| スレ | 伝えること | 返ってくるもの |
| --- | --- | --- |
| 起票 | 困りごと（「〇〇が使いづらい」でよい）。詰めるときの問いにはここで答える | Issue 番号。詰め終わると Requestor スレへ「取りかかってよし」を送る |
| Requestor | 「#N は保留」「#N を分解して」「#N は自分でやる」 | Ready な Issue の実装と、PR の link |
| PM | 特にない。報告を受けるだけ | 「異常なし」か、破れとその相手先 |

人がすることです。

- Issue が出たら読む。実装前に直すのがいちばん安い。
- PR が届いたら GitHub で読み、承認して merge する。実装に不満があれば PR にレビューを書く。Requestor スレが拾って直させる。
- 要求に不満があれば起票スレに伝える。Issue を書き直して、Requestor スレに出し直させる。
- 「私がキックしてよいか」という提案には、assignee を付け替えて答える。

## インストール

T3 Code の glm-acp-agent は `~/.claude/skills/<name>/SKILL.md` からコマンドを読み、シンボリックリンクは読み飛ばします。そのため、直接 clone します。

```sh
git clone https://github.com/seri114/setup-my-semantics ~/.claude/skills/setup-my-semantics
```

`.agents/skills/` を読むエージェントで使うときは、`~/.agents/skills/setup-my-semantics` からリンクします。

## my-semantics を読めるようにする

対象プロジェクトが my-semantics 以外のとき、スキルはそのプロジェクトの `trackedFolders` に my-semantics のチェックアウトを足します。my-semantics を T3 のプロジェクトとして登録しておいてください。
