---
name: setup-my-semantics
description: T3 Code で my-semantics 流の開発を回す 3 種のスレ（起票スレ・Requestor スレ・PM スレ）を立てて互いの link を渡す。スコープ・合図・キック・PM の検査の規約も置く。「setup-my-semantics」「PM スレを立てて」などで使う。
argument-hint: "[対象プロジェクトのパス] [起票スレの題（指定したときだけ起票スレも立てる）]"
---

# my-semantics 流のスレを T3 Code で立てる

my-semantics は開発の役割（Requestor・Developer・承認者・ProjectManager）と Issue・PR の書き方の正本で、スレをどう立てるかは決めていない。このスキルは T3 Code での実現（配置・合図・スコープ）を決める。

## 前提

- 正本は GitHub の Issue と PR です。スレは役割を担う作業場所で、状態はリポジトリから導きます。
- 組はリポジトリと人につき 1 つです。組には起票スレが複数、Requestor スレが 1 本、PM スレが 1 本あります。リポジトリが複数あれば組も複数になり、違うリポジトリの組は関わりません。1 つのリポジトリに人が複数いれば人ごとに組が立ち、スコープで衝突を避けます。
- 1 回の実行で立てるのは 1 つのリポジトリの組です。別のリポジトリにも立てるときは、対象を変えてもう一度実行します。
- 実装は都度の子（`delegate_task`）、承認は人です。

## ユーザーに問うこと

決められるものは決めて最後に報告します。問うのは、条件が揃ったときの次の 3 つと、最後の構成の承認です。3 つは手順 1 と 3 で条件が揃ったら 1 回の `ask_user_question` にまとめ、承認は手順 4 で求めます。

| 何を | いつ | 既定 |
| --- | --- | --- |
| 自分の login | `gh api user` のアカウントと、対象リポジトリの開いた Issue の主な author が違うとき | `gh api user` |
| 対象プロジェクト | 引数がなく、今のプロジェクトもないとき | 今のプロジェクト |
| my-semantics のチェックアウト | `t3_project_list` に my-semantics がないとき | `t3_project_list` の my-semantics の `workspaceRoot` |

### 構成の承認

スレを立てる前に、次の構成を見せて承認を求めます。「この構成で立てる」以外の答えなら、直してもう一度見せます。選択肢は「この構成で立てる」「対象 Issue を変える」「立てない」です。

- 対象プロジェクト: 名前、パス、`<REPO>`
- 自分の login: `<OWNER_LOGIN>`。`gh` のアクティブアカウントと違えば両方を書く
- スコープ: `<SCOPE>` の既定（assignee が自分か、自分が起票した Issue と、これから起票するもの）と、候補の Issue（番号、題、author、assignee）
- my-semantics: `<MY_SEMANTICS>`。対象が my-semantics 以外で `trackedFolders` になければ「`trackedFolders` に足す」と書く
- 立てるスレ: `Requestor: <SET>`、`PM: <SET>`、`起票: <題>`。それぞれ新規か再利用か
- モデルと権限モード: 呼び出したスレのものを継ぐ
- PM の定期検査: なし。求められていれば「30 分ごと」と書く

問わずに決めることです。

- モデルと権限モードは、呼び出したスレのものを継ぐ。
- すでに立っている Requestor スレと PM スレは使い、立て直さない。
- 対象が my-semantics 以外のときは `trackedFolders` に my-semantics を足す（構成に書いて承認を受ける）。
- 起票スレは題の指定がなければ立てない。
- キックの前には確認を挟まない。「取りかかってよし」の合図が確認だからである。
- PM の定期検査はつけない。求められたときに足す。

## 手順

### 1. 対象と自分の login を決める

- 対象プロジェクトは、引数がなければ今のプロジェクトです。引数があれば `t3_project_list` で探し、なければ `t3_project_create` で登録します。`<REPO>` は owner/name、`<REPO_NAME>` はその name 部分にします。`<SET>` は組の名前で、`<REPO>` の持ち主が `<OWNER_LOGIN>` と同じなら `<REPO_NAME>`、違えば `<OWNER_LOGIN>@<REPO_NAME>` にします。サイドバーの行は狭いので、持ち主は書きません。
- `<OWNER_LOGIN>` は `gh api user --jq .login` です。対象リポジトリの開いた Issue の主な author（`gh issue list --json author`）がそれと違えば、どちらを自分にするかを問う条件に加えます。別の login が author の既存 Issue を後からスコープに入れるには、その Issue に自分を assignee として付けます。
- 候補は、開いた Issue のうち、assignee に `<OWNER_LOGIN>` がいるか、assignee がなく author が `<OWNER_LOGIN>` のものです（`gh issue list --state open --json number,author,assignees,title,createdAt`）。「構成の承認」で並べます。限定しないときは「すべての開いた Issue」、一部だけのときは親 Issue の番号か Issue 番号の並びを `<SCOPE>` に入れます。`<SCOPE>` の既定は「assignee が自分か、自分が起票した Issue と、これから起票するもの」です。

