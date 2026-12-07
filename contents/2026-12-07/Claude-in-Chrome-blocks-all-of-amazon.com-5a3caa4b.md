---
source: "https://github.com/anthropics/claude-code/issues/114233"
hn_url: "https://news.ycombinator.com/item?id=50790257"
title: "Claude in Chrome blocks all of amazon.com"
article_title: "[BUG] Claude in Chrome blocks all of amazon.com (Amazon Ads, KDP reports, product pages) with \"not allowed due to safety restrictions\" since 2026-12-05 — worked through 2026-12-04 · Issue #114233 · anthropics/claude-code · GitHub"
image: "https://opengraph.githubassets.com/673441a70d4402d5161ade248293c9dee5cf3217f64a045b604cb52e6fccad26/anthropics/claude-code/issues/114233"
author: "bear_with_me"
captured_at: "2026-12-07T03:02:12Z"
capture_tool: "hn-digest"
hn_id: 50790257
score: 1
comments: 0
posted_at: "2026-12-07T02:25:56Z"
tags:
  - hacker-news
  - translated
---

# Claude in Chrome blocks all of amazon.com

- HN: [50790257](https://news.ycombinator.com/item?id=50790257)
- Source: [github.com](https://github.com/anthropics/claude-code/issues/114233)
- Score: 1
- Comments: 0
- Posted: 2026-12-07T02:25:56Z

## Translation

タイトル: Chrome のクロードが amazon.com をすべてブロックします
記事のタイトル: [バグ] Chrome のクロードは、2026 年 12 月 5 日以降、「安全上の制限により許可されていません」として amazon.com のすべて (Amazon 広告、KDP レポート、商品ページ) をブロックします — 2026 年 12 月 4 日まで動作しました · Issue #114233 · anthropics/claude-code · GitHub
説明: 何が起こるか 2026 年 12 月 5 日の朝 (太平洋時間) 以来、Chrome のクロードがすべての amazon.com アドレスを拒否します: このサイトは安全上の制限により許可されていません。前の晩 (2026 年 12 月 4 日) は正常に動作していました。同じ Clau...

記事本文:
[バグ] Chrome のクロードは、2026 年 12 月 5 日以降、「安全上の制限のため許可されません」として amazon.com (Amazon 広告、KDP レポート、商品ページ) のすべてをブロックします — 2026 年 12 月 4 日まで機能しました · 問題 #114233 · anthropics/claude-code · GitHub
コンテンツにスキップ
ナビゲーションメニュー
サインイン 製品 プラットフォーム GitHub リポジトリ ホスティング、コード レビュー、およびコラボレーション
タスク、プロジェクト、自動化作業用の Copilot AI コーディング エージェント
ビルドと出荷アクションの CI/CD と自動化
コード品質 品質分析、修正、適用
Codespaces クラウド開発環境
セキュアコードのセキュリティ脆弱性の検出と修復
機密保護 機密スキャンと漏洩防止
開発者向け学習ドキュメント
変更ログ 変更ログ GitHub 製品全体の最新機能、改善点、修正のソースがすべて 1 か所にまとめられています。
事業段階別事業紹介
アドオン GitHub Advanced Security エンタープライズ グレードのコード セキュリティ
Copilot for business エンタープライズグレードの AI 機能
プレミアム サポート エンタープライズ レベルの 24 時間年中無休のサポート
リソース Learn & Connect ドキュメント
GitHub Universe GitHub Universe 開発者による、開発者のためのイベント - トーク、ワークショップ、GitHub の次の展開。
検索 / サインイン サインアップ 外観設定
別のタブまたはウィンドウでサインインしました。リロードしてセッションを更新します。
別のタブまたはウィンドウでサインアウトしました。リロードしてセッションを更新します。
別のタブまたはウィンドウでアカウントを切り替えました。リロードしてセッションを更新します。
アラートを閉じる
{{ メッセージ }}
人類学
セキュリティと品質 36 ( 36 )
[バグ] Chrome のクロードは、2026 年 12 月 5 日以降、すべての amazon.com (Amazon 広告、KDP レポート、商品ページ) を「安全上の制限により許可されていません」としてブロックします — 2026 年 12 月 4 日まで機能しました #114233
リンクをコピーする 新しい問題 リンクをコピーする バックログ バックログ [バグ] Chrome でクロードがブロックされる

2026 年 12 月 5 日以降、「安全上の制限により許可されていません」となっている amazon.com (Amazon 広告、KDP レポート、商品ページ) のすべて — 2026 年 12 月 4 日まで機能しました #114233 リンクをコピー ラベル エリア:chrome バグ 何かが機能していません プラットフォーム:macos 問題は特に macOS 回帰で発生します 説明
発行体のアクション 何が起こるか
2026 年 12 月 5 日の朝 (太平洋時間) 以来、Chrome の Claude は次のようなすべての amazon.com アドレスを拒否しています。
このサイトは安全上の制限により許可されていません。
前の晩 (2026 年 12 月 4 日) は正常に動作していました。同じ Claude Code セッションが、advertising.amazon.com のページに移動し、読み取りおよび編集し、kdpreports.amazon.com をエラーなく読み取りました。
2026 年 12 月 5 日にテスト済み (Chrome でクロードを駆動するクロード コード、ナビゲート ツール)
ユーザー自身の Amazon 広告タブのクロード サイドパネルも同様にブロックされます。拡張機能の設定にはブロックされたサイトのリストが表示されない (承認されたサイトのリストが空である) ため、ユーザーが変更できるものはありません。
これらは、アカウント所有者独自の販売者ツールです。Amazon 広告 (独自の広告予算の管理) と Kindle ダイレクト パブリッシング レポート (独自の本の印税) です。 Amazon は、公開されているデフォルトでブロックされているカテゴリ (金融サービス、銀行、投資、暗号通貨、アダルト、著作権侵害) のいずれにも含まれていません。これは、#95326 (reddit.com、ある日は機能し、次の日はブロックされた) と同じサーバー側のドメイン分類回帰のように見えますが、現在 amazon.com に影響を及ぼしています。
amazon.com、advertising.amazon.com、および kdpreports.amazon.com は、2026 年 12 月 4 日までと同様にロードされます。そうでない場合、ブロックによって理由とレビューをリクエストする方法が提供されます。
macOS (Darwin 25.3.0)、Claude in Chrome 拡張機能を備えた Google Chrome
クロード・イン・クローム MCP ツールを介してクロード コード (VS コード拡張) から駆動されます。サイドパネルには同じブロックが表示されます
github-actions にバグが追加されました 何かが動作していないプラットフォーム

form:macos 問題は 2026 年 12 月 5 日に macOS area:chrome 回帰で特に発生します
teteboun 2026 年 12 月 5 日にコメントしました
その他のアクション ここでも同様ですが、タイミングを絞り込んでいます。
セットアップ: Linux、Google Chrome、Claude in Chrome 拡張機能 1.0.110 (2026 年 12 月 4 日にインストールされ、それ以降更新されていません)。claude コードから claude-in-chrome MCP ツールを介して駆動されます。
タイムライン (2026 年 12 月 5 日、協定世界時、クロード コード セッション ログより):
つまり、切り替えは 13:49 から 15:45 UTC の間に発生し、拡張機能の更新やブラウザ接続の変更は行われませんでした。上記のレポート (他の OS、デスクトップ アプリの内蔵ブラウザもブロックされる) と合わせて、これは amazon.* のサーバー側ルール (reddit.com の #95326 など) を示しています。
jls42 が 2026 年 12 月 5 日にコメントしました
amazon.fr (ホームページと製品ページ) でも同様で、Claude コードから駆動される Linux + Chrome: 2026 年 12 月 5 日 ~15:45 UTC 以降ブロックされ、同日の 14:45 UTC には機能しました。他のサイトは通常通り開きます。
調べていただきありがとうございます!
alikaanyetik 2026 年 12 月 5 日にコメントしました
ブロックされています:ellercentral.amazon.com、advertising.amazon.com、www.amazon.com。
12 月 5 日以前に動作していましたが、同日の ~16:00 UTC 以降ブロックされました (上記で報告された ~15:45 UTC と一致します)。セラーセントラルタブのサイドパネルも失敗し、許可のプロンプトが表示されません。 [承認済みサイト] は空で、変更するブロック リストはありません。
私たちは Amazon の出品者であり、毎日のセラーセントラルの作業 (ケース、払い戻し、価格設定の準備) を Chrome の Claude を通じて実行しているため、これにより実際の作業が停止します。
これに該当する他の人のために: ヘルプセンターは、誤って分類されたサイトを usersafety@anthropic.com に報告するよう求めています。この問題へのリンクと、問題に対する高評価を電子メールで送信するのが、おそらくレビューしてもらう最も早い方法です。
https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely
パトリックフラックスマン・スドー社

2026 年 12 月 5 日にコメント
その他のアクション +1、2026 年 12 月 5 日以降同様 (Windows 11、Max プラン、スイス)。
これは 12 月 5 日の朝遅く (CET) まで機能していました。同じセッションで kdpreports.amazon.com 、KDP 本棚、および amazon.it / .fr / .de / .com の公開製品ページが読み取られ、 kdp.amazon.com で 2 つのペーパーバックの更新が公開されました。数時間後、すべての Amazon アドレスが「安全上の制限により、このサイトは許可されません」というメッセージで拒否されました。
12 月 5 日の夕方にテスト:
内蔵ブラウザも拒否し、他の電子商取引サイトが開くため、これは #95326 (reddit.com) のような amazon.* のサーバー側ドメイン ルールのように見えます。使用例: 自分の KDP 印税レポートを読み、自分の書籍のリストを管理し、すべての変更を私が承認します。これが意図的であるかどうかについて簡単に答えていただければ助かります。
plb3000 が 2026 年 12 月 5 日にコメントしました
その他のアクション +1、2026 年 12 月 5 日以降同じ (Windows 11、Claude Max、ドイツ)。
「安全上の制限により、このサイトは許可されません」でブロックされました:
sellercentral.amazon.de/orders-v3/mfn/unshipped
2026 年 12 月 2 日にも同じワークフローが機能しました。Chrome でクロードを駆動するクロード コードにより、セラーセントラルで自分の注文の発送が確認されました (注文ごとに配送業者と追跡 ID)。許可のプロンプトは表示されず、ドメインを許可する設定もありません。
これは販売者自身のアカウントであり、金融​​、銀行、支払いサイトではありません。 Amazon 販売者ドメイン ( sellcentral.amazon.* ) へのアクセスを復元するか、アカウント所有者向けにサイトごとのレビュー/オーバーライドを追加してください。
biagruot 2026 年 12 月 5 日にコメントしました
その他のアクション +1、2026 年 12 月 5 日以降も同様 (Windows 11)。
本日テストされました。アドレスごとに 1 回の試行が行われます。
このブロックは Chrome 拡張機能に限定されません。Claude デスクトップ アプリのブラウザ ペインは、同じ「安全上の制限のため、このサイトは許可されていません」というメッセージを表示して Amazon を拒否します。

2026 年 12 月 4 日に動作しました。
イブラヒーム・カーンは 2026 年 12 月 5 日にコメントしました
console.aws.amazon.com および us-west-1.console.aws.amazon.com のすべてのページで、「安全上の制限のため、このサイトは許可されていません」が返されます。 2026 年 12 月 5 日の朝には、拡張機能バージョン 1.0.109 で問題なく動作しました。 1.0.110にアップデートしたら止まりました。
wesch123 が 2026 年 12 月 5 日にコメントしました
その他のアクション +1、2026 年 12 月 5 日以降 (macOS、米国)、2 台の Mac で同じ。
「安全上の制限により、このサイトは許可されません」でブロックされました:
sellercentral.amazon.com/cu/case-lobby
Chrome で Claude を駆動する Claude コード (ナビゲート ツール)。これは当社独自のセラーセントラルアカウントです。今週初めには、同じワークフローが通常どおり実行されました。
kageyama-ai が 2026 年 12 月 5 日にコメントしました
日本発モアアクション+1（amazon.co.jp / read.amazon.co.jp）、Windows 11。
Claude デスクトップ アプリの組み込みブラウザ (アプリ 18.35363.2) と Chrome の Claude の両方で同じブロック。
デスクトップ アプリの main.log からのタイムライン (UTC) (「[PreviewContext] 外部ナビゲーションは許可されていません ... 決定: 'ブロックされました'」):
amazon.co.jp では、切り替えは上記で報告された ~15:45 UTC よりも早く (~07:00 UTC) 行われ、read.amazon.co.jp がその後に続きました。サーバー側の段階的なロールアウトのように見えます。
使用例: 読み取り専用。 Kindle Cloud Reader で購入した Kindle 本 (3D モデリング プロジェクト用の解剖学の参考書) を読んでいます。購入やアカウントの変更はありません。
少なくとも読むために read.amazon.* を復元するか、レビューをリクエストする理由と方法を提示してください。
ivlocor 2026 年 12 月 5 日にコメントしました
2026 年 12 月 5 日以降、スペイン、Windows 11 からのその他のアクション +1。 2026 年 12 月 4 日までは正常に動作しました (同じワークフロー: KDP で自分の本を出版しました)。
新しいクロード コード セッションからテストされ、アドレスごとに 1 回の試行が行われます。
どこでも同じメッセージ: 「安全上の制限により、このサイトは許可されません」。 KDP ページを開いたとき

私自身がタブ内にいると、ツールもそれを読み取ることを拒否します（「このサイトはブロックされています。ブロックはタブで開いているページ上にあります...」）。
レポートだけでなく、kdp.amazon.com (著者が独自のタイトルを作成して公開する本棚) もブロックされているため、現時点ではクロードを通じて Kindle ダイレクト パブリッシングをまったく使用できないことに注意してください。 KDP にはアップロードや販売レポート用のパブリック API がないため、代替パスはありません。
juancalopez1977-droid 2026 年 12 月 5 日にコメントしました
その他のアクション Windows 11 では 2026 年 12 月 5 日以降、Chrome 1.0.110 (2026 年 12 月 4 日に自動更新) ではクロードが 2 つの Chrome プロファイルで同じです。ブロックされています:ellercentral.amazon.com、advertising.amazon.com、www.amazon.com。最後に成功したアクセスは 2026 年 12 月 2 日でした。 google.com は正常に動作します。権限でサイトを承認しても役に立ちません。 usersafety@anthropic.com にも報告されました。
tamrahargus 2026 年 12 月 6 日にコメントしました
その他のアクション Chrome のクロードは、12 月 4 日に私の Amazon アカウントで動作しました (カートに商品を追加しました)。現在、すべての amazon.com ページで「このサイトは安全上の制限により許可されていません。」というメッセージが表示されます。 Chrome と拡張機能を再起動しました。変化なし。他の店はちゃんとやってるよ。 Amazon へのアクセスを復元してください。これが、私が Chrome 拡張機能を使用する理由の大きな部分を占めています。私のエージェントはすべて、家計の運営の一環として、これ (食料品店のカートやアマゾンのカートに商品を投入するなど) を中心に設計されています。
00CRACK00 が 2026 年 12 月 6 日にコメントしました
その他のアクション こちらも同様、EU 販売者 (フランス)、有料加入者 (月額約 180 ユーロ)。
2026 年 12 月 5 日 15:45 UTC 頃以降、Chrome のクロードとクロード デスクトップ アプリの内蔵ブラウザの両方で、すべての Amazon ドメインが「安全上の制限によりこのサイトは許可されません」というメッセージで拒否されます: sellcentral-europe.amazon.com、amazon.fr、amazon.de、amazon.it、amazon.es、amazon.co.uk。私のブロックリストには何も入っていません。他のサイトは正常に動作します。
うまくいきました

私自身の販売者アカウントで数週間毎日。フランスの Amazon 販売者コミュニティ (Mission Liberté 2.0) の多くの販売者も同様にブロックされています。
Anthropic の誰かが、これが意図的なものか誤分類なのかを確認し、ETA を教えていただけますか?意図的なものであれば、当社独自の販売者アカウント ( #114452 ) を読み取り専用にオプトインすることで、ほとんどの問題が解決されます。 Amazon 販売パートナー プラグインは私たちにとって代替手段ではありません。現時点では米国のみです。
クリシャウォーターズ 2026 年 12 月 6 日にコメントしました
追加アクション +1。 Amazon アソシエイトのディールソーシング。 2026 年 12 月 5 日から 6 日以降、www.amazon.com、/deals、/gp/goldbox、検索 URL、およびaffiliate-program.amazon.com など、すべての amazon.com URL が「安全上の制限によりこのサイトは許可されません」として拒否されます。これにより、対話型の使用だけでなく、スケジュールされたタスクのセッションもブロックされます。 Facebook と Walmart は同じ Chrome で正常にロードされます。拡張機能のアクセス許可には、何もブロックされていないことが表示されます。 macOS、拡張機能バージョン 1.0.109 (1.0.110 ではない) であるため、これは最新のアップデートが原因ではありません。ブロックが意図的であるかどうかを確認してアクセスを復元するか、サイトごとに読み取り専用のオプトインを追加してください。
stutrfox 2026 年 12 月 6 日にコメントしました
renzxl 2026 年 12 月 6 日にコメントしました
その他のアクション 12 月 5 日以降同じです (12 月 4 日まで動作): すべての

[切り捨てられた]

## Original Extract

What happens Since the morning of Dec 5, 2026 (Pacific time), Claude in Chrome refuses every amazon.com address with: This site is not allowed due to safety restrictions. It worked normally the evening before (Dec 4, 2026): the same Clau...

[BUG] Claude in Chrome blocks all of amazon.com (Amazon Ads, KDP reports, product pages) with "not allowed due to safety restrictions" since 2026-12-05 — worked through 2026-12-04 · Issue #114233 · anthropics/claude-code · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
anthropics
Security and quality 36 ( 36 )
[BUG] Claude in Chrome blocks all of amazon.com (Amazon Ads, KDP reports, product pages) with "not allowed due to safety restrictions" since 2026-12-05 — worked through 2026-12-04 #114233
Copy link New issue Copy link Backlog Backlog [BUG] Claude in Chrome blocks all of amazon.com (Amazon Ads, KDP reports, product pages) with "not allowed due to safety restrictions" since 2026-12-05 — worked through 2026-12-04 #114233 Copy link Labels area:chrome bug Something isn't working platform:macos Issue specifically occurs on macOS regression Description
Issue body actions What happens
Since the morning of Dec 5, 2026 (Pacific time), Claude in Chrome refuses every amazon.com address with:
This site is not allowed due to safety restrictions.
It worked normally the evening before (Dec 4, 2026): the same Claude Code session navigated, read and edited pages on advertising.amazon.com and read kdpreports.amazon.com without any error.
Tested on Dec 5, 2026 (Claude Code driving Claude in Chrome, navigate tool)
The Claude side panel in the user's own Amazon Ads tab is blocked the same way. The extension settings show no blocked-sites list (the approved-sites list is empty), so there is nothing the user can change.
These are the account owner's own seller tools: Amazon Ads (managing their own ad budgets) and Kindle Direct Publishing reports (their own book royalties). Amazon is not in any of the published default blocked categories (financial services, banking, investment, crypto, adult, piracy). This looks like the same server-side domain classification regression as #95326 (reddit.com, worked one day and blocked the next), now hitting amazon.com.
amazon.com, advertising.amazon.com and kdpreports.amazon.com load as they did through Dec 4, 2026, or the block gives a reason and a way to request a review.
macOS (Darwin 25.3.0), Google Chrome with the Claude in Chrome extension
Driven from Claude Code (VS Code extension) through the claude-in-chrome MCP tools; the side panel shows the same block
github-actions added bug Something isn't working platform:macos Issue specifically occurs on macOS area:chrome regression on Dec 5, 2026
teteboun commented on Dec 5, 2026
More actions Same here, with timings that narrow it down.
Setup: Linux, Google Chrome, Claude in Chrome extension 1.0.110 (installed 2026-12-04, not updated since), driven from Claude Code through the claude-in-chrome MCP tools.
Timeline (Dec 5, 2026, UTC, from my Claude Code session logs):
So the switch happened between 13:49 and 15:45 UTC, with no extension update and no change of browser connection on my side. Together with the reports above (other OSes, the desktop app's built-in browser blocked too), this points to a server-side rule on amazon.* , like #95326 for reddit.com.
jls42 commented on Dec 5, 2026
Same on amazon.fr (homepage and product pages), Linux + Chrome, driven from Claude Code: blocked since 2026-12-05 ~15:45 UTC, worked at 14:45 UTC the same day. Other sites open normally.
Thanks a lot for looking into it!
alikaanyetik commented on Dec 5, 2026
Blocked: sellercentral.amazon.com, advertising.amazon.com, www.amazon.com .
Worked earlier on Dec 5, blocked since ~16:00 UTC the same day (matches the ~15:45 UTC reported above). The side panel on a Seller Central tab fails too, with no permission prompt. "Your approved sites" is empty and there is no blocked list to change.
We are an Amazon seller and run our daily Seller Central work (cases, reimbursements, pricing prep) through Claude in Chrome, so this stops real work.
For others hitting this: the help center asks to report misclassified sites to usersafety@anthropic.com . Emailing them with a link to this issue, plus a thumbs-up on the issue, is probably the fastest way to get it reviewed.
https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely
patricflachsmann-sudo commented on Dec 5, 2026
More actions +1, same here since Dec 5, 2026 (Windows 11, Max plan, Switzerland).
It worked until the late morning (CET) of Dec 5: the same session read kdpreports.amazon.com , the KDP bookshelf and public product pages on amazon.it / .fr / .de / .com, and published two paperback updates on kdp.amazon.com . A few hours later every Amazon address is refused with "This site is not allowed due to safety restrictions".
Tested in the evening of Dec 5:
Since the built-in browser refuses too and other e-commerce sites open, this looks like a server-side domain rule on amazon.* , like #95326 (reddit.com). Use case: reading my own KDP royalty reports and managing my own books' listings, with every change approved by me. A short answer on whether this is intentional would help.
plb3000 commented on Dec 5, 2026
More actions +1, same here since Dec 5, 2026 (Windows 11, Claude Max, Germany).
Blocked with "This site is not allowed due to safety restrictions":
sellercentral.amazon.de/orders-v3/mfn/unshipped
The same workflow worked on Dec 2, 2026: Claude Code driving Claude in Chrome confirmed shipment of my own orders in Seller Central (carrier and tracking ID per order). No permission prompt appears, and there is no setting to allow the domain.
This is the seller's own account, not a financial, banking or payment site. Please restore access to the Amazon seller domains ( sellercentral.amazon.* ), or add a per-site review/override for account owners.
biagruot commented on Dec 5, 2026
More actions +1, same here since 2026-12-05 (Windows 11).
Tested today, one attempt per address:
The block is not limited to the Chrome extension: the browser pane in the Claude desktop app refuses Amazon with the same "This site is not allowed due to safety restrictions" message. It worked on 2026-12-04.
Ibraheem-Khan commented on Dec 5, 2026
All pages on console.aws.amazon.com and us-west-1.console.aws.amazon.com return "This site is not allowed due to safety restrictions". It worked without any problem on the morning of 5 Dec 2026 with extension version 1.0.109. It stopped after the update to 1.0.110.
wesch123 commented on Dec 5, 2026
More actions +1, same here since 2026-12-05 (macOS, US), on two Macs.
Blocked with "This site is not allowed due to safety restrictions":
sellercentral.amazon.com/cu/case-lobby
Claude Code driving Claude in Chrome ( navigate tool). This is our own Seller Central account; the same workflows ran normally earlier this week.
kageyama-ai commented on Dec 5, 2026
More actions +1 from Japan (amazon.co.jp / read.amazon.co.jp), Windows 11.
Same block in both the Claude desktop app's built-in browser (app 18.35363.2) and Claude in Chrome.
Timeline (UTC), from the desktop app's main.log ("[PreviewContext] External navigation not allowed ... decision: 'blocked'"):
On amazon.co.jp the switch came earlier (~07:00 UTC) than the ~15:45 UTC reported above, and read.amazon.co.jp followed later. It looks like a staged server-side rollout.
Use case: read-only. Reading Kindle books I bought (anatomy reference books for a 3D modeling project) in Kindle Cloud Reader. No purchases, no account changes.
Please restore read.amazon.* at least for reading, or give a reason and a way to request a review.
ivlocor commented on Dec 5, 2026
More actions +1 from Spain, Windows 11, since 2026-12-05. Worked normally through 2026-12-04 (same workflow: publishing my own books on KDP).
Tested from a fresh Claude Code session, one attempt per address:
Same message everywhere: "This site is not allowed due to safety restrictions". When I open a KDP page myself in the tab, the tools also refuse to read it ("This site is blocked. The block is on the page open in tab ...").
Note that kdp.amazon.com (the bookshelf, where authors create and publish their own titles) is blocked too, not only the reports, so Kindle Direct Publishing can't be used at all through Claude right now. KDP has no public API for uploads or sales reports, so there is no alternative path.
juancalopez1977-droid commented on Dec 5, 2026
More actions Same here since 2026-12-05 on Windows 11, Claude in Chrome 1.0.110 (auto-updated 2026-12-04), on two Chrome profiles. Blocked: sellercentral.amazon.com, advertising.amazon.com, www.amazon.com . Last successful access was 2026-12-02. google.com works normally. Approving the site in permissions doesn't help. Also reported to usersafety@anthropic.com .
tamrahargus commented on Dec 6, 2026
More actions Claude in Chrome worked with my Amazon account on Dec 4 (adding items to my cart). Now every amazon.com page returns "This site is not allowed due to safety restrictions." I restarted Chrome and the extension; no change. Other stores work fine. Please restore Amazon access. This is a huge part of why I use the Chrome extension. My agents are all designed around this (populating grocery carts and amazon cart, etc.) as part of running my household.
00CRACK00 commented on Dec 6, 2026
More actions Same here, EU seller (France), paying subscriber (about €180/month).
Since Dec 5, 2026 around 15:45 UTC, every Amazon domain is refused with "This site is not allowed due to safety restrictions", in both Claude in Chrome and the Claude desktop app's built-in browser: sellercentral-europe.amazon.com, amazon.fr, amazon.de, amazon.it, amazon.es, amazon.co.uk. Nothing is on my blocked list. Other sites work normally.
It worked every day for weeks on my own seller account. Many sellers in our French Amazon seller community (Mission Liberté 2.0) are blocked the same way.
Could someone from Anthropic please confirm whether this is intentional or a misclassification, and give an ETA? If it is intentional, a read-only opt-in for our own seller accounts ( #114452 ) would solve most of it. The Amazon Selling Partner plugin is not an alternative for us: it is US-only for now.
krissyawaters commented on Dec 6, 2026
More actions +1. Amazon Associates deal-sourcing. Since Dec 5-6, 2026, every amazon.com URL is refused with "This site is not allowed due to safety restrictions": www.amazon.com , /deals, /gp/goldbox, search URLs, and affiliate-program.amazon.com. This also blocks a scheduled-task session, not just interactive use. Facebook and Walmart load fine in the same Chrome. Extension permissions show nothing blocked. macOS, extension version 1.0.109 (not 1.0.110), so this is not caused by the latest update. Please confirm whether the block is intentional and restore access, or add a per-site read-only opt-in.
stutrfox commented on Dec 6, 2026
renzxl commented on Dec 6, 2026
More actions Same here since Dec 5 (worked through Dec 4): every a

[truncated]
