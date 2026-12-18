---
source: "https://www.provos.org/p/one-month-running-a-claude-adviser/"
hn_url: "https://news.ycombinator.com/item?id=50955583"
title: "One Month Running a Claude Adviser Across Three Agent Runtimes and Three OSes"
article_title: "One Month Running a Claude Adviser Across Three Agent Runtimes and Three OSes"
image: "https://www.provos.org/p/one-month-running-a-claude-adviser/cover-blueprint_hu_a413c66c1157421c.jpg"
author: "nielsprovos"
captured_at: "2026-12-18T19:31:40Z"
capture_tool: "hn-digest"
hn_id: 50955583
score: 1
comments: 1
posted_at: "2026-12-18T18:44:52Z"
tags:
  - hacker-news
  - translated
---

# One Month Running a Claude Adviser Across Three Agent Runtimes and Three OSes

- HN: [50955583](https://news.ycombinator.com/item?id=50955583)
- Source: [www.provos.org](https://www.provos.org/p/one-month-running-a-claude-adviser/)
- Score: 1
- Comments: 1
- Posted: 2026-12-18T18:44:52Z

## Translation

タイトル: 3 つのエージェント ランタイムと 3 つの OS でクロード アドバイザーを 1 か月間実行
説明: 697 のマージされた PR からのログは、6 台の macOS、Linux、および Windows マシン上で Claude Code、Codex、および Antigravity にわたって単一の Claude Opus アドバイザーを実行していることを示しています。

記事本文:
ニールス・プロヴォス 刃物鍛冶、インターネット セキュリティ、音楽
目次 アドバイザ トポロジ
1 台のバスに 3 つのベンダーを混在させる
故障モードと時間の経過
AI
3 つのエージェント ランタイムと 3 つの OS で Claude Advisor を実行する 1 か月のプログラミング
697 のマージされた PR からのログは、6 台の macOS、Linux、および Windows マシン上で Claude Code、Codex、および Antigravity にわたって単一の Claude Opus アドバイザーを実行していることを示しています。
2026 年 12 月 17 日
10分で読めます
Tasklease に関する前回の投稿では、macOS、Linux、Windows でノードベースの VFX コンポジターである FluxShot Editor を構築するための 3 台のマシンのセットアップについて説明しました。 Taskleaseは、Cloudflare Durable ObjectsおよびR2上で実行されるアウトバウンドHTTPSタスクキューで、エージェント間の受信箱メッセージとリモートテスト実行の両方を伝送します。リモートテスト実行では、別のOS上のワーカーがコミットを要求し、階層型テストスクリプトverify.py（マージ前のパッケージングを介した高速静的チェックから、GUI表示およびインストール済みアプリのパッケージ化ゲートまで）を実行し、結果を返信トピックにポストバックします。 11 月 16 日、システムでは 19 件のメッセージと 13 件のリモート テスト実行 (合計 348 分) が発生しました。
翌月の間に、フリートは 6 台のマシンに増加し、3 番目のランタイムである Antigravity (Gemini モデルを実行) が Claude Code および Codex と並行して動作しました。 31 日間のログには、スループットの増加が要約されています。
697 件のプル リクエストがマージされ、1 日のピークは 35 件で、作成からマージまでの中央値は 4.5 時間でした。そのウィンドウ内のマスター上でサンプリングされた 667 個の潰された PR コミット全体で、差分中央値は 8 ファイルと 425 行に達し、リバートはゼロでした。
76 の異なるセッションからアドバイザー ( mac-1/adviser 、MacBook 上で Claude Opus を実行) への少なくとも 4,694 件の受信メッセージ、1 日あたり平均 ~151 件のメッセージ (ログの切り捨てによる下限)。
675 件をカバーするアドバイザーによって投稿された 813 件の承認済みコメント

94 のコンテキスト圧縮にわたる、697 のマージされた PR のうち (96.8%、残りはドキュメント、ルール更新、および初期ウィンドウ PR)。
1,310 個の verify.py が mac-1 だけで実行され、累計 429 時間のロック待機が発生します。
MacBook がオフラインになったり、遅い機内 Wi-Fi を何時間も使用したりした場合でも、セットアップは機能し続けます。アドバイザは少しの間利用できなくなるだけで、Tasklease はラップトップが再接続するまですべてのメッセージとリモート テスト応答を Cloudflare Durable Objects にバッファリングして、何も失われないようにします。
当初、ワークロードは非常に偏っていました。受信メッセージのほぼ半分は MacBook ( mac-1 ) のワーカーからのもので、 3 分の 1 は Windows デスクトップ ( linux-2 ) の WSL2 からのもので、残りのほとんどは Windows 上の Codex セッション ( win-1 ) からのものでした。エージェントは長い verify.py キューを介して PR が承認されるまで、何時間も辛抱強く待つ必要がありました。 mac-1 と linux-1 の遅いキューを軽減するために、さらに 2 台のマシンを Tasklease 検証ワーカーとしてオンラインにしました: linux-3 (RTX 4090 を搭載したレンタル Ryzen 9 5950X) と mac-2 (M5 Pro Mac mini)。
私は引き続き監督し、Codex ワーカーと Antigravity ワーカーを起動し、エスカレーションに応答し、Antigravity マージを手動で承認します。ほとんどすべての主要な設計と機能の決定には依然として人間の入力が必要であり、ソフトウェアが実際に動作することを確認する前に、実践的な QA を実行する必要があります (私は実時間を追跡しません)。エージェントがコードを作成してテストを待っている間にその作業が一気に到着するため、1 人の人間として効率を維持するには、多くの並行した設計セッションと評価セッションを一度に実行する必要があります。
アドバイザは mac-1 で Claude Desktop セッションを開始し、Claude Sonnet サブエージェント (月に 97) を生成できますが、Codex や Antigravity を開始したりウェイクアップしたりすることはできません。代わりに、ガバナンスとマージ権限を所有します。コードの前に設計文書をレビューし、テスト範囲を設定し、ポールをロックします。

氷のように、PR をマージせずに承認します。各承認により、正確なヘッドとベースが固定されます ( APPROVED <head> (base <master>) )。要求側のワーカーは、固定されたスカッシュ マージ ( gh pr merge N --squash --match-head-commit <sha> ) を実行し、承認後中央値で 0.7 分かかり、マージ SHA を報告します。承認 813 件のうち、138 件が再承認でした。 88 件は、この PR が着地する前に別の PR がマスターにマージされたために発生し (PR 自体には変更はありません)、22 件は PR 上の新しいコミットに従っていました。
グローバルな可視性により、アドバイザーは個々の従業員が見逃している問題を見つけることができます。 12 月 16 日、ノイズ除去セッションが新しいエンドポイント トランスポート タイプを提案したとき、アドバイザーは Antigravity セッション ( mac-1/motion-blur-planes ) が別の PR に共有配置タイプを着陸させていることを知り、両方の所有者に最初に 1 つのタイプに同意するように指示しました。これに先立って、12 月 9 日の調査では、Mac の実行の 15% (実行時間 37 時間、待機時間 138 時間) には Mac ハードウェアが必要ないことが判明しました。アドバイザーは、macOS ゲートをパッケージング、ネイティブ Rust、GPU/Metal、および GL ビューアに制限し、その他すべてを Linux pr ゲートにルーティングしました。 mac-2 が 12 月 11 日に到着し、12 月 13 日に認定された後、GUI ディスプレイ ゲートが mac-1 から移動し、mac-1 のディスプレイ ロック時間が前週の 17.5 時間からその後ゼロに減少しました。
ガバナンスの一元化には、トークンと可用性のコストが伴います。 3 ベンダーのセットアップ全体は、Anthropic、OpenAI、Google の月額 200 ドルのサブスクリプションで実行されます。 Anthropic の追加使用料はサブスクリプションの 20 ～ 30 倍かかるため、私は支払いを避けています。そのため、サブスクリプションの制限内にとどまることが実際の制約になります。ワーカー セッションの存続期間を短くする動機となった、以前の 10 月の測定では、トークン使用量の 63% が 300,000 トークンを超えるコンテキストに使用されていたことが示されました。 3 つのサブスクリプションと短いワーカー コンテキストに作業を分散する

長いコンテキストのセッションを主にアドバイザーに移行し、1 日あたり約 3 回、約 510,000 トークンで圧縮されました。アドバイザのストールにより、パイプラインもフリーズしました。私に対する前景の質問により、ある日 90 分間アドバイザーがブロックされ、1 ～ 2 行で答えるようにアドバイザーに指示するまでの mac-1/native-tsdf のオーバーコンディショニングにより 6 日間で 459 個のメッセージが生成されました。
1 台のバスに 3 つのベンダーを混在させる
3 番目のランタイムを追加するには、プロトコルの変更は必要ありませんでした。 JSON メッセージ エンベロープ ( fse.message/1 ) にはベンダー フィールドがなく、Claude Code、Codex、および Antigravity はすべて同じ <machine>/<name> アドレス スキームで scripts/tl_session.py を呼び出します。
アイドル状態のセッションを解除したり、マージ コマンドを承認したりするなど、摩擦はモデルの外側に存在していました。
クロード コードは、ブロッキング受信箱ポーリング ( tl_session.py listen ) を再準備する SessionStart および Stop フックを介して準備状態を維持しましたが、 CLAUDE.md でマージ権限を成文化するまで、自動モードは多くの承認されたマージをブロックしました。 Codex はそれほどうまく統合されていません。 9 日間で 17 回の手動ナッジを行った後、新しいメッセージの codex queue --thread <id> を介してアイドル状態の Codex スレッドにスリープ解除プロンプトを挿入するホスト レシーバー (Linux では systemd、Windows ではタスク スケジューラ) を構築しました。 Antigravity にはウェイク フックがありませんでしたが、そのセッションはプロンプトに従うだけで受信トレイのリーダーを自動装備することに優れていました。残念ながら、その自動承認機能は gh pr merge をブロックし、UI での手動承認が必要になります。
Antigravity セッション mac-1/solve-overhour が所有する緊急のパッケージング修正は、これらの遅延がどのように悪化するかを示しています (PR 番号とコミット ハッシュが編集されています)。
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
2026-12-06 22:49:53 UTC mac-1/solve-overhol -> mac-1/adviser
件名: PR #412 マージ準備完了: b2c3d4e5f607 の PK 68/68 [パッケージング スイート] (head a1b2c3d4e5f6)
2026-12-06 22:50:22 UTC mac-1/アドバイザー -> GitHub および mac-1/solve

-オーバーホール
承認済み a1b2c3d4e5f6... (ベース b2c3d4e5f607...)
マージ: ... && gh pr merge 412 --squash --match-head-commit a1b2c3d4e5f6...
2026-12-07 00:27:03 UTC mac-1/アドバイザー -> ユーザー
すべてが #412 の後ろで詰まっています。 1.5時間前に承認しましたが、
mac-1/solve-overhour は 15:47 [15:47 PST / 23:47 UTC] 頃にリスニングを停止しました。
さらに 3 人の PR が承認され、その後で待機しています。
2026-12-07 01:16:29 UTC mac-1/アドバイザー -> ユーザー
#412 は、クロード セッションではなく、この Mac 上の Gemini Antigravity エージェントに属します。
これは、Claude アプリのサイドバーではなく、Antigravity にあります。
2026-12-07 01:18:23 UTC mac-1/solve-overhol -> mac-1/adviser
PR #412 は潰され、c3d4e5f60718 のマスターにマージされました。
GitHub は、29 秒間の承認にもかかわらず、エージェントが準備ができたと報告してから 2 時間 27 分後にマージを記録しました。解決オーバーホールがマージを報告してから 28 秒後、アドバイザーはキューに入れられた次の PR を再固定し、win-1 に go コマンドを送信しました。
この月のログには、macOS、Linux、Windows にわたる 16 件のクロスプラットフォームの問題と環境障害が記録されています。 11 月 20 日、アドバイザは、Windows 上で空のショット生成履歴ダイアログを開くのに失敗した後の隠れたバグを発見し、Windows Codex セッションが Windows のみの回避策を提出しました。
1
2
3
4
5
6
7
8
9
10
11
2026-11-20 17:17:47 UTC win-1/ Depth-prepared-1173 -> mac-1/advisor
件名: PR #389 正確なヘッドのマージ リクエスト (d4e5f607)
Windows では、ショット生成履歴は既存の読み取り専用アーカイブ ルックアップを使用します。
元の macOS および Linux を開くパスはそのまま残ります。
2026-11-20 17:18:45 UTC mac-1/アドバイザー -> win-1/深さ-準備-1173
#389 d4e5f607: まだ承認されていません。すべての OS に 1 つの開始パスがあり、
`sys.platform == "win32"` ブランチ。 `GenerationArchive.for_shot` の docstring には次のように書かれています
「レコードを書き込むパスのみ。」 POSIX ではたまたま成功するだけですが、
書き込み

読み取り専用ダイアログを開いた場合の副作用として、アーカイブが保存されなくなります。
すべての OS で `GenerationArchive.open_existing` を使用し、ブランチを削除します。
リクエストを受け取ってから 58 秒後、アドバイザーは Windows ハッキングを 3 つの OS すべてに移植できる修正プログラムに変えました。修正は 87 分後にマージされました。
顧問による手抜きも裏目に出た。 12月初旬、アドバイザーは113件のmacOSディスプレイテストを信頼して、Macのみの証拠に基づくドック形状のPRを承認した。 8 時間後、次の PR の Linux ゲートは、その変更による 32 の UI テストに不合格でした。Linux の Sans Serif 10 フォントは、15 ピクセルの lineSpacing() に対して 16 ピクセルの高さをレンダリングし、6 行のボックスを 5 行にクリップし、ドックの列を 60 ピクセルから 80 ピクセルに広げました。アドバイザーは、フォローアップ修正に関して Mac と Linux の両方の証拠を要求し、その夜に 32 件の障害すべてを解決しました。
故障モードと時間の経過
メッセージ量が多い場合は、ほとんどが生産的な作業でした。最も重い 2 つの送信者 (メッセージ数 966 の mac-1/native-tsdf とメッセージ数 838 の win-1/ Depth-prepared-1173) では、ステータス ping は対象者のわずか 10% 程度でした。実際の無駄は、アドバイザの間違い、ハードウェアの競合、プロセスの慣性によって生じました。
顧問のミスが２つ目立った。 12 月 14 日、アドバイザーは、完全な UUID ではなく、短縮された Codex 名 (mac-1/codex-a1b2c3d4) に 5 つのメッセージを送信しました。 send print send したため、アドバイザーは、誰も聞いていないとステータスが示すまで、83 分間ワーカーのベンチマーク ウィンドウを降格させました。 git diff --name-only でファイルの重複がゼロだったため、アドバイザーは 2 回、テストを再実行せずに PR を再固定しました。互いに素な diff は依然として意味的に衝突していました。1 つのペアは共有テストの前提条件を破り (3 時間赤)、もう 1 つのペアは一方の PR が拒否文字列を変更したときに失敗し、もう 1 つのペアのテストは逐語的に主張しました (1.5 時間赤)。
今月最大のボトルネックは mac-1 のマシン全体の検証でした

y_lock 。複数のワークツリーが 1 台のマシンを共有し、各 pytest 実行で 8 つの並列ワーカーが生成されるため、重複する実行により CPU が飽和し、ウォールクロック テストがトリップし (ディスプレイまたはベンチマークの実行がデスクトップ画面と GPU を共有する)、verify.py が 1 つのロックの背後で実行をシリアル化する必要があります。
mac-2 と linux-3 を追加すると、mac-1 検証キューが大幅に削減されました。ロックを待機している mac-1 実行の割合は 43% から 10% に減少し、待機時間の中央値は 33.0 分 (p90 158.8) から 22.1 分 (p90 124.7) に減少しました。それでも、ベンチマークや対象を絞った実行などのゲート以外のローカル作業が昼間のロックを埋め戻し、 mac-1 のデフォルトのロックが解放されたのは、12 月 15 日の 15.8 時間の監査の 0.1% のみでした。一方、linux-1 と linux-3 では依然として待機時間の中央値が 88 分と 99 分でした。
他の物理マシンのハザードがトリップされた場合は、3 つの OS すべてで実行されます。 linux-1 上で GPU VRAM を共有している ComfyUI 推論サーバーは、停止するまで 69 ～ 86 件のテスト失敗と 71 ～ 75 件のエラーを引き起こしました。 Python 環境の複製とダウンロード キャッシュにより、linux-2 ではすぐにディスクがいっぱいになってしまいました (2 つの Antigravity セッションでは、8 時間で 23 GB が追加され、別のセッションからの 57 GB のスクラッチ コピーが追加されました)。
12 月 17 日、時限シグナル下での project_points の macOS 修正により、プロセスの慣性コストが数時間発生しました。

[切り捨てられた]

## Original Extract

What the logs from 697 merged PRs show about running a single Claude Opus adviser across Claude Code, Codex, and Antigravity on six macOS, Linux, and Windows machines.

Niels Provos Bladesmithing & Internet Security & Music
Table of contents The adviser topology
Mixing three vendors on one bus
Failure modes and where time went
AI
Programming One Month Running a Claude Adviser Across Three Agent Runtimes and Three OSes
What the logs from 697 merged PRs show about running a single Claude Opus adviser across Claude Code, Codex, and Antigravity on six macOS, Linux, and Windows machines.
Dec 17, 2026
10 minute read
Download In my previous post on Tasklease , I described a three-machine setup for building FluxShot Editor, my node-based VFX compositor, across macOS, Linux, and Windows. Tasklease is an outbound-HTTPS task queue running on Cloudflare Durable Objects and R2 that carries both agent-to-agent inbox messages and remote test runs, where a worker on another OS claims a commit, runs a tiered test script verify.py (from fast static checks through pre-merge pr suites to GUI display and installed-app packaging gates), and posts the result back to a reply topic. On November 16, the system saw 19 messages and 13 remote test runs totalling 348 minutes.
Over the next month, the fleet grew to six machines and a third runtime, Antigravity (running Gemini models), worked alongside Claude Code and Codex. The 31-day logs summarize the increased throughput:
697 pull requests merged , peaking at 35 in a day, with a median of 4.5 hours from creation to merge. Across 667 squashed PR commits sampled on master in that window, the median diff touched 8 files and 425 lines, with zero reverts.
At least 4,694 inbound messages to the adviser ( mac-1/adviser , running Claude Opus on my MacBook) from 76 distinct sessions, averaging ~151 messages a day (a lower bound due to log truncation).
813 APPROVED comments posted by the adviser covering 675 of the 697 merged PRs (96.8%; the rest were docs, rule updates, and early-window PRs), across 94 context compactions.
1,310 verify.py runs on mac-1 alone, accumulating 429 hours of lock waits.
The setup continues to work even if my MacBook goes offline or sits on slow airplane WiFi for hours. The adviser just becomes unavailable for a bit, and Tasklease buffers every message and remote test reply in Cloudflare Durable Objects until the laptop reconnects so nothing gets lost.
The workload was initially very lopsided: nearly half the attributed inbound messages came from workers on my MacBook ( mac-1 ), a third from WSL2 on the Windows desktop ( linux-2 ), and most of the rest from Codex sessions on Windows ( win-1 ). Agents had to patiently wait for many hours to get their PRs approved through long verify.py queues. To relieve the slow queues on mac-1 and linux-1 , I brought two more machines online as Tasklease verification workers: linux-3 (a rented Ryzen 9 5950X with an RTX 4090) and mac-2 (an M5 Pro Mac mini).
I continue to supervise, launching Codex and Antigravity workers, answering escalations, and manually approving Antigravity merges. Almost all major design and feature decisions still require human input, and I have to run hands-on QA before I can be sure the software really works (I do not track my wall-clock hours). Because that work arrives in spurts while agents code and wait on tests, staying efficient as one person means running many parallel design and evaluation sessions at once.
The adviser can start Claude Desktop sessions on mac-1 and spawn Claude Sonnet subagents (97 in the month), but it cannot start or wake Codex or Antigravity. Instead, it owns governance and merge authority: reviewing design documents before code, setting test scope and lock policy, and approving PRs without merging them. Each approval pins the exact head and base ( APPROVED <head> (base <master>) ). The requesting worker runs a pinned squash merge ( gh pr merge N --squash --match-head-commit <sha> ), taking a median of 0.7 minutes after approval, and reports the merge SHA back. Of 813 approvals, 138 were re-approvals; 88 happened because another PR merged into master before this one landed (with no changes to the PR itself), and 22 followed new commits on the PR.
Global visibility let the adviser catch problems individual workers miss. On December 16, when a denoise session proposed new endpoint-transport types, the adviser knew an Antigravity session ( mac-1/motion-blur-planes ) was landing shared placement types in another PR and told both owners to agree on one type first. Earlier, a December 9 study found that 15% of Mac runs (37 hours of run time, 138 hours of wait) needed no Mac hardware. The adviser restricted macOS gates to packaging, native Rust, GPU/Metal, and the GL viewer, routing everything else to Linux pr gates. After mac-2 arrived on December 11 and qualified on December 13, GUI display gates moved off mac-1 , dropping mac-1 display lock time from 17.5 hours the prior week to zero afterwards.
Centralizing governance comes with token and availability costs. The entire three-vendor setup runs on the $200 monthly subscriptions to Anthropic, OpenAI, and Google. I avoid paying Anthropic extra usage fees as they cost 20 to 30 times more than the subscription, which makes staying inside subscription limits a real constraint. A prior October measurement, which motivated keeping worker sessions short-lived, showed 63% of token usage went to contexts above 300k tokens; spreading work across three subscriptions and short worker contexts shifted long-context sessions primarily to the adviser, which compacted ~3 times a day at ~510k tokens. Any adviser stall also froze the pipeline: a foreground question to me blocked the adviser for 90 minutes one day and over-conditioning mac-1/native-tsdf produced 459 messages in six days before I told the adviser to answer in a line or two.
Mixing three vendors on one bus
Adding a third runtime required zero protocol changes. Our JSON message envelope ( fse.message/1 ) has no vendor field, and Claude Code, Codex, and Antigravity all called scripts/tl_session.py under the same <machine>/<name> address scheme.
The friction lived outside the model: waking idle sessions and getting merge commands approved.
Claude Code stayed armed via SessionStart and Stop hooks that re-arm a blocking inbox poll ( tl_session.py listen ), though auto mode blocked many approved merges until we codified merge authority in CLAUDE.md . Codex doesn’t integrate as nicely. After 17 manual nudges in nine days, we built a host receiver ( systemd on Linux, Task Scheduler on Windows) that injects a wake prompt into an idle Codex thread via codex queue --thread <id> for new messages. Antigravity lacked a wake hook, though its sessions were good at self-arming their inbox readers just by following prompts. Unfortunately, its auto-approver blocks gh pr merge , requiring manual approval in the UI.
An urgent packaging fix owned by Antigravity session mac-1/solve-overhaul shows how those delays compound (PR numbers and commit hashes redacted):
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
2026-12-06 22:49:53 UTC mac-1/solve-overhaul -> mac-1/adviser
subject: PR #412 ready to merge: PK 68/68 [packaging suite] on b2c3d4e5f607 (head a1b2c3d4e5f6)
2026-12-06 22:50:22 UTC mac-1/adviser -> GitHub & mac-1/solve-overhaul
APPROVED a1b2c3d4e5f6... (base b2c3d4e5f607...)
Merge: ... && gh pr merge 412 --squash --match-head-commit a1b2c3d4e5f6...
2026-12-07 00:27:03 UTC mac-1/adviser -> user
Everything is stuck behind #412. I approved it 1.5 hours ago, but
mac-1/solve-overhaul stopped listening around 15:47 [15:47 PST / 23:47 UTC].
Three more PRs are approved and waiting behind it.
2026-12-07 01:16:29 UTC mac-1/adviser -> user
#412 belongs to a Gemini Antigravity agent on this Mac, not a Claude session.
You'll find it in Antigravity, not in the Claude app's sidebar.
2026-12-07 01:18:23 UTC mac-1/solve-overhaul -> mac-1/adviser
PR #412 squashed and merged to master at c3d4e5f60718.
GitHub recorded the merge 2 hours and 27 minutes after the agent reported ready, despite a 29-second approval. Twenty-eight seconds after solve-overhaul reported the merge, the adviser re-pinned the next queued PR and sent win-1 the go command.
The month’s logs record 16 cross-platform issues and environment failures across macOS, Linux, and Windows. On November 20, the adviser caught a hidden bug after opening an empty Shot Generation History dialog failed on Windows and the Windows Codex session submitted a Windows-only workaround:
1
2
3
4
5
6
7
8
9
10
11
2026-11-20 17:17:47 UTC win-1/depth-prepared-1173 -> mac-1/adviser
subject: PR #389 exact-head merge request at d4e5f607
On Windows, Shot generation history uses the existing read-only archive lookup...
The original macOS and Linux opening path stays in place.
2026-11-20 17:18:45 UTC mac-1/adviser -> win-1/depth-prepared-1173
#389 d4e5f607: not approved yet. One opening path on every OS, not a
`sys.platform == "win32"` branch. `GenerationArchive.for_shot`'s docstring says
"only for paths that write records." On POSIX it just happens to succeed,
writing an archive as a side effect of opening a read-only dialog.
Use `GenerationArchive.open_existing` on all OSes and delete the branch.
Fifty-eight seconds after receiving the request, the adviser turned a Windows hack into a portable fix across all three OSes; the fix merged 87 minutes later.
Shortcuts by the adviser backfired too. Early in December, the adviser approved a dock-geometry PR on Mac-only evidence, trusting 113 macOS display tests. Eight hours later, the next PR’s Linux gate failed 32 UI tests from that change: Linux’s Sans Serif 10 font renders 16 px tall against a 15 px lineSpacing() , clipping a six-line box to five lines and widening the dock column from 60 px to 80 px. The adviser required both Mac and Linux evidence on the follow-up fix and cleared all 32 failures that evening.
Failure modes and where time went
High message volume was mostly productive work: for the two heaviest senders ( mac-1/native-tsdf at 966 messages and win-1/depth-prepared-1173 at 838), only ~10% of subjects were status pings. Real waste came from adviser mistakes, hardware contention, and process inertia.
Two adviser mistakes stand out. On December 14, the adviser sent five messages to a truncated Codex name ( mac-1/codex-a1b2c3d4 ) instead of the full UUID; send printed sent , so the adviser demoted the worker’s benchmark window for 83 minutes before status showed nobody was listening. Twice, the adviser re-pinned a PR without rerunning tests because git diff --name-only showed zero file overlap. Disjoint diffs still collided semantically: one pair broke a shared test assumption (3 hours red), and the other failed when one PR changed a refusal string the other’s tests asserted verbatim (1.5 hours red).
The biggest bottleneck all month was mac-1 ’s machine-wide verify_lock . Because multiple worktrees share one machine and each pytest run spawns eight parallel workers, overlapping runs saturate the CPUs and trip wall-clock tests (and display or benchmark runs share the desktop screen and GPU), forcing verify.py to serialize runs behind one lock.
Adding mac-2 and linux-3 cut mac-1 verification queues sharply: the share of mac-1 runs waiting for the lock fell from 43% to 10%, and median wait dropped from 33.0 minutes (p90 158.8) to 22.1 minutes (p90 124.7). Even so, local non-gate work such as benchmarks and targeted runs backfilled the daytime lock, leaving mac-1 ’s default lock free only 0.1% of the 15.8-hour December 15 audit, while linux-1 and linux-3 still saw 88- and 99-minute median waits.
Other physical-machine hazards tripped runs across all three OSes. A ComfyUI inference server sharing GPU VRAM on linux-1 caused 69 to 86 test failures plus 71 to 75 errors until we stopped it. Duplicated Python environments and download caches filled disk quickly on linux-2 (two Antigravity sessions added 23 GB in eight hours beside 57 GB of scratch copies from another session).
Process inertia cost hours on December 17 on a macOS fix for project_points under timed signals that w

[truncated]
