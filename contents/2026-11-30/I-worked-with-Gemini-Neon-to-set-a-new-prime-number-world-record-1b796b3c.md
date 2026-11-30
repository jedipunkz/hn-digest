---
source: "https://github.com/atonalfreerider/grh-prime-prover/releases/tag/v1.1.0"
hn_url: "https://news.ycombinator.com/item?id=50695278"
title: "I worked with Gemini Neon to set a new prime number world record"
article_title: "Release v1.1.0 — 1,500-Digit (4,980-Bit) Post-GRH World Record & A100 CUDA Prover · atonalfreerider/grh-prime-prover · GitHub"
image: "https://opengraph.githubassets.com/6e93491cfe5deeb33393804546baebc5cfdf2ce37aeee3caf2188ab012efc738/atonalfreerider/grh-prime-prover/releases/tag/v1.1.0"
author: "atonalfreerider"
captured_at: "2026-11-30T03:58:41Z"
capture_tool: "hn-digest"
hn_id: 50695278
score: 1
comments: 0
posted_at: "2026-11-30T03:04:35Z"
tags:
  - hacker-news
  - translated
---

# I worked with Gemini Neon to set a new prime number world record

- HN: [50695278](https://news.ycombinator.com/item?id=50695278)
- Source: [github.com](https://github.com/atonalfreerider/grh-prime-prover/releases/tag/v1.1.0)
- Score: 1
- Comments: 0
- Posted: 2026-11-30T03:04:35Z

## Translation

タイトル: 私はジェミニ ネオンと協力して素数の新しい世界記録を樹立しました
記事のタイトル: リリース v1.1.0 — 1,500 桁 (4,980 ビット) GRH 世界記録および A100 CUDA Prover 以降 · atonalfreerider/grh-prime-prover · GitHub
説明: GRH 以降 100 ～ 1,000 桁での無条件決定性素数証明 (Voorhees および Google Neon) - リリース v1.1.0 — GRH 以降の 1,500 桁 (4,980 ビット) 世界記録および A100 CUDA Prover · atonalfreerider/grh-prime-prover

記事本文:
リリース v1.1.0 — 1,500 桁 (4,980 ビット) GRH 後の世界記録および A100 CUDA 証明者 · atonalfreerider/grh-prime-prover · GitHub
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
無調フリーライダー
v1.1.0 — 1,500 桁 (4,980 ビット) GRH 以降の世界記録および A100 CUDA Prover
フィルター
読み込み中
申し訳ありませんが、問題が発生しました。
読み込み中にエラーが発生しました。このページをリロードしてください。
v1.1.0
bc8f663
転置動的共有メモリ CIOS CUDA 証明者 (grh_cuda_prover.cu — ゼロ DRAM スピル、ゼロ バンク C) を使用して、シングル GPU Google Colab NVIDIA A100-SXM4-40GB 世界記録認定バンドルを検証しました。

が発生します):
10 進数 1,500 桁 (4,980 ビット) でのリンゴとリンゴの比較
新しい世界記録 (素数 ∈ P / GRH 後ミラー・バッハ、1,500 桁 / 4,980 ビット): 20.78 分で、1,496,950 個の素数塩基すべて ( $B = 23,826,741$ 、証人 = 0) にわたって N = 10^1499 + 2001 が無条件に認定 ( 1,247.00 s 、 1,200.4 ベース/秒 ) — シングル GPU のコンピューティング規模を考慮したレコード サイズとレコード時間。 SHA-256: 1d4b24c8ac0a15da69cb886202ad0aba543518f0e4a35b8d4be7bed90cad3198 。
1× A100 での AKS (1c FFT lb) との同等の速度向上: 100d 285.5 d -> 5.1 ms (4.84 × 10⁹× )。 617d/2048b RSAプライム 14,730年 -> 9.04秒 ( 5.14 × 10¹⁰× ); 1,000d 185,131 年 -> 2.93 分 ( 3.32 × 10¹⁰× ); 1,500日 214万年 -> 20.78分 ( 5.41 × 10¹⁰× )。
大規模な複合ファクタリング マイルストーン (同じ A100 実行): 4096 ビット (1,233d) 共有素数 RSA を 0.632 秒で分解 (ペアワイズに対して 34.04 倍) + 両方の 617d 素数を 9.05 秒と 9.03 秒で認証。 1,024d の隠れ 25d 複合材を gmp-ecm により 152.37 秒で亀裂 + Post-GRH 認定。 1,001d 10^1000 + 139 = 89 * 349 * 463 * P_993 は完全に認定されています。
読み込み中にエラーが発生しました。このページをリロードしてください。
© 2026 GitHub, Inc.
フッターナビゲーション
私の個人情報を共有しないでください

## Original Extract

Unconditional deterministic primality certification at 100 to 1,000 digits post-GRH (Voorhees & Google Neon) - Release v1.1.0 — 1,500-Digit (4,980-Bit) Post-GRH World Record & A100 CUDA Prover · atonalfreerider/grh-prime-prover

Release v1.1.0 — 1,500-Digit (4,980-Bit) Post-GRH World Record & A100 CUDA Prover · atonalfreerider/grh-prime-prover · GitHub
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
atonalfreerider
v1.1.0 — 1,500-Digit (4,980-Bit) Post-GRH World Record & A100 CUDA Prover
Filter
Loading
Sorry, something went wrong.
There was an error while loading. Please reload this page .
v1.1.0
bc8f663
Verified single-GPU Google Colab NVIDIA A100-SXM4-40GB world-record certification bundle using our Transposed Dynamic Shared-Memory CIOS CUDA prover ( grh_cuda_prover.cu — zero DRAM spill, zero bank conflicts):
Apples-to-Apples Comparison at 1,500 Decimal Digits (4,980 bits)
NEW WORLD RECORD ( PRIMES ∈ P / Post-GRH Miller–Bach, 1,500 digits / 4,980 bits): N = 10^1499 + 2001 unconditionally certified across all 1,496,950 prime bases ( $B = 23,826,741$ , witness = 0) in 20.78 min ( 1,247.00 s , 1,200.4 bases/s ) — record size and record time accounting for the single-GPU scale of compute. SHA-256: 1d4b24c8ac0a15da69cb886202ad0aba543518f0e4a35b8d4be7bed90cad3198 .
Same-Magnitude Speedups vs. AKS (1c FFT lb) on 1× A100: 100d 285.5 d -> 5.1 ms ( 4.84 × 10⁹× ); 617d/2048b RSA primes 14,730 yr -> 9.04 s ( 5.14 × 10¹⁰× ); 1,000d 185,131 yr -> 2.93 min ( 3.32 × 10¹⁰× ); 1,500d 2.14M yr -> 20.78 min ( 5.41 × 10¹⁰× ).
Large Composite Factoring Milestones (same A100 run): 4096-bit (1,233d) shared-prime RSA broken in 0.632 s ( 34.04× vs pairwise) + both 617d primes certified in 9.05 s & 9.03 s ; 1,024d hidden-25d composite cracked via gmp-ecm in 152.37 s + Post-GRH certified; 1,001d 10^1000 + 139 = 89 * 349 * 463 * P_993 completely certified.
There was an error while loading. Please reload this page .
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
