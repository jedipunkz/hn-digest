---
source: "https://lab.connorjdavis.com/posts/snarklens/"
hn_url: "https://news.ycombinator.com/item?id=50955953"
title: "SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference"
article_title: "SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference · Connor Davis Lab"
image: ""
author: "reedwhistle"
captured_at: "2026-12-18T19:31:19Z"
capture_tool: "hn-digest"
hn_id: 50955953
score: 1
comments: 0
posted_at: "2026-12-18T19:10:32Z"
tags:
  - hacker-news
  - translated
---

# SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference

- HN: [50955953](https://news.ycombinator.com/item?id=50955953)
- Source: [lab.connorjdavis.com](https://lab.connorjdavis.com/posts/snarklens/)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T19:10:32Z

## Translation

タイトル: SNARKLens: 信頼できない LLM 推論に対するホワイトボックスのモニタリングとステアリングの証明
記事のタイトル: SNARKLens: 信頼できない LLM 推論に対するホワイトボックスのモニタリングとステアリングの証明 · Connor Davis Lab
説明: ゼロトラスト LLM 推論、監視、制御に向けた進歩

記事本文:
SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference · Connor Davis Lab lab.connorjdavis.com / SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference サブスタックについて ↗ 内容 証明可能な LLM 推論
背景: SNARK と FlashProve
2. インタラクティブな Oracle Proof (IOP) と Reduction (IOR)
3. リードソロモン符号化とマークルへの取り組み
SNARKLens による FlashProve の拡張
MI_TAP: 線形読み出しの証明
MI_STEER: アクティブおよび条件付きステアリングの証明
Llama-3-8B での SNARKLens の評価
整数量子化は信号の解釈可能性を維持しますか?
MI_TAP と MI_STEER はエンドツーエンドで機能しますか?
証明者が不正行為をしようとすると何が起こるでしょうか?
アーキテクチャ カバレッジと非線形モニター
量子化の質問と証明限界
SNARKLens: 信頼できない LLM 推論に対するホワイトボックスのモニタリングとステアリングの証明
ゼロトラスト LLM の推論、監視、制御に向けた進歩
内容 証明可能な LLM 推論
背景: SNARK と FlashProve
2. インタラクティブな Oracle Proof (IOP) と Reduction (IOR)
3. リードソロモン符号化とマークルへの取り組み
SNARKLens による FlashProve の拡張
MI_TAP: 線形読み出しの証明
MI_STEER: アクティブおよび条件付きステアリングの証明
Llama-3-8B での SNARKLens の評価
整数量子化は信号の解釈可能性を維持しますか?
MI_TAP と MI_STEER はエンドツーエンドで機能しますか?
証明者が不正行為をしようとすると何が起こるでしょうか?
アーキテクチャ カバレッジと非線形モニター
量子化の質問と証明限界
最近、私はジェフ・ベゾスの「20年後も解決しない問題は何か」というフレームワークをAIの安全性と制御に適用しようとしています。私たちが置かれている特異点の非定常性を考えると、これは非常に困難ですが、信頼できない推論が常に存在するという考えは良いでしょう。

これは、この問題に対処するために私が行ってきた最近の作業の技術レポートです。 Anthropic の FlashProve を拡張し、重みに加えてホワイトボックスの監視とステアリング介入が暗号的に証明されるようにします。インタラクティブな図のため、大画面で楽しむのが最適です。
現在、フロンティア モデルを自分で実行する余裕のある人はほとんどいないため、ほとんどの LLM 推論はサードパーティ API を通じて実行されます。これにより、あなたとモデルをホストする人との間に信頼境界が作成されます。しかし、たとえローカル コンピューティングが大幅に安くなったとしても、その信頼境界が消えることはありません。あなた (またはあなたの代わりに行動するエージェント) が、制御できない場所で実行されている別の AI と対話するときは常に、コンピューティング プロバイダー、ハードウェアとソフトウェア スタック、モデル自体など、信頼できない推論環境を扱うことになります。すべてが不透明な境界の背後にあるため、その信頼が壊れたかどうかを知る方法はなく、壊れた場合、相手側は簡単にそれを拒否することができます。プロバイダーは、コストを削減したり、安全プローブを省略したり、アクティベーションを改ざんしたりするために、モデルをサイレントにスワップまたはデグレードする可能性があります。これに対処するには、ブラインドトラストを実際に実行されたことの証明に置き換える推論プロトコルが必要です。
Anthropic の最近の FlashProve は、その方向への一歩です。暗号化された計算証明を使用して LLM 推論を検証します。 FlashProve などの証明システムには 2 つの目標があります。
所定の計算の整合性を証明する: 入力 x in x_{\text{in}} x in およびパラメーター θ \theta θ を持つ関数 f θ f_{\theta} f θ が与えられた場合、要求された出力が y = f θ ( x in ) y = f_{\theta}(x_{\text{in}}) y = f θ ( x in ) を満たすことを証明します。 。
パラメータ θ \theta θ (ゼロ知識、ここでは「ZK」) の秘密を保持します。
FlashProve はトランスフォーマーのこれらの目標を達成します

zkSNARK および zkML 文献からのハッシュベースの暗号証明を使用した forward-pass (Llama 4 Maverick)。その方法はすぐにわかりますが、今はそれが当然のことだと考えてみましょう。
その暗号保証を重みを超えて拡張し、特定のプロンプトに対するモデルの内部状態にトークンを出力できたらどうなるでしょうか?人間のユーザーまたは AI エージェントとして、私はモデルが交換されていないことを知りたいと思っていますが、モデルが私にどのように答えたかが私が期待しているものであるかどうかも知りたいと思っています (実際には知りたいです)。嘘をついていないか、サンドバッグではないか、弱体化されていないか、コードに脆弱性を持ち込んでいないかを知りたいのです。監査人として、モデルが評価を認識しているのか、それとも報酬ハッキングをしているのかを知りたいと思っています。また、ステアリング条件が該当する場合、ステアリング介入が実際に実行されたかどうかも知りたいです。
信頼性の高い内省とステアリングは、AI の安全性と制御の中核です。機械的解釈可能性は、内部活性化を読み取​​るプローブから推論中にそれらをシフトするステアリングベクトルまで、両方のための「ホワイトボックス」手法のツールキットを開発しました。
これらのツールが機能すると信じ続ける限り、それらが期待どおりに使用されるという高い保証が必要です。理想的には、次の 3 つの個別のステートメントに対して高い保証が必要です。
当社の監視ツールとステアリング ツールは、AI の安全性、調整、制御に役立ちます。
これらのツールは、私たちが期待するときに忠実に使用されます。
これらのツールを適用するには、推論プロバイダー、環境、またはモデルに対するゼロトラストが必要です。
1 つ目は、解釈可能性コミュニティの主な目標の 1 つです。 2 番目と 3 番目は最初のものと直交しており、この作業の焦点です。
SNARKLens は FlashProve を拡張するため、クライアントは、クライアントが規定したアクティベーションの監視とステアリングが推論中に実行されたことを暗号的に検証できます。折りたためます

a potentially heterogeneous mix of linear activation reads and writes across multiple layers into FlashProve’s forward-pass SNARK with negligible extra proof overhead, letting each request specify its own probes and steering vectors against a single model commitment.
In theory, this capability gives (human or agentic) clients zero-trust transparency and control over their interactions with untrusted models served on compute they do not own. Because each probe and steering spec is locked into the SNARK per request, a passing proof verifies exact probe readouts and guarantees that only the declared steering interventions ran, catching any unauthorized weight or activation change.
Today SNARKLens offers a first step towards realizing this vision. This work lays the foundation of the protocol for Lean-verified monitoring ( MI_TAP ) and steering ( MI_STEER ) of a transformer forward-pass based on FlashProve’s SNARK design. So far it is limited to a single, small model (Llama-3-8B) and is slow relative to unadulterated vLLM inference, but there are several performance hills to climb, both by optimizing the prover under the current FlashProve-based system and by exploring faster proof system designs from first principles.
背景: SNARK と FlashProve
At a high level, FlashProve sits in the field of verifiable computing and builds on a SNARK: a Succinct Non-interactive ARgument of Knowledge. Succinctness lets an untrusted prover run an expensive forward pass and produce a compact proof that a resource-limited verifier can check without re-running the model. Non-interactivity means the proof is a single portable file that requires no back-and-forth with the server and can be archived or verified offline by any third party.
以下は、FlashProve が目的を達成するために使用する 4 つのステップです。

SNARK への Llama-3-8B のフォワード パス。FlashProve の代数を使用して、小さな素体 F 97 \mathbb{F}_{97} F 97 上の縮小された 4 トークン x 4 次元のおもちゃレイヤーで示されています。
注意: ハッシュベースの SNARK や FlashProve にすでに慣れている場合は、「SNARKLens の設計」に進んでください。
まず、FlashProve は、浮動小数点推論を素数を法とする整数に変換し、64 ビットのゴルディロックス体 F p \mathbb{F}_p F p で各変換演算を量子化して境界付けします。ここで、p = 2 64 − 2 32 + 1 p = 2^{64} - 2^{32} + 1 p = 2 64 − 2 32 + 1 。これにより、トレース (静的重みとすべての中間アクティベーション) と、トレースが入力に対して正しく実行された場合にのみ保持される低次の多線形多項式制約のシステムが生成されます。線形演算は直接多線形方程式になります。非線形演算は、二値積ツリーを介して 2 次の多項方程式に還元されたルックアップ テーブルのメンバーシップ チェックになります。
F 97 \mathbb{F}_{97} F 97 によるインタラクティブな 4 × 4 おもちゃの算術演算。線形投影とバイナリ積ツリーを介して削減された非線形 SiLU ルックアップを切り替えます。ここでチートを切り替えると、以下の sumcheck に反映されます。
2. インタラクティブな Oracle Proof (IOP) と Reduction (IOR)
算術化後、Llama-3-8B の 1 回の順方向パスにより、25 億を超える制約によって制御される約 17 億のトレース値が生成されます。各トレース値は、8 バイトの F p \mathbb{F}_p F p 要素 (256 トークン リクエストあたり約 14 GB) であり、モデルの 8B 重みは、約 170 億のコミットされたバイトサイズのリム (13 ビット線形重みごとに 2 つ、21 ビット埋め込みエントリごとに 3 つ、および 2 の累乗テーブル パディングごと) に分割されます。 25 億の制約は、約 8 億の算術方程式と 17 億の四肢範囲チェックに分類されます。チェック中

em を直接実行すると、検証者にトレース全体を強制的に読み取ることになりますが、これはモデルをローカルで実行するのと何ら変わりません。 Interactive Oracle Proof (IOP) は、証明者がトレースをロックされた読み取り専用の「オラクル」 (以下の手順 3 でマークル ツリーでインスタンス化される) に書き込むことで、完全なトレースの読み取りを回避します。これにより、検証者はランダムな数個の位置でのみクエリを実行できるようになります。
少数のトレース値をスポットチェックするだけでは、17 億件のアクティベーションのうち 1 つだけを偽造した証明者を捕まえることはできません。そのため、IOP はまず、トレース内のどこかに嘘がある可能性が高いロックされたオラクルの 1 つのランダムな評価に 25 億件の制約すべてを集約する方法を必要とします。この縮小は、sumcheck プロトコルによって提供されます。簡潔にするために、ここでは sumcheck について完全に説明したり証明したりするつもりはありません (興味があれば、ここで Justin Thaler の説明をお勧めします)。しかし、高いレベルでは、プロトコルはトレース テーブル (レイヤーの T × d モデル T \times d_{\text{model}} T × d モデル アクティベーションなど) で要求された合計を取得し、それを複数のラウンドにわたって連続して半分に「折りたたんで」、単一の評価を取得します。
たとえば、T T T トークンにわたるフォールディングには、log ⁡ 2 T \log_2 T log 2 T ラウンドがかかります。各ラウンド i i i で、証明者は既存の行から導出された 2 次多項式の 3 つの係数を送信します。検証者は、この多項式が前のラウンドの合計と一致していることを確認し、新しいランダムなチャレンジ r i ∈ F p 3 r_i \in \mathbb{F}_{p^3} r i ∈ F p 3 を描画します。 F p 3 \mathbb{F}_{p^3} F p 3 は、健全性エラーを小さく保つために選択された F p \mathbb{F}_p F p の約 192 ビットの拡張フィールドです。検証者は、その 2 次多項式を r i r_i r i で評価して次のラウンドの目標合計を設定します。その間、ペアの行は一緒に折り畳まれます。

ights r i r_i r i と 1 − r i 1 - r_i 1 − r i を使用して、ラウンド i + 1 i + 1 i + 1 の半分のサイズのテーブルを形成します。これらのチャレンジを収集すると、ランダムなトークン ポイント z t = ( r 1 , … , r log ⁡ 2 T ) z_t = (r_1, \dots, r_{\log_2 T}) z t = ( r 1 , … , r l o g 2 T ) が生成されます。 d モデル d_{\text{model}} d モデル ニューロン列を同様に折りたたむと、同様の列点 z J z_J z J が生成され、T × d モデル T \times d_{\text{model}} T × d モデル テーブル全体が ( z t , z J ) (z_t, z_J) ( z t , z J ) での単一評価に縮小されます。ロックされたオラクルに対して。 2 つの別個の次数 2 多項式は、F p 3 \mathbb{F}_{p^3} F p 3 の全 ≈ 2 192 \およそ 2^{192} ≈ 2 192 点で最大 2 回一致する可能性があるため (Schwartz–Zippel Lemma による)、どのラウンドでも嘘をついた証明者は圧倒的な確率で捕らえられます。
多くのレイヤーにわたって証明をスケールするために、FlashProve はトランスフォーマーを連続した 4 レイヤーのセグメントに分割し、Interactive Oracle Reduction (IOR) を使用してそれらをチェーンします。各セグメントは一度に 4 つのレイヤーを証明し、その出力残差ストリームを次のセグメントの入力に直接リンクします。各セグメント内では、バッチ化されたサムチェックにより、4 つのレイヤーすべての制約がランダムなチャレンジ ポイントでの少数の評価に集約されます。
LSB のフォールド r 1 = 13 r_1 = 13 r 1 = 13 ( 1 − r 1 ) a + r

[切り捨てられた]

## Original Extract

Progress toward zero-trust LLM inference, monitoring, and control

SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference · Connor Davis Lab lab.connorjdavis.com / SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference About Substack ↗ Contents Provable LLM Inference
Background: SNARKs and FlashProve
2. Interactive Oracle Proof (IOP) and Reductions (IORs)
3. Reed–Solomon Encoding & Merkle Commitment
Extending FlashProve with SNARKLens
MI_TAP: Proving Linear Readouts
MI_STEER: Proving Active and Conditional Steering
Evaluating SNARKLens on Llama-3-8B
Does integer quantization preserve interpretability signal?
Do MI_TAP and MI_STEER work end-to-end?
What happens when the prover tries to cheat?
Architecture Coverage and Nonlinear Monitors
Quantization Questions and Proof Limits
SNARKLens: Proving White-Box Monitoring and Steering for Untrusted LLM Inference
Progress toward zero-trust LLM inference, monitoring, and control
Contents Provable LLM Inference
Background: SNARKs and FlashProve
2. Interactive Oracle Proof (IOP) and Reductions (IORs)
3. Reed–Solomon Encoding & Merkle Commitment
Extending FlashProve with SNARKLens
MI_TAP: Proving Linear Readouts
MI_STEER: Proving Active and Conditional Steering
Evaluating SNARKLens on Llama-3-8B
Does integer quantization preserve interpretability signal?
Do MI_TAP and MI_STEER work end-to-end?
What happens when the prover tries to cheat?
Architecture Coverage and Nonlinear Monitors
Quantization Questions and Proof Limits
Lately I’ve been trying to apply Jeff Bezos’s framework of “what problem isn’t going to go away in 20 years” for AI safety and control. This is very difficult given the non-stationarity of the Singularity we find ourselves in, but I think one good bet is that there will always be untrusted inference. This is a technical report of recent work I’ve been doing to try to address this problem. It extends Anthropic’s FlashProve so that white-box monitoring and steering interventions are cryptographically proven in addition to the weights. Because of the interactive diagrams, it is best enjoyed on a big screen.
Today, most LLM inference runs through third-party APIs because few people can afford to run frontier models themselves. This creates a trust boundary between you and whoever hosts the model. But even if local compute gets much cheaper, that trust boundary won’t go away. Anytime you (or an agent acting on your behalf) interact with another AI running somewhere you don’t control, you are dealing with an untrusted inference environment: the compute provider, the hardware and software stack, and the model itself. Since everything sits behind an opaque boundary, you have no way to tell if that trust gets broken, and if it does, the other side can easily repudiate it. A provider could silently swap or degrade a model to cut costs, omit safety probes, or tamper with activations. To address this, we need inference protocols that replace blind trust with proof of what actually ran.
Anthropic’s recent FlashProve is a step in that direction. It uses cryptographic proofs of computation to verify LLM inference. Proof systems such as FlashProve have two goals:
Prove the integrity of a prescribed computation: given an input x in x_{\text{in}} x in ​ and a function f θ f_{\theta} f θ ​ with parameters θ \theta θ , prove that the claimed output satisfies y = f θ ( x in ) y = f_{\theta}(x_{\text{in}}) y = f θ ​ ( x in ​ ) .
Preserve the secrecy of the parameters θ \theta θ (zero-knowledge, herein “ZK”).
FlashProve achieves these goals for a transformer forward-pass (Llama 4 Maverick) using hash-based cryptographic proofs from the zkSNARK and zkML literature. We will see how in a moment, but for now let’s take it for granted.
What if we could extend that cryptographic assurance beyond the weights and output tokens to the model’s internal state for a given prompt? As a human user or AI agent, I want to know the model hasn’t been swapped, but I also want to know (like, really know) that how it answered me is what I expect. I want to know it didn’t lie, isn’t sandbagging, hasn’t been nerfed, and isn’t introducing vulnerabilities into my code. As an auditor, I want to know if the model is aware of an evaluation or is reward hacking. I also want to know that if a steering condition applies, the steering intervention actually ran.
Reliable introspection and steering are central to AI safety and control. Mechanistic interpretability has developed a toolkit of “white-box” methods for both, from probes that read internal activations to steering vectors that shift them during inference.
As long as we continue to believe that these tools work, we need high assurance that they are being used when we expect. Ideally, we really want high assurance on three separate statements:
Our monitoring and steering tools are useful for AI safety, alignment, and control.
These tools are faithfully used when we expect them to be.
Applying these tools requires zero trust in the inference provider, environment, or model.
The first is one of the primary goals of the interpretability community. The second and third are orthogonal to the first and are the focus of this work.
SNARKLens extends FlashProve so clients can cryptographically verify that client -prescribed activation monitoring and steering ran during inference. It folds a potentially heterogeneous mix of linear activation reads and writes across multiple layers into FlashProve’s forward-pass SNARK with negligible extra proof overhead, letting each request specify its own probes and steering vectors against a single model commitment.
In theory, this capability gives (human or agentic) clients zero-trust transparency and control over their interactions with untrusted models served on compute they do not own. Because each probe and steering spec is locked into the SNARK per request, a passing proof verifies exact probe readouts and guarantees that only the declared steering interventions ran, catching any unauthorized weight or activation change.
Today SNARKLens offers a first step towards realizing this vision. This work lays the foundation of the protocol for Lean-verified monitoring ( MI_TAP ) and steering ( MI_STEER ) of a transformer forward-pass based on FlashProve’s SNARK design. So far it is limited to a single, small model (Llama-3-8B) and is slow relative to unadulterated vLLM inference, but there are several performance hills to climb, both by optimizing the prover under the current FlashProve-based system and by exploring faster proof system designs from first principles.
Background: SNARKs and FlashProve
At a high level, FlashProve sits in the field of verifiable computing and builds on a SNARK: a Succinct Non-interactive ARgument of Knowledge. Succinctness lets an untrusted prover run an expensive forward pass and produce a compact proof that a resource-limited verifier can check without re-running the model. Non-interactivity means the proof is a single portable file that requires no back-and-forth with the server and can be archived or verified offline by any third party.
Below are the four steps FlashProve uses to turn a Llama-3-8B forward pass into a SNARK, illustrated with a scaled-down 4-token x 4-dim toy layer over a small prime field F 97 \mathbb{F}_{97} F 97 ​ using FlashProve’s algebra.
NB: If you are already familiar with hash-based SNARKs and/or FlashProve, you can skip ahead to SNARKLens Design .
First, FlashProve converts floating-point inference into integers modulo a prime, quantizing and bounding each transformer operation over the 64-bit Goldilocks field F p \mathbb{F}_p F p ​ , where p = 2 64 − 2 32 + 1 p = 2^{64} - 2^{32} + 1 p = 2 64 − 2 32 + 1 . This produces a trace (static weights plus every intermediate activation) and a system of low-degree multilinear polynomial constraints that hold if and only if the trace is the correct execution over the input. Linear operations become multilinear equations directly. Nonlinear operations become lookup table membership checks reduced via binary product trees to degree-2 polynomial equations:
Interactive 4 × 4 toy arithmetization over F 97 \mathbb{F}_{97} F 97 ​ . Switch between a linear projection and a nonlinear SiLU lookup reduced via a binary product tree. Toggling a cheat here propagates into sumcheck below.
2. Interactive Oracle Proof (IOP) and Reductions (IORs)
After arithmetization, a single forward pass of Llama-3-8B produces roughly 1.7 billion trace values governed by over 2.5 billion constraints. Each trace value is an 8-byte F p \mathbb{F}_p F p ​ element (~14 GB per 256-token request), alongside the model’s 8B weights split into ~17 billion committed byte-sized limbs (two per 13-bit linear weight, three per 21-bit embedding entry, plus power-of-two table padding). The 2.5 billion constraints break down into roughly 800 million arithmetic equations and 1.7 billion limb range checks. Checking them directly would force the verifier to read the entire trace, which is no better than running the model locally. An Interactive Oracle Proof (IOP) avoids reading the full trace by having the prover write its trace into a locked, read-only “oracle” (instantiated with Merkle trees in Step 3 below) that allows the verifier to query at only a few random positions.
Spot-checking a handful of trace values wouldn’t catch a prover who forged just one activation out of 1.7 billion, so the IOP first needs a way to collapse all 2.5 billion constraints into a single random evaluation of the locked oracle where a lie anywhere in the trace shows up with high probability. That collapse is provided by the sumcheck protocol. I’m not going to fully explain or prove sumcheck here for the sake of brevity (I recommend Justin Thaler’s description here if you’re curious). But at a high level, the protocol takes a claimed sum over a trace table (such as a layer’s T × d model T \times d_{\text{model}} T × d model ​ activations) and successively “folds” it in half over multiple rounds to get a single evaluation.
For example, folding across T T T tokens takes log ⁡ 2 T \log_2 T lo g 2 ​ T rounds. In each round i i i , the prover sends the three coefficients of a quadratic polynomial derived from the existing rows. The verifier checks that this polynomial is consistent with the previous round’s sum and draws a fresh random challenge r i ∈ F p 3 r_i \in \mathbb{F}_{p^3} r i ​ ∈ F p 3 ​ . F p 3 \mathbb{F}_{p^3} F p 3 ​ is a ~192-bit extension field of F p \mathbb{F}_p F p ​ chosen to keep soundness error tiny. The verifier evaluates that quadratic polynomial at r i r_i r i ​ to set the next round’s target sum, while paired rows are folded together with weights r i r_i r i ​ and 1 − r i 1 - r_i 1 − r i ​ to form the half-sized table for round i + 1 i + 1 i + 1 . Collecting these challenges produces a random token point z t = ( r 1 , … , r log ⁡ 2 T ) z_t = (r_1, \dots, r_{\log_2 T}) z t ​ = ( r 1 ​ , … , r l o g 2 ​ T ​ ) . Folding across the d model d_{\text{model}} d model ​ neuron columns in the same way produces a similar column point z J z_J z J ​ , reducing the entire T × d model T \times d_{\text{model}} T × d model ​ table to a single evaluation at ( z t , z J ) (z_t, z_J) ( z t ​ , z J ​ ) checked against the locked oracle. Because two distinct degree-2 polynomials can agree at most twice across all ≈ 2 192 \approx 2^{192} ≈ 2 192 points in F p 3 \mathbb{F}_{p^3} F p 3 ​ (by the Schwartz–Zippel Lemma ), a prover who lies in any round is caught with overwhelming probability.
In order to scale proving across many layers, FlashProve partitions the transformer into contiguous four-layer segments and chains them together using Interactive Oracle Reductions (IORs) : each segment proves four layers at a time, linking its output residual stream directly to the next segment’s input. Inside each segment, batched sumcheck collapses all four layers’ constraints down to a handful of evaluations at random challenge points.
Fold LSB r 1 = 13 r_1 = 13 r 1 ​ = 13 ( 1 − r 1 ) a + r

[truncated]
