---
source: "https://kidger.site/thoughts/just-know-stuff/"
hn_url: "https://news.ycombinator.com/item?id=50773386"
title: "Just know stuff. (Or, how to achieve success in a machine learning PhD)"
article_title: "Just know stuff. (Or, how to achieve success in a machine learning PhD.) · Patrick Kidger"
image: "https://kidger.site/images/avatar2.jpg"
author: "learner_yearner"
captured_at: "2026-12-05T14:01:29Z"
capture_tool: "hn-digest"
hn_id: 50773386
score: 2
comments: 1
posted_at: "2026-12-05T13:36:57Z"
tags:
  - hacker-news
---

# Just know stuff. (Or, how to achieve success in a machine learning PhD)

- HN: [50773386](https://news.ycombinator.com/item?id=50773386)
- Source: [kidger.site](https://kidger.site/thoughts/just-know-stuff/)
- Score: 2
- Comments: 1
- Posted: 2026-12-05T13:36:57Z

## Translation

Title: Just know stuff. (Or, how to achieve success in a machine learning PhD)
Article title: Just know stuff. (Or, how to achieve success in a machine learning PhD.) · Patrick Kidger
Description: Introduction So I recently completed my PhD in Mathematics from the University of Oxford. (Hurrah! It was so much fun.)
In 2-and-a-bit years I wrote 12 papers, received 4139 GitHub stars, got 3271 Twitter followers, authored 1 textbook – doing double-duty as my thesis – and got the coveted big-tech
[truncated]

Article text:
Just know stuff. (Or, how to achieve success in a machine learning PhD.)
So I recently completed my PhD in Mathematics from the University of Oxford. (Hurrah! It was so much fun.)
In 2-and-a-bit years I wrote 12 papers, received 4139 GitHub stars, got 3271 Twitter followers, authored 1 textbook – doing double-duty as my thesis – and got the coveted big-tech job-offer.
On Neural Differential Equations
If you’re interested in a textbook on Neural Differential Equations with a smattering of scientific computing, then my thesis is available online.
Quite a few folks seem to have looked at this, and messaged me – mostly on Twitter or Mastodon – asking for advice on how to achieve success in a machine learning PhD?
Each time my answer is: Just Know Stuff.
Now, I don’t think “Just Know Stuff” is a terribly controversial opinion – undergraduate classes are largely based around imparting knowledge; the first year of a new PhD’s life is usually spent reading up on the literature – but from the number of questions I get it would seem that this is something worth restating.
Know your field inside-out. Know as much about adjacent fields (in math, statistics, …) as you can. Don’t just know how to program; know how to do software development. Know the mathematical underpinnings your work is built upon. And so on and so on. Indeed: possessing a technical depth of knowledge is how you come up with new ideas and learn to recognise bad ones .
This does beg the follow-up question: what is worth knowing? What is worth learning?
And the answer to that is what I started repeating to all of you folks messaging me. But then that started taking up way too much time, mostly because I write way too much. So now I’m writing this post instead – this way I’ll only have to write way too much only once!
The following is a highly personal list of the things I found to be useful during my PhD, and which I think are of a broad enough appeal that they probably represent a reasonable core of knowledge for those just starting an ML PhD. The following is by no mean exhaustive, and you should certainly expect to add a lot of domain-specific stuff on top of this. But perhaps the following is a useful starting point.
This list is targeted towards early-stage PhD or pre-PhD students. If you’re late-stage and reading through this thinking “yeah, of course I know this stuff”, then well… that’s the point!
Know both forward- and reverse-mode autodifferentiation. (Nice reference: Appendix A of my thesis. ;) ) Write some custom gradient operations in both PyTorch and JAX.
Look up “optimal Jacobian accumulation” on the autodifferentiation page on Wikipedia.
Optional: learn how JAX derives reverse-mode autoderivatives by combining partial evaluation, forward-mode-autodifferentiation, and transposition.
Optional: why is the computation of a divergence computationally expensive using autodifferentiation? Learn Hutchinson’s trace estimator. (Why is that efficient?) Learn the Hutch++ trace estimator . (Which is surprisingly poorly known.)
What is meant by Strassen’s algorithm? Learn how matrix multiplies are actually done in practice. Learn Winograd convolutions.
Write your own implementation of a convolutional layer. Write your own implementation of multihead attention.
Know the universal approximation theorem. (I recommend Leshno et al. 1993 or Pinkus 1999 as references. Not the much-more-frequently cited references to older results by Cybenko or Hornik, who give much weaker results.) Optional: if you’re really keen then look up the modern line of work on alternate universal approximation theorems .
Learn the basics of graph neural networks. (E.g. what is oversmoothing?) How do these generalise CNNs?
Learn modern Transformer architectures. Look up recent papers (or implementations) to see some of the more common architectural tricks. Build a toy implementation.
Learn U-Nets. Build a toy implementation.
Know how residual networks are discretised ordinary differential equations.
know how Gated Recurrent Units (GRUs) are also discretised differential equations.
Know how stochastic gradient descent is also a discretised differential equation too! (Yes, including the “stochastic”: that’s a Monte-Carlo discretisation of an expectation.) These are gradient flows .
Know what is meant by the manifold hypothesis.
Learn the basics of policy gradients. Implement PPO to solve cart-pole. ( Spinning up is a great resource.)
Learn KL divergence, Wasserstein distance, MMD distance.
Learn normalising flows, VAEs, WGANs, score-based diffusion models. Implement a basic score-based diffusion from scratch.
Try the basics of distributed training of a model. (Over multiple GPUs; multiple computers.) Start with jax.pmap .
Know how to do hyperparameter optimisation via Bayesian optimisation. My favourite library for this is Ax . Optional: try doing this in a distributed fashion, with a main thread sending hyperparameter jobs to different machines, and receiving results back. (The “Service API” for Ax is the appropriate tool here.)
Learn the formulae for Adadelta, Adam, etc. What were the innovations for each optimiser? (Momentum, second moments, …) What are some of the newer ones that are now being used (Adabelief, RAdam, NAdamW, … etc. etc. – this is a flavour-of-the-month kind of field.)
Learn why we use first-order optimisation techniques (SGD and friends), rather than anything else. (Why not Gauss–Newton? Why not Newton–Raphson? Why not Levenberg–Marquardt?) On that note, let’s move on to…
(Elementary) scientific computing
…start by learning all of those algorithms I just mentioned as well (they’re all nonlinear solvers).
Learn QR decompositions, LU decompositions, SVD decompositions, Cholesky decompositions. Solve linear systems via each of the above decompositions. (Recognise that this is better than inverting a matrix.) Learn the varying computational costs and stabilities of the different ways of doing this. (SVD -> Cholesky-> QR -> LU.)
Reduce linear least squares to linear solves via the normal equations. Know that this squares the condition number. Recognise that this is the textbook approach to fitting a linear model.
Learn what is meant by the Moore–Penrose pseudoinverse of a matrix.
Learn the basics of numerical differential equation solvers: Euler’s method
Optional: Implicit Euler method. Know that it works provided hL < 1 , where h is the step size and L is the Lipschitz constant of the vector field. (Know the contraction mapping theorem.)
Optional: other diffeq solvers, e.g. explicit Runge–Kutta methods. This is a nice summary of when to use each.
Know Monte-Carlo sampling. Know Quasi Monte-Carlo sampling. Know the convergence rates for both.
Learn what is meant by quadrature.
Know the quirks of floating-point arithmetic: non-associativity, catastrophic cancellation, the impossibility of representing some integers, that you should not compare floats via equality, the meaning of numerical stability. This is the reason expm1 and logsumexp exist as standalone functions.
Optional: sparsity. The different kinds of sparse format (CSC, COO, …);
Sparse linear solvers (e.g. iterative/Krylov methods);
There’s (a lot) more scientific computing out there, but I’m writing for an ML audience here. The above is perhaps a minimum worth being conversant on.
(Those of you deriving PAC-Bayes bounds, you might be able to skip this section. Unless you want an industry job post-PhD, that is.)
Academic software is almost always a poorly-maintained kludge of leaky abstractions, awful formatting, and bugs that don’t cripple things only because some other bug stops them from doing so.
This is a systemic professional failing. As an (applied) ML researcher, the overwhelming majority of your time will be spent in front of a screen, staring at code. And yet most of you (yes, you) would not pass muster as a junior developer.
So, how to improve? First of all, never accept the kludge.
You’ve messed up your Git repo? Figure out the commands to fix it… don’t just delete it and clone from the remote. ( https://xkcd.com/1597 )
You’ve written messy code? Assuming you’re using Python: learn PEP8, pre-commit, Black, flake8, isort. (Or ruff if you’re ahead-of-the-curve.) Feel free to steal the configs from one of my repositories .
Your code is too slow? Learn a more performant language (C++, Rust, Triton) and write things there.
Focus on writing clean code, based around orthogonal abstractions. When the code starts getting messy – and it will – be willing to refactor your code into something more legible. Avoid both spaghetti code and ravioli code.
And returning to the overall theme:
Learn Python to an advanced enough level that you know what descriptors, weak references, and metaclasses are. Learn what closures are.
Learn how to build your own Python package and push it to PyPI.
Learn both PyTorch and JAX. When the documentation is inadequate, look at their source code.
Optional: reimplement JAX core transforms from scratch .
Learn some object oriented design patterns. At least as far as dependency inversion and factories.
Learn some C/C++. Pass-by-reference vs pass-by-copy. Pointers.
Write some bindings for using these from Python. (In ML, this is easiest using PyTorch+LibTorch+pybind11.)
Learn some Julia. Understand why multiple dispatch is so cool, and how this helps build numerical programs. Write some macros and learn what is meant by homoiconicity.
Learn some Haskell. Learn functional programming. Learn some type theory. (Learn the difference between a sum type and a union type.) Learn what is meant by monads. Learn what is meant by referential transparency. Optional: look up Koka and learn what is meant by algebraic effects.
Optional: look up Idris or Liquid Haskell and learn what is meant by dependent types.
Learn some Common Lisp or Scheme. Understand why its code is the same as its abstract syntax tree (AST). Write some macros and really understand homoiconicity.
What is meant by generic programming? What is meant by variadic generics? When are these helpful? ( Cough cough .)
Learn big-O notation for computational complexity. Learn how a hash map is implemented. Look up how a Python dict is implemented. Look up the exponential memory allocation trick for continually appending to e.g. a Python list.
Know dynamic programming. (The classic example here is the Fibonacci numbers.) Learn to recognise when a problem can be solved this way. Recognise the equivalence between dynamic programming and caching (a la Python’s functools.lru_cache ).
Have a read of programming blogs. (Personally, this is how I procrastinate from more serious work.)
Learn how to collaborate on code! Typically via GitHub-style pull-request workflows. We’re not going to hire you without evidence we can work with you.
Know how to write tests. Integrate them into a CI/CD system e.g. GitHub Actions. (Once again, feel free to steal from one of my repos .)
There’s loads more I could add here: learn some compiler theory (tail call optimisation, peephole optimisation, …). Learn distributed computing. Learn different database systems. Learn a bit about how a CPU works (L1/L2/L3 caches, CPU cycles, vectorisation, branch prediction, some basic assembly, etc.). Learn other programming languages (Nim, Zig, Dex, …) Learn when to use a few mildly nontrivial data structures (heaps, btrees, ropes, …)
You don’t need to become a serious software developer. (i.e. knowing all of the above list and substantially more.) Just don’t write code that makes my eyes bleed.
In nearly every respect I’d actually recommend against the university-taught courses for much of the above list. YMMV, but these are usually pretty poor. (Perhaps because they’re taught by academics… who, as already discussed, don’t usually know what they’re doing here. E.g. C++ courses that taught the new and delete operators as good practice…) Try the internet instead.
I recommend reading programming forums, YouTube videos from programming conferences,

[truncated]

## Original Extract

Introduction So I recently completed my PhD in Mathematics from the University of Oxford. (Hurrah! It was so much fun.)
In 2-and-a-bit years I wrote 12 papers, received 4139 GitHub stars, got 3271 Twitter followers, authored 1 textbook – doing double-duty as my thesis – and got the coveted big-tech
[truncated]

Just know stuff. (Or, how to achieve success in a machine learning PhD.)
So I recently completed my PhD in Mathematics from the University of Oxford. (Hurrah! It was so much fun.)
In 2-and-a-bit years I wrote 12 papers, received 4139 GitHub stars, got 3271 Twitter followers, authored 1 textbook – doing double-duty as my thesis – and got the coveted big-tech job-offer.
On Neural Differential Equations
If you’re interested in a textbook on Neural Differential Equations with a smattering of scientific computing, then my thesis is available online.
Quite a few folks seem to have looked at this, and messaged me – mostly on Twitter or Mastodon – asking for advice on how to achieve success in a machine learning PhD?
Each time my answer is: Just Know Stuff.
Now, I don’t think “Just Know Stuff” is a terribly controversial opinion – undergraduate classes are largely based around imparting knowledge; the first year of a new PhD’s life is usually spent reading up on the literature – but from the number of questions I get it would seem that this is something worth restating.
Know your field inside-out. Know as much about adjacent fields (in math, statistics, …) as you can. Don’t just know how to program; know how to do software development. Know the mathematical underpinnings your work is built upon. And so on and so on. Indeed: possessing a technical depth of knowledge is how you come up with new ideas and learn to recognise bad ones .
This does beg the follow-up question: what is worth knowing? What is worth learning?
And the answer to that is what I started repeating to all of you folks messaging me. But then that started taking up way too much time, mostly because I write way too much. So now I’m writing this post instead – this way I’ll only have to write way too much only once!
The following is a highly personal list of the things I found to be useful during my PhD, and which I think are of a broad enough appeal that they probably represent a reasonable core of knowledge for those just starting an ML PhD. The following is by no mean exhaustive, and you should certainly expect to add a lot of domain-specific stuff on top of this. But perhaps the following is a useful starting point.
This list is targeted towards early-stage PhD or pre-PhD students. If you’re late-stage and reading through this thinking “yeah, of course I know this stuff”, then well… that’s the point!
Know both forward- and reverse-mode autodifferentiation. (Nice reference: Appendix A of my thesis. ;) ) Write some custom gradient operations in both PyTorch and JAX.
Look up “optimal Jacobian accumulation” on the autodifferentiation page on Wikipedia.
Optional: learn how JAX derives reverse-mode autoderivatives by combining partial evaluation, forward-mode-autodifferentiation, and transposition.
Optional: why is the computation of a divergence computationally expensive using autodifferentiation? Learn Hutchinson’s trace estimator. (Why is that efficient?) Learn the Hutch++ trace estimator . (Which is surprisingly poorly known.)
What is meant by Strassen’s algorithm? Learn how matrix multiplies are actually done in practice. Learn Winograd convolutions.
Write your own implementation of a convolutional layer. Write your own implementation of multihead attention.
Know the universal approximation theorem. (I recommend Leshno et al. 1993 or Pinkus 1999 as references. Not the much-more-frequently cited references to older results by Cybenko or Hornik, who give much weaker results.) Optional: if you’re really keen then look up the modern line of work on alternate universal approximation theorems .
Learn the basics of graph neural networks. (E.g. what is oversmoothing?) How do these generalise CNNs?
Learn modern Transformer architectures. Look up recent papers (or implementations) to see some of the more common architectural tricks. Build a toy implementation.
Learn U-Nets. Build a toy implementation.
Know how residual networks are discretised ordinary differential equations.
know how Gated Recurrent Units (GRUs) are also discretised differential equations.
Know how stochastic gradient descent is also a discretised differential equation too! (Yes, including the “stochastic”: that’s a Monte-Carlo discretisation of an expectation.) These are gradient flows .
Know what is meant by the manifold hypothesis.
Learn the basics of policy gradients. Implement PPO to solve cart-pole. ( Spinning up is a great resource.)
Learn KL divergence, Wasserstein distance, MMD distance.
Learn normalising flows, VAEs, WGANs, score-based diffusion models. Implement a basic score-based diffusion from scratch.
Try the basics of distributed training of a model. (Over multiple GPUs; multiple computers.) Start with jax.pmap .
Know how to do hyperparameter optimisation via Bayesian optimisation. My favourite library for this is Ax . Optional: try doing this in a distributed fashion, with a main thread sending hyperparameter jobs to different machines, and receiving results back. (The “Service API” for Ax is the appropriate tool here.)
Learn the formulae for Adadelta, Adam, etc. What were the innovations for each optimiser? (Momentum, second moments, …) What are some of the newer ones that are now being used (Adabelief, RAdam, NAdamW, … etc. etc. – this is a flavour-of-the-month kind of field.)
Learn why we use first-order optimisation techniques (SGD and friends), rather than anything else. (Why not Gauss–Newton? Why not Newton–Raphson? Why not Levenberg–Marquardt?) On that note, let’s move on to…
(Elementary) scientific computing
…start by learning all of those algorithms I just mentioned as well (they’re all nonlinear solvers).
Learn QR decompositions, LU decompositions, SVD decompositions, Cholesky decompositions. Solve linear systems via each of the above decompositions. (Recognise that this is better than inverting a matrix.) Learn the varying computational costs and stabilities of the different ways of doing this. (SVD -> Cholesky-> QR -> LU.)
Reduce linear least squares to linear solves via the normal equations. Know that this squares the condition number. Recognise that this is the textbook approach to fitting a linear model.
Learn what is meant by the Moore–Penrose pseudoinverse of a matrix.
Learn the basics of numerical differential equation solvers: Euler’s method
Optional: Implicit Euler method. Know that it works provided hL < 1 , where h is the step size and L is the Lipschitz constant of the vector field. (Know the contraction mapping theorem.)
Optional: other diffeq solvers, e.g. explicit Runge–Kutta methods. This is a nice summary of when to use each.
Know Monte-Carlo sampling. Know Quasi Monte-Carlo sampling. Know the convergence rates for both.
Learn what is meant by quadrature.
Know the quirks of floating-point arithmetic: non-associativity, catastrophic cancellation, the impossibility of representing some integers, that you should not compare floats via equality, the meaning of numerical stability. This is the reason expm1 and logsumexp exist as standalone functions.
Optional: sparsity. The different kinds of sparse format (CSC, COO, …);
Sparse linear solvers (e.g. iterative/Krylov methods);
There’s (a lot) more scientific computing out there, but I’m writing for an ML audience here. The above is perhaps a minimum worth being conversant on.
(Those of you deriving PAC-Bayes bounds, you might be able to skip this section. Unless you want an industry job post-PhD, that is.)
Academic software is almost always a poorly-maintained kludge of leaky abstractions, awful formatting, and bugs that don’t cripple things only because some other bug stops them from doing so.
This is a systemic professional failing. As an (applied) ML researcher, the overwhelming majority of your time will be spent in front of a screen, staring at code. And yet most of you (yes, you) would not pass muster as a junior developer.
So, how to improve? First of all, never accept the kludge.
You’ve messed up your Git repo? Figure out the commands to fix it… don’t just delete it and clone from the remote. ( https://xkcd.com/1597 )
You’ve written messy code? Assuming you’re using Python: learn PEP8, pre-commit, Black, flake8, isort. (Or ruff if you’re ahead-of-the-curve.) Feel free to steal the configs from one of my repositories .
Your code is too slow? Learn a more performant language (C++, Rust, Triton) and write things there.
Focus on writing clean code, based around orthogonal abstractions. When the code starts getting messy – and it will – be willing to refactor your code into something more legible. Avoid both spaghetti code and ravioli code.
And returning to the overall theme:
Learn Python to an advanced enough level that you know what descriptors, weak references, and metaclasses are. Learn what closures are.
Learn how to build your own Python package and push it to PyPI.
Learn both PyTorch and JAX. When the documentation is inadequate, look at their source code.
Optional: reimplement JAX core transforms from scratch .
Learn some object oriented design patterns. At least as far as dependency inversion and factories.
Learn some C/C++. Pass-by-reference vs pass-by-copy. Pointers.
Write some bindings for using these from Python. (In ML, this is easiest using PyTorch+LibTorch+pybind11.)
Learn some Julia. Understand why multiple dispatch is so cool, and how this helps build numerical programs. Write some macros and learn what is meant by homoiconicity.
Learn some Haskell. Learn functional programming. Learn some type theory. (Learn the difference between a sum type and a union type.) Learn what is meant by monads. Learn what is meant by referential transparency. Optional: look up Koka and learn what is meant by algebraic effects.
Optional: look up Idris or Liquid Haskell and learn what is meant by dependent types.
Learn some Common Lisp or Scheme. Understand why its code is the same as its abstract syntax tree (AST). Write some macros and really understand homoiconicity.
What is meant by generic programming? What is meant by variadic generics? When are these helpful? ( Cough cough .)
Learn big-O notation for computational complexity. Learn how a hash map is implemented. Look up how a Python dict is implemented. Look up the exponential memory allocation trick for continually appending to e.g. a Python list.
Know dynamic programming. (The classic example here is the Fibonacci numbers.) Learn to recognise when a problem can be solved this way. Recognise the equivalence between dynamic programming and caching (a la Python’s functools.lru_cache ).
Have a read of programming blogs. (Personally, this is how I procrastinate from more serious work.)
Learn how to collaborate on code! Typically via GitHub-style pull-request workflows. We’re not going to hire you without evidence we can work with you.
Know how to write tests. Integrate them into a CI/CD system e.g. GitHub Actions. (Once again, feel free to steal from one of my repos .)
There’s loads more I could add here: learn some compiler theory (tail call optimisation, peephole optimisation, …). Learn distributed computing. Learn different database systems. Learn a bit about how a CPU works (L1/L2/L3 caches, CPU cycles, vectorisation, branch prediction, some basic assembly, etc.). Learn other programming languages (Nim, Zig, Dex, …) Learn when to use a few mildly nontrivial data structures (heaps, btrees, ropes, …)
You don’t need to become a serious software developer. (i.e. knowing all of the above list and substantially more.) Just don’t write code that makes my eyes bleed.
In nearly every respect I’d actually recommend against the university-taught courses for much of the above list. YMMV, but these are usually pretty poor. (Perhaps because they’re taught by academics… who, as already discussed, don’t usually know what they’re doing here. E.g. C++ courses that taught the new and delete operators as good practice…) Try the internet instead.
I recommend reading programming forums, YouTube videos from programming conferences,

[truncated]