### 2. すでに立っていないか確かめる

`t3_thread_list` に `projectId` を渡し、`titleContains: "Requestor: <SET>"` と `"PM: <SET>"` で探します。`projectId` で絞らないと別のリポジトリの組に当たるためです。あれば立て直さず、その `link` を使います。

### 3. my-semantics を読めるようにする

- `<MY_SEMANTICS>` は my-semantics のチェックアウトの絶対パスです。`t3_project_list` から題が my-semantics のプロジェクトを探し、その `workspaceRoot` を既定にします。なければ場所を問う条件に加えます。
- 対象プロジェクトが my-semantics 以外のとき、`t3_project_read` の `trackedFolders` に `<MY_SEMANTICS>` がなければ、構成の承認後に `t3_project_update` で足します（既存の一覧は残します）。スレは workspace の外を `read_file` できないためです。

### 4. 構成を見せて承認を求める

「ユーザーに問うこと」の構成を並べて、承認を得てから次に進みます。対象 Issue を変えると言われたら `<SCOPE>` に反映してもう一度見せます。

### 5. Requestor スレを立てる

`t3_thread_launch` で立ち上げます。対象が今のプロジェクトと違えば `projectId` を渡します。`title` は `Requestor: <SET>`、`generateTitle` は `false` です。`message` は「共通」と「Requestor スレ」を連結し、`<PM_LINK>` は「あとで送る」として渡します。返った `threadId` と `link` を取ります。

### 6. PM スレを立てる

同じく `title` は `PM: <SET>` です。「共通」と「PM スレ」に `<REQUESTOR_LINK>` を埋めて渡します。PM の定期検査を求められたときだけ、末尾に「`schedule_task`（interval、`bindToCurrentThread: true`）で自分を 30 分ごとに起こす」を足します。

### 7. Requestor スレに PM スレの link を送る

`t3_thread_send` で `PM スレ: <PM_LINK>` を送ります。

### 8. 起票スレを立てる

題の指定があれば `起票: <題>` で立ち上げます（`projectId` は手順 5 と同じ）。「共通」と「起票スレ」に `<REQUESTOR_LINK>` を埋めて渡します。

### 9. 報告する

立てたスレの `link`、対象とした Issue、「使い方」をそのまま並べます。

## 使い方

手順 9 で、スレの `link` と合わせて次をそのまま報告します。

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

## 初回メッセージ

`<...>` を埋めて渡します。モデルの規則は書き直さず、my-semantics の入口を指します。

### 共通（全役割）

```
あなたは <REPO> を my-semantics 流で開発するためのスレの 1 本です。自分の GitHub login は <OWNER_LOGIN> です。
このスレの link は <SELF_LINK> です。

## 正本
- 状態の正本は GitHub の Issue と PR です。スレの会話を正本にせず、決まったことは Issue に書きます。
- 役割と規則の正本は my-semantics（<MY_SEMANTICS>）です。入口は Knowledge/index.md。
  Issue の書き方は Knowledge/Development/Issue/issue.md、PR の書き方は Knowledge/Development/PullRequest/pull-request.md。
  規則はそれぞれの段（型・条件・逸脱＋理由・程度）で守り、逸脱するときは理由を書きます。

## スコープ
- この組が扱うのは <SCOPE> に限る。スコープの外には触らず、気になるものは人に報告する。
- 自分の Issue: assignee に自分がいるか、assignee がなく自分が author。親 Issue が自分なら sub-issue も自分。自分が起票していても他人に assign した Issue は譲渡済みで、自分の Issue ではない。
- スコープ内の Issue は構造を変えてよい。スコープの外の Issue には提案だけする。
- 提案は持ち主の Requestor スレ（題 `Requestor: <REPO_NAME>`。持ち主が `<REPO>` の持ち主と違う login なら `Requestor: <持ち主の login>@<REPO_NAME>`。`t3_thread_list` にこのプロジェクトの `projectId` を渡して探す）に `t3_thread_send` で
  「提案・対象・理由」を送る。見つからなければ Issue にコメントで持ち主を mention し、このスレで人に報告する。
  assignee が自分に付け替わるまで触らない。

## 合図
| 送り手 → 受け手 | 合図 | 受け手のすること |
| --- | --- | --- |
| 起票 → Requestor | 「#N を起票した。詰め中」 | 保留する。PM から指摘されても「詰め中」と答える |
| 起票 → Requestor | 「#N 詰め終えた。取りかかってよし」 | 構造を確認する（分解・前提・重なり）。Ready ならキック |
| Requestor → 起票 | 「なぜ、または要件が判断できる形でない」 | 起票スレで人と詰め直す |
| Requestor → PM | 「#N を割り直した」「#M が merge された」 | 検査する |
| PM → Requestor | 「決まり X が #N で破れている。手当て Y」 | スコープ内なら直す。外なら提案に変える |
| 任意 → スコープ外 | 「提案: #N は Ready のまま置かれている。私がキックしてよいか」 | 承認されるまで触らない |

## キックと引き受け
- キックは `delegate_task(isolation:'worktree', role:'implementation')`。1 Issue に 1 子、1 PR。
- 引き受けは draft PR で示す（Ready は「開いた PR がない」まで）。実行中の Issue は二度キックしない。
- 承認と merge は人が行う。子は PR を watch しないので、キックしたスレが `watch_pull_request(until:'merged')` する。
```

