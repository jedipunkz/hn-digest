---
source: "https://defensesindepth.bio/ai-agents-come-for-biology/"
hn_url: "https://news.ycombinator.com/item?id=51021632"
title: "AI Agents Come for Biology?"
article_title: "AI agents come for biology? — Defenses in Depth"
image: "https://defensesindepth.bio/assets/img/08-social-preview.png"
author: "goatley"
captured_at: "2026-12-23T12:08:07Z"
capture_tool: "hn-digest"
hn_id: 51021632
score: 3
comments: 0
posted_at: "2026-12-23T11:38:49Z"
tags:
  - hacker-news
---

# AI Agents Come for Biology?

- HN: [51021632](https://news.ycombinator.com/item?id=51021632)
- Source: [defensesindepth.bio](https://defensesindepth.bio/ai-agents-come-for-biology/)
- Score: 3
- Comments: 0
- Posted: 2026-12-23T11:38:49Z

## Translation

Title: AI Agents Come for Biology?
Article title: AI agents come for biology? — Defenses in Depth
Description: A blog focused on protecting humanity against biological threats and exploring the offense/defense balance of the physical world.

Article text:
Defenses in Depth
Posts
About
Subscribe
AI agents come for biology?
Damon Binder ·
22 December 2026 · 13 min read
In previous posts we looked at how AI has changed mathematics. Most stunningly, AI systems have now solved more than forty of the top hundred open problems in math, where normally you might expect about one to be solved each year. But just as crazy is the extent to which mathematicians now work with AI on regular math, with preprints now posted at almost three times the rate of 2023.
The rapid progress in mathematics was largely unanticipated a year ago. With the benefit of hindsight, people now like to say that math accelerated because, unlike other disciplines, it doesn’t require data. I think this is a touch naive. It’s true that if AIs were teleported back to the year 1500, their ability to make progress would be slowed by the difficulties in acquiring data around the world. But in the Year of Our Lord 2026, vast treasure troves of data exist, largely due to the painstaking work of millions of scientists over the past century.
The instructions needed to build an organism are recorded in its genome, running from about a kilobyte of data for the smallest viruses to about a gigabyte for humans, and there are millions of species. Biologists have spent the last several decades gathering an ever increasing mountain of data, with the public archives now holding over 75 petabytes of sequence data, doubling about every two and a half years.
The population of biologists has not kept pace. But as AIs have become increasingly capable, they can now analyze this data at a scale no humans can. In this post we look at Claude Conjectures , 1 a recently announced catalog of claims discovered by autonomous AI agents in much the same way as many of the open math problems were solved, and ask how impressive these discoveries are.
What are the conjectures about?
On December 17th, Anthropic released a set of 270 “ Claude Conjectures ”. Each of these is a claim about something unusual or new that has been discovered by looking at existing biological data, mostly genomic data. Here are four randomly selected examples:
Some uncultured DNA viruses may organize long stretches of their genomes in 7-bp steps
Tetraneura aphids carry chromosomal cassettes whose RNA may enter the root cells of foxtail millet
A circularly permuted group II ribozyme may trans-splice itself onto RNAs of its Thermus host
Some Patescibacteria may replicate their chromosomes with a family A DNA polymerase instead of DnaE
These are fairly representative. Most conjectures are about a specific piece of molecular machinery, whether a gene or family of genes, a set of genes that work together as a pathway, or a genetic element such as a transposon. That is true of the last three examples above and of 193 of the 270 overall. 2 What is claimed about it usually fits into one of a few stylized stories:
The remaining 77 conjectures mostly describe a process, such as how RNA is edited or how the genetic code is read, that runs differently in some organism, without identifying the machinery responsible.
Most conjectures are about a specific molecule in a specific species or group of species. There are millions of species, and some are more important than others. There are species that we care about because of their importance to medicine (e.g. humans, mice, and brewer’s yeast), to agriculture (e.g. rice, pigs, and brewer’s yeast), to industry (e.g. E. coli , Aspergillus , and brewer’s yeast), or simply because they bring us joy (e.g. dogs, octopuses, and brewer’s yeast).
If we use the number of papers about a species as a proxy for its importance, most of these claims concern less well-studied ones:
Out of the 224 conjectures concerning a specific organism or group of organisms, nine are about humans. Only seven other organisms featured—mice, E. coli , peanuts, Toxoplasma , Bacteroides , Bifidobacterium , and Agrobacterium —are cited in more than ten thousand papers. Sadly, brewer’s yeast does not appear. By comparison, 87 of the conjectures are about organisms that have never been named and are known only from genomic sequences.
Are the conjectures new and correct?
We begin with novelty, because it is easier to test. AI agents are very good at searching the literature, so we should expect Anthropic to have found almost every earlier version of a conjecture. They report four, all in a GitHub repository of reports by Claude agents posted in November.
I ran independent searches with GPT-6.2 Astra, and also used Grok to search Twitter for posts claiming that a conjecture was not new. These found only one more, database annotations that anticipated conjecture 36 . 3 The vast majority of the conjectures are almost certainly new, and I would guess that none has been demonstrated beyond reasonable doubt in a peer-reviewed article.
Correctness is much harder to ascertain. Unlike in math, you cannot simply write the conjectures up in Lean and formally verify them. How much further evidence a conjecture needs varies, so I had Opus sort them by the main evidence needed to settle each. Here is the rough division:
While a handful of the conjectures are almost certainly correct, and perhaps a few dozen more could be resolved by experts examining the data in detail, the vast majority will require either more data or experiments.
Little testing has been reported so far. Anthropic says it has preliminary lab evidence supporting four of the conjectures, and the catalog marks another 18 as being tested, nine of them by Anthropic and the rest by outside labs. We do not know whether they have found evidence against any. There have been some attempts to audit the conjectures automatically, such as this scorecard , but these rely on AI agents themselves, and it is hard to know how far to trust them. 4
I expect the vast majority of the patterns Claude has found to be real, although I would not be surprised if its interpretation is mistaken in a substantial minority of cases. Even these are not necessarily useless false positives, since some may turn out to have a richer and more interesting explanation than the one Claude proposed. In the rest of this post, we’ll nevertheless take each conjecture at face value as true and examine how much it would matter if it were.
There are countless genes, proteins, and species in the world, far more than humans could ever study in detail. Should we care about these claims?
As we have already seen, most are not about species of conventional importance to medicine, agriculture, or industry. But much of biotechnology is built from parts borrowed from nature, and these parts come just as easily from obscure organisms as from beloved ones. The enzyme behind PCR, for example, came from a hot-spring bacterium, and CRISPR gene editing came from a bacterial immune system.
With the help of Claude, we picked out those conjectures describing molecules of a kind that have previously been made into tools. These cover 27 percent of the catalog:
Of course, the discovery of something new does not guarantee that it will be useful. Among the most interesting cases are those where an entirely new family of molecule has been found doing something that interests engineers:
In total, I count 18 of the conjectures as being of this form. For five of the six classes they claim more new families than have been found in the previous decade, and in three classes the claims would more than double the number known. Across the historic families, the track record of adaptation into lab tools has also been high, with 19 of the 45 subsequently put to use. 5
The remaining 56 concern families already known, doing something they were not known to do. Claude thought the only one truly unprecedented was conjecture 174, an enzyme that would modify G to C in messenger RNA, which RNA editors cannot do. The abilities described are nonetheless plausibly useful in the laboratory, such as inserting a gene at a chosen site, appending a sequence onto a cellular RNA, or aiming meiotic crossovers. Laboratories can mostly do these things already, though only in particular organisms or at low efficiency, so a natural version that worked better would be worth having.
Biologists also care about the weird and exceptional for their own sake. Partly this is because it is, frankly, cool to discover that bacteria living in a cat’s mouth may keep fragments of the cat’s own DNA in their immune memory. Dinner party guests and grant reviewers are not always so easily impressed. For them, a more respectable explanation may be given: life, for all its diversity, runs on nearly the same core machinery everywhere, and the exceptions show which of its rules are necessary and which are accidents of history.
Many conjectures in the catalog claim an exception to a rule of this sort. To see how unusual these claims are, we group them by the rule they break and compare them with the number of exceptions already known:
In total the table covers 54 of the conjectures, which between them claim 61 new exceptions. By comparison, 93 exceptions of the same kinds were published over the past decade, 40 of them variant genetic codes. Finding new exceptions is not that surprising in itself, but assuming they hold up, the number in the catalog is still impressive when compared to the historical discovery rate:
The most interesting are the three kinds of exception that had never been seen before. In all known life, proteins are normally started by one dedicated tRNA, matched to the codon AUG. One conjecture claims that some gut phages carry a second, matched to AGG. Two others claim that a fungal pathogen secretes an enzyme that rewrites its host’s messenger RNA, in a plant in one case and an insect in the other. A fourth claims that a marine relative of the trypanosomes builds some of its messages from pieces of guide RNA, with no gene for them in its DNA.
Other conjectures are interesting because, if true, they would break a record previously reported in the literature:
RNA genomes are thought to be limited in size by how accurately they can be copied, so one ten times the previous record is quite surprising. A virus with hundreds of genome segments would also be surprising, since each extra segment is thought to make it less likely that a cell receives the full set, and hundreds of segments is far beyond the previous record of 16. The other three are substantially less interesting, as there was no particular reason to think they were close to extremal.
The tools and exceptions above account for 122 of the conjectures. To rank all 270, I had Claude Opus do pairwise judgments. Each conjecture was rewritten as a short statement of fact, and Opus was shown two at a time and asked which was the more important discovery, assuming both were true. The results were combined into Elo ratings on the standard chess scale, with the median conjecture set to 1500.
The top-ranked conjecture is unusual in that it is not based on genomic data. It claims that an ordinary MRI scan can pick up the brain’s electrical activity directly during deep sleep, where functional MRI normally sees activity only through changes in blood flow. Researchers have tried for decades to detect this effect in people, with conflicting results. The claim drew criticism (in my opinion, of mixed fairness 6 ) from an fMRI researcher, and Anthropic has since added further tests in response.
The fourth conjecture is also one we have not seen before. It claims that X11, an uncultured lineage from coastal mud, is more closely related to eukaryotes than the Asgard archaea, which are currently believed to be their closest relatives. This would be of substantial scientific interest if true, as it could shed light on the origin of eukaryotes. An independent automated audit argued that the sequence placing X11 there is an assembly artifact, a hybrid of an archaeon and an amoeba. However, because Anthropic has not released its own sequence, th

[truncated]

## Original Extract

A blog focused on protecting humanity against biological threats and exploring the offense/defense balance of the physical world.

Defenses in Depth
Posts
About
Subscribe
AI agents come for biology?
Damon Binder ·
22 December 2026 · 13 min read
In previous posts we looked at how AI has changed mathematics. Most stunningly, AI systems have now solved more than forty of the top hundred open problems in math, where normally you might expect about one to be solved each year. But just as crazy is the extent to which mathematicians now work with AI on regular math, with preprints now posted at almost three times the rate of 2023.
The rapid progress in mathematics was largely unanticipated a year ago. With the benefit of hindsight, people now like to say that math accelerated because, unlike other disciplines, it doesn’t require data. I think this is a touch naive. It’s true that if AIs were teleported back to the year 1500, their ability to make progress would be slowed by the difficulties in acquiring data around the world. But in the Year of Our Lord 2026, vast treasure troves of data exist, largely due to the painstaking work of millions of scientists over the past century.
The instructions needed to build an organism are recorded in its genome, running from about a kilobyte of data for the smallest viruses to about a gigabyte for humans, and there are millions of species. Biologists have spent the last several decades gathering an ever increasing mountain of data, with the public archives now holding over 75 petabytes of sequence data, doubling about every two and a half years.
The population of biologists has not kept pace. But as AIs have become increasingly capable, they can now analyze this data at a scale no humans can. In this post we look at Claude Conjectures , 1 a recently announced catalog of claims discovered by autonomous AI agents in much the same way as many of the open math problems were solved, and ask how impressive these discoveries are.
What are the conjectures about?
On December 17th, Anthropic released a set of 270 “ Claude Conjectures ”. Each of these is a claim about something unusual or new that has been discovered by looking at existing biological data, mostly genomic data. Here are four randomly selected examples:
Some uncultured DNA viruses may organize long stretches of their genomes in 7-bp steps
Tetraneura aphids carry chromosomal cassettes whose RNA may enter the root cells of foxtail millet
A circularly permuted group II ribozyme may trans-splice itself onto RNAs of its Thermus host
Some Patescibacteria may replicate their chromosomes with a family A DNA polymerase instead of DnaE
These are fairly representative. Most conjectures are about a specific piece of molecular machinery, whether a gene or family of genes, a set of genes that work together as a pathway, or a genetic element such as a transposon. That is true of the last three examples above and of 193 of the 270 overall. 2 What is claimed about it usually fits into one of a few stylized stories:
The remaining 77 conjectures mostly describe a process, such as how RNA is edited or how the genetic code is read, that runs differently in some organism, without identifying the machinery responsible.
Most conjectures are about a specific molecule in a specific species or group of species. There are millions of species, and some are more important than others. There are species that we care about because of their importance to medicine (e.g. humans, mice, and brewer’s yeast), to agriculture (e.g. rice, pigs, and brewer’s yeast), to industry (e.g. E. coli , Aspergillus , and brewer’s yeast), or simply because they bring us joy (e.g. dogs, octopuses, and brewer’s yeast).
If we use the number of papers about a species as a proxy for its importance, most of these claims concern less well-studied ones:
Out of the 224 conjectures concerning a specific organism or group of organisms, nine are about humans. Only seven other organisms featured—mice, E. coli , peanuts, Toxoplasma , Bacteroides , Bifidobacterium , and Agrobacterium —are cited in more than ten thousand papers. Sadly, brewer’s yeast does not appear. By comparison, 87 of the conjectures are about organisms that have never been named and are known only from genomic sequences.
Are the conjectures new and correct?
We begin with novelty, because it is easier to test. AI agents are very good at searching the literature, so we should expect Anthropic to have found almost every earlier version of a conjecture. They report four, all in a GitHub repository of reports by Claude agents posted in November.
I ran independent searches with GPT-6.2 Astra, and also used Grok to search Twitter for posts claiming that a conjecture was not new. These found only one more, database annotations that anticipated conjecture 36 . 3 The vast majority of the conjectures are almost certainly new, and I would guess that none has been demonstrated beyond reasonable doubt in a peer-reviewed article.
Correctness is much harder to ascertain. Unlike in math, you cannot simply write the conjectures up in Lean and formally verify them. How much further evidence a conjecture needs varies, so I had Opus sort them by the main evidence needed to settle each. Here is the rough division:
While a handful of the conjectures are almost certainly correct, and perhaps a few dozen more could be resolved by experts examining the data in detail, the vast majority will require either more data or experiments.
Little testing has been reported so far. Anthropic says it has preliminary lab evidence supporting four of the conjectures, and the catalog marks another 18 as being tested, nine of them by Anthropic and the rest by outside labs. We do not know whether they have found evidence against any. There have been some attempts to audit the conjectures automatically, such as this scorecard , but these rely on AI agents themselves, and it is hard to know how far to trust them. 4
I expect the vast majority of the patterns Claude has found to be real, although I would not be surprised if its interpretation is mistaken in a substantial minority of cases. Even these are not necessarily useless false positives, since some may turn out to have a richer and more interesting explanation than the one Claude proposed. In the rest of this post, we’ll nevertheless take each conjecture at face value as true and examine how much it would matter if it were.
There are countless genes, proteins, and species in the world, far more than humans could ever study in detail. Should we care about these claims?
As we have already seen, most are not about species of conventional importance to medicine, agriculture, or industry. But much of biotechnology is built from parts borrowed from nature, and these parts come just as easily from obscure organisms as from beloved ones. The enzyme behind PCR, for example, came from a hot-spring bacterium, and CRISPR gene editing came from a bacterial immune system.
With the help of Claude, we picked out those conjectures describing molecules of a kind that have previously been made into tools. These cover 27 percent of the catalog:
Of course, the discovery of something new does not guarantee that it will be useful. Among the most interesting cases are those where an entirely new family of molecule has been found doing something that interests engineers:
In total, I count 18 of the conjectures as being of this form. For five of the six classes they claim more new families than have been found in the previous decade, and in three classes the claims would more than double the number known. Across the historic families, the track record of adaptation into lab tools has also been high, with 19 of the 45 subsequently put to use. 5
The remaining 56 concern families already known, doing something they were not known to do. Claude thought the only one truly unprecedented was conjecture 174, an enzyme that would modify G to C in messenger RNA, which RNA editors cannot do. The abilities described are nonetheless plausibly useful in the laboratory, such as inserting a gene at a chosen site, appending a sequence onto a cellular RNA, or aiming meiotic crossovers. Laboratories can mostly do these things already, though only in particular organisms or at low efficiency, so a natural version that worked better would be worth having.
Biologists also care about the weird and exceptional for their own sake. Partly this is because it is, frankly, cool to discover that bacteria living in a cat’s mouth may keep fragments of the cat’s own DNA in their immune memory. Dinner party guests and grant reviewers are not always so easily impressed. For them, a more respectable explanation may be given: life, for all its diversity, runs on nearly the same core machinery everywhere, and the exceptions show which of its rules are necessary and which are accidents of history.
Many conjectures in the catalog claim an exception to a rule of this sort. To see how unusual these claims are, we group them by the rule they break and compare them with the number of exceptions already known:
In total the table covers 54 of the conjectures, which between them claim 61 new exceptions. By comparison, 93 exceptions of the same kinds were published over the past decade, 40 of them variant genetic codes. Finding new exceptions is not that surprising in itself, but assuming they hold up, the number in the catalog is still impressive when compared to the historical discovery rate:
The most interesting are the three kinds of exception that had never been seen before. In all known life, proteins are normally started by one dedicated tRNA, matched to the codon AUG. One conjecture claims that some gut phages carry a second, matched to AGG. Two others claim that a fungal pathogen secretes an enzyme that rewrites its host’s messenger RNA, in a plant in one case and an insect in the other. A fourth claims that a marine relative of the trypanosomes builds some of its messages from pieces of guide RNA, with no gene for them in its DNA.
Other conjectures are interesting because, if true, they would break a record previously reported in the literature:
RNA genomes are thought to be limited in size by how accurately they can be copied, so one ten times the previous record is quite surprising. A virus with hundreds of genome segments would also be surprising, since each extra segment is thought to make it less likely that a cell receives the full set, and hundreds of segments is far beyond the previous record of 16. The other three are substantially less interesting, as there was no particular reason to think they were close to extremal.
The tools and exceptions above account for 122 of the conjectures. To rank all 270, I had Claude Opus do pairwise judgments. Each conjecture was rewritten as a short statement of fact, and Opus was shown two at a time and asked which was the more important discovery, assuming both were true. The results were combined into Elo ratings on the standard chess scale, with the median conjecture set to 1500.
The top-ranked conjecture is unusual in that it is not based on genomic data. It claims that an ordinary MRI scan can pick up the brain’s electrical activity directly during deep sleep, where functional MRI normally sees activity only through changes in blood flow. Researchers have tried for decades to detect this effect in people, with conflicting results. The claim drew criticism (in my opinion, of mixed fairness 6 ) from an fMRI researcher, and Anthropic has since added further tests in response.
The fourth conjecture is also one we have not seen before. It claims that X11, an uncultured lineage from coastal mud, is more closely related to eukaryotes than the Asgard archaea, which are currently believed to be their closest relatives. This would be of substantial scientific interest if true, as it could shed light on the origin of eukaryotes. An independent automated audit argued that the sequence placing X11 there is an assembly artifact, a hybrid of an archaeon and an amoeba. However, because Anthropic has not released its own sequence, th

[truncated]
