---
source: "https://cube-root.com/articles/the-script-has-flipped.html"
hn_url: "https://news.ycombinator.com/item?id=50756875"
title: "The script has flipped: AI writes the logic, a compiler derives the plumbing"
article_title: "The script has flipped: AI writes the logic, a compiler derives the plumbing | Cube Root"
image: "https://cube-root.com/slides/ide_full.png"
author: "sanjay-sharma"
captured_at: "2026-12-04T05:44:59Z"
capture_tool: "hn-digest"
hn_id: 50756875
score: 1
comments: 0
posted_at: "2026-12-04T05:43:29Z"
tags:
  - hacker-news
  - translated
---

# The script has flipped: AI writes the logic, a compiler derives the plumbing

- HN: [50756875](https://news.ycombinator.com/item?id=50756875)
- Source: [cube-root.com](https://cube-root.com/articles/the-script-has-flipped.html)
- Score: 1
- Comments: 0
- Posted: 2026-12-04T05:43:29Z

## Translation

タイトル: スクリプトが反転しました: AI がロジックを記述し、コンパイラーが配管を導き出します
記事のタイトル: スクリプトが反転しました: AI がロジックを記述し、コンパイラーが配管を導き出します |立方根
説明: モデルとエージェントのフレームワークは数週間ごとに変更されます。一度お金を動かすコードは、彼らと一緒に変更する必要はありません。

記事本文:
∛ 立方根
たとえ機械が故障したとしても、お金は一度動かなければなりません。
お問い合わせ ブラウザで IDE を試してください →
ホーム
立方根の概要
完全に構築されたフロー
比較してみると
記事
← 記事
スクリプトが反転しました。AI がロジックを記述し、コンパイラーが配管を導き出します。
モデルとエージェントのフレームワークは数週間ごとに変更されます。一度お金を動かすコードは、彼らと一緒に変更する必要はありません。
キューブ ルート · 2026 年 12 月 3 日 · 12 分で読みました
AI エージェントはビジネス アプリケーションの動作を変えました。リクエストは 1 回の電話で 1 回の応答ではなくなりました。エージェントはモデルに質問し、ツールを待ち、人を待ち、そして再び質問します。すべての実行は、障害が発生したマシン上での多くのステップの流れです。
また、地面の移動速度も変更されました。モデル、エージェントのフレームワーク、プロトコルは数週間ごとに変更されます。今月のツールに密接に関係しているコードは、来年のリライトになります。
Software as a Service は年間数千億ドル規模のビジネスに成長し、どこにでも存在します。その多くは使用されるだけでなく構築されており、構築されたサービスには SDK が付属しています。 SDK を通じて、ビジネス ロジックにまで浸透しました。チームはそれを自分たちで構築しない代償として受け入れました。 AI がロジックを作成することで、その代償は摩擦になりました。毎週変更すべき部分が、変更すべきではない部分と結びついています。
ここでは、両方の部分が 1 つのコードに含まれています。つまり、エンジンの SDK に対して記述された、銀行振込のお金の移動部分です。エンジン MyEngine はこの記事のために考案されたものです。製品の API ではありません。マークされた線がホームです。
補償を元に戻す = Engine.compensations();
{を試してください
文字列ポスト = Engine.step("debit", () -> Bank.debit(t));
undo.add(() ->engine.step("reverse", () ->bank.reverse(posting)));
送信された文字列 = Engine.step("送信", () -> Rail.send(posting));

結果 = "送信" + 送信;
} catch (例外 e) {
undo.run();
結果 = "鉄道によって拒否されました - 借方は取り消されます";
}
そして、これは同じコードを 2 つに分割したものです。
パート 1: ビジネス ロジック。ファイルに残ります。毎週変わる部分で、一人で読める部分です。
{を試してください
文字列転記 = debit.apply(t);
送信された文字列 = send.apply(posting);
結果 = "送信" + 送信;
} catch (例外 e) {
結果 = "鉄道によって拒否されました - 借方は取り消されます";
}
パート 2: 配管。ファイルの外に移動します。誰もそれを書きません。コンパイラはパート 1 からそれを派生させます。
プラットフォームの 5 行がビジネス コードから残り、何も失われませんでした。この記事の残りの部分では、なぜ分割が今必要なのか、分割によって何が節約できるのか、分割を行うには何が必要なのかについて説明します。
こちらがフリップです。以前はコードを書くのにコストがかかりました。今では AI が 1 分でそれを書きますが、コストはそれが書いたものをチェックすることです。こう見ると、コードには人間が見て確認できるコードと、確認できないコードの2種類があります。
レイヤ 1 は、言語独自の型 (Java の Function<A, B>、Python の Callable、TypeScript の関数型) で記述されている場合にのみ無料のままです。 SDKはありません。その場合、モデル、エージェント フレームワーク、エンジンに関連付けられません。
AI が次にどこへ行くのかは誰にもわかりません。ただし、この分裂はすでに明らかであり、開発を最初の接点である IDE から再考することを意味します。
最初の決定は、コード行を記述する前に行われます。つまり、何をインストールするかです。
SDK は最も重要なものです。インストールされた瞬間に、コードはそのプラットフォームに対して作成されます。現在のようにプラットフォームが急速に変化すると、プラットフォームをインストールしたチームが移行コストを負担することになります。
したがって、IDE はブラウザで開く必要があります。プラグインもインストールするものも、SDK も必要ありません。コードは言語自体に対して書かれています: 純粋な Java、純粋な Pyt

ホン、純粋な TypeScript。
コード内の SDK はどのように見えるか
これは、同じ発明された SDK に対して書き込まれた銀行振込全体です。 MyEngine は製品の API ではありません。実際の SDK は名前が異なります。形は見慣れたものです。
com.myengine.sdk.Engine をインポートします。
com.myengine.sdk.Workflow をインポートします。
インポートcom.myengine.sdk.保留中;
com.myengine.sdk.Compensations をインポートします。
@ワークフロー
パブリック クラス CoreTransferWorkflow {
プライベート最終エンジンエンジン = Engine.current();
public String run(Transfer t) {
Pending<RiskVerdict> リスク = Engine.async(() -> {
質問の転写 = Engine.step("riskPrompt", () -> Prompts.risk(t));
LlmResponse 答え = Engine.step("リスクモデル", () -> model.ask(question));
return Engine.step("readVerdict", () -> verdicts.read(answer));
});
Pending<ScreeningVerdict> スクリーニング = Engine.async(() ->
Engine.step("制裁", () -> 制裁.screen(t)));
Engine.awaitAll(リスク、スクリーニング);
文字列決定 = "承認";
if (risk.get().level().equals("high") || Screening.get().result().equals("hit")) {
決定 = Engine.waitForSignal("レビュー");
}
文字列結果 = "レビューで拒否されました";
if (決定.equals("承認")) {
補償を元に戻す = Engine.compensations();
{を試してください
文字列ポスト = Engine.step("debit", () -> Bank.debit(t));
undo.add(() ->engine.step("reverse", () ->bank.reverse(posting)));
送信された文字列 = Engine.step("送信", () -> Rail.send(posting));
結果 = "送信" + 送信;
} catch (例外 e) {
undo.run();
結果 = "鉄道によって拒否されました - 借方は取り消されます";
}
}
結果を返す。
}
}
マークされた行はエンジンに名前を付けます。これらはコードに含めたくない行です。そしてそれらは目に見える絆だけです。
ファイルを開いて確認することを期待する人もいるでしょう。ここにビジネス ロジックがあり、そこにインフラストラクチャがあります。そのようなファイルはありません。インフラストラクチャは帯域内にあり、部分的です

ビジネス ロジックの l。
ロジックを単独でレビューすることはできません。 AI がフローを生成したら、それを見てビジネスに「はい」か「いいえ」を言いたいと思うでしょう。すべての変更は両方の層に影響するため、すべてのレビューにはエンジンだけでなくビジネスにも精通した人が必要です。ロジックを個別にアップグレードまたは改良することはできません。
配管は正しく調整するのが難しい部分です。プラットフォーム コードは、リスナー、再試行、およびそれらの間のタイミングを使用して、多くのマシン間で実行されます。そこに競合状態が存在します。既知のバグをテストできます。物事が起こる可能性のあるすべての順序をテストすることはできないため、テストによってバグが存在することが示されることはあっても、バグが残っていないことが示されることは決してありません。
このようなコードのチェックには非常に熟練したエンジニアが必要ですが、同時実行性のバグも熟練のエンジニアを見逃してしまいます。ロジックが変更されるたびに AI がこのコードを再度作成すると、そのたびにチェックできる少数の人がコードを再度チェックする必要があります。トークンは、誰も読み取りによって検証できない部分に費やされます。
今日の耐久性の高い実行エンジンは慎重に設計され、広く使用されており、レイヤー 2 の信頼性を高めています。それらのほとんどはライブラリであり、ライブラリは、それが提供するコードから呼び出す必要があります。これは便利ですが、2 つのレイヤーを分離したままにすることはできません。
3 番目のコストがあり、それが請求書に表示されます。 AI はトークンによって支払われます。つまり、AI が読み取るすべての行と書き込むすべての行に対してです。作業セッションでは、各ターンでコードが再度読み取られます。そのため、コストはコードよりも速く増加します。コードの 2 倍はコストの 2 倍を超えます。これは、より多くの読み取り、より多くのターンで正しく処理され、各ターンでより多くの再読み込みが必要になるためです。
配管は最もコストがかかる箇所であり、3 倍以上です。
2 種類のコードは異なる方法でテストされるため、テストが最も大規模になります。ビジネス ロジックは例でテストされます: これ

移籍は危険だが、そっちは危険ではない。それぞれ数行で、AI はそれらを 1 パスで書き込みます。配管は、何が問題になるかについてテストされます。借方と送信の間にマシンが停止したり、2 つの回答が間違った順序で到着したり、再試行が 2 回発生したりするなどです。それぞれのケースには独自のハーネスが必要ですが、すべてのケースをリストすることは誰にもできません。したがって、テストはテストするコードよりも大きくなり、コードの大部分を捕捉することを期待してテストが作成され、そのすべての行がトークンによって読み書きされます。
小さな金額がその大きさを示しています。配管を取り外すと、コードの大きさが半分になるとします。コードのサイズに応じてターン数が増加し、毎ターンすべてを再度読み取る場合、コストは半分には下がりません。約4分の1にまで下がってしまいます。そして、それはコードのみをカウントします。配管に必要なテストを追加しますが、これらのテストはまったく記述されなくなり、節約効果はさらに大きくなります。
したがって、ここではその議論を明確に述べます。生成され、ビジネス コードと絡み合ったインフラストラクチャ コードは、すぐにそれを運ぶすべてのエンタープライズ システムの首に巻き付くアホウドリになるでしょう。各変更には前回よりもコストがかかります。より多くの読み取り、より多くのテスト、より多くのチェックが必要になります。そして、AI が追加する機能ごとに成長します。
コストは最も高かった場所から削除されます。コンパイラーはトークンによって支払われません。また、プラットフォームのテストは、プラットフォームを構築する人々によって 1 回だけ行われ、それを使用するすべてのチームによって再度テストされるわけではありません。
それらの間の接着剤はさらに硬くなっています
3 番目のコードがあります。ビジネス ロジックがインフラストラクチャと接する境界に存在します。
ビジネスロジック
ルールとエージェントのループ。小さい、人が読む
1.接着剤
バージョン、契約、型指定された配線
ルーティングとカナリア、会話、アップグレード
2. インフラストラクチャ
耐久性、並列呼び出し、取り消し、状態
3. エッジ
効果のある呼び出し:
銀行、

モデル、ツール
3 つのうちどれも
ビジネスロジック。
ビジネス ロジックではない 3 つの部分。接着剤は中央に位置し、両側に反応します。
接着剤は簡単だと思う人もいるかもしれません。 3 つの中で最も難しいです。
ノリを業務コードに書き込むとこんな感じになります。 MyEngine が再び発明しました:
int v = Engine.version("制裁チェックの追加", 1, 2); // 変更前に開始された実行は古いパスを維持します
if (v >= 2) {
スクリーニング = 制裁.screen(t);
}
文字列レール = Engine.flag("canary-rail-v2") ? "レール-v2" : "レール-v1";
バージョン チェックとカナリア フラグ。銀行業務に詳しい人が読み取るファイルです。グルーはビジネス ロジックの一部であってはなりません。それがインフラストラクチャ側に推し進められるほど、より良いものになります。
接着剤の解き方：8つのルール
リスク担当者の回答に 2 つの小さな変更を加えます。
Record RiskVerdict(String level) {} // 契約 1
Record RiskVerdict(String level, Stringreason) {} // フィールドが追加されました: まだ契約 1
Record RiskVerdict(intスコア) {} // フィールドが削除されました、別の種類: 契約 2
エージェントを呼び出す転送は、契約 1 に基づいて作成されました。実行中です。何が起こるべきでしょうか?
そのテーブルの背後にはルールがあります。これらは、誰が構築したとしても、どのようなプラットフォームにも当てはまります。
ルール 4 については一言で説明する価値があります。誰も聞いていないメッセージはデッドレターになり、デッドレターは解決するよりも多くの問題を引き起こします。誰かがメッセージを見つけ、理解し、再度送信する必要があります。どのルートもどこかで終わる方が良いです。そのため、新しいコントラクトは早い段階で公開できます。新しいコードの準備ができるまで、そのメッセージは待機するか、アダプターを介して古いバージョンによって応答されるまでです。準備ができていると思っていても準備ができていなかったチームは何も失うものはなく、呼び出し側は移動する時間を得ることができます。
これらのルールには、ビジネス ロジックに 1 行も必要ありません。それぞれ開催可能です

コンパイラとプラットフォームによって行われるため、接着剤はコンパイラとプラットフォーム側に属します。
人間がチェックできないものはコンパイラがチェックする必要があります
読み取りやテストによってコードを検証できない場合は、実行前に別の方法、つまりコンパイラによってチェックする必要があります。
一部のコンパイラは、他のコンパイラよりもこれをはるかに多く実行します。 Rustが有名ですね。そのコンパイラは、プログラムが実行される前にデータ競合を拒否します。つまり、バグがあるプログラムはコンパイルできないため、エンジニアはそのバグを探しません。
同じアイデアが、フローの 1 つ上のレベルに属します。ビジネス ロジックを読み取るコンパイラは、誰かがそれを作成する代わりに、配管を導出できます。安全であることが示された場合にのみ 2 つのステップを一緒に実行し、ラインに名前を付けて競合するヒントを拒否します。配管は、変更のたびに AI によって再度書き込まれることはありません。毎回同じ方法で導出されます。
同じ転送、1 層のみ
ビジネス ロジックは次のようになります。プレーンジャワ。 JDK のみをインポートします。
java.util.function.Functionをインポートします。
パブリック クラス CoreTransfer {
private Function<Transfer, Transcript> リスクプロンプト; // AI エージェントの質問
private Function<Transcript, LlmResponse> リスクモデル; // 応答するモデル
プライベート関数<LlmRespo

[切り捨てられた]

## Original Extract

Models and agent frameworks change every few weeks. The code that moves money once should not have to change with them.

∛ Cube Root
Money must move once, even when machines fail.
Contact Try the IDE in your browser →
Home
Introduction to Cube Root
A fully built flow
How it compares
Articles
← Articles
The script has flipped: AI writes the logic, a compiler derives the plumbing
Models and agent frameworks change every few weeks. The code that moves money once should not have to change with them.
Cube Root · December 3, 2026 · 12 min read
AI agents have changed what a business application does. A request is no longer one call and one answer. An agent asks a model, waits for tools, waits for a person, and asks again. Every run is a flow of many steps, on machines that fail.
They have also changed how fast the ground moves. Models, agent frameworks and protocols change every few weeks. Code tied closely to this month's tooling is next year's rewrite.
Software as a service grew into a business worth hundreds of billions of dollars a year, and it is everywhere. Much of it is not only used but built on, and a service that is built on comes with an SDK. Through the SDKs it made its way all the way into the business logic. Teams accepted that as the price of not building it themselves. With AI writing the logic, that price has become friction: the part that should change every week is tied to the part that must not.
Here are both parts in one piece of code: the money-moving end of a bank transfer, written against an engine's SDK. The engine, MyEngine, is invented for this article; it is no product's API. The marked lines are the platform.
Compensations undo = engine.compensations();
try {
String posting = engine.step("debit", () -> bank.debit(t));
undo.add(() -> engine.step("reverse", () -> bank.reverse(posting)));
String sent = engine.step("send", () -> rail.send(posting));
outcome = "sent " + sent;
} catch (Exception e) {
undo.run();
outcome = "refused by the rail - the debit is reversed";
}
And here is the same code, split in two.
Part 1: the business logic. It stays in your file. It is the part that changes every week, and a person can read it.
try {
String posting = debit.apply(t);
String sent = send.apply(posting);
outcome = "sent " + sent;
} catch (Exception e) {
outcome = "refused by the rail - the debit is reversed";
}
Part 2: the plumbing. It moves out of the file. Nobody writes it; a compiler derives it from part 1.
Five lines of platform left the business code, and nothing was lost. The rest of this article is about why that split is now necessary, what it saves, and what it takes to make it.
Here is the flip. Writing code used to be the cost. Now an AI writes it in a minute, and the cost is checking what it wrote. Seen that way, there are two kinds of code: one a person can check by looking at it, and one a person cannot.
Layer 1 stays free only if it is written with the language's own types: Function<A, B> in Java, Callable in Python, a function type in TypeScript. No SDK. Then it is tied to no model, no agent framework and no engine.
Nobody knows where AI goes next. This split is already clear, though, and it means rethinking development from its first point of contact: the IDE.
The first decision is made before a line of code is written: what you install.
The SDK is the one that matters most. The moment it is installed, the code is written against that platform. When platforms change as fast as they do now, the team that installed it is the team that carries the cost of moving.
So the IDE should open in a browser. No plugin, nothing to install, and no SDK. The code is written against the language itself: pure Java, pure Python, pure TypeScript.
What an SDK looks like in the code
Here is the whole bank transfer written against the same invented SDK. MyEngine is no product's API. Real SDKs differ in their names. The shape is familiar.
import com.myengine.sdk.Engine;
import com.myengine.sdk.Workflow;
import com.myengine.sdk.Pending;
import com.myengine.sdk.Compensations;
@Workflow
public class CoreTransferWorkflow {
private final Engine engine = Engine.current();
public String run(Transfer t) {
Pending<RiskVerdict> risk = engine.async(() -> {
Transcript question = engine.step("riskPrompt", () -> prompts.risk(t));
LlmResponse answer = engine.step("riskModel", () -> model.ask(question));
return engine.step("readVerdict", () -> verdicts.read(answer));
});
Pending<ScreeningVerdict> screening = engine.async(() ->
engine.step("sanctions", () -> sanctions.screen(t)));
engine.awaitAll(risk, screening);
String decision = "approved";
if (risk.get().level().equals("high") || screening.get().result().equals("hit")) {
decision = engine.waitForSignal("review");
}
String outcome = "rejected in review";
if (decision.equals("approved")) {
Compensations undo = engine.compensations();
try {
String posting = engine.step("debit", () -> bank.debit(t));
undo.add(() -> engine.step("reverse", () -> bank.reverse(posting)));
String sent = engine.step("send", () -> rail.send(posting));
outcome = "sent " + sent;
} catch (Exception e) {
undo.run();
outcome = "refused by the rail - the debit is reversed";
}
}
return outcome;
}
}
The marked lines name the engine. They are the lines you do not want in your code. And they are only the ties you can see.
One would expect to open a file and see it: here is the business logic, there is the infrastructure. There is no such file. The infrastructure is in-band: it is part and parcel of the business logic.
You cannot review the logic on its own. When an AI produces a flow, you want to look at it and say yes or no to the business. You cannot: every change touches both layers, so every review needs someone who knows the engine as well as the business. The logic cannot be upgraded or refined independently.
The plumbing is the hard part to get right. Platform code runs across many machines, with listeners, retries and timing between them. That is where the race conditions live. You can test for the bugs you know. You cannot test every order in which things may happen, so a test can show that a bug is there, and never that none is left.
Checking such code takes an extremely seasoned engineer, and concurrency bugs get past seasoned engineers too. If an AI writes this code again each time the logic changes, it must be checked again each time, by the few people who can. The tokens are spent on the part nobody can validate by reading.
The durable execution engines of today are carefully engineered and widely used, and they make layer 2 dependable. Most of them are libraries, and a library has to be called from the code it serves. That is useful, but it does not keep the two layers apart.
There is a third cost, and it is the one that shows up on a bill. An AI is paid by the token: for every line it reads and every line it writes. In a working session it reads the code again at each turn. So the cost grows faster than the code does: twice the code is more than twice the cost, because there is more to read, more turns to get it right, and more to read again at every turn.
The plumbing is where that cost is highest, three times over.
Testing is the largest because the two kinds of code are tested in different ways. Business logic is tested with examples: this transfer is risky, that one is not. A few lines each, and an AI writes them in one pass. Plumbing is tested against what might go wrong: a machine dies between the debit and the send, two answers arrive in the wrong order, a retry lands twice. Each case needs a harness of its own, and nobody can list all the cases. So the tests grow larger than the code they test, they are written in the hope of catching most of it, and every line of them is read and written by the token.
A small sum shows the size of it. Suppose taking the plumbing out makes the code half as large. If the number of turns grows with the size of the code, and every turn reads all of it again, the cost does not fall to a half. It falls to about a quarter. And that counts the code only. Add the tests the plumbing needed, which are no longer written at all, and the saving is larger still.
So here is the argument, stated plainly. Infrastructure code that is generated, and entangled with the business code, will soon be an albatross around the neck of every enterprise system that carries it. Each change costs more than the last: more to read, more to test, more to have checked. And it grows with every feature the AI adds.
The cost is removed where it was highest. A compiler is not paid by the token, and a platform is tested once, by the people who build it, not again by every team that uses it.
The glue between them is harder still
There is a third piece of code. It lives at the boundary, where the business logic meets the infrastructure.
Business logic
the rules and the agent's loop; small, read by a person
1. The glue
versions, contracts, typed wiring
routing and canary, conversations, upgrades
2. The infrastructure
durability, parallel calls, the undo, the state
3. The edge
a call with an effect:
the bank, the model, a tool
None of the three is
business logic.
Three parts that are not business logic. The glue sits in the middle and answers to both sides.
One might think the glue is the easy part. It is the hardest of the three.
When the glue is written into the business code, it looks like this. MyEngine again, invented:
int v = engine.version("add-sanctions-check", 1, 2); // runs begun before the change keep the old path
if (v >= 2) {
screening = sanctions.screen(t);
}
String rail = engine.flag("canary-rail-v2") ? "rail-v2" : "rail-v1";
A version check and a canary flag, in the file a person who knows banking is supposed to read. Glue should never be part of the business logic. The further it is pushed to the infrastructure side, the better.
How to solve the glue: eight rules
Take two small changes to what the risk agent answers.
record RiskVerdict(String level) {} // contract 1
record RiskVerdict(String level, String reason) {} // a field added: still contract 1
record RiskVerdict(int score) {} // a field removed, another kind: contract 2
The transfer that calls the agent was built against contract 1. Runs are under way. What should happen?
Behind that table are rules. They hold for any platform, whoever builds it.
Rule 4 deserves a word. A message that finds nobody listening becomes a dead letter, and dead letters create more problems than they solve: someone has to find them, understand them and send them again. It is better that every route ends somewhere. So a new contract can be published early: until the new code is ready, its messages wait, or are answered by the older version through an adapter. A team that thought it was ready and was not loses nothing, and its callers get time to move.
Not one of these rules needs a line in the business logic. Each can be held by a compiler and a platform, which is why the glue belongs on that side:
What a person cannot check, a compiler should
Code that cannot be validated by reading it, or by testing it, has to be checked another way: by a compiler, before it runs.
Some compilers do far more of this than others. Rust is the well-known one. Its compiler refuses a data race before the program ever runs: the engineer does not hunt for that bug, because the program that has it does not compile.
The same idea belongs one level up, in the flow. A compiler that reads the business logic can derive the plumbing instead of anyone writing it. It runs two steps together only where it has shown that to be safe, and it refuses a hint that would race, naming the line. The plumbing is then not written again by an AI at each change. It is derived, the same way every time.
The same transfer, one layer only
This is what the business logic should look like. Plain Java; it imports nothing but the JDK.
import java.util.function.Function;
public class CoreTransfer {
private Function<Transfer, Transcript> riskPrompt; // the AI agent's question
private Function<Transcript, LlmResponse> riskModel; // the model that answers
private Function<LlmRespo

[truncated]
