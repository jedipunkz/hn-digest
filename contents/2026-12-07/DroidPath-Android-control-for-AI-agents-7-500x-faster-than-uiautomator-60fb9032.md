---
source: "https://github.com/V0val0x/DroidPath"
hn_url: "https://news.ycombinator.com/item?id=50790286"
title: "DroidPath – Android control for AI agents, 7,500x faster than uiautomator"
article_title: "GitHub - V0val0x/DroidPath: Cross-platform Rust + Tauri v2 + Kotlin Shadow DOM MCP server & persistent A* symbolic UI router for autonomous Android control (Windows, Linux, macOS) · GitHub"
image: "https://opengraph.githubassets.com/10e92071ce9f114a51da67d91b1384e30097df0c35352cc9f1a067a975faa4ed/V0val0x/DroidPath"
author: "Ak4shik"
captured_at: "2026-12-07T03:02:00Z"
capture_tool: "hn-digest"
hn_id: 50790286
score: 1
comments: 0
posted_at: "2026-12-07T02:30:11Z"
tags:
  - hacker-news
  - translated
---

# DroidPath – Android control for AI agents, 7,500x faster than uiautomator

- HN: [50790286](https://news.ycombinator.com/item?id=50790286)
- Source: [github.com](https://github.com/V0val0x/DroidPath)
- Score: 1
- Comments: 0
- Posted: 2026-12-07T02:30:11Z

## Translation

タイトル: DroidPath – AI エージェント用の Android コントロール、uiautomator より 7,500 倍高速
記事タイトル: GitHub - V0val0x/DroidPath: クロスプラットフォーム Rust + Tauri v2 + Kotlin Shadow DOM MCP サーバー & 自律的な Android 制御用の永続的な A* シンボリック UI ルーター (Windows、Linux、macOS) · GitHub
説明: クロスプラットフォーム Rust + Tauri v2 + Kotlin Shadow DOM MCP サーバー & 自律的な Android 制御用の永続的な A* シンボリック UI ルーター (Windows、Linux、macOS) - V0val0x/DroidPath

記事本文:
GitHub - V0val0x/DroidPath: クロスプラットフォーム Rust + Tauri v2 + Kotlin Shadow DOM MCP サーバー & 自律的な Android 制御用の永続的な A* シンボリック UI ルーター (Windows、Linux、macOS) · GitHub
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
V0val0x
DroidPath の公開通知 通知設定を変更するにはサインインする必要があります
スター 12 ( 12 ) リポジトリにスターを付けるにはサインインする必要があります
クロスプラットフォーム Rust + Tauri v2 + Kotlin Shadow DOM MCP サーバー & 自律的な Android 制御用の永続的な A* シンボリック UI ルーター (Windows、Linux、macOS)
Readme MIT ライセンスの行動規範
0 フォーク レポート

リポジトリ メイン ブランチ タグ ファイルに移動 コード その他のアクション メニューを開く 最新のコミット
50 コミット 50 コミット フォルダーとファイル
.github .github android-daemon android-daemon apps/ droidpath-desktop apps/ droidpath-desktop アセット アセット クレート クレート ドキュメント ドキュメント パッケージ/ droidpath-cli パッケージ/ droidpath-cli スキーマ スキーマ スクリプト スクリプト .cursorrules .cursorrules .dockerignore .dockerignore .gitignore .gitignore ACCESSIBILITY.md ACCESSIBILITY.md CHANGELOG.md CHANGELOG.md CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml Dockerfile Dockerfile GEMINI.md GEMINI.md ライセンス ライセンス README.md README.md README_RU.md README_RU.md SECURITY.md SECURITY.md docker-compose.headless.yml docker-compose.headless.yml Glama.json Glama.json server.json server.json すべてのファイルを表示 リポジトリ ファイルのナビゲーション
自律型 Android AI エージェント用の高性能インフラストラクチャと API
ミリ秒未満のシャドウ DOM ストリーミング · 永続的な A* シンボリック UI ルーター · 標準化された OpenAI/Anthropic/MCP ツール スキーマ · オプトイン ハイブリッド ビジョン · ヘッドレス Docker-Android フリート
英語 | Русская версия (ロシア語) · エージェント統合 · ベンチマーク · ヘッドレス Docker フリート · セキュリティ · 変更ログ
従来の Android 自動化ツールは脆弱な QA スクリプト用に構築されており、純粋な Vision-Language Model (VLM) ループは数千のトークンを消費し、タップするたびにスクリーンショットを撮るタスクごとに 10 秒以上かかります。
DroidPath は、自律 AI エージェントの実行レイヤーとしてゼロから構築されています。
ゼロラウンドトリップ マルチホップ ルーティング (レイヤー 3 A*): オンデバイス Kotlin デーモンからループバック TCP 経由でライブ増分アクセシビリティ差分 (Shadow DOM) をストリーミングし、画面を永続的な空間グラフ (shadow_graph.json) にコンパイルし、multi-sc を実行します。

Rust でローカルにワークフローを実行するには、 4–10 の代わりに 1 つの LLM 呼び出しを使用します。
プラグアンドプレイ エージェント スキーマ (OpenAI · Anthropic · MCP): CLI ( droidpath schemas )、ライブ HTTP ( GET /schemas/openai.json 、 /schemas/anthropic.json 、 /schemas/mcp.json )、または schemas/ 内の静的ファイルを介して、すぐに使用できる JSON 関数呼び出しスキーマをエクスポートします。カスタム パーサーは必要ありません。
オプトイン ハイブリッド UI ツリー + ビジョン ストリーミング: アイコンまたはキャンバスの視覚的なコンテキストが必要ですか? include_vision: true を android_get_ui_tree に渡すと、構造化 UI ツリーと、ダウンスケールされ高度に圧縮された JPEG の両方をマルチモーダル MCP コンテンツ ( text + image ) として受け取ります。デフォルトでは厳密にオフになっており、FLAG_SECURE 画面ではハードブロックされています。
自己修正エージェント フィードバック ループ: 要素が見つからない場合、またはルートが逸脱した場合、DroidPath は裸の "Error" を返すことはありません。構造化された PII 編集されたテレメトリ ( screen_delta 、新しく出現したノード、ランク付けされた最も近い候補者、および示唆された_next_actions ) を返すため、エージェントは 1 ターンで回復します。
ヘッドレス Docker-Android フリート: 一時的な非衝突デーモン ポート ( --daemon-port 0 )、ADB_SERVER_SOCKET ルーティング、sys.boot_completed 同期、および正常な SIGTERM シャットダウンを使用して、ヘッドレス Linux コンテナ内の並列自律エージェントを拡張します。
安全性とプライバシーの構築: 危険な行為 (支払い、転送、削除) に対する人間参加型 ( require_confirmation ) ゲートの必須化、自動 FLAG_SECURE / 生体認証一時停止、デバイス上のパスワード マスキング、およびハッシュまたは永続化前の Luhn カード / OTP PII 編集。
コンパイルされた target/release/droidpath-mcp に対してノード scripts/benchmark_agentic.mjs --mode live --json を使用して、ロック解除された Google Pixel 10a ( com.android.settings 、54 のインタラクティブ ノード) で USB ADB 経由でライブ測定しました。
Live Pixel 10a ハードウェア プリミティブとエンドツーエンド スイート:
Shadow DOM レア

d レイテンシー: 定常状態 0.32 ミリ秒 (コールド接続時 41.89 ミリ秒) 対 2,423.9 ミリ秒 adb uiautomator ダンプ (7,575 倍高速 · 10.7 KB 対 29.4 KB XML)
ライブ E2E マルチステップ ナビゲーション (ディスプレイ、バッテリー、電話について): 平均 603 ミリ秒のコールド スタート (シード グラフ ハイドレーション) および平均 561 ミリ秒のウォーム A* で 100% 成功 (3/3)
オプトイン ハイブリッド ビジョン ( include_vision: true 、 540×1212 JPEG q45 + 54 ノード): 452.33 ミリ秒 · 38.6 KB JPEG 対 adb screencap -p からの 658.1 ミリ秒 · 235.3 KB 生 PNG (ペイロードが 6.1 倍小さい)
マルチステップ アーキテクチャとコストの比較 ($3.00 / 100 万入力トークン · リプレイ モデル):
完全なハードウェアと再生方法、および再生コマンドは docs/benchmarks.md にあります。
クイック スタート (1-Click ネイティブ インストール)
前提条件: USB/ワイヤレス デバッグ (root なし、コンパニオン APK なし) および adb ( brew install android-platform-tools / winget install Google.PlatformTools / sudo apt install adb ) を備えた Android 8.0 以降 (API 26 以降)。
カール -fsSL https://raw.githubusercontent.com/V0val0x/DroidPath/main/scripts/install.sh | bash -s -- --configure-mcp all --deploy
Windows (PowerShell):
$ env: DRIDPATH_DEPLOY = " 1 " ; $ env: DRIDPATH_CONFIGURE_MCP = " すべて " ; irm https://raw.githubusercontent.com/V0val0x/DroidPath/main/scripts/install.ps1 |アイエックス
インストールを確認し、エージェント API を開始します。
droidpath-mcp Doctor # ADB、デバイス、デーモン JAR および空間グラフを検証する
droidpath-mcp --stdio # stdio 経由で MCP サーバーを実行します (クロード、カーソル、Gemini CLI)
droidpath-mcp --http --port 8766 # ループバック HTTP/SSE + /schemas/* API を実行します
droidpath-mcp schemas --format openai # 標準化された OpenAI 関数呼び出しスキーマを出力します
エージェントフレームワークとSDKの統合
LangChain ( langchain-mcp-adapters )
langchain_mcp_adapters から。クライアントインポート MultiServerMCPClient
ランググラフから。事前構築済みインポート create_react_agent
MultiServerMCPClient との非同期

({
"droidpath" : { "command" : "droidpath-mcp" 、 "args" : [ "--stdio" ]、 "transport" : "stdio" }
}) クライアントとして:
Agent = create_react_agent ( "anthropic:claude-3-7-sonnet-latest" , client . get_tools ())
エージェントを待ちます。 ainvoke ({ "messages" : [( "user" , "ディスプレイ設定を開いて常夜灯を有効にしてください。" )]})
CrewAI (MCPサーバーアダプター)
from crewai import エージェント、タスク、クルー
crewai_tools から MCPServerAdapter をインポート
mcp import StdioServerParameters から
MCPServerAdapter (StdioServerParameters (command = "droidpath-mcp" , args = [ "--stdio" ])) をツールとして使用します。
オペレーター = エージェント (役割 = "Android オペレーター" 、目標 = "Android ワークフローの実行" 、バックストーリー = "..." 、ツール = ツール )
task = タスク ( description = "android_navigate_to_node(auto_explore=true) 経由でバッテリー セーバーに移動します。" 、 Expected_output = "Arrival JSON" 、 Agent = Operator )
クルー (エージェント = [ オペレーター ]、タスク = [ タスク ])。キックオフ（）
OpenAI および Anthropic SDK (ゼロパーサー スキーマ)
# 静的 JSON スキーマをエクスポートするか、http://127.0.0.1:8766/schemas/* からライブで取得します
droidpath-mcp スキーマ --format openai > openai-tools.json
droidpath-mcp スキーマ --format anthropic > anthropic-tools.json
OpenAI SDK 、 Anthropic SDK (オプトイン ハイブリッド ビジョン付き) 、 LangChain 、 CrewAI 、 MCP 、および自己修正フィードバック ループ をカバーする完全な Python/TypeScript サンプルについては、 docs/integrations.md を参照してください。
ヘッドレス Docker-Android エージェント フリート
GUI や VNC のオーバーヘッドなしで自律的な Android エージェントを並列実行します。
import DRIDPATH_AUTH_TOKEN= " ローカル開発トークン "
docker compose -f docker-compose.headless.yml up --build -d
動的一時ポート ( --daemon-port 0 ) は、並列ワーカー間の TCP 衝突を防ぎます。
DRIDPATH_HEADLESS=1 は、sys.boot_completed=1 を待機し、指数バックオフ UiAutomation の再試行を有効にします。
ADB_SERVER_SOCKET は ADB クリアをルートします

Docker ネットワーク間またはホスト ADB サーバーに対してのみ。
フリートのスケーリングと macOS/CI ホスト ADB レシピについては、docs/headless-docker.md を参照してください。
標準化されたエージェント ツール サーフェス (9 つのツール)
9 つのツールはすべて、MCP ( tools/list )、OpenAI ( schemas/openai-tools.json )、および Anthropic ( schemas/anthropic-tools.json ) 全体で一貫して公開されています。
┌─────────────────────────────┐
│ AI エージェント (LangChain · CrewAI · Claude · Cursor · OpenAI · Anthropic) │
━━━━━━━━━━━━━━━━━━━━━┬───────────────────┘
│ MCP (stdio / HTTP+SSE) + /schemas/*.json
▼
┌─────────────────────────────┐
│ droidpath-mcp および droidpath-core (ネイティブ Rust · ゼロ JVM · ~2 MB) │
│ • レイヤー 3 A* 空間グラフルーター & 永続的なshadow_graph.json │
│ • 自己修正エージェントのフィードバック ループ (デルタ + PII で編集されたランキング) │
│ • 危険な HITL ゲートキーパーと FLAG_SECURE プライバシー一時停止 │
━━━━━━━━━━━━━━━━━━━━━┬───────────────────┘
│ ループバック TCP NDJSON (:27189 またはエフェメラル :0)
▼
┌─────────────

───────────────────┐
│ android-daemon.jar (Single-DEX Kotlin · app_process · No Root/APK) │
│ • イベント駆動型の UiAutomation シャドウ DOM の差分 (<1 ミリ秒の増分) │
│ • ネイティブゼロフリング入力インジェクションとオプトイン圧縮ハイブリッドビジョン │
━━━━━━━━━━━━━━━━━━━━━━━━━┘
DroidPath は、ネイティブ macOS AndOnMac と 100% 互換性のあるshadow_graph.json で、ライブ ビジュアル デバッグとグラフ検査用のオプションの Tauri v2 デスクトップ HUD ( apps/droidpath-desktop ) が含まれています。
ソースからのビルドとテスト
# RustコアとMCPサーバー
カーゴ テスト -p droidpath-core -p droidpath-mcp
カーゴ クリッピー -p droidpath-core -p droidpath-mcp --all-targets -- -D 警告
# Kotlin Android デーモン (テスト + 単一 DEX android-daemon.jar)
./android-daemon/scripts/build-dex.sh
ノードパッケージ/droidpath-cli/scripts/sync-daemon.mjs
# ノード CLI
ノード --test パッケージ/droidpath-cli/test/cli.test.mjs
# 再現可能なエージェントベンチマーク
ノードスクリプト/benchmark_agentic.mjs
コミュニティとライセンス
貢献ガイド · 行動規範 · セキュリティ ポリシー · アクセシビリティ
MIT ライセンスに基づいてライセンスされています。
クロスプラットフォーム Rust + Tauri v2 + Kotlin Shadow DOM MCP サーバー & 自律的な Android 制御用の永続的な A* シンボリック UI ルーター (Windows、Linux、macOS)
Readme MIT ライセンスの行動規範
0 フォーク レポート リポジトリ リリース
© 2026 GitHub, Inc.
フッターナビゲーション
私の個人情報を共有しないでください

## Original Extract

Cross-platform Rust + Tauri v2 + Kotlin Shadow DOM MCP server & persistent A* symbolic UI router for autonomous Android control (Windows, Linux, macOS) - V0val0x/DroidPath

GitHub - V0val0x/DroidPath: Cross-platform Rust + Tauri v2 + Kotlin Shadow DOM MCP server & persistent A* symbolic UI router for autonomous Android control (Windows, Linux, macOS) · GitHub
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
V0val0x
DroidPath Public Notifications You must be signed in to change notification settings
Star 12 ( 12 ) You must be signed in to star a repository
Cross-platform Rust + Tauri v2 + Kotlin Shadow DOM MCP server & persistent A* symbolic UI router for autonomous Android control (Windows, Linux, macOS)
Readme MIT license Code of conduct
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
50 Commits 50 Commits Folders and files
.github .github android-daemon android-daemon apps/ droidpath-desktop apps/ droidpath-desktop assets assets crates crates docs docs packages/ droidpath-cli packages/ droidpath-cli schemas schemas scripts scripts .cursorrules .cursorrules .dockerignore .dockerignore .gitignore .gitignore ACCESSIBILITY.md ACCESSIBILITY.md CHANGELOG.md CHANGELOG.md CLAUDE.md CLAUDE.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml Dockerfile Dockerfile GEMINI.md GEMINI.md LICENSE LICENSE README.md README.md README_RU.md README_RU.md SECURITY.md SECURITY.md docker-compose.headless.yml docker-compose.headless.yml glama.json glama.json server.json server.json View all files Repository files navigation
High-Performance Infrastructure & API for Autonomous Android AI Agents
Sub-millisecond Shadow DOM Streaming · Persistent A* Symbolic UI Router · Standardized OpenAI/Anthropic/MCP Tool Schemas · Opt-In Hybrid Vision · Headless Docker-Android Fleets
English | Русская версия (Russian) · Agent Integrations · Benchmarks · Headless Docker Fleets · Security · Changelog
Traditional Android automation tools were built for brittle QA scripts, and pure Vision-Language Model (VLM) loops burn thousands of tokens and 10+ seconds per task taking screenshots at every tap.
DroidPath is built from the ground up as an execution layer for autonomous AI agents:
Zero-Roundtrip Multi-Hop Routing (Layer 3 A*): Streams live incremental accessibility diffs ( Shadow DOM ) from an on-device Kotlin daemon over loopback TCP, compiles screens into a persistent Spatial Graph ( shadow_graph.json ), and executes multi-screen workflows locally in Rust with 1 LLM call instead of 4–10 .
Plug-and-Play Agent Schemas (OpenAI · Anthropic · MCP): Export ready-to-use JSON function-calling schemas via CLI ( droidpath schemas ), live HTTP ( GET /schemas/openai.json , /schemas/anthropic.json , /schemas/mcp.json ), or static files in schemas/ — zero custom parsers required.
Opt-In Hybrid UI Tree + Vision Streaming: Need visual context for icons or canvases? Pass include_vision: true to android_get_ui_tree to receive both the structured UI tree and a downscaled, heavily compressed JPEG as multimodal MCP content ( text + image ). Strictly off by default and hard-blocked on FLAG_SECURE screens .
Self-Correcting Agentic Feedback Loop: When an element isn't found or a route deviates, DroidPath never returns a bare "Error" . It returns structured, PII-redacted telemetry ( screen_delta , newly appeared nodes, ranked closest_candidates , and suggested_next_actions ) so agents recover in 1 turn.
Headless Docker-Android Fleets: Scale parallel autonomous agents inside headless Linux containers with ephemeral non-colliding daemon ports ( --daemon-port 0 ), ADB_SERVER_SOCKET routing, sys.boot_completed synchronization, and graceful SIGTERM shutdown.
Safety & Privacy by Construction: Mandatory Human-in-the-Loop ( requires_confirmation ) gating for hazardous actions (payments, transfers, deletes), automatic FLAG_SECURE / biometric pause, on-device password masking, and Luhn card / OTP PII redaction before hashing or persistence.
Measured live over USB ADB on an unlocked Google Pixel 10a ( com.android.settings , 54 interactive nodes) using node scripts/benchmark_agentic.mjs --mode live --json against compiled target/release/droidpath-mcp :
Live Pixel 10a Hardware Primitives & End-to-End Suite:
Shadow DOM Read Latency: 0.32 ms steady-state ( 41.89 ms cold connect) vs 2,423.9 ms adb uiautomator dump ( 7,575× faster · 10.7 KB vs 29.4 KB XML)
Live E2E Multi-Step Navigation ( Display , Battery , About phone ): 100% success (3/3) at 603 ms avg Cold-Start (Seed Graph hydration) and 561 ms avg Warm A*
Opt-In Hybrid Vision ( include_vision: true , 540×1212 JPEG q45 + 54 nodes): 452.33 ms · 38.6 KB JPEG vs 658.1 ms · 235.3 KB raw PNG from adb screencap -p ( 6.1× smaller payload )
Multi-Step Architecture & Cost Comparison ( $3.00 / 1M input tokens · Replay Model):
Full hardware & replay methodology and reproduction commands are in docs/benchmarks.md .
Quick Start (1-Click Native Install)
Prerequisites: Android 8.0+ (API 26+) with USB/Wireless Debugging (no root, no companion APK) and adb ( brew install android-platform-tools / winget install Google.PlatformTools / sudo apt install adb ).
curl -fsSL https://raw.githubusercontent.com/V0val0x/DroidPath/main/scripts/install.sh | bash -s -- --configure-mcp all --deploy
Windows (PowerShell):
$ env: DROIDPATH_DEPLOY = " 1 " ; $ env: DROIDPATH_CONFIGURE_MCP = " all " ; irm https: // raw.githubusercontent.com / V0val0x / DroidPath / main / scripts / install.ps1 | iex
Verify installation and start the agent API:
droidpath-mcp doctor # Verify ADB, devices, daemon JAR & Spatial Graph
droidpath-mcp --stdio # Run MCP server over stdio (Claude, Cursor, Gemini CLI)
droidpath-mcp --http --port 8766 # Run loopback HTTP/SSE + /schemas/* API
droidpath-mcp schemas --format openai # Print standardized OpenAI function-calling schema
Agent Framework & SDK Integrations
LangChain ( langchain-mcp-adapters )
from langchain_mcp_adapters . client import MultiServerMCPClient
from langgraph . prebuilt import create_react_agent
async with MultiServerMCPClient ({
"droidpath" : { "command" : "droidpath-mcp" , "args" : [ "--stdio" ], "transport" : "stdio" }
}) as client :
agent = create_react_agent ( "anthropic:claude-3-7-sonnet-latest" , client . get_tools ())
await agent . ainvoke ({ "messages" : [( "user" , "Open Display settings and enable Night Light." )]})
CrewAI ( MCPServerAdapter )
from crewai import Agent , Task , Crew
from crewai_tools import MCPServerAdapter
from mcp import StdioServerParameters
with MCPServerAdapter ( StdioServerParameters ( command = "droidpath-mcp" , args = [ "--stdio" ])) as tools :
operator = Agent ( role = "Android Operator" , goal = "Execute Android workflows" , backstory = "..." , tools = tools )
task = Task ( description = "Navigate to Battery Saver via android_navigate_to_node(auto_explore=true)." , expected_output = "Arrival JSON" , agent = operator )
Crew ( agents = [ operator ], tasks = [ task ]). kickoff ()
OpenAI & Anthropic SDKs (Zero-Parser Schemas)
# Export static JSON schemas or fetch live from http://127.0.0.1:8766/schemas/*
droidpath-mcp schemas --format openai > openai-tools.json
droidpath-mcp schemas --format anthropic > anthropic-tools.json
See docs/integrations.md for complete Python/TypeScript examples covering OpenAI SDK , Anthropic SDK (with opt-in hybrid vision) , LangChain , CrewAI , MCP , and the Self-Correcting Feedback Loop .
Headless Docker-Android Agent Fleets
Run parallel autonomous Android agents without any GUI or VNC overhead:
export DROIDPATH_AUTH_TOKEN= " local-dev-token "
docker compose -f docker-compose.headless.yml up --build -d
Dynamic ephemeral ports ( --daemon-port 0 ) prevent TCP collisions across parallel workers.
DROIDPATH_HEADLESS=1 waits for sys.boot_completed=1 and enables exponential backoff UiAutomation retries.
ADB_SERVER_SOCKET routes ADB cleanly across Docker networks or to a host ADB server.
See docs/headless-docker.md for fleet scaling and macOS/CI host-ADB recipes.
Standardized Agent Tool Surface (9 Tools)
All 9 tools are exposed consistently across MCP ( tools/list ), OpenAI ( schemas/openai-tools.json ), and Anthropic ( schemas/anthropic-tools.json ):
┌─────────────────────────────────────────────────────────────────────────┐
│ AI Agents (LangChain · CrewAI · Claude · Cursor · OpenAI · Anthropic) │
└───────────────────────────────┬─────────────────────────────────────────┘
│ MCP (stdio / HTTP+SSE) + /schemas/*.json
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ droidpath-mcp & droidpath-core (Native Rust · Zero JVM · ~2 MB) │
│ • Layer 3 A* Spatial Graph Router & Persistent shadow_graph.json │
│ • Self-Correcting Agentic Feedback Loop (Delta + PII-Redacted Ranking) │
│ • Hazardous HITL Gatekeeper & FLAG_SECURE Privacy Pause │
└───────────────────────────────┬─────────────────────────────────────────┘
│ Loopback TCP NDJSON (:27189 or ephemeral :0)
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ android-daemon.jar (Single-DEX Kotlin · app_process · No Root/APK) │
│ • Event-Driven UiAutomation Shadow DOM Diffs (<1 ms incremental) │
│ • Native Zero-Fling Input Injection & Opt-In Compressed Hybrid Vision │
└─────────────────────────────────────────────────────────────────────────┘
DroidPath is 100% shadow_graph.json compatible with native macOS AndOnMac and includes an optional Tauri v2 Desktop HUD ( apps/droidpath-desktop ) for live visual debugging and graph inspection.
Building & Testing from Source
# Rust core & MCP server
cargo test -p droidpath-core -p droidpath-mcp
cargo clippy -p droidpath-core -p droidpath-mcp --all-targets -- -D warnings
# Kotlin Android daemon (tests + single-DEX android-daemon.jar)
./android-daemon/scripts/build-dex.sh
node packages/droidpath-cli/scripts/sync-daemon.mjs
# Node CLI
node --test packages/droidpath-cli/test/cli.test.mjs
# Reproducible Agentic Benchmark
node scripts/benchmark_agentic.mjs
Community & License
Contributing Guide · Code of Conduct · Security Policy · Accessibility
Licensed under the MIT License .
Cross-platform Rust + Tauri v2 + Kotlin Shadow DOM MCP server & persistent A* symbolic UI router for autonomous Android control (Windows, Linux, macOS)
Readme MIT license Code of conduct
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
