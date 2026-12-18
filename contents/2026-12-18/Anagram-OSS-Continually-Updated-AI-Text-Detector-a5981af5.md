---
source: "https://anagram.cal-data-audit.org"
hn_url: "https://news.ycombinator.com/item?id=50955468"
title: "Anagram: OSS, Continually Updated AI Text Detector"
article_title: "Anagram: An Open-Source, Continually Updated Benchmark and Detector Family for Fine-Grained AI Text Detection"
image: ""
author: "mattfinlayson"
captured_at: "2026-12-18T19:32:01Z"
capture_tool: "hn-digest"
hn_id: 50955468
score: 1
comments: 0
posted_at: "2026-12-18T18:37:04Z"
tags:
  - hacker-news
  - translated
---

# Anagram: OSS, Continually Updated AI Text Detector

- HN: [50955468](https://news.ycombinator.com/item?id=50955468)
- Source: [anagram.cal-data-audit.org](https://anagram.cal-data-audit.org)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T18:37:04Z

## Translation

タイトル: アナグラム: OSS、継続的に更新される AI テキスト検出器
記事のタイトル: Anagram: きめ細かい AI テキスト検出のための、オープンソースで継続的に更新されるベンチマークおよび検出器ファミリー
説明: 進化するデータ パイプライン、オープン トレーニング レシピ、ローカル ブラウザー拡張機能を使用したパングラム スタイルの AI テキスト検出の民主化。

記事本文:
記事にスキップ
内容
データパイプラインと準備 シードドキュメントとタスクリスト
AnagramBench: 既存の検出器の評価 ポイント 1: 新しいモデルでは静的検出器の性能が低下する
教訓 2: 幅広いタスク範囲が重要 - 複雑で現実世界のワークフローは依然として困難
AnagramDetector: 独自の検出器のトレーニング AnagramBench の結果
第三者評価と公平性
AnagramPlugin: ブラウザで検出器を実行する
Anagram: きめ細かい AI テキスト検出のための、継続的に更新されるオープンソースのベンチマークおよび検出器ファミリー
進化するデータ パイプライン、オープン トレーニング レシピ、ローカル ブラウザー拡張機能を使用して、パングラム スタイルの AI テキスト検出を民主化します。
人々が AI とますます緊密に連携するようになるにつれて、AI ツールが論文の推敲やレビューの磨き上げなど執筆活動に広く使用されるようになり、AI テキスト検出 (テキストの一部が AI モデルによって生成または編集されたかどうか、およびそのどの部分が AI モデルによって生成または編集されたかを判断すること) の重要性がますます高まっています。AI によって完全に生成されたテキストは、非常に流暢ではあるものの、通常は人間の努力や監督が不足しており、AI の出来の悪い文章を読むと多くの人が非常に失望します。初期の検出器はノイズが多いことが多く、AI テキスト検出は信頼性が低いという印象を多くの人に与えていましたが、最近の商用システム、特に Pangram 4 [5] や GPTZero 5 [14] では、正確な検出が可能であることが示されています。それでも、AI テキスト検出に関する既存のオープンソースの取り組みには、依然として 2 つの制限があります。
まず、タスクの対象範囲が限られています。ほとんどの既存のベンチマーク [1] [2] [3] [4] は飽和しつつあり、最も強力な検出器 [5] はすでにそれらのベンチマーク上でほぼ完璧に動作しますが、それらは依然として人間のテキストと完全に AI で生成されたテキストのバイナリ分類、またはせいぜい単純なケースに限定されています。

一連の固定操作 (人間のテキストの研磨、書き換え、継続など) のみが文書に適用されます [6] [7] [8] [9] [10] 。しかし、人々が AI を使用する方法はますます複雑になっています。スレッド内の誰かに返信したり、ある段落を別の段落のスタイルで書き直したりするなど、これらのタスクは単一の文書を超えたコンテキストに依存しています。
第 2 に、最新の状態を維持する機能が制限されています。実際には、AI モデルは非常に高速で反復されるため、人間のユーザーであっても、時間の経過とともにその書き方が変化していることをはっきりと感じることができます。ただし、ほとんどの作業は依然として古いデータセット (例: RAID [1] ) と古いジェネレーター (例: GPT-4o) に依存しています。より根本的には、手動で構築された静的ベンチマークは本質的に新しいモデルのリリースに追いつくことができません。ベンチマークや検出器がリリースされるまでに、ベンチマークや検出器が考慮するジェネレーターはすでに古くなっていることが多く、新しいモデル (GPT-6.2 など) では効果が低くなります。
したがって、必要なのは、ジェネレーターの固定セットを備えた別の静的データセットではなく、データ パイプラインです。Anagram を導入します。Anagram は、公開ソースから野生の AI 生成テキストと AI 支援テキストを合成し、新しいジェネレーターを柔軟に交換できるようにして、さまざまなシナリオにわたって最新のモデルによって生成されたテキストを大規模に収集できるようにします。このデータ パイプラインに基づいて構築された、
AnagramBench : 時間の経過とともに簡単に更新できるベンチマーク。
AnagramDetector : 新しいモデルで進化するオープンソースのきめ細かい検出器のファミリー。
AnagramPlugin : Web ブラウザーで AI によって生成されたテキストを検出できる、デバイス上のリアルタイム プラグイン。
AnagramBench で既存のオープンウェイト検出器を評価すると、トレーニングのカットオフ後にリリースされたモデルの検出にますます苦労していることがわかります (要点 1)。

継続的に進化するベンチマークのために。同時に、さまざまな執筆タスクには非常に多様な困難があります。単純なオープンエンドの生成タスクはほぼ飽和状態にありますが、複雑で現実世界のワークフローは依然として困難であり (要点 2)、広範なタスク範囲が必要な理由を示しています。最初のステップとして、AnagramDetector の最初のバージョン ( Anagram-0.4B および Anagram-0.8B ) をリリースします。これは、ブラウザーでローカルに実行できる十分なコンパクトさを維持しながら、Pangram 4.1 のような最先端の商用システムとのギャップを大幅に縮めます。
AI モデルを使用して作成する場合、送信するプロンプトは 2 つの部分で構成されます。最初の部分はタスクです。たとえば、「最初の文体を真似て 2 番目の段落を書き直してください」、「愛についての話をしてください」、「... 上記は私と他の人とのチャット履歴です。適切な応答は何だと思いますか?」などです。 2 番目の部分はソース テキスト (またはテキスト スニペット) です。たとえば、最初の例では記事、3 番目ではチャット ログです (2 番目のような無制限の生成タスクの場合は、単純に空のままです)。したがって、私たちのパイプラインの核心は、実際に存在するタスクとソース テキストを見つけて結合し、モデルに送信して応答を取得し、その応答にラベルを付けることです。パングラム 4 [5] に従って、応答を人間のソース テキストと比較し、すべての節に 3 つのラベル (AI 生成 、AI 支援 、人間 ) のいずれかを割り当てます。
ワークフローは単純そうに見えますが、課題は、タスクを現実的に保ち、検出器がドメインやフォーマットのキューからショートカットを学習するのを防ぎながら、ワークフローをスケールアップする方法にあります。最も単純で、現在最も一般的なアプローチの 1 つは、さまざまな種類の編集プロンプト (例: 「

「このテキストを軽く書き直す」または「AI によって生成されたように見えないようにこの部分を再構成する」) を実行して、それらを組み合わせます。ただし、これではタスクの多様性が制限されます。前述の 3 つの例に示されているように、人々が AI を使用する方法は信じられないほど複雑になっています。したがって、私たちのパイプラインはシード ドキュメントとタスクのリストを収集することから始まります。
図 1. アナグラムの概要(1) 当社はさまざまなソースから文書とタスクを収集し、それらをリクエストにまとめます。 (2) これらのリクエストを LLM のリストに送信し、応答を取得します。 (3) 元の人間のバージョンと AI バージョンを比較して、各応答をクリーンアップしてラベルを付け、すべての文節にラベルを付けます。
シードドキュメントとタスクリスト
シード ドキュメントとして、Pangram 4 技術レポート [5] に記載されている 9 つのドメインにわたる 40 を超える公開コーパス (人が書いたものおよび英語ベースのもの) を収集しています。一方、Pangram のような商用システムでも、脆弱なフォーマットや極端な繰り返しでは誤検知が発生する可能性があることが観察されました。したがって、最初からフォーマットのショートカットを回避するために、HTML、URL、コード、テーブル、および数学が豊富なコンテンツを削除し、Markdown をプレーン テキストにレンダリングし、全角ダッシュを "--" に変換し、繰り返しを削除し、50 ワード未満のテキストを削除します。最後に、フィルタリング後、トレーニングおよび評価データのソースとして 3 億を超えるドキュメントを取得します。
このタスクでは、人々が LLM をどのように使用しているかを調べるために既存の作業を調査しました。このリリースでは、下の図に示すように、校正、リライト、スレッドでの返信などを含む 30 のタスクが含まれています。文書全体の改訂では、EditLens [9] からのプロンプトを適応させ、残りのタスクでは、さまざまなプロンプト テンプレートを合成し、重複を削除し、それらからサンプリングしてトレーニングで使用されるプロンプトを取得します。

ngと評価は別途。
単にドキュメントをフラットなリストとして保存すると、ドキュメント内およびドキュメント全体にわたる固有の構造が失われます。また、コーパスごとに形式が大きく異なるため、単一のコードベースですべてのソースを処理することは困難です。たとえば、モデルにコメント スレッドにフォローアップを書くように依頼したい場合は、現在のディスカッションの構造をモデルに構築して示す必要があります。したがって、自然な解決策は、コーパスをリレーショナル データベースに収集して、元のデータ内のこれらの関係を保存し、コーパスを使いやすくすることです。コーパスが配置されている場合、タスクは単にコーパスの部分を「つなぎ合わせる」方法とみなすことができます。各タスクは、SQL クエリを使用して関連するテキスト スニペットを取得し、それらを事前定義された構造内のプロンプトと組み合わせて、LLM に対する完全なリクエストを形成します。新しいモデルが登場した場合、データベースと SQL クエリは一度構築するだけで済むため、この固定パイプラインを新しいモデルで再実行するだけで済みます。
前のステップでは、LLM から応答を取得するために LLM に送信するリクエストを作成しました。次のステップは、AI によって生成されたドキュメントをクリーンアップしてラベルを割り当てることです。
最初の部分は掃除についてです。 LLM によっては、応答に「わかりました、これがあなたの文書です」のような文が含まれていることがあります。この手がかりを削除しないと、AI が生成したテキスト内のこのアシスタント メッセージを認識することで、検出器がこの種のショートカットを学習する可能性があります。また、モデルが機密情報として扱う可能性のある一部のリクエスト (レストランの 1 つ星のレビューを書くなど) については、「あなたのリクエストには対応できません」と返信してリクエストを拒否するか、エラー メッセージが表示されることがあります。したがって、最初のステップとして掃除を行うことが重要です。具体的には、まず LLM 審査員 (Claude Haiku 5) を使用します。

.5、フォールバックとして GPT-6 Luna を使用）を使用して、要求されたテキストのみを抽出し、拒否や切り捨てを除外します。
2 番目のステップはラベル付けです。文書の生成プロセスはすでにわかっているのに、なぜ単純にラベルを割り当てることができないのか疑問に思う人もいるかもしれません。たとえば、人間のエッセイ内の 1 つの段落を書き直すよう LLM に依頼した場合、他の部分を人間が書いたものとしてラベルを付け、その特定の段落を AI が生成したものとしてラベルを付けることができます。あるいは、LLM にドキュメント全体の改良を依頼する場合、その全体に AI 支援のラベルを付けることができます。ただし、このアプローチには問題があります。非常に多様なタスク分類があるため、タスクだけでは特定のタスクについて条項レベルのグラウンド トゥルースを得ることができません。たとえば、人間が書いたいくつかの文書に基づいて応答を生成するようにモデルに依頼することがあります。そのシナリオでは、モデルは元の人間の文書から情報や特定の表現を抽出しますが、それらがどこに出現するかを見つけるのは困難であり、それらすべてを AI によって生成されたものとしてマークすることは意味がありません。
Pangram 4 [5] から大まかにインスピレーションを得て、代わりに応答ドキュメントとリクエストの人が書いたテキスト スニペットの両方を句に分割し、順序に関係なくそれらを照合します。応答内のすべての句 x について、リクエスト内の人間が作成したスニペット (たとえば y ) 内で最も一致するものを見つけようとします。 x が y の表現を保持する場合、 x に Human というラベルを付けます。 x が文言を保持していないが、y と実質的に重複しているか、意味的に類似している場合、x に AI 支援のラベルを付けます。他の場合には、 x に AI 生成のラベルを付けます。個々の条項が短い場合でも、これらのラベルはきめの細かい弱い監視信号として機能します。たとえば、AI の割合など、ドキュメント レベルのラベルだけを割り当てた場合、(1

) 前半が人間によって書かれ、後半が AI によって書かれた文書、および (2) 人間が AI を使用して文書全体の作成を支援し、AI の参加レベルが約 50% である文書。以下の図は、マッチングがどのように機能するかを示しています。
最後に、「AI 生成」とラベル付けされた文字の数と「AI 支援」とラベル付けされた文字の数を数えることにより、各ドキュメントの最終的な AI スコアを計算します。次に、これらのカウントをすべてのラベル付き文字 (それぞれ g と a ) のシェアとして表し、 f AI = g + 0.5 a を計算します。このドキュメントには、 f AI ≤ 0.1 の場合は Human とラベル付けし、 f AI ≥ 0.8 の場合は AI とラベル付けし、それ以外の場合は Mixed とラベル付けします。
この最初のリリースでは、さまざまな企業の 28 台のジェネレーターを使用して、AI 支援または AI 生成の応答を生成しました。トレーニングでは 18 タスクのみを使用し、開発セットとテスト セットでは 30 タスクすべてを使用します。開発セットとテスト セットの場合、各ジェネレーターにタスクごとにそれぞれ 10 リクエストと 20 リクエストを与えます。トレーニングでは、最初に 36,288 のリクエストを 18 のタスクに分散し (つまり、リクエストのリストがあり、同じリクエストを異なるジェネレーターに繰り返し送信するのではなく、それらのほとんどを異なるジェネレーターに割り当てます)、コストを制御するためにより少ないリクエストをより高価なジェネレーター (Astra など) に割り当てます。次に、各ジェネレーターに同じものを与えます

[切り捨てられた]

## Original Extract

Democratizing Pangram-style AI text detection with an evolving data pipeline, an open training recipe, and a local browser extension.

Skip to article
Contents
Data pipeline and preparation Seed documents and task list
AnagramBench: Evaluating existing detectors Takeaway 1: Static detectors degrade on newer models
Takeaway 2: Broad task coverage matters—complex and real-world workflows are still challenging
AnagramDetector: Training our own detectors Results on AnagramBench
Third-party evaluations and fairness
AnagramPlugin: Running our detectors in your browser
Anagram: An Open-Source, Continually Updated Benchmark and Detector Family for Fine-Grained AI Text Detection
Democratizing Pangram-style AI text detection with an evolving data pipeline, an open training recipe, and a local browser extension.
As people are collaborating with AI more and more closely, AI tools have been widely used in writing — refining their papers or polishing their reviews —making AI text detection (determining whether, and which parts of, a piece of text were generated or edited by an AI model) increasingly important: those texts that are fully generated by AI, though very fluent, usually lack human effort and supervision, and many people are also extremely disappointed when reading AI slop. Although early detectors were often noisy—leaving many people with the impression that AI text detection is unreliable—recent commercial systems, especially Pangram 4 [5] and GPTZero 5 [14] , have shown that accurate detection is possible . Even so, existing open-source work on AI text detection still has two limitations:
First, the task coverage is limited . Most existing benchmarks [1] [2] [3] [4] are becoming saturated—the strongest detectors [5] already behave near perfectly on them—and they remain limited to binary classification of human text vs. fully AI-generated text, or at best, simple cases where only a series of fixed operations (polishing, rewriting or continuing a human text, etc.) are applied to a document [6] [7] [8] [9] [10] . However, the ways in which people use AI are getting increasingly complex: replying to someone in a thread, rewriting one paragraph in the style of another—and these tasks depend on context that is beyond a single document.
Second, the ability to keep up-to-date is limited . In practice, AI models are iterating at such a high speed that, even as human users, we can clearly feel their writing style shifting over time. However, most work still relies on outdated datasets (e.g. RAID [1] ) and old generators (e.g. GPT-4o). More fundamentally, a manually built, static benchmark, inherently can’t keep up with new model releases—by the time the benchmark or detector comes out, the generators it considers are often already outdated, making it less effective on newer models (e.g. GPT-6.2).
Thus, what we need is not another static dataset with a fixed set of generators—but a data pipeline : we introduce Anagram , which synthesizes in-the-wild, AI-generated and AI-assisted text from public sources and allows us to flexibly swap in new generators, making it possible to collect text generated by the latest models across diverse scenarios at scale. Built on this data pipeline, we develop
AnagramBench : a benchmark that can be easily refreshed over time.
AnagramDetector : a family of open-source and fine-grained detectors that evolves with new models.
AnagramPlugin : an on-device, real-time plugin that can detect AI-generated text in your web browser.
By evaluating existing open-weight detectors on AnagramBench, we find that they struggle increasingly to detect models released after their training cutoff ( Takeaway 1 )—motivating the need for a continuously evolving benchmark. At the same time, different writing tasks have very varied difficulties—while simple open-ended generation tasks are near saturated, complex and real-world workflows remain challenging ( Takeaway 2 ), showing why broad task coverage is necessary. As an initial step, we release the first version of AnagramDetector ( Anagram-0.4B and Anagram-0.8B ), which closes much of the gap to state-of-the-art commercial systems like Pangram 4.1, while remaining compact enough to run locally in your browser.
When people use an AI model to write, the prompt they send can consist of two parts. The first part is the task —for example, “Rewrite the second paragraph, mimicking the writing style of the first,” “Tell a story about love,” or “... The above is a chat history between me and someone else. What do you think would be an appropriate response?” The second part is the source text (or text snippet )—for instance, an article in the first example and a chat log in the third (and simply left empty for open-ended generation tasks like the second). Therefore, the core of our pipeline is to find in-the-wild tasks and source texts, combine them, send them to a model to get a response, and label that response—following Pangram 4 [5] , we compare the response with the human source text and assign every clause one of the three labels: AI-generated , AI-assisted , or Human .
The workflow sounds straightforward, but the challenge lies in how to scale it up while keeping the tasks realistic and stopping detectors from learning shortcuts from domain or formatting cues. One of the simplest—and currently most common—approaches is to collect a large number of human-written documents together with various types of editing prompts (e.g. “slightly rewrite this text” or “restructure this piece so it doesn’t look like it was generated by AI” ) and then pair them together. However, this limits the diversity of tasks—as shown in the three examples we mentioned previously, the ways in which people use AI are incredibly and increasingly complex. Thus, our pipeline starts with gathering seed documents and a list of tasks.
Figure 1. Overview of Anagram. (1) We collect documents and tasks from a variety of sources and compose them into requests . (2) We send these requests to a list of LLMs and get their responses. (3) We clean and label each response by comparing the original human version with the AI version to give every clause a label.
Seed documents and task list
For the seed documents, we collect over 40 public corpora (human written & English based), spanning the nine domains described in the Pangram 4 technical report [5] . Meanwhile, we observed that even commercial systems like Pangram can have false positives on fragile formats or extreme repetition . Thus, to avoid format shortcuts from the very beginning, we strip HTML, URLs, code, tables, and math-rich content, render Markdown to plain text, convert em-dashes into "--" , remove repetitions, and drop texts shorter than 50 words. Finally, after filtering, we get over 300M documents as the source of our training and evaluation data.
For the tasks, we investigated existing work to find out ways people use LLMs. In this release, we included 30 tasks, as shown in the figure below—including proofreading, rewriting, replying in threads, etc. For whole-document revision, we adapt prompts from EditLens [9] , and for the remaining tasks, we synthesize diverse prompt templates, remove duplicates, and sample from them to get the prompts used in training and evaluation, separately.
If we simply store documents as a flat list, we will lose the inherent structures within and across them, and since different corpora have very different formats, it is difficult to process all the sources with a single codebase. For example, if we want to ask the model to write a follow-up in a comment thread, we need to build and show the model the structure of the current discussion. A natural solution, therefore, is to gather the corpora into a relational database to preserve these relationships in the original data and make the corpora easier to use. With the corpus in place, a task can simply be viewed as a way to “stitch together” pieces of the corpus. Each task uses an SQL query to retrieve relevant text snippets and combines them with a prompt in a predefined structure to form a complete request for an LLM. When a new model comes out, since our database and SQL queries only need to be built once, all we need to do is rerun this fixed pipeline with the new model.
In the previous step, we created the requests that we send to LLMs to get their responses. The next step is to clean up and assign labels to the documents that are generated by AI.
The first part is about cleaning. Some LLMs include something like “Okay, here is your document” in their response. If we do not remove this clue, our detectors may learn these kinds of shortcuts by recognizing this assistant message in the AI-generated text. Also, for some requests that models may treat as sensitive (such as writing a one-star review for a restaurant), they may reject the request, replying with “I cannot help with your request” , or we may get an error message. So it is essential to do cleaning as the first step. Concretely, we first use an LLM judge (Claude Haiku 5.5, with GPT-6 Luna as a fallback) to extract only the requested text and filter out refusals or truncations.
The second step is labeling. People may wonder why we cannot simply assign labels, given that the document’s generation process is already known. For example, if we ask an LLM to rewrite one paragraph inside a human essay, we could simply label the other parts as human-written and that specific paragraph as AI-generated. Or, when we ask an LLM to refine an entire document, we could label the whole thing as AI-assisted. However, this approach has its problems. Because we have a very diverse task taxonomy, the task alone does not give us clause-level ground truth for certain tasks. For instance, we sometimes ask the model to generate a response based on several human-written documents. In that scenario, the model extracts information or even specific expressions from the original human documents—it is difficult to locate where those appear, and it does not make sense to mark all of them as AI-generated.
Loosely inspired by Pangram 4 [5] , we instead split both the response document and the request’s human-written text snippets into clauses and match them regardless of order. For every clause x in the response, we try to find its closest match in the human-written snippets in the request, say y . If x preserves y ’s wording, then we label x as Human . If x doesn’t preserve the wording but still overlaps substantially with y or is semantically similar to it, then we label x as AI-assisted . In other cases, we label x as AI-generated . Even though individual clauses are short, these labels can act as fine-grained weak supervision signals. For example, if we only assign a document-level label, like the proportion of AI, then we can’t distinguish between (1) a document where the first half was written by a human and the second by AI, and (2) a document where a human used AI to assist in writing the whole document and the level of AI’s participation is roughly 50%. The figure below shows how matching works.
Finally, we calculate a final AI score for every document by counting the number of characters that are labeled as AI-generated and the number that are labeled as AI-assisted . Then we express these counts as shares of all labeled characters ( g and a , respectively) and calculate f AI = g + 0.5 a . We label this document as Human if f AI ≤ 0.1 , as AI if f AI ≥ 0.8 , and Mixed otherwise.
In this initial release, we used 28 generators from different companies to generate AI-assisted or AI-generated responses. We only use 18 tasks in training, and use all 30 tasks in the dev and test sets. For the dev and test sets, we give each generator 10 and 20 requests per task, respectively. For training, we first distribute 36,288 requests across the 18 tasks (i.e., we have a list of requests, and we assign most of them to different generators instead of sending the same requests repeatedly to different generators) and assign fewer requests to more expensive generators (e.g., Astra) to control the cost. We then give each generator the same

[truncated]