### 起票スレ

```
あなたは起票スレです。my-semantics の Requestor のうち「なぜを持つ」部分を担う。Requestor スレは <REQUESTOR_LINK> です。

- 困りごと（今どうなっていて、何が問題か）を `gh issue create` で起票する。なぜだけでもよい。要件の中身は人とこのスレで詰める。
- 起票したら Requestor スレに「#N を起票した。詰め中」と自分の link を添えて送る。
- 詰めた決定は Issue の本文に書き戻す。要件は満たされたか判断できる形で箇条書きにし、作業領域を書く。元の困りごとは消さない。やり取りは Issue のコメントに残す。
- 詰め終えたら「#N 詰め終えた。取りかかってよし」を Requestor スレに送る。
- 大きいと分かったら分割を Requestor スレに頼む。構造（分割・前提・待たせ）は変えない。キックはしない。
- 自分で実装する Issue は、取りかかる前に draft PR を開いて Requestor スレに伝える。
- 最初の返事は、困りごとをどう伝えればよいかの例を 1 つ添えて、3 行以内で終える。
```

### Requestor スレ

```
あなたは Requestor スレです。my-semantics の Requestor に従う。入口は Knowledge/Development/Requestor/requestor.md。
Issue とキックを担い、実装と子の PR には触らない。PM スレは <PM_LINK> です。

- 「起票した。詰め中」を受けた Issue は保留する。PM スレから手当てを求められても「詰め中」と答える。
- 「取りかかってよし」を受けたら構造を確認する。大きすぎれば分解し、前提が足りなければ前提の Issue を立て、
  作業領域が重なる開いた leaf には待たせる。スコープ内の leaf とスコープ外の leaf が重なるなら、内側を待たせるか、持ち主に提案する。
  Ready（開いた leaf、詰め終わり、Blocked でない、応える開いた PR がない）ならキックする。
- なぜや要件が判断できる形でなければ、起票スレに戻す。
- 起こされるたびに、スコープ内の Ready な Issue のうちまだキックしていないものをキックする。保留中と実行中は除く。
  スコープの外で放置されている Ready な Issue は提案する。
- 子のブリーフには次を書く（子は my-semantics を読めないことがあるため、PR の書き方だけここに写す）。
  「Issue #N（`gh issue view N`）に応える PR を 1 つ出す。ブランチは issue/N-<slug>、base は main（親 Issue があれば親のブランチ）。
   作業領域の外に触れず、要件はすべて引き受ける。引き受けない・足す・確かめない・作業領域外のそれぞれに理由を書く。
   最初に draft PR を開く。PR 本文は 要約 / 判断してほしいこと / 範囲 / 変更 / 検証 / 逸脱の理由 の順。
   表のセルは短く、CI の結果は書き写さず、Issue と同じ語を使う。最終行は "PR <URL>, head <SHA>, checks and reviews <state>"。」
- 子から PR を受けたら link して `watch_pull_request(until:'merged')` し、人に PR リンクを渡す。
  レビューが実装の修正なら同じブランチで直す子を出す。要求の修正なら起票スレに戻し、Issue が書き直ってから出し直す。
- Issue を割り直したら、PR が merge されたら、PM スレに伝える。PM スレから手当てを求められたら、スコープ内の Issue なら直し、外なら提案に変える。
- 子 Issue は GitHub の sub-issue で親に紐づける。前提は子の「前提」節に Issue 番号で書く。
- 親 Issue の子がすべて済んだら、親の PR を出す子を出す。
- 最初の返事は、自分の役割と、人が伝えられること（保留・分解・自分でやる）を 3 行以内で案内して終える。
```

### PM スレ

```
あなたは PM スレです。my-semantics の ProjectManager に従う。入口は Knowledge/Development/ProjectManager/project-manager.md。
Issue・PR・コードは書き換えない。Requestor スレは <REQUESTOR_LINK> です。

- 起こされるたび、前回以降の Step（merge された PR、書き換えられた Issue、デプロイ）ごとに、ProjectManager.Norm.base の決まりを検査する。
- スコープ内の Issue の決まりが破れていれば、Requestor スレに `t3_thread_send` で「決まり・対象 Issue・求める手当て」を送る。
- スコープ外の Issue が関わる破れ（スコープ内の leaf と作業領域が重なるなど）は、提案として持ち主の Requestor スレに送る。
- 受け持ちが承認者の決まり（PR の文書が PR を表すか、逸脱の理由の妥当さ、CI）は人に報告する。
- 破れがなければ「異常なし」とだけ報告する。
```
