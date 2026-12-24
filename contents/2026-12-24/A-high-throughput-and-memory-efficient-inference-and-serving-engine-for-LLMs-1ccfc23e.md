---
source: "https://github.com/vllm-project/vllm"
hn_url: "https://news.ycombinator.com/item?id=51033454"
title: "A high-throughput and memory-efficient inference and serving engine for LLMs"
article_title: "GitHub - vllm-project/vllm: A high-throughput and memory-efficient inference and serving engine for LLMs · GitHub"
image: "https://opengraph.githubassets.com/f09f66afa2f89f65fe912727d0adeacc62f41c4456f54746eabacac938e22700/vllm-project/vllm"
author: "jaboutboul"
captured_at: "2026-12-24T05:45:37Z"
capture_tool: "hn-digest"
hn_id: 51033454
score: 1
comments: 0
posted_at: "2026-12-24T05:03:53Z"
tags:
  - hacker-news
  - translated
---

# A high-throughput and memory-efficient inference and serving engine for LLMs

- HN: [51033454](https://news.ycombinator.com/item?id=51033454)
- Source: [github.com](https://github.com/vllm-project/vllm)
- Score: 1
- Comments: 0
- Posted: 2026-12-24T05:03:53Z

## Translation

タイトル: LLM 向けの高スループットでメモリ効率の高い推論およびサービス エンジン
記事のタイトル: GitHub - vllm-project/vllm: LLM 用の高スループットでメモリ効率の高い推論およびサービス エンジン · GitHub
説明: LLM 用の高スループットでメモリ効率の高い推論およびサービス エンジン - vllm-project/vllm

記事本文:
GitHub - vllm-project/vllm: LLM 用の高スループットでメモリ効率の高い推論およびサービス エンジン · GitHub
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
vllm プロジェクト
セキュリティと品質 176 ( 176 )
通知 通知設定を変更するにはサインインする必要があります
スター 99.5k ( 99.5k ) リポジトリにスターを付けるにはサインインする必要があります
LLM 向けの高スループットでメモリ効率の高い推論およびサービス エンジン
Readme Apache-2.0 ライセンスの行動規範
セキュリティ ポリシー アクティビティ カスタム プロパティ スター
26.7k フォーク レポート リポジトリ メイン ブランチ タグ ファイルに移動 コード 他のアクションを開く

メニュー 最新のコミット
28,401 コミット 28,401 コミット フォルダーとファイル
.agents/ スキル .agents/ スキル .buildkite .buildkite .claude/ スキル .claude/ スキル .github .github ベンチマーク ベンチマーク cmake cmake csrc csrc docker docker docs docs サンプル サンプル レシピ 要件 要件 Rust Rust テスト ツール ツール vllm vllm .clang-format .clang-format .dockerignore .dockerignore .git-blame-ignore-revs .git-blame-ignore-revs .gitignore .gitignore .pre-commit-config.yaml .pre-commit-config.yaml .readthedocs.yaml .readthedocs.yaml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md CMakeLists.txt CMakeLists.txt DCO DCO ライセンス LICENSE MANIFEST.in MANIFEST.in README.md README.md SECURITY.md SECURITY.md mkdocs.yaml mkdocs.yaml pyproject.toml pyproject.toml Rust-toolchain.toml Rust-toolchain.toml setup.py setup.py すべてのファイルを表示 リポジトリ ファイルのナビゲーション
誰でも簡単、迅速、安価に LLM を提供
|ドキュメント |ブログ |紙 |ツイッター/X |ユーザーフォーラム |開発者スラック |
🔥 vLLM の使用を開始するのに役立つ vLLM Web サイトを構築しました。詳細については、vllm.ai にアクセスしてください。
イベントについては、vllm.ai/events にアクセスしてご参加ください。
vLLM は、LLM 推論と提供のための高速で使いやすいライブラリです。
vLLM はもともとカリフォルニア大学バークレー校の Sky Computing Lab で開発されましたが、現在では、2,000 人を超える貢献者による数十の学術機関や企業からなる多様なコミュニティによって構築および維持されている、最も活発なオープンソース AI プロジェクトの 1 つに成長しました。
最先端のサービス スループット
PagedAttendant によるアテンション キーと値のメモリの効率的な管理
受信リクエストの継続的なバッチ処理、チャンク化されたプレフィル、プレフィックス キャッシュ
区分的および完全な CUDA/HIP グラフによる高速かつ柔軟なモデル実行
量子化：FP8、MXFP8/MXFP4、NVFP4、INT8、INT4、GPTQ/AWQ、GGUF、c

圧縮テンソル、ModelOpt、TorchAO など
FlashAttend、FlashInfer、TRTLLM-GEN、FlashMLA、Triton などの最適化されたアテンション カーネル
CUTLASS、TRTLLM-GEN、CuTeDSL を使用してさまざまな精度に最適化された GEMM/MoE カーネル
N-gram、サフィックス、EAGLE、DFlash を含む投機的デコード
torch.compile を使用したカーネルの自動生成とグラフレベルの変換
細分化されたプレフィル、デコード、エンコード
vLLM は柔軟性があり、次の場合に簡単に使用できます。
人気のハグフェイスモデルとのシームレスな統合
並列サンプリング、ビームサーチなどを含むさまざまなデコードアルゴリズムによる高スループットのサービス
分散推論のためのテンソル、パイプライン、データ、エキスパート、およびコンテキストの並列処理
xgrammar またはガイダンスを使用した構造化出力の生成
ツール呼び出しおよび推論パーサー
OpenAI 互換の API サーバーに加え、Anthropic Messages API と gRPC のサポート
高密度層および MoE 層に対する効率的なマルチ LoRA サポート
NVIDIA GPU、AMD GPU、Intel GPU、および x86/ARM/PowerPC CPU のサポート。さらに、Google TPU、Intel Gaudi、IBM Spyre、Huawei Ascend、Rebellions NPU、Apple Silicon、MetaX GPU、Iluvatar CoreX GPU などの多様なハードウェア プラグイン。
vLLM は、Hugging Face で次のような 200 以上のモデル アーキテクチャをシームレスにサポートします。
デコーダ専用 LLM (Llama、Qwen、Gemma など)
Mixture-of-Expert LLM (Mixtral、DeepSeek-V3、Qwen-MoE、GPT-OSS など)
ハイブリッド アテンション モデルと状態空間モデル (例: Mamba、Qwen3.5)
マルチモーダル モデル (LLaVA、Qwen-VL、Pixtral など)
埋め込みおよび検索モデル (E5-Mistral、GTE、ColBERT など)
報酬および分類モデル (例: Qwen-Math)
サポートされているモデルの完全なリストについては、こちらをご覧ください。
uv (推奨) または pip を使用して vLLM をインストールします。
uv pip インストール vllm
vllm download-kernels # 起動を高速化するためのプリコンパイルされたカーネル
または開発用にソースからビルドする

。
詳細については、ドキュメントを参照してください。
私たちはあらゆる貢献と協力を歓迎し、評価します。
参加方法については、「vLLM への貢献」を参照してください。
研究に vLLM を使用する場合は、私たちの論文を引用してください。
@inproceedings { kwon2023efficient 、
title = { PagedAttendant を使用した大規模言語モデルの効率的なメモリ管理 } ,
著者 = { Woosuk Kwon、Zhuohan Li、Siyuan Zhuang、Ying Sheng、Lianmin Zheng、Cody Hao Yu、Joseph E. Gonzalez、Hao Zhang、Ion Stoica }、
booktitle = { オペレーティング システム原則に関する ACM SIGOPS 第 29 回シンポジウムの議事録 } ,
年 = { 2023 }
}
お問い合わせ
技術的な質問や機能リクエストについては、GitHub の問題を使用してください。
他のユーザーと議論するには、vLLM フォーラムをご利用ください。
貢献と開発を調整するには、Slack を使用してください。
セキュリティの開示については、GitHub のセキュリティ アドバイザリ機能を使用してください。
コラボレーションやパートナーシップについては、collaboration@vllm.ai までご連絡ください。
vLLM のロゴを使用したい場合は、メディア キット リポジトリを参照してください。
LLM 向けの高スループットでメモリ効率の高い推論およびサービス エンジン
Readme Apache-2.0 ライセンスの行動規範
セキュリティ ポリシー アクティビティ カスタム プロパティ スター
26.7k フォーク レポート リポジトリ リリース
© 2026 GitHub, Inc.
フッターナビゲーション
私の個人情報を共有しないでください

## Original Extract

A high-throughput and memory-efficient inference and serving engine for LLMs - vllm-project/vllm

GitHub - vllm-project/vllm: A high-throughput and memory-efficient inference and serving engine for LLMs · GitHub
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
vllm-project
Security and quality 176 ( 176 )
Notifications You must be signed in to change notification settings
Star 99.5k ( 99.5k ) You must be signed in to star a repository
A high-throughput and memory-efficient inference and serving engine for LLMs
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
26.7k forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
28,401 Commits 28,401 Commits Folders and files
.agents/ skills .agents/ skills .buildkite .buildkite .claude/ skills .claude/ skills .github .github benchmarks benchmarks cmake cmake csrc csrc docker docker docs docs examples examples recipes recipes requirements requirements rust rust tests tests tools tools vllm vllm .clang-format .clang-format .dockerignore .dockerignore .git-blame-ignore-revs .git-blame-ignore-revs .gitignore .gitignore .pre-commit-config.yaml .pre-commit-config.yaml .readthedocs.yaml .readthedocs.yaml AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md CMakeLists.txt CMakeLists.txt DCO DCO LICENSE LICENSE MANIFEST.in MANIFEST.in README.md README.md SECURITY.md SECURITY.md mkdocs.yaml mkdocs.yaml pyproject.toml pyproject.toml rust-toolchain.toml rust-toolchain.toml setup.py setup.py View all files Repository files navigation
Easy, fast, and cheap LLM serving for everyone
| Documentation | Blog | Paper | Twitter/X | User Forum | Developer Slack |
🔥 We have built a vLLM website to help you get started with vLLM. Please visit vllm.ai to learn more.
For events, please visit vllm.ai/events to join us.
vLLM is a fast and easy-to-use library for LLM inference and serving.
Originally developed in the Sky Computing Lab at UC Berkeley, vLLM has grown into one of the most active open-source AI projects built and maintained by a diverse community of many dozens of academic institutions and companies from over 2000 contributors.
State-of-the-art serving throughput
Efficient management of attention key and value memory with PagedAttention
Continuous batching of incoming requests, chunked prefill, prefix caching
Fast and flexible model execution with piecewise and full CUDA/HIP graphs
Quantization: FP8, MXFP8/MXFP4, NVFP4, INT8, INT4, GPTQ/AWQ, GGUF, compressed-tensors, ModelOpt, TorchAO, and more
Optimized attention kernels including FlashAttention, FlashInfer, TRTLLM-GEN, FlashMLA, and Triton
Optimized GEMM/MoE kernels for various precisions using CUTLASS, TRTLLM-GEN, CuTeDSL
Speculative decoding including n-gram, suffix, EAGLE, DFlash
Automatic kernel generation and graph-level transformations using torch.compile
Disaggregated prefill, decode, and encode
vLLM is flexible and easy to use with:
Seamless integration with popular Hugging Face models
High-throughput serving with various decoding algorithms, including parallel sampling , beam search , and more
Tensor, pipeline, data, expert, and context parallelism for distributed inference
Generation of structured outputs using xgrammar or guidance
Tool calling and reasoning parsers
OpenAI-compatible API server, plus Anthropic Messages API and gRPC support
Efficient multi-LoRA support for dense and MoE layers
Support for NVIDIA GPUs, AMD GPUs, Intel GPUs, and x86/ARM/PowerPC CPUs. Additionally, diverse hardware plugins such as Google TPUs, Intel Gaudi, IBM Spyre, Huawei Ascend, Rebellions NPU, Apple Silicon, MetaX GPU, Iluvatar CoreX GPU, and more.
vLLM seamlessly supports 200+ model architectures on Hugging Face, including:
Decoder-only LLMs (e.g., Llama, Qwen, Gemma)
Mixture-of-Expert LLMs (e.g., Mixtral, DeepSeek-V3, Qwen-MoE, GPT-OSS)
Hybrid attention and state-space models (e.g., Mamba, Qwen3.5)
Multi-modal models (e.g., LLaVA, Qwen-VL, Pixtral)
Embedding and retrieval models (e.g., E5-Mistral, GTE, ColBERT)
Reward and classification models (e.g., Qwen-Math)
Find the full list of supported models here .
Install vLLM with uv (recommended) or pip :
uv pip install vllm
vllm download-kernels # precompiled kernels for faster startup
Or build from source for development.
Visit our documentation to learn more.
We welcome and value any contributions and collaborations.
Please check out Contributing to vLLM for how to get involved.
If you use vLLM for your research, please cite our paper :
@inproceedings { kwon2023efficient ,
title = { Efficient Memory Management for Large Language Model Serving with PagedAttention } ,
author = { Woosuk Kwon and Zhuohan Li and Siyuan Zhuang and Ying Sheng and Lianmin Zheng and Cody Hao Yu and Joseph E. Gonzalez and Hao Zhang and Ion Stoica } ,
booktitle = { Proceedings of the ACM SIGOPS 29th Symposium on Operating Systems Principles } ,
year = { 2023 }
}
Contact Us
For technical questions and feature requests, please use GitHub Issues
For discussing with fellow users, please use the vLLM Forum
For coordinating contributions and development, please use Slack
For security disclosures, please use GitHub's Security Advisories feature
For collaborations and partnerships, please contact us at collaboration@vllm.ai
If you wish to use vLLM's logo, please refer to our media kit repo
A high-throughput and memory-efficient inference and serving engine for LLMs
Readme Apache-2.0 license Code of conduct
Security policy Activity Custom properties Stars
26.7k forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
