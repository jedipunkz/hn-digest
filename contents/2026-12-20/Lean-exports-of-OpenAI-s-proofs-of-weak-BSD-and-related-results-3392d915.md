---
source: "https://math.mit.edu/~drew/openai-bsd/"
hn_url: "https://news.ycombinator.com/item?id=50974097"
title: "Lean exports of OpenAI's proofs of weak BSD and related results"
article_title: "Lean exports of OpenAI’s proofs of weak BSD and related results"
image: ""
author: "AureliusMA"
captured_at: "2026-12-20T07:39:59Z"
capture_tool: "hn-digest"
hn_id: 50974097
score: 4
comments: 0
posted_at: "2026-12-20T06:45:42Z"
tags:
  - hacker-news
---

# Lean exports of OpenAI's proofs of weak BSD and related results

- HN: [50974097](https://news.ycombinator.com/item?id=50974097)
- Source: [math.mit.edu](https://math.mit.edu/~drew/openai-bsd/)
- Score: 4
- Comments: 0
- Posted: 2026-12-20T06:45:42Z

## Translation

Title: Lean exports of OpenAI's proofs of weak BSD and related results
Article title: Lean exports of OpenAI’s proofs of weak BSD and related results

Article text:
Lean exports of OpenAI’s proofs of weak BSD and related results
Andrew Sutherland (MIT), with Claude Code. Page last updated 2026-12-20 05:50 UTC. All 40 checks passed.
OpenAI’s repository openai/math at commit 25d68c071b48 contains Lean proofs of the results of its scope document 386 , stated as five comparator challenges (Lean v4.34.1, Mathlib at its tag v4.34.1, axioms propext , Classical.choice , Quot.sound ). Below are exports of the proofs: for each challenge, every declaration its theorems depend on, Mathlib and Lean’s library included, in Lean’s ndjson export format . With them anyone can check the proofs without building the 19,775 modules of the proofs. We checked them on separate isolated machines: every check passed (below).
The size of the proofs: the modules of the repository that the solution modules import, directly or not, on top of Mathlib (and Lean’s library). These are exactly the modules the build machines compiled (their build logs list the same modules). Code lines are those that are neither blank nor comment.
An export is untrusted data: nothing about how it was made matters, because a kernel rechecks every declaration in it from scratch, and comparator checks that each theorem has exactly the statement of the challenge, built independently from the challenge file, and uses no other axioms. The exports were made with lean4export (its tag v4.34.0, built with Lean v4.34.1) on fresh machines whose network had been cut, after lake update , lake exe cache get and lake build <solution module> in lean/ as the repository’s instructions say; the command was lake env lean4export <solution module> -- $(cat names-X.txt) .
Result: every check passed for all five challenges (40 of 40 checks exit 0): for each, comparator, both --compare checks and four more kernels accept the solution export against the challenge built independently on an isolated check machine, with only the axioms propext , Classical.choice and Quot.sound . Verdicts (UTC, 20 December 2026): BSD 04:24; ShaFiniteness 04:00; ShaAV 04:21; FunctionFieldBSD 04:57; TateDivisorsSurface 04:08.
The statement of weak BSD that was proved
Exactly as in the challenge file ComparatorChallenges/BSD.lean , which imports only Mathlib (Lean v4.34.1, Mathlib at its tag v4.34.1); comparator checked that the solution’s theorem has exactly this statement, with these two definitions and every Mathlib constant identical:
namespace HasseWeil
variable {K : Type*} [Field K] [NumberField K]
/-- The $L$-series of `E` has the meromorphic continuation `L` if `L` is meromorphic on
$\mathbb{C}$ and agrees with `E.LSeries` on $\operatorname{Re} s > 3/2$, where the series
converges absolutely. -/
def HasMeromorphicContinuation (E : WeierstrassCurve K) (L : ℂ → ℂ) : Prop :=
Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = E.LSeries s
end HasseWeil
namespace WeierstrassCurve.Affine
open HasseWeil
namespace NumberField
variable {K : Type*} [Field K] [NumberField K] [DecidableEq K] (E : Affine K)
/-- Weak BSD asserts that the L-series admits a meromorphic continuation
whose order at one equals the Mordell–Weil rank. -/
def WeakBSD : Prop :=
∃ L : ℂ → ℂ, HasMeromorphicContinuation E L ∧ meromorphicOrderAt L 1 = Module.finrank ℤ E.Point
end NumberField
namespace Rat
variable (E : Affine ℚ) [E.IsElliptic]
/-- The **weak Birch and Swinnerton-Dyer conjecture** over `ℚ`, a Clay Millennium Prize Problem. -/
theorem weakBSD : NumberField.WeakBSD E := by
sorry
end Rat
end WeierstrassCurve.Affine
With the two definitions of the challenge unfolded, only Mathlib’s notions remain: WeierstrassCurve.LSeries (the Hasse–Weil L-series, below), Meromorphic (meromorphic at every point of ℂ), meromorphicOrderAt (the order of a zero or pole, in WithTop ℤ , ⊤ for a function vanishing near the point), Module.finrank and the group WeierstrassCurve.Affine.Point of points of E (the affine points and the point at infinity). Lean accepts the two statements as equal by definition ( rfl ; the file , its output ):
def weakBSDStmt : Prop :=
∀ (E : WeierstrassCurve.Affine ℚ) [E.IsElliptic],
∃ L : ℂ → ℂ,
(Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = WeierstrassCurve.LSeries E s) ∧
meromorphicOrderAt L 1 = Module.finrank ℤ E.Point
/-- Lean accepts the unfolded statement as equal, by definition, to the challenge's. -/
theorem weakBSDStmt_eq :
weakBSDStmt = ∀ (E : WeierstrassCurve.Affine ℚ) [E.IsElliptic], WeierstrassCurve.Affine.NumberField.WeakBSD E :=
rfl
Here 3 / 2 < s.re is the half-plane where the Euler product converges absolutely, so L is a meromorphic continuation of the L-series to all of ℂ, and the theorem asserts that one exists. Its order at s = 1 does not depend on which continuation is taken (two meromorphic functions on ℂ that agree on a half-plane agree off a discrete set), and Module.finrank ℤ E.Point is the rank of E(ℚ) , finitely generated by the Mordell–Weil theorem. The statement is the rank part of BSD for every elliptic curve over ℚ given by a Weierstrass equation, together with the meromorphic continuation of its L-function.
The kernels check elaborated terms, not source text. This is the unfolded statement printed with set_option pp.all true , so that every coercion, instance, implicit argument and universe level is shown, as elaborated against Mathlib alone (Lean v4.34.1, Mathlib d13f23b7 ), with none of the proof loaded. weakBSDStmt._proof_1 and _proof_2 are the proofs that 3 ≥ 2 and 2 ≥ 2 that Lean needs to write the numerals 3 and 2 in ℝ.
def weakBSDStmt : Prop :=
∀ (E : WeierstrassCurve.Affine.{0} Rat) [@WeierstrassCurve.IsElliptic.{0} Rat Rat.commRing E],
@Exists.{1} (Complex → Complex) fun (L : Complex → Complex) =>
And
(And
(@Meromorphic.{0, 0} Complex
(@DenselyNormedField.toNontriviallyNormedField.{0} Complex Complex.instDenselyNormedField) Complex
Complex.instNormedAddCommGroup
(@NonUnitalCStarAlgebra.toNormedSpace.{0} Complex
(@NonUnitalCommCStarAlgebra.toNonUnitalCStarAlgebra.{0} Complex
(@CommCStarAlgebra.toNonUnitalCommCStarAlgebra.{0} Complex instCommCStarAlgebraComplex)))
L)
(∀ (s : Complex),
@LT.lt.{0} Real Real.instLT
(@HDiv.hDiv.{0, 0, 0} Real Real Real
(@instHDiv.{0} Real (@DivInvMonoid.toDiv.{0} Real Real.instDivInvMonoid))
(@OfNat.ofNat.{0} Real (nat_lit 3)
(@instOfNatAtLeastTwo.{0} Real (nat_lit 3) Real.instNatCast weakBSDStmt._proof_1))
(@OfNat.ofNat.{0} Real (nat_lit 2)
(@instOfNatAtLeastTwo.{0} Real (nat_lit 2) Real.instNatCast weakBSDStmt._proof_2)))
(Complex.re s) →
@Eq.{1} Complex (L s) (@WeierstrassCurve.LSeries.{0} Rat Rat.instField Rat.numberField E s)))
(@Eq.{1} (WithTop.{0} Int)
(@meromorphicOrderAt.{0, 0} Complex
(@DenselyNormedField.toNontriviallyNormedField.{0} Complex Complex.instDenselyNormedField) Complex
Complex.instNormedAddCommGroup
(@NonUnitalCStarAlgebra.toNormedSpace.{0} Complex
(@NonUnitalCommCStarAlgebra.toNonUnitalCStarAlgebra.{0} Complex
(@CommCStarAlgebra.toNonUnitalCommCStarAlgebra.{0} Complex instCommCStarAlgebraComplex)))
L (@OfNat.ofNat.{0} Complex (nat_lit 1) (@One.toOfNat1.{0} Complex Complex.instOne)))
(@Nat.cast.{0} (WithTop.{0} Int) (@WithTop.natCast.{0} Int instNatCastInt)
(@Module.finrank.{0, 0} Int (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E) Int.instSemiring
(@AddCommGroup.toAddCommMonoid.{0} (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E)
(@WeierstrassCurve.Affine.Point.instAddCommGroup.{0} Rat Rat.instField E instDecidableEqRat))
(@AddCommGroup.toIntModule.{0} (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E)
(@Wei
[truncated]
From Mathlib/AlgebraicGeometry/EllipticCurve/LFunction.lean at the tag v4.34.1 ( copy ): the Euler product over all primes of the local factors of a minimal model, with the usual factors at primes of good, split multiplicative, nonsplit multiplicative and additive reduction. WeierstrassCurve.LSeries is Mathlib’s LSeries of these coefficients, which is their Dirichlet series where it converges.
section LocalField
variable (R : Type*) [CommRing R] [IsDomain R] [IsDiscreteValuationRing R] {K : Type*}
[Field K] [Algebra R K] [IsFractionRing R K] (W : WeierstrassCurve K)
open Classical Polynomial in
/-- The local polynomial associated to a Weierstrass curve `W` over a nonarchimedean local field.
In the case of good reduction it is given by `1 - a T + q T ^ 2` where `q` is the cardinality of the
residue field `κ` and `a = q + 1 - |W(κ)|`. Note that `q` (and also `|W(κ)|`) is defined via
`Nat.card`, so `q` has junk value `0` when the residue field is infinite. -/
noncomputable def localPolynomial : ℤ[X] :=
letI W' := W.minimal R
letI q : ℤ := Nat.card (IsLocalRing.ResidueField R)
letI a : ℤ := q + 1 - (Nat.card (W'.reduction R).toAffine.Point)
if W'.HasGoodReduction R then 1 - C a * X + C q * X ^ 2
else if W'.HasSplitMultiplicativeReduction R then 1 - X
else if W'.HasMultiplicativeReduction R then 1 + X
else 1
/-- The local power series associated to a Weierstrass curve over a nonarchimedean local field. -/
noncomputable def localPowerSeries : PowerSeries ℤ :=
PowerSeries.invOfUnit (W.localPolynomial R) 1
/-- The local Euler factor associated to a Weierstrass curve over a nonarchimedean local field. -/
noncomputable def localEulerFactor : ArithmeticFunction ℤ :=
.ofPowerSeries (Nat.card (IsLocalRing.ResidueField R)) (W.localPowerSeries R)
end LocalField
section NumberField
open ArithmeticFunction IsDedekindDomain NumberField
variable {K : Type*} [Field K] [NumberField K] (W : WeierstrassCurve K)
/-- The L-function of a Weierstrass curve `W` over a number field `K` as a formal Dirichlet series.
For each prime ideal `p` of the ring of integers of `K` with norm `‖p‖` residue field `κ_p`,
we define the local polynomial `fₚ(T)` as:
* `fₚ = 1 - aₚ T + ‖p‖ T ^ 2` where `aₚ = ‖p‖ + 1 - |W(κ_p)|` if `W` has good reduction at `p`,
* `fₚ = 1 - T` if `W` has split multiplicative reduction at `p`,
* `fₚ = 1 + T` if `W` has nonsplit multiplicative reduction at `p`,
* `fₚ = 1`
[truncated]
The statement is word for word that of the theorem WeierstrassCurve.Affine.Rat.weakBSD in Formal Conjectures’ FormalConjectures/Millennium/BSD.lean (commit 6d4b1f31 , the latest change to that file, 15 December 2026), with the same definition of WeakBSD and the definition of HasseWeil.HasMeromorphicContinuation from FormalConjectures/Wikipedia/HasseWeil.lean (same name, binders and body), on the same Lean (v4.34.1) and Mathlib ( d13f23b7 ) that Formal Conjectures uses. OpenAI’s challenge file is Formal Conjectures’ file (it says “This file was modified”) with everything else removed (the strong BSD conjecture, API lemmas, the attributes) and that one definition copied in, so that it imports only Mathlib. We compared the source texts (copies: BSD.lean , HasseWeil.lean ); we did not compile Formal Conjectures’ files, which import Formal Conjectures’ own libraries.
Each challenge is checked on a check machine of its own (an AWS instance started fresh for this, in a network of its own; it never receives the proofs’ sources). With the network on, it fetched only the challenge file and its config from the commit (checked against the hashes of the files we read), Lean’s toolchains, and the sources of Mathlib and its dependencies and of lean4export; then its network was cut from outside and its passwordless sudo removed. It built the challenge in our Mathlib-only project, with Mathlib and its dependencies compiled from source and no build cache, exported it, and, once the solution export had been copied in and matched the build machine’s hashes, ran these checks at once, each but comparator in a sandbox of its own (comparator sandboxes itself):
challenge export : lake env lean4export ComparatorChallenges.X -- $(cat names-X.txt) , which must write nothing to stderr;
comparator (Lean v4.36.0): lake comparator --config X.json --challenge-from-export … --solution-from-export … with the authors’ X.json : every constant the challenge’s statements use is identical in the solution, each theorem has exactly the challenge’s statement and uses only the permitted axioms, and Lean’s kernel a

[truncated]

## Original Extract

Lean exports of OpenAI’s proofs of weak BSD and related results
Andrew Sutherland (MIT), with Claude Code. Page last updated 2026-12-20 05:50 UTC. All 40 checks passed.
OpenAI’s repository openai/math at commit 25d68c071b48 contains Lean proofs of the results of its scope document 386 , stated as five comparator challenges (Lean v4.34.1, Mathlib at its tag v4.34.1, axioms propext , Classical.choice , Quot.sound ). Below are exports of the proofs: for each challenge, every declaration its theorems depend on, Mathlib and Lean’s library included, in Lean’s ndjson export format . With them anyone can check the proofs without building the 19,775 modules of the proofs. We checked them on separate isolated machines: every check passed (below).
The size of the proofs: the modules of the repository that the solution modules import, directly or not, on top of Mathlib (and Lean’s library). These are exactly the modules the build machines compiled (their build logs list the same modules). Code lines are those that are neither blank nor comment.
An export is untrusted data: nothing about how it was made matters, because a kernel rechecks every declaration in it from scratch, and comparator checks that each theorem has exactly the statement of the challenge, built independently from the challenge file, and uses no other axioms. The exports were made with lean4export (its tag v4.34.0, built with Lean v4.34.1) on fresh machines whose network had been cut, after lake update , lake exe cache get and lake build <solution module> in lean/ as the repository’s instructions say; the command was lake env lean4export <solution module> -- $(cat names-X.txt) .
Result: every check passed for all five challenges (40 of 40 checks exit 0): for each, comparator, both --compare checks and four more kernels accept the solution export against the challenge built independently on an isolated check machine, with only the axioms propext , Classical.choice and Quot.sound . Verdicts (UTC, 20 December 2026): BSD 04:24; ShaFiniteness 04:00; ShaAV 04:21; FunctionFieldBSD 04:57; TateDivisorsSurface 04:08.
The statement of weak BSD that was proved
Exactly as in the challenge file ComparatorChallenges/BSD.lean , which imports only Mathlib (Lean v4.34.1, Mathlib at its tag v4.34.1); comparator checked that the solution’s theorem has exactly this statement, with these two definitions and every Mathlib constant identical:
namespace HasseWeil
variable {K : Type*} [Field K] [NumberField K]
/-- The $L$-series of `E` has the meromorphic continuation `L` if `L` is meromorphic on
$\mathbb{C}$ and agrees with `E.LSeries` on $\operatorname{Re} s > 3/2$, where the series
converges absolutely. -/
def HasMeromorphicContinuation (E : WeierstrassCurve K) (L : ℂ → ℂ) : Prop :=
Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = E.LSeries s
end HasseWeil
namespace WeierstrassCurve.Affine
open HasseWeil
namespace NumberField
variable {K : Type*} [Field K] [NumberField K] [DecidableEq K] (E : Affine K)
/-- Weak BSD asserts that the L-series admits a meromorphic continuation
whose order at one equals the Mordell–Weil rank. -/
def WeakBSD : Prop :=
∃ L : ℂ → ℂ, HasMeromorphicContinuation E L ∧ meromorphicOrderAt L 1 = Module.finrank ℤ E.Point
end NumberField
namespace Rat
variable (E : Affine ℚ) [E.IsElliptic]
/-- The **weak Birch and Swinnerton-Dyer conjecture** over `ℚ`, a Clay Millennium Prize Problem. -/
theorem weakBSD : NumberField.WeakBSD E := by
sorry
end Rat
end WeierstrassCurve.Affine
With the two definitions of the challenge unfolded, only Mathlib’s notions remain: WeierstrassCurve.LSeries (the Hasse–Weil L-series, below), Meromorphic (meromorphic at every point of ℂ), meromorphicOrderAt (the order of a zero or pole, in WithTop ℤ , ⊤ for a function vanishing near the point), Module.finrank and the group WeierstrassCurve.Affine.Point of points of E (the affine points and the point at infinity). Lean accepts the two statements as equal by definition ( rfl ; the file , its output ):
def weakBSDStmt : Prop :=
∀ (E : WeierstrassCurve.Affine ℚ) [E.IsElliptic],
∃ L : ℂ → ℂ,
(Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = WeierstrassCurve.LSeries E s) ∧
meromorphicOrderAt L 1 = Module.finrank ℤ E.Point
/-- Lean accepts the unfolded statement as equal, by definition, to the challenge's. -/
theorem weakBSDStmt_eq :
weakBSDStmt = ∀ (E : WeierstrassCurve.Affine ℚ) [E.IsElliptic], WeierstrassCurve.Affine.NumberField.WeakBSD E :=
rfl
Here 3 / 2 < s.re is the half-plane where the Euler product converges absolutely, so L is a meromorphic continuation of the L-series to all of ℂ, and the theorem asserts that one exists. Its order at s = 1 does not depend on which continuation is taken (two meromorphic functions on ℂ that agree on a half-plane agree off a discrete set), and Module.finrank ℤ E.Point is the rank of E(ℚ) , finitely generated by the Mordell–Weil theorem. The statement is the rank part of BSD for every elliptic curve over ℚ given by a Weierstrass equation, together with the meromorphic continuation of its L-function.
The kernels check elaborated terms, not source text. This is the unfolded statement printed with set_option pp.all true , so that every coercion, instance, implicit argument and universe level is shown, as elaborated against Mathlib alone (Lean v4.34.1, Mathlib d13f23b7 ), with none of the proof loaded. weakBSDStmt._proof_1 and _proof_2 are the proofs that 3 ≥ 2 and 2 ≥ 2 that Lean needs to write the numerals 3 and 2 in ℝ.
def weakBSDStmt : Prop :=
∀ (E : WeierstrassCurve.Affine.{0} Rat) [@WeierstrassCurve.IsElliptic.{0} Rat Rat.commRing E],
@Exists.{1} (Complex → Complex) fun (L : Complex → Complex) =>
And
(And
(@Meromorphic.{0, 0} Complex
(@DenselyNormedField.toNontriviallyNormedField.{0} Complex Complex.instDenselyNormedField) Complex
Complex.instNormedAddCommGroup
(@NonUnitalCStarAlgebra.toNormedSpace.{0} Complex
(@NonUnitalCommCStarAlgebra.toNonUnitalCStarAlgebra.{0} Complex
(@CommCStarAlgebra.toNonUnitalCommCStarAlgebra.{0} Complex instCommCStarAlgebraComplex)))
L)
(∀ (s : Complex),
@LT.lt.{0} Real Real.instLT
(@HDiv.hDiv.{0, 0, 0} Real Real Real
(@instHDiv.{0} Real (@DivInvMonoid.toDiv.{0} Real Real.instDivInvMonoid))
(@OfNat.ofNat.{0} Real (nat_lit 3)
(@instOfNatAtLeastTwo.{0} Real (nat_lit 3) Real.instNatCast weakBSDStmt._proof_1))
(@OfNat.ofNat.{0} Real (nat_lit 2)
(@instOfNatAtLeastTwo.{0} Real (nat_lit 2) Real.instNatCast weakBSDStmt._proof_2)))
(Complex.re s) →
@Eq.{1} Complex (L s) (@WeierstrassCurve.LSeries.{0} Rat Rat.instField Rat.numberField E s)))
(@Eq.{1} (WithTop.{0} Int)
(@meromorphicOrderAt.{0, 0} Complex
(@DenselyNormedField.toNontriviallyNormedField.{0} Complex Complex.instDenselyNormedField) Complex
Complex.instNormedAddCommGroup
(@NonUnitalCStarAlgebra.toNormedSpace.{0} Complex
(@NonUnitalCommCStarAlgebra.toNonUnitalCStarAlgebra.{0} Complex
(@CommCStarAlgebra.toNonUnitalCommCStarAlgebra.{0} Complex instCommCStarAlgebraComplex)))
L (@OfNat.ofNat.{0} Complex (nat_lit 1) (@One.toOfNat1.{0} Complex Complex.instOne)))
(@Nat.cast.{0} (WithTop.{0} Int) (@WithTop.natCast.{0} Int instNatCastInt)
(@Module.finrank.{0, 0} Int (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E) Int.instSemiring
(@AddCommGroup.toAddCommMonoid.{0} (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E)
(@WeierstrassCurve.Affine.Point.instAddCommGroup.{0} Rat Rat.instField E instDecidableEqRat))
(@AddCommGroup.toIntModule.{0} (@WeierstrassCurve.Affine.Point.{0} Rat Rat.commRing E)
(@Wei
[truncated]
From Mathlib/AlgebraicGeometry/EllipticCurve/LFunction.lean at the tag v4.34.1 ( copy ): the Euler product over all primes of the local factors of a minimal model, with the usual factors at primes of good, split multiplicative, nonsplit multiplicative and additive reduction. WeierstrassCurve.LSeries is Mathlib’s LSeries of these coefficients, which is their Dirichlet series where it converges.
section LocalField
variable (R : Type*) [CommRing R] [IsDomain R] [IsDiscreteValuationRing R] {K : Type*}
[Field K] [Algebra R K] [IsFractionRing R K] (W : WeierstrassCurve K)
open Classical Polynomial in
/-- The local polynomial associated to a Weierstrass curve `W` over a nonarchimedean local field.
In the case of good reduction it is given by `1 - a T + q T ^ 2` where `q` is the cardinality of the
residue field `κ` and `a = q + 1 - |W(κ)|`. Note that `q` (and also `|W(κ)|`) is defined via
`Nat.card`, so `q` has junk value `0` when the residue field is infinite. -/
noncomputable def localPolynomial : ℤ[X] :=
letI W' := W.minimal R
letI q : ℤ := Nat.card (IsLocalRing.ResidueField R)
letI a : ℤ := q + 1 - (Nat.card (W'.reduction R).toAffine.Point)
if W'.HasGoodReduction R then 1 - C a * X + C q * X ^ 2
else if W'.HasSplitMultiplicativeReduction R then 1 - X
else if W'.HasMultiplicativeReduction R then 1 + X
else 1
/-- The local power series associated to a Weierstrass curve over a nonarchimedean local field. -/
noncomputable def localPowerSeries : PowerSeries ℤ :=
PowerSeries.invOfUnit (W.localPolynomial R) 1
/-- The local Euler factor associated to a Weierstrass curve over a nonarchimedean local field. -/
noncomputable def localEulerFactor : ArithmeticFunction ℤ :=
.ofPowerSeries (Nat.card (IsLocalRing.ResidueField R)) (W.localPowerSeries R)
end LocalField
section NumberField
open ArithmeticFunction IsDedekindDomain NumberField
variable {K : Type*} [Field K] [NumberField K] (W : WeierstrassCurve K)
/-- The L-function of a Weierstrass curve `W` over a number field `K` as a formal Dirichlet series.
For each prime ideal `p` of the ring of integers of `K` with norm `‖p‖` residue field `κ_p`,
we define the local polynomial `fₚ(T)` as:
* `fₚ = 1 - aₚ T + ‖p‖ T ^ 2` where `aₚ = ‖p‖ + 1 - |W(κ_p)|` if `W` has good reduction at `p`,
* `fₚ = 1 - T` if `W` has split multiplicative reduction at `p`,
* `fₚ = 1 + T` if `W` has nonsplit multiplicative reduction at `p`,
* `fₚ = 1`
[truncated]
The statement is word for word that of the theorem WeierstrassCurve.Affine.Rat.weakBSD in Formal Conjectures’ FormalConjectures/Millennium/BSD.lean (commit 6d4b1f31 , the latest change to that file, 15 December 2026), with the same definition of WeakBSD and the definition of HasseWeil.HasMeromorphicContinuation from FormalConjectures/Wikipedia/HasseWeil.lean (same name, binders and body), on the same Lean (v4.34.1) and Mathlib ( d13f23b7 ) that Formal Conjectures uses. OpenAI’s challenge file is Formal Conjectures’ file (it says “This file was modified”) with everything else removed (the strong BSD conjecture, API lemmas, the attributes) and that one definition copied in, so that it imports only Mathlib. We compared the source texts (copies: BSD.lean , HasseWeil.lean ); we did not compile Formal Conjectures’ files, which import Formal Conjectures’ own libraries.
Each challenge is checked on a check machine of its own (an AWS instance started fresh for this, in a network of its own; it never receives the proofs’ sources). With the network on, it fetched only the challenge file and its config from the commit (checked against the hashes of the files we read), Lean’s toolchains, and the sources of Mathlib and its dependencies and of lean4export; then its network was cut from outside and its passwordless sudo removed. It built the challenge in our Mathlib-only project, with Mathlib and its dependencies compiled from source and no build cache, exported it, and, once the solution export had been copied in and matched the build machine’s hashes, ran these checks at once, each but comparator in a sandbox of its own (comparator sandboxes itself):
challenge export : lake env lean4export ComparatorChallenges.X -- $(cat names-X.txt) , which must write nothing to stderr;
comparator (Lean v4.36.0): lake comparator --config X.json --challenge-from-export … --solution-from-export … with the authors’ X.json : every constant the challenge’s statements use is identical in the solution, each theorem has exactly the challenge’s statement and uses only the permitted axioms, and Lean’s kernel a

[truncated]
