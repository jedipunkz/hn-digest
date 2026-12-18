---
source: "https://motherduck.com/blog/build-a-better-search-for-your-ai-agent-with-duckdb/"
hn_url: "https://news.ycombinator.com/item?id=50955846"
title: "Build a better search for your AI agent with DuckDB"
article_title: "Build a better search for your AI agent with DuckDB - MotherDuck Blog"
image: "https://motherduck-com-web-prod.s3.us-east-1.amazonaws.com/assets/img/seven_circles_of_search_thumbnail_ca30aaebfd.png"
author: "tosh"
captured_at: "2026-12-18T19:31:28Z"
capture_tool: "hn-digest"
hn_id: 50955846
score: 1
comments: 0
posted_at: "2026-12-18T19:02:20Z"
tags:
  - hacker-news
  - translated
---

# Build a better search for your AI agent with DuckDB

- HN: [50955846](https://news.ycombinator.com/item?id=50955846)
- Source: [motherduck.com](https://motherduck.com/blog/build-a-better-search-for-your-ai-agent-with-duckdb/)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T19:02:20Z

## Translation

タイトル: DuckDB を使用して AI エージェントのより適切な検索を構築する
記事のタイトル: DuckDB を使用して AI エージェントのより適切な検索を構築する - MotherDuck ブログ
説明: AI エージェントが DuckDB と MotherDuck を使用して適切な SQL 関数を見つけられるようにします。キーワード検索、埋め込み、ハイブリッド検索、LLM 再ランキングを比較します。

記事本文:
メイン コンテンツにスキップ AI エージェントの SQL は実行されますが、数値が間違っています。それを修正するコンテキストレイヤーを構築する方法を学びましょう。 1 月 6 日 場所を確保してください
製品コミュニティ 会社概要 価格 お問い合わせ ログイン 無料で始める 製品チーム データ チーム 変換、レポート、洞察 ソフトウェア エンジニア アプリケーションの強力な分析 創設者 データを実際に使用する オペレーター 数秒でデータ アプリを作成して共有 機能 ハイパーテナント 強力なコンピューティング、完全な分離 AI + MCP サーバー 自然言語ガイドから回答を得る コンテキストはウェアハウスに属します DuckLake 最速で簡単なデータLakehouse Dives エージェントによって構築されたインタラクティブなビジュアライゼーション フライト エージェントネイティブのデータ パイプライン 統合 お気に入りのツールと接続 比較 すべて表示 vs Snowflake vs Postgres vs BigQuery vs Redshift vs Databricks vs ClickHouse 詳細 概要 DuckDB ユーザー向け ケーススタディ 信頼とセキュリティ サポート コミュニティ MotherDuck ブログ エンジニアリングの詳細と製品ニュース ビデオとストリーム チュートリアルとライブ ストリームを見る Slack コミュニティ 会話に参加する イベント 今後のイベントとミートアップ ダイブ ギャラリー コミュニティ構築のインタラクティブ ダッシュボード その他の YouTube DuckDB スニペット 無料の DuckDB ブック 無料の DuckLake ブック Agentic 時代の BI SQL チートシート Learn Data Outpost Duck Merch DuckDB ニュースレター Postgres は Vibes から Eval まで充実しています COMPANY 会社概要 MotherDuck の飛行方法 DuckDB サポート DuckDB 展開に対するエンタープライズ サポート 採用情報 仲間に加わってください!プレス 池周辺のニュースとストーリー 研究 学術論文と技術研究 ドキュメント 価格 お問い合わせ ログイン 無料で始める ブログに戻る DuckDB で AI エージェントのより適切な検索を構築する
検索の 7 つのサークル: 単純なキーワード マッチングからセマンティック検索、DuckDB と MotherDuck での LLM 再ランキングまで。
私たちはとても使います

グーグルで何かを検索したり、AI の友人に尋ねたりすることで、検索の難しさを時々忘れてしまうことがあります。ほとんどの場合、問題は解決されましたが、何もする必要がないという意味ではありません。検索は依然として、AI の相棒を含む多くのソフトウェアの基盤です。検索を理解することは、アプリ、ダッシュボード、またはクエリをきびきびと高速で理解しているように感じさせるか、キーボードを叩きつけたくなるかの違いを意味します。
これが最近の個人的な検索での不満です。Airflow UI でデータ ソースを探していましたが、見つからず、見つけるのに 10 分を費やしましたが、項目が ingest_source_name 🤦 と呼ばれているときに、Airflow UI 検索で source_name が見つからないことに気づきました。幸いなことに、最近では、空白の削除がスペースの削除や文字列のトリミングと同じであることを理解する検索を設定するのにそれほど時間はかかりません。
DuckDB ドキュメントの検索エンジンの構築
DuckDB 関数を検索する必要がある SQL エージェントを構築していると想像してください。誰かが空白を削除する方法を尋ねたときに、それがトリムであることを確認するにはどうすればよいでしょうか?
一緒に地獄の七輪を探索しましょう。
まず、物事をシンプルですが興味深いものにしてみましょう。 DuckDB 2.0 SQL リファレンスをテーブルとしてロードし、ドキュメントの各行を検索します。 DuckDB のドキュメントはすべて Github 上にあるため、Github API をクエリすることで 2.0/sql フォルダー内のすべてのマークダウン ファイルを簡単に見つけることができます。これをスケジュールに従って実行したい場合は、データ パイプライン用の MotherDuck のランタイムである Flights を使用できます。
テキストを適切に前処理することには多くの価値がありますが、今のところは、単純に行ごとに分割するだけの軽い前処理を開始します。
サークル1：LIKEとILIKEによるパターンマッチング
ロードされたら、開始できます

最初の検索サークルは単純な LIKE です。自分が何を探しているのか分かっていれば何も悪いことはありませんが、そうでない場合、人生はすぐに困難になる可能性があります。
ただし、空白の代わりにトリムを検索すると、まったく異なるビューが得られます。
これがいかにすぐに手に負えなくなるかがわかります。確かに、正規表現一致または複数の LIKE ステートメントを使用して、サークル 1 にもう少し深く進むことはできますが、最終的にはこのアプローチではニーズをカバーできなくなります。
検索で最初に遭遇する問題の 1 つはタイプミスです。おそらく、 DuckDB の代わりに DukkDB と入力すると、それが最もよく起こることです。 DuckDB には、単語内の文字の変位を測定することでこの問題を解決できる検索アルゴリズムがいくつか組み込まれています。これは単純で短い検索クエリにはうまく機能しますが、テキストが長く続くとパフォーマンスがすぐに低下します。最も一般的なのは Jaro-Winkler と Levenshtein の 2 つです。 Jaro-Winkler は 0 と 1 の間の類似度を返しますが、Levenshtein は 2 つの文字列と一致するために変更する必要がある文字数を返します。
これを「何文字変更する必要があるか？」と考えます。これらのタイプのテキスト検索は、関数名のタイプミスを特定するのには適していますが、名前をテキスト行全体に一致させるにはあまり適していないことがすぐにわかります。たとえば、DETACH db;たとえば、DuckDB 2.0 には次の制限がある (36 の変更) よりも、Duck db に近い (8 の変更) です。
ただし、データセットを辞書に変更すると、検索に最適になります。 duckdb_functions テーブルを使用するとします。関数名を解体しても、目的の関数を取得できます。
サークル 3: DuckDB の全文検索 (FTS)
全文検索は、最初に文書をトークンと呼ばれる個々の用語に分割することによって機能します。この場合のドキュメントは、単なる完全なドキュメント ページです。

w。分割はスペースや _ などの特殊文字に対して単純に行われ、多くの単語には問題ありませんが、適切な前処理と微調整が実際にどのようにユースケースに役立つかを見ていきます。最初のステップは FTS インデックスの作成です
インデックスは、FTS ルックアップを支援するいくつかのテーブルを備えた独自のスキーマです。たとえば、dict テーブルでは、すべてがトークン化され、ドキュメント頻度 (df) 番号、つまりドキュメント全体で出現する回数が割り当てられていることがわかります。通常、さまざまなドキュメントで発生する回数が増えるほど、関連性や関心が薄れます。 「the」、「are」、「of」などのストップワードはすでにフィルターで除外されています。コーパス内の多くの文書に出現する他の単語の重みは低くなります。
BM25 (ベスト マッチング 25) を使用して検索結果をランク付けできるようになりました。単語が文書内に出現する頻度、その単語がすべての文書でどれだけまれであるか、および文書自体の長さが考慮されます。たとえば、「whitespace」を検索すると、 literal_types.md とKeywords_and_identifiers.md の 2 つの一致が見つかります。
サークル 4: DuckDB の微調整された全文検索 (FTS)
これまでは検索機能を使用してきました。ここからは検索システムを構築していきます。つまり、何をインデックスするか、検索クエリをどのように処理するか、結果をどのようにランク付けするかについて決定を下すことになります。
FTS では、いくつかの理由でページが失われることがあります。
インデックス作成により単語が切り取られたり、検索が困難になるような方法で単語が変更されたりした
検索クエリで別のスペルまたは単語が使用されている
検索をより柔軟にするために、FTS は正確な検索クエリに対して正確なコンテンツを検索しません。代わりに、微調整できるいくつかの機能を使用して検索インデックスが構築されます。通常、文字列「read_csv_auto from S3」は read、csv、auto、from、s に分割されます。すべてが小文字であるだけでなく、アンダースコアも小文字であることがわかります。

d 番号は省略されます。これは、ほとんどの大きなテキスト本文ではうまく機能しますが、ドキュメント内で正確な関数名や用語を検索するのが難しくなります。最初に調整できるのは、ignore と呼ばれるインデックス付けパラメーターです。これには、正規表現を使用して、何が単語の境界であり、何が単語の境界ではないかを判断します。 ignore = '[^a-z0-9_]+' を使用すると、数字とアンダースコアが単語の境界として無視されるため、これをより適切に制御できるため、 read_csv_auto() は read_csv_auto になり、S3 は s3 にのみ小文字化されます。
また、単一のインデックスも必要ありません。少なくとも、単一のテキスト本文も必要ありません。インデックス内で複数の列を組み合わせることができるため、いくつかの前処理を行うことで、次のような列を作成できます。
たとえば、次の例では、ドキュメントの本文と使用される関数の両方が表示されます。
次に、次のようにして新しいインデックスを作成します。
より良いインデックスを使用すると、より良い検索結果が得られますが、動詞の異なるスペルや異なる活用の問題は解決されません。たとえば、「パーティション テーブル」を検索した場合、「テーブル パーティショニング」が含まれるページを見つけられるようにしたいと考えています。ステマーは、単語を語幹に圧縮することでこの問題を解決します。パーティション化とパーティション化は両方とも、partit としてインデックスに保存されます。クエリとクエリはクエリなどとして保存されます。これにより、動詞と名詞が完全に一致しない場合でも、自然言語で検索できます。
行ったインデックスの変更に基づいて、結果のランキングをさらに向上させることができます。 DuckDB 2.0 では、 field_weights と呼ばれる新しいパラメータが FTS 関数に追加されました。これにより、作成したさまざまな列に、最終スコアで異なる重みを与えることができます。フッターでの言及よりも、見出しまたはページ タイトルでの一致の方が、価値のある結果を示す適切な指標であると想像できます。このパラメータは次のように単純なオブジェクトとして設定できます。

field_weight := {'page_title': 1, 'Heading': 2, 'names': 4, 'name_words': 2, 'functions_used': 1, 'body': 1}) 。これらの値は特定のドメインに大きく依存するため、前処理と前処理されたフィールドの重みの両方を微調整することで、通常は検索を最大限に改善できます。
本当に次のレベルに進みたい場合は、サークル 2 で使用したファジー マッチングを使用し、それをインデックスによって作成された辞書に適用できます。そうすれば、誰かが検索しているときに、正しい単語や検索クエリを提案するか、自動的に考慮して、タイプミスを修正できます。
ご覧のとおり、辞書内の単語はすでにステム化されているため、最初に検索クエリもステム化する必要があります。これは類似性ランキングであるため、常にスコアが存在するため、テキストにない単語を誤って置き換えないように独自のしきい値を設定する必要があることに注意してください。
大きな問題が 1 つ残っています。それを解決することで、これまでの何よりも検索がレベルアップします。それは「意味」です。これまで見てきたすべてのメソッドは単語の一致に関するものです。タイポ修正はスペルミスの単語を修正し、ステミングは反転とリバースが同じ単語であることを認識します。しかし、空白の削除を検索しても、その説明では「Unicode スペース区切り文字」についてのみ説明されているため、trim は見つかりません。これらが同じ意味であることはわかっていますが、索引から見ると、これらは異なる言葉です。今日のヒーローである埋め込みを紹介します。
埋め込みにより、テキストの一部が数字のリスト、つまり単語の都市地図内の座標に変わります。 AI について言及せずにここまで説明してきましたが、埋め込みモデルは、膨大な量のテキストでトレーニングされた AI モデルであり、同じコンテキスト内に出現する単語は同様の意味を持つという考えに基づいて構築されています。トレーニングは、モデルのさまざまなタイプのパズルを使用して行われます。

ホールドアウトの例: 「___ 関数を使用して文字列からスペースを削除します。」これにより、「trim」や「strip」などの単語は、このコンテキストでは同じ位置に収まるため、最終的に同様の座標に配置されます。
埋め込みがどのように機能するかをさらに詳しく知りたい場合は、 DuckDB でのベクトル検索の構築について書いています。
DuckDB にはネイティブの埋め込みモデルがありませんが、Motherduck では embedding() 関数を使用して、たとえば OpenAI の text-embedding-3-small モデルを使用できます。次の例では、名前と説明を含む一連のドキュメントを作成し、それらを埋め込みます。次に、埋め込まれたドキュメントの座標と埋め込まれた検索クエリの座標を比較し、最後に array_cosine_similarity を使用して 2 つの間の距離を計算します。
これにより、検索クエリごとの上位 3 つの結果を示す表が得られます。
そして、埋め込みはマルチモーダルになる可能性があることをご存知ですか?マルチモーダル モデルでは、埋め込みプロセス中にさまざまなメディア (テキスト、画像、オーディオ) を使用して座標を割り当てることができます。つまり、たとえば、「cat」という単語と猫の画像の類似性を計算できることになります。もちろん、これは画像検索に最適です。埋め込みモデルの使用料はかかりますが、コストは次のとおりです。

[切り捨てられた]

## Original Extract

Help your AI agent find the right SQL function with DuckDB and MotherDuck. Compare keyword search, embeddings, hybrid search and LLM reranking.

Skip to main content Your AI agent's SQL runs, but the number is wrong. Learn to build a context layer that fixes it. Jan 6 Save your spot
PRODUCT COMMUNITY COMPANY DOCS PRICING CONTACT US LOG IN START FREE PRODUCT TEAMS Data Teams Transformations, reporting, and insights Software Engineers Powerful analytics for your application Founders Actually use your data Operators Craft and share data apps in seconds FEATURES Hypertenancy Powerful compute, full isolation AI + MCP Server Get answers from natural language Guides Context belongs in the warehouse DuckLake The fastest, easiest data lakehouse Dives Interactive visualizations, built by agents Flights Agent-native data pipelines Integrations Connect with the tools you love COMPARISONS See all vs Snowflake vs Postgres vs BigQuery vs Redshift vs Databricks vs ClickHouse MORE Overview For DuckDB Users Case Studies Trust & Security Support COMMUNITY MotherDuck Blog Engineering deep dives and product news Videos & Streams Watch tutorials and live streams Slack Community Join the conversation Events Upcoming events and meetups Dive Gallery Community-built interactive dashboards MORE YouTube DuckDB Snippets Free DuckDB Book Free DuckLake Book BI in the Agentic Era SQL Cheatsheet Learn Data Outpost Duck Merch DuckDB Newsletter Postgres is Full From Vibes to Eval COMPANY About Us How MotherDuck took flight DuckDB Support Enterprise support for your DuckDB deployments Careers Join the flock! Press News and stories from around the pond Research Academic papers and technical research DOCS PRICING CONTACT US LOG IN START FREE GO BACK TO BLOG Build a better search for your AI agent with DuckDB
The 7 Circles of Search: From simple keyword matching to semantic search and LLM reranking in DuckDB and MotherDuck.
We're so used to Googling something or just asking our AI friend, that we forget sometimes how hard searching is. It is for the most part a solved problem, but it doesn't mean you don't have to do anything. Search is still the foundation for a lot of software, including your AI sidekick. Understanding search can mean the difference between making your app, dashboard or query feel snappy, fast and like it understands you or making you want to smack your keyboard in two.
Here's a recent personal search frustration: I was looking for a data source in our Airflow UI, not finding it, spending 10 minutes trying to find it, only to realize that the Airflow UI search does not find source_name when the item is called ingest_source_name 🤦. Luckily, these days it doesn't take much to set up a search that understands that removing whitespace is the same as stripping spaces or trimming strings.
Building a search engine for the DuckDB documentation
Imagine we're building a SQL agent that needs to look up DuckDB functions. How do we make sure it finds trim when someone asks how to remove whitespace?
Let's descend through the seven circles of hell search together.
To begin, let's keep things simple, but interesting. We'll load the DuckDB 2.0 SQL reference as a table and search through each line of the documentation. All the DuckDB documentation is on Github, so we can easily find all markdown files in the 2.0/sql folder by querying the Github API. If you'd like to run this on a schedule, you can use Flights , MotherDuck's runtime for data pipelines.
There will be a lot of value in proper pre-processing of the text, but for now we'll do some light pre-processing to start: nothing more than naively splitting by line.
Circle 1: Pattern matching with LIKE and ILIKE
Once that's loaded, we can start with our first circle of search: a simple LIKE . Nothing wrong with that when you know what you're looking for, but if you don't, life can get hard very quickly.
However, searching for trim instead of whitespace gives us a totally different view:
You can see how this can quickly get out of hand. Sure we can advance a little deeper into circle one by using a regex match or multiple LIKE statements, but eventually this approach won't cover our needs.
One of the first issues we run into with search is typos. Maybe you type DukkDB instead of DuckDB , it happens to the best of us. There are a few search algorithms built into DuckDB that can solve this problem for us by measuring the displacement of letters in the word. This works great for simple, short search queries, but performance quickly degrades over longer stretches of text. Jaro-Winkler and Levenshtein are the two most common. Jaro-Winkler returns a similarity between 0 and 1, whereas Levenshtein returns the number of characters that need to be changed to match the two strings.
Thinking of this as "How many characters need to be changed?" shows you immediately that these types of text searches are great for identifying typos in function names, but not so great for matching a name to a full line of text. For example DETACH db; is a closer match (8 changes) to Duck db than for example DuckDB 2.0 has the following limitations: (36 changes).
When we change the dataset to a dictionary however, it becomes great for lookups. Let's say we use the duckdb_functions table. We can butcher the function name and still get the intended function:
Circle 3: Full Text Search (FTS) in DuckDB
Full text search works by first splitting a document into individual terms, called tokens. A document in this case is just a full docs page for now. The splitting happens naively on spaces and some special characters like _ , which is fine for many words, but we'll see how proper pre-processing and fine-tuning can really help our use case. The first step is creating the FTS index
The index is its own schema with a couple of tables to assist the FTS lookups. For example, in the dict table you'll see that everything has been tokenized and assigned a document frequency (df) number, the amount of times it appears across documents. The more it occurs across different documents, the less relevant or interesting it usually is. Stopwords like "the", "are" and "of" are already filtered out. Other words that appear in many documents in our corpus get less weight.
We can now use BM25 (Best Matching 25) to rank our search results. It takes into account how often a word appears in a document, how rare that word is across all documents and the length of the document itself. For example when we search for 'whitespace' we now find two matches: literal_types.md and keywords_and_identifiers.md .
Circle 4: Fine-tuned Full Text Search (FTS) in DuckDB
So far we've been using search functions. From here on, we're building a search system. That means making decisions about what we index, how we process search queries and how we rank the results.
FTS can miss pages for a few reasons:
The indexing cut up a word or changed it in a way that makes it harder to search for
A search query uses a different spelling or word
To make the search more flexible FTS does not search the exact content for the exact search query. Instead a search index is built with some features that we can fine tune. Normally the string "read_csv_auto from S3" is split into read, csv, auto, from, s . You can see that everything is lowercased, but also the underscore and numbers are dropped. That works well for most large bodies of text, but makes searching for exact function names and terms more difficult in documentation. The first thing we can tune is an indexing parameter called ignore . This takes a regular expression to determine what is a word boundary and what not. If we use ignore = '[^a-z0-9_]+' we can better control this because now digits and underscores are ignored as a word boundary so read_csv_auto() becomes read_csv_auto and S3 is only lowercased to s3 .
We also don't need a single index, or at least, not a single body of text. We can combine multiple columns in our index so with some preprocessing we can have columns for:
For example the following gives us both the body of the document and the functions used:
We can then create our new index with
While having a better index makes for better search results, it doesn't solve the problem of different spellings or different conjugations of verbs. For example if I search for "partitioned tables" I want to be able to find a page that has "table partitioning" in it. A stemmer solves this problem by condensing words to their stem. Both partitioning and partitioned are stored in the index as partit . Querying and queries are stored as queri and so on. This allows you to search with natural language even if the verbs and nouns don't match exactly.
We can further improve the ranking of results based on the index changes we made. DuckDB 2.0 added a new parameter to the FTS function called field_weights . This allows us to give the different columns we made different weights in the final score. You can imagine that having matched in a heading or page title is a better indication of a valuable result than a mention in a footer. You can set this parameter as a simple object like so: field_weight := {'page_title': 1, 'heading': 2, 'names': 4, 'name_words': 2, 'functions_used': 1, 'body': 1}) . Fine-tuning both the preprocessing and the weights of the preprocessed fields is what usually gives you the best search improvements, because those values are highly dependent on your specific domain.
If you really want to take things to the next level, you can use the fuzzy matching we used in circle 2 and apply it to the dictionary that was created by the index. That way you can correct the typos while someone is searching, either by suggesting the right word or search query or by automatically taking it into account.
As you can see the words in the dictionary are already stemmed, so we do need to stem the search query first too. Be aware that because this is a similarity ranking, there will always be a score so you'll need to set your own threshold to not accidentally replace words that are not in the text.
There's one big problem left, and solving it will level up our search more than anything so far: meaning. Every method we've seen is about matching words. Typo correction fixes a misspelled word, and stemming knows reversing and reverse are the same word. But search for remove whitespace and none of them find trim, because its description only talks about "Unicode space separators". We know those mean the same thing, but to the index, they're different words. Enter our hero of the day: embeddings.
An embedding turns a piece of text into a list of numbers: coordinates in a city map of words. We got this far without mentioning AI, but an embedding model is an AI model trained on huge amounts of text and built on the idea that words that show up in the same context mean similar things. The training happens with different types of puzzles for the model, for example a holdout: "Use the ___ function to remove spaces from a string". This makes sure that words like trim or strip end up at similar coordinates because they can fit in the same position in this context.
If you'd like to dig deeper into how embeddings work, we've written about building vector search in DuckDB .
DuckDB does not have a native embedding model, but Motherduck allows you to use the embedding() function to use for example OpenAI's text-embedding-3-small model. In the following example we create a set of documents with a name and a description and embed them. We then compare the coordinates of the embedded document with the coordinates of the embedded search query and finally calculate the distance between the two with array_cosine_similarity .
This gives us a table with the top 3 results per search query:
And did you know that embeddings can be multi-modal? A multi-modal model can use different media (text, images, audio) to assign a coordinate during the embedding process. That means, for example, that you can calculate the similarity between the word cat and an image of a cat, which is of course great for image search. While you do pay for the use of embedding models, the cost is

[truncated]
