---
source: "https://github.com/insanai/sibuna"
hn_url: "https://news.ycombinator.com/item?id=50695403"
title: "Show HN: Sibuna – A FOSS easy clustered load balancer to protect from AI bots"
article_title: "GitHub - insanai/sibuna: Distributed load balancer and web application firewall. Sibuna routes TCP, UDP and HTTP across a cluster, supports HTTP/2, HTTP/3 and gRPC, and manages Let's Encrypt and internal TLS certificates. · GitHub"
image: "https://opengraph.githubassets.com/54c1a6094c9f388101934cbbf07ec11526f3d2d0a8446ec5ebaef6a05e6ef921/insanai/sibuna"
author: "vikrantrathore"
captured_at: "2026-11-30T03:58:33Z"
capture_tool: "hn-digest"
hn_id: 50695403
score: 1
comments: 0
posted_at: "2026-11-30T03:26:08Z"
tags:
  - hacker-news
  - translated
---

# Show HN: Sibuna – A FOSS easy clustered load balancer to protect from AI bots

- HN: [50695403](https://news.ycombinator.com/item?id=50695403)
- Source: [github.com](https://github.com/insanai/sibuna)
- Score: 1
- Comments: 0
- Posted: 2026-11-30T03:26:08Z

## Translation

タイトル: Show HN: Sibuna – AI ボットから保護する FOSS の簡単なクラスター化ロード バランサー
記事タイトル: GitHub - insanai/sibuna: 分散ロードバランサーと Web アプリケーション ファイアウォール。 Sibuna は、クラスター全体で TCP、UDP、HTTP をルーティングし、HTTP/2、HTTP/3、gRPC をサポートし、Let's Encrypt と内部 TLS 証明書を管理します。 · GitHub
説明: 分散ロード バランサーと Web アプリケーション ファイアウォール。 Sibuna は、クラスター全体で TCP、UDP、HTTP をルーティングし、HTTP/2、HTTP/3、gRPC をサポートし、Let's Encrypt と内部 TLS 証明書を管理します。 - インサナイ/シブナ
HN テキスト: こんにちは、皆さん、私は仕事で haproxy を使用していますが、Web アプリケーション ファイアウォールを実装し、AI ボット攻撃から保護するためにプラグインを使用するのは少し難しくなります。そこで最初は、haproxy の背後で実行される Cloudflare エンタープライズ製品に似た Web アプリケーション ファイアウォールを構築するために、zig を学ぶための実験として sibuna を構築しました (コミュニティによる私の仕事と意図の扱い方により、後に Rust に移行しました)。このアプローチの問題の 1 つは、TLS を処理できず、フロントエンドで TLS を変更する必要があることでした。そのため、sibuna をロード バランサーと Web アプリケーション ファイアウォールに変換することを考えました。また、sibuna は簡単に変更できないものに対するポスト量子暗号のサポートに役立つと考えられており、企業が将来的にさまざまなポスト量子暗号の義務に準拠するために sibuna を活用する方法についての詳細も含まれています。すべての設計上の選択と詳細を確認できる詳細なドキュメントが含まれています。また、openbsd、freebsd、linux、windows、osx 用のパッケージもあります。すべての詳細が記載されたプロジェクトのランディング ページは、https://insanai.github.io/sibuna/ で見つけることができます。このプロジェクトは、LLM (大規模言語モデル) による広範なコーディング支援を利用して行われているため、レビューできなかった領域がいくつかある可能性があります。

敵対的な取り組みを通じて実装を相互検証するために、できる限りの努力を尽くして最善を尽くしました。

記事本文:
GitHub - insanai/sibuna: 分散ロード バランサーと Web アプリケーション ファイアウォール。 Sibuna は、クラスター全体で TCP、UDP、HTTP をルーティングし、HTTP/2、HTTP/3、gRPC をサポートし、Let's Encrypt と内部 TLS 証明書を管理します。 · GitHub
コンテンツにスキップ
ナビゲーションメニュー
サインイン 製品 プラットフォーム GitHub リポジトリ ホスティング、コード レビュー、コラボレーション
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
インサナイ
sibuna 公開通知 通知設定を変更するにはサインインする必要があります
スター 43 ( 43 ) リポジトリにスターを付けるにはサインインする必要があります
分散ロード バランサーと Web アプリケーション ファイアウォール。 Sibuna は、クラスター全体で TCP、UDP、HTTP をルーティングし、HTTP/2、HTTP/3、gRPC をサポートし、Let's Encry を管理します

pt および内部 TLS 証明書。
insanai.github.io/sibuna/ トピックス
セキュリティ ポリシー アクティビティ カスタム プロパティ スター
2 つのフォーク レポート リポジトリ メイン ブランチ タグ ファイルに移動 コード その他のアクション メニューを開く 最新のコミット
981 コミット 981 コミット フォルダーとファイル
.cargo .cargo .github .github ライセンス ライセンス ベンチマーク ベンチマーク cmd cmd クレート クレート 配布 配布 docs docs ツール ツール ベンダー/ jlv ベンダー/ jlv Web Web .gitignore .gitignore COTRIBUTING.md COTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml ライセンス ライセンス通知通知 README.ar.md README.ar.md README.de.md README.de.md README.es.md README.es.md README.hi.md README.hi.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.zh-CN.md README.zh-CN.md SECURITY.md SECURITY.md Clippy.toml Clippy.toml Rust-toolchain.toml Rust-toolchain.toml Rustfmt.toml Rustfmt.toml すべてのファイルを表示 リポジトリ ファイルのナビゲーション
分散エッジ ロード バランサーと Web アプリケーション ファイアウォール
特徴・
負荷分散 ·
ベンチマーク ·
クイックスタート ·
コンソール・
仕組み ·
ドキュメント
English · 简体中文 ·
한국어 · 日本語 ·
スペイン語 · ドイツ語 ·
हिन्दी · हिन्दी · عربية
Sibuna は、1 つのエッジ ノードまたはメッシュから TCP、UDP、および HTTP を正常なサーバーにルーティングします。 TLS を終了し、選択した HTTP ルートを検査し、DDoS フラッドからバックエンドを保護することができます。
HTTP/2 または HTTP/3 経由でブラウザにサービスを提供し、Let's Encrypt で公開証明書を更新し、HTTP/1.1 レプリ​​カに転送する前にリクエストを検査します。
ローカル CA で内部名の証明書を発行します。クライアントはそのルートを信頼し、TLS 経由でサービスを呼び出します。 HTTP/2 バックエンドは、gRPC メッセージとトレーラーを伝送します。
チェックされたルーティング設定をメッシュ全体に配布します。ノードは、各ノードが同時に禁止と学習したアフィニティを共有できます。

トラフィックを独自のバックエンド プールに転送します。
1 つの実行可能ファイル: エンジン、組み込み SQLite ストレージ、ブラウザー ソルバー、およびコンソール アセット。
ネイティブ パッケージ: Linux、macOS、Windows、FreeBSD、OpenBSD。ブラウザ ソルバーは WebAssembly を使用します。
ブラウザーチャレンジ: 連続作業の証明 (デフォルト) または Hashcash、その後の署名付きセッション。
アクセス ポリシー: アドレス、パス、ヘッダー、ユーザー エージェントごとにリクエストを許可、チャレンジ、評価、または拒否します。
負荷分散: TLS 終端、自動証明書、クラスター モードを使用した、複数のサーバーの前での TCP、UDP、および HTTP。 「負荷分散」を参照してください。
エッジでの DDoS 保護 クライアント IP およびフロントエンドごとに同時フローを制限し、圧力がかかる新​​しいアドレスの許可を制限し、確認されたフロー用に UDP 容量を予約できます。アップリンクを飽和させるフラッドには、アップストリーム フィルタリングが必要です。
TLS フィンガープリント: 信頼できるイングレスが転送する JA4 フィンガープリントと正確に、またはプレフィックスによって照合します。
アプリケーション検査: SQL インジェクション、XSS、パス トラバーサル、コマンド インジェクションの組み込みチェック。
ローカル レート制限: ルールごとにオプションの制限を設けて、バーストと持続トラフィックを制御します。
オペレーターコンソール: トラフィック、サンプリングされた国の活動、記録されたインシデントおよびポリシーの編集。
クラスターのサポート: 別のビルドでは、PostgreSQL を通じてポリシーとレピュテーションを共有します。
Sibuna 1.0.0-rc.7 にはエッジ モードが含まれています。ソースから候補を構築することもできます。
シブナ lb --バインド :8080 --サーバー 10.0.0.1:80 --サーバー 10.0.0.2:80
sibuna lb --tls auto --domain example.org --server 10.0.0.1:80
sibuna lb --bind :8080 --server 10.0.0.1:80 --print-config >edge.jlv
シブナチェック -fedge.jlv
sibuna --config-fileedge.jlv
Jlavi を使用した Sibuna の構成
転送: TCP および UDP、サーバー名 (正確またはワイルドカード) によってルーティングされる TLS パススルー、QUIC パススルー、および PROXY プロトコル。
攻撃中: フローの制限 f

または各クライアント アドレスと各フロントエンド、接続が受け入れられメッシュ上で共有されるときにチェックされる禁止、自動禁止、リセットまたはターピットによる拒否、既知のクライアントを最初に許可するプレッシャー モード、複数のコアでスレッドを受け入れる、確認済みのクライアント用に予約を保持する UDP パケット バジェット。
HTTP: HAProxy スタイルの PEM バンドルとポスト量子キー交換による TLS 終端 (X25519MLKEM768)。 HTTP/1.1、HTTP/2、HTTP/3、WebSocket。ホスト名 (正確な名前、または *.example.org などのワイルドカード) と HTTP/1.1、HTTP/2、または HTTP/3 サーバーへのパスによるルート。 Linux では、イベント駆動型ワーカーがプロセッサごとに 1 つのワーカーで接続を処理します。
証明書: 更新、フォールバック機関、および外部アカウント バインディングによる ACME 経由の自動。フックプログラム、RFC 2136 アップデート、または Cloudflare API を使用した DNS 経由のワイルドカード。 OCSP ステープル留め。警備員の後ろで要求に応じて証明書を受け取ります。 localhost 、内部名、および IP アドレスのローカル認証局。失効リストと独自の ACME サーバーを備えています。
サーバー: ヘルスチェック、スロースタート、ドレイン、重み付け、スティッキーセッション、各サーバーのフロー制限。
実行中の変更: 受け入れられたリロードにより、確立された TCP ストリームが保持されます。管理ソケットは、サーバーのドレイン、重み付け、追加、および削除を行います ( sibuna ctl /run/sibuna/edge.sock set server app/10.0.0.1:80 state dry )。 Linux では、新しい実行可能ファイルは古い実行可能ファイルからリスニング ソケットと UDP マッピングを取得します。 QUIC接続が終了します。
クラスター: メッシュのノードはサーバーのスティッキー テーブルとフロー制限を共有し、クライアントをそれを所有するノードに転送します。 PostgreSQL データベースは、1 つの構成をすべてのノードに公開し、ロールバックできます。マップされたファイルは、再起動後もアフィニティ ヒントを保持します。
フック: 接続時およびリクエスト時に、予算付きの WebAssembly としてコンパイルされるか、

Unix ソケット上のエージェント。
観察: メトリクス、アクセス ログ、サーバー、フロー、拒否のコンソール ビュー。
ゲートまたはシールドは、それを必要とする名前に適用されるか、まったく適用されません。ファイルはそのまま残ります
権限: 実行時の変更は、次のリロードまで持続します。
運用トラフィックの資格は引き続きオープンです。そのクラスター
機能は 3 つのホストでテストされました。それぞれのデザインの打ち合わせ
に、構築される内容と既知のギャップをリストします。
リリースをダウンロードしてください
プラットフォーム。デフォルトのパッケージには、ストレージとコンソールのサポートが含まれています。コンソールは次から始まります
--コンソール 。
macOS ビルドは署名されていません。各パッケージにはライセンス、ソースが含まれています
リンクとビルドマニフェスト。アーカイブを使用する前に、SHA256SUMS に対してアーカイブを検証してください。
Debian/RPM パッケージは Linux x86-64 および ARM64 をカバーします。 Arch シブナビンは x86 ～ 64 をカバーします。
FreeBSD 15.1 および OpenBSD 7.9 パッケージは x86-64 をカバーし、CLI をインストールします。
Linux パッケージには、オプションの無効化された systemd サービスが含まれています。 BSD パッケージは何も作成しません
サービス、アカウント、または状態。これらはアップストリーム ダウンロードです。コミュニティアーカイブの受け入れ
は別です。このリリースには、Helm チャートとコンテナー イメージも含まれています。
ghcr.io/insanai/sibuna 。
パッケージ操作ガイドを参照してください
インストール、検証、プライベート状態、アップグレード、Kubernetes セットアップについて。
Sibuna Homebrew タップは CLI 式を提供します
macOS および Linux (Apple Silicon、ARM64、および
x86-64)。タップは最新の公開リリースに従います。
インストールしてもサービスが開始されません:
ブリュータップインサナイ/シブナ
brew install insanai/sibuna/sibuna
シブナ --バージョン
Linux x86-64 の場合、アプリはポート 3000 でリッスンします。
カール -fLO https://github.com/insanai/sibuna/releases/download/v1.0.0-rc.7/sibuna-linux-amd64.tar.gz
カール -fLO https://github.com/insanai/sibuna/releases/download/v1.0.0-rc.7/SHA256SUMS
sha256sum --無視-

-c SHA256SUMS がありません
tar -xzf sibuna-linux-amd64.tar.gz
(umask 077 ; openssl rand -hex 32 > sibuna.seed)
./sibuna --host 127.0.0.1 --port 8080 --upstream-port 3000 --secret-file ./sibuna.seed
http://127.0.0.1:8080 を開いてローカルで試してください。パブリック サイトの場合は、信頼できるサイトで HTTPS を終了します。
侵入し、シブナのリスナーを非公開にします。フォローしてください
Caddy または nginx の導入ガイド。
デフォルトのモードは reverse_proxy です。入力を転送する場合は --mode forward_auth を使用します
シブナにアクセスの決定を要求し、尋ねます。このガイドには両方の構成が含まれています。
Shield の組み込み検査はデフォルトで有効になっています。それを行わずに入場するには --gate を使用してください
検査官。 --policy-file <file> を使用して、API クライアントのルールを含むアクセス ルールを選択します
ブラウザチャレンジを実行できないヘルスチェック。 ./sibuna --help にはすべてのオプションがリストされます。
Windows では、ZIP を解凍し、PowerShell で .\sibuna.exe --help を実行します。
Ctrl+C を使用して停止します。 Windows ACL を使用して、シード、資格情報、およびデータ ファイルへのアクセスを制限します。
すべての機能セットには Rust 1.100 が必要です。 --no-default-features を使用して JSON のみのデーモンを構築し、必要に応じて sqlite,console を選択します。
ブラウザ ソルバーとコンソール インターフェイスは WebAssembly にコンパイルされた Rust です。ビルドには Node や npm は必要ありません。
git clone https://github.com/insanai/sibuna.git
CDシブナ
rusup ツールチェーン インストール 1.100.0 --profile minimum --target wasm32-unknown-unknown
カーゴ +1.100.0 build --release -p sibuna
実行可能ファイルは target/release/sibuna です。 --data-dir を使用して状態を SQLite に保存します。
クラスターのビルドでは --features postgres-tls を使用し、1 つの PostgreSQL データベースを共有します。
--database-url-file および --cluster-node 。
テスト、糸くず、サイズのチェックについては、CONTRIBUTING.md を参照してください。
コンソールは同じ実行可能ファイル内で実行されます。デーモンの停止中に管理者をブートストラップします。
./sibuna init-ad

min admin --data-dir ./data
./sibuna --host 127.0.0.1 --upstream-port 3000 --secret-file ./sibuna.seed \
--data-dir ./data --console 127.0.0.1:19446
http://127.0.0.1:19446/console/ を開き、一時パスワードを変更します。
操作ガイドではHTTPSについて説明しています
アクセス、GeoIP インポート、ユーザー、API トークン、およびウォール ディスプレイ。
地球儀には、過去 1 分間のサンプリングされた国の活動が表示されます。マーカーはおおよその値を示します
国の立場。矢印はサーバーの構成された場所を指します。彼らは見せません
個々のライブ接続。 GeoIP には、別途インポートされたデータセットが必要です。
--console-location <緯度,経度> を設定して、サーバーを地球上に配置します。
トラフィックの概要 - ライブリクエストの結果、アドミッションカウンターとチャレンジカウンター、ノードの健全性とスパークライン。
セキュリティの概要 - 記録された調査結果、課題、禁止、ライブ イベント フィード。
ポリシー - 記録されたヒットとともにノードが順番に適用するルール。
イベント - 記録されたインシデントをモジュール、国、住所、経路、時間ごとにフィルターします。
地球儀と交通の概要は、実行中の通常の Chrome ウィンドウでキャプチャされました。
v1.0.0-ベータ.2;他のビューには v1.0.0-beta.1 が表示されます。すべてのキャプチャはローカル テスト ノードを使用します
生成されたトラフィックとテスト GeoIP マッピングを使用します。表示される数値はベンチマーク結果ではありません。
フロントエンドは c を受け入れます

[切り捨てられた]

## Original Extract

Distributed load balancer and web application firewall. Sibuna routes TCP, UDP and HTTP across a cluster, supports HTTP/2, HTTP/3 and gRPC, and manages Let's Encrypt and internal TLS certificates. - insanai/sibuna

Hi Everyone, I have been using haproxy for my work, but then to implement Web Application Firewall and also to protect from AI bot attacks its bit harder to do with plugins. So initially I built sibuna as an experiment to learn zig (later moved to rust due to the way community treated my work and intentions) to build a web application firewall similar to cloudflare enterprise product running behind haproxy. One issue in that approach was that I cannot handle TLS and required the frontend to change it, so thought to convert sibuna into a load balancer and web application firewall. Also thought sibuna can help with post-quantum cryptography support for things which cannot be easily changed, so included details on how companies can leverage sibuna to comply with various post quantum crytography mandate in future. It has detailed documentation including every design choice and details which you can verify. Also it has packages for openbsd, freebsd, linux, windows and osx. You can find the project landing page with all the details at: https://insanai.github.io/sibuna/ This project is done with extensive coding help from LLM (large language models), so there might be some areas I might not have been able to review, but tried my best with as much efforts as possible to cross verify the implementation through adversarial efforts.

GitHub - insanai/sibuna: Distributed load balancer and web application firewall. Sibuna routes TCP, UDP and HTTP across a cluster, supports HTTP/2, HTTP/3 and gRPC, and manages Let's Encrypt and internal TLS certificates. · GitHub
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
insanai
sibuna Public Notifications You must be signed in to change notification settings
Star 43 ( 43 ) You must be signed in to star a repository
Distributed load balancer and web application firewall. Sibuna routes TCP, UDP and HTTP across a cluster, supports HTTP/2, HTTP/3 and gRPC, and manages Let's Encrypt and internal TLS certificates.
insanai.github.io/sibuna/ Topics
Security policy Activity Custom properties Stars
2 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
981 Commits 981 Commits Folders and files
.cargo .cargo .github .github LICENSES LICENSES benchmarks benchmarks cmd cmd crates crates distribution distribution docs docs tools tools vendor/ jlv vendor/ jlv web web .gitignore .gitignore CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE NOTICE NOTICE README.ar.md README.ar.md README.de.md README.de.md README.es.md README.es.md README.hi.md README.hi.md README.ja.md README.ja.md README.ko.md README.ko.md README.md README.md README.zh-CN.md README.zh-CN.md SECURITY.md SECURITY.md clippy.toml clippy.toml rust-toolchain.toml rust-toolchain.toml rustfmt.toml rustfmt.toml View all files Repository files navigation
Distributed edge load balancer and web application firewall
Features ·
Load balancing ·
Benchmarks ·
Quickstart ·
Console ·
How it works ·
Documentation
English · 简体中文 ·
한국어 · 日本語 ·
Español · Deutsch ·
हिन्दी · العربية
Sibuna routes TCP, UDP and HTTP to healthy servers from one edge node or a mesh. It can terminate TLS, inspect selected HTTP routes and help protect backends from DDoS floods.
Serve browsers over HTTP/2 or HTTP/3, renew public certificates with Let's Encrypt and inspect requests before forwarding them to HTTP/1.1 replicas.
Issue certificates for internal names with the local CA. Clients trust its root and call the service over TLS. An HTTP/2 backend carries gRPC messages and trailers.
Distribute a checked routing configuration across the mesh. Nodes can share bans and learned affinity while each node forwards traffic to its own backend pools.
One executable: engine, embedded SQLite storage, browser solver and console assets.
Native packages: Linux, macOS, Windows, FreeBSD and OpenBSD. The browser solver uses WebAssembly.
Browser challenges: proof of sequential work (default) or Hashcash, followed by a signed session.
Access policies: allow, challenge, weigh or deny requests by address, path, headers and User-Agent.
Load balancing: TCP, UDP and HTTP in front of several servers, with TLS termination, automatic certificates and a cluster mode. See Load balancing .
DDoS protection at the edge We can cap concurrent flows per client IP and frontend, limit admission of new addresses under pressure and reserve UDP capacity for confirmed flows. Floods that saturate the uplink require upstream filtering.
TLS fingerprints: match the JA4 fingerprint that a trusted ingress forwards, exactly or by prefix.
Application inspection: built-in checks for SQL injection, XSS, path traversal and command injection.
Local rate limits: control bursts and sustained traffic, with optional limits per rule.
Operator console: traffic, sampled country activity, recorded incidents and policy editing.
Cluster support: a separate build shares policies and reputation through PostgreSQL.
Sibuna 1.0.0-rc.7 includes edge mode. We can also build the candidate from source .
sibuna lb --bind :8080 --server 10.0.0.1:80 --server 10.0.0.2:80
sibuna lb --tls auto --domain example.org --server 10.0.0.1:80
sibuna lb --bind :8080 --server 10.0.0.1:80 --print-config > edge.jlv
sibuna check -f edge.jlv
sibuna --config-file edge.jlv
Configuring Sibuna with Jlavi
Forwarding: TCP and UDP, TLS passthrough routed by server name (exact or wildcard), QUIC passthrough and the PROXY protocol.
Under attack: limits of flows for each client address and each frontend, bans checked when a connection is accepted and shared over the mesh, automatic bans, refusal by reset or tarpit, a pressure mode that admits known clients first, accept threads on several cores, and a UDP packet budget that keeps a reserve for confirmed clients.
HTTP: TLS termination with HAProxy-style PEM bundles and post-quantum key exchange (X25519MLKEM768); HTTP/1.1, HTTP/2, HTTP/3 and WebSocket; routes by host name (exact or a wildcard such as *.example.org ) and path to HTTP/1.1, HTTP/2 or HTTP/3 servers. On Linux, event-driven workers serve the connections, one worker per processor.
Certificates: automatic over ACME with renewal, fallback authorities and external account binding; wildcards through DNS with a hook program, an RFC 2136 update or the Cloudflare API; OCSP stapling; certificates on demand behind a guard; a local authority for localhost , internal names and IP addresses, with a revocation list and an ACME server of its own.
Servers: health checks, slow start, draining, weights, sticky sessions and a limit of flows for each server.
Changes while it runs: an accepted reload preserves established TCP streams. The admin socket drains, weighs, adds and removes servers ( sibuna ctl /run/sibuna/edge.sock set server app/10.0.0.1:80 state drain ). On Linux a new executable takes the listening sockets and the UDP mappings from the old one; QUIC connections end.
Cluster: the nodes of a mesh share the sticky table and the flow limits of a server, and forward a client to the node that owns it. A PostgreSQL database can publish one configuration to every node and roll it back. A mapped file keeps affinity hints across a restart.
Hooks: at the connection and at the request, compiled in, as WebAssembly with a budget, or as an agent on a Unix socket.
Observation: metrics, access logs and a console view of servers, flows and refusals.
The gate or the shield applies to the names that need it, or to none. The file stays the
authority: a change at run time lasts until the next reload.
Production traffic qualification remains open. Its cluster
features were tested on three hosts. Each design discussion
lists what is built and the known gaps.
Download a release for your
platform. The default package includes storage and console support. The console starts with
--console .
macOS builds are unsigned. Each package includes licenses, source
links and a build manifest. Verify the archive against SHA256SUMS before using it.
Debian/RPM packages cover Linux x86-64 and ARM64; Arch sibuna-bin covers x86-64.
FreeBSD 15.1 and OpenBSD 7.9 packages cover x86-64 and install the CLI.
Linux packages include an optional, disabled systemd service. BSD packages create no
service, account or state. These are upstream downloads; community archive acceptance
is separate. The release also includes a Helm chart and a container image,
ghcr.io/insanai/sibuna .
See the package operations guide
for installation, verification, private state, upgrades and Kubernetes setup.
The Sibuna Homebrew tap provides a CLI formula
that installs the verified release archive for macOS and Linux (Apple Silicon, ARM64 and
x86-64). The tap follows the newest published release.
Installation does not start a service:
brew tap insanai/sibuna
brew install insanai/sibuna/sibuna
sibuna --version
For Linux x86-64, with your app listening on port 3000:
curl -fLO https://github.com/insanai/sibuna/releases/download/v1.0.0-rc.7/sibuna-linux-amd64.tar.gz
curl -fLO https://github.com/insanai/sibuna/releases/download/v1.0.0-rc.7/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf sibuna-linux-amd64.tar.gz
(umask 077 ; openssl rand -hex 32 > sibuna.seed)
./sibuna --host 127.0.0.1 --port 8080 --upstream-port 3000 --secret-file ./sibuna.seed
Open http://127.0.0.1:8080 to try it locally. For a public site, terminate HTTPS at a trusted
ingress and keep Sibuna's listener private. Follow the
deployment guide for Caddy or nginx.
The default mode is reverse_proxy . Use --mode forward_auth when your ingress forwards
requests and asks Sibuna for an access decision. The guide includes both configurations.
Shield's built-in inspection is enabled by default. Use --gate for admission without that
inspector. Choose access rules with --policy-file <file> , including rules for API clients
and health checks that cannot run a browser challenge. ./sibuna --help lists every option.
On Windows, extract the ZIP and run .\sibuna.exe --help in PowerShell.
Use Ctrl+C to stop it. Restrict access to seed, credential and data files with Windows ACLs.
All feature sets require Rust 1.100 . We build the JSON-only daemon with --no-default-features and select sqlite,console as needed.
The browser solver and the console interface are Rust compiled to WebAssembly; the build does not need Node or npm.
git clone https://github.com/insanai/sibuna.git
cd sibuna
rustup toolchain install 1.100.0 --profile minimal --target wasm32-unknown-unknown
cargo +1.100.0 build --release -p sibuna
The executable is target/release/sibuna . It stores state in SQLite with --data-dir .
Cluster builds use --features postgres-tls and share one PostgreSQL database through
--database-url-file and --cluster-node .
See CONTRIBUTING.md for tests, lints and size checks.
The console runs in the same executable. Bootstrap an administrator while the daemon is stopped:
./sibuna init-admin admin --data-dir ./data
./sibuna --host 127.0.0.1 --upstream-port 3000 --secret-file ./sibuna.seed \
--data-dir ./data --console 127.0.0.1:19446
Open http://127.0.0.1:19446/console/ and change the temporary password.
The operations guide explains HTTPS
access, GeoIP imports, users, API tokens and wall displays.
The globe shows sampled country activity over the last minute. Markers give approximate
country positions. Arrows point toward the server's configured location. They do not show
individual live connections. GeoIP needs a separately imported dataset.
Set --console-location <latitude,longitude> to place the server on the globe.
Traffic overview - live request outcomes, admission and challenge counters, node health and sparklines.
Security overview - recorded findings, challenges, bans and a live event feed.
Policies - the rules a node applies, in order, with their recorded hits.
Events - recorded incidents, with filters by module, country, address, path and time.
The globe and traffic overview were captured in a normal Chrome window running
v1.0.0-beta.2; the other views show v1.0.0-beta.1. All captures use a local test node
with generated traffic and test GeoIP mappings. The displayed counts are not benchmark results.
A frontend accepts the c

[truncated]
