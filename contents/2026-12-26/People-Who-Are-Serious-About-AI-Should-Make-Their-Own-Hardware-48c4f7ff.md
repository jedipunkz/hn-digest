---
source: "https://sahin.io/blog/people-who-are-really-serious-about-ai-should-make-their-own-hardware"
hn_url: "https://news.ycombinator.com/item?id=51057211"
title: "People Who Are Serious About AI Should Make Their Own Hardware"
article_title: "People Who Are Really Serious About AI Should Make Their Own Hardware — Sahin Boydas"
image: "https://sahin.io/images/articles/people-who-are-really-serious-about-ai-should-make-their-own-hardware.jpg"
author: "sahin"
captured_at: "2026-12-26T04:50:04Z"
capture_tool: "hn-digest"
hn_id: 51057211
score: 2
comments: 0
posted_at: "2026-12-26T03:56:00Z"
tags:
  - hacker-news
---

# People Who Are Serious About AI Should Make Their Own Hardware

- HN: [51057211](https://news.ycombinator.com/item?id=51057211)
- Source: [sahin.io](https://sahin.io/blog/people-who-are-really-serious-about-ai-should-make-their-own-hardware)
- Score: 2
- Comments: 0
- Posted: 2026-12-26T03:56:00Z

## Translation

Title: People Who Are Serious About AI Should Make Their Own Hardware
Article title: People Who Are Really Serious About AI Should Make Their Own Hardware — Sahin Boydas
Description: Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.

Article text:
People Who Are Really Serious About AI Should Make Their Own Hardware — Sahin Boydas
Skip to main content Sahin Boydas follow @sahin View Prompt Theme: ✦ Motion Random theme Select theme Navigation Overview About Startups Angel Investments Book Communities Press Coverage YouTube Social Media Spirituality Resources Infographic + more @sahin Home Resources AI Hardware and Infrastructure People Who Are Really Serious About AI Should Make Their Own Hardware Back to all articles AI Hardware and Infrastructure Opinion People Who Are Really Serious About AI Should Make Their Own Hardware
Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.
By Sahin Boydas · #1 Most Active Angel Investor in 2024, per Lenny's Newsletter
Published Dec 15, 2026 12 min read 2,387 words Share ai-hardware custom-chips vertical-integration apple google amazon openai anthropic From experience Table of Contents ( 9 sections) "People who are really serious about software should make their own hardware."
Alan Kay, 1982, quoted by Steve Jobs at the iPhone launch in 2007
Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.
Alan Kay said it about software in 1982. Steve Jobs repeated it on stage when he introduced the iPhone. In AI, it's truer than ever. The most serious AI companies no longer want to buy someone else's chips.
I see three steps on this ladder:
Own the cloud and the model on top of it.
Own the factory that makes the chips.
Apple, Google, Amazon, and Musk are climbing it step by step. OpenAI and Anthropic mostly rent their way up. That's the gap this piece is about.
Step one: design your own chip. Apple's eight-year breakup with its suppliers
Over eight quiet years, Apple replaced supplier after supplier with chips of its own design:
2017: Apple told Imagination it would design its own iPhone graphics. Imagination's shares fell more than 60% that day, and Apple's royalties were about half of Imagination's revenue ( BBC ).
2020: The M1 became Apple's first chip designed specifically for the Mac ( Apple ), replacing Intel.
2025: The C1 became "the first cellular modem designed by Apple," in the iPhone 16e ( Apple ).
2025: The N1 took over Bluetooth, Wi-Fi, and Thread radios that Broadcom chips used to handle ( 9to5Mac ).
There's an honest caveat. Qualcomm still makes the modem in the iPhone 17, 17 Pro, and 17 Pro Max ( 9to5Mac ). And Apple doesn't manufacture these chips. It designs them, and a foundry like TSMC makes them.
Most people read this as a supply-chain story. I read it as a power story: when your biggest customer makes the part you sell, your leverage disappears. Apple climbed step one and stayed there. It designs chips, but it doesn't rent out cloud compute or run a fab. Google and Amazon climbed higher.
Google: its own chips, its own cloud, its own models
Google got into custom silicon early, and it trains its own Gemini models on its own chips. In 2016, it revealed the Tensor Processing Unit, a chip built for deep neural networks ( WIRED ). Google later said the first TPU delivered 15 to 30 times higher performance and 30 to 80 times higher performance per watt than contemporary CPUs and GPUs ( Google Cloud ).
In phones, Google dropped Qualcomm's Snapdragon for its own Tensor chip in the Pixel 6 in 2021 ( Google , Engadget ).
Here's the twist. Google didn't fully own either chip. Google works with Broadcom on its TPUs, and Broadcom is set to keep developing them with Google until 2031 ( DCD ). Broadcom is the same supplier Apple is pushing out of the iPhone. And according to Engadget, Tensor spent its first four generations as a heavily reworked Samsung Exynos design. Google only moved to a chip of its own base design with Tensor G5, made by TSMC.
So Google's "in-house" was really "in-house with a partner." That's a bet, not a weakness: own what differentiates you, let specialists handle the rest.
Then Google climbed the second step. It runs its own cloud, trains its own models, and is turning its internal chip into a product. In November 2026, Oracle Cloud was reported to become the first rival hyperscaler to offer TPUs, starting in 2027, and Alphabet named TPU system sales a meaningful revenue contributor ( RCR Tech ). Apple replaces suppliers. Google is becoming one.
Step two: own the cloud and the model. Amazon
Amazon bought its way in. It acquired Annapurna Labs, an Israeli chip startup, in January 2015 ( Wikipedia ). That team now builds Amazon's Nitro, Graviton, and Trainium chips.
Amazon's first target was itself: Nitro chips took over networking and storage inside AWS servers. Then Graviton went after Intel and AMD, and Trainium and Inferentia went after Nvidia in AI.
What makes Amazon different is that it sells the result. In its Q4 2025 results, Amazon said Trainium and Graviton had a combined annual revenue run rate of over $10 billion. Graviton was used by over 90% of the top 1,000 AWS customers. Trainium2 powers Project Rainier, with more than 500,000 Trainium2 chips ( Amazon ).
The bigger picture: AWS brought in $128.7 billion of Amazon's $716.9 billion in 2025 sales, but $45.6 billion of its $80.0 billion in operating income (same source). Custom chips make Amazon's most profitable business cheaper to run.
Now Amazon has its own model too. On December 1, 2026, it released Amazon Ergo, an open-weights model for coding and AI agents. It runs on Amazon Bedrock, served on AWS Trainium3. Amazon says Ergo's speed comes from "co-designing the model, hardware, and software" ( Amazon ). That's the Alan Kay line, updated for AI.
Amazon owns the chip design, the cloud, and now a model. It rents that stack to others, including Anthropic.
Step three: the factory. Tesla and Elon Musk
Tesla dropped Nvidia for its own self-driving computer back in 2019 ( Bloomberg ).
The road has been bumpy. In August 2025, Tesla disbanded the team behind Dojo, its in-house AI training supercomputer. Musk called Dojo 2 "an evolutionary dead end." Tesla shifted focus to its AI5 and AI6 chips, manufactured by TSMC and Samsung respectively ( TechCrunch ).
Then Tesla went further than Apple ever has. In August 2026, Tesla and SpaceX said they would build "Terafab," an advanced chip factory in Grimes County, Texas, with an initial investment of $16.8 billion ( TechCrunch ). Apple designs chips and lets TSMC make them. Tesla wants to design them and make them.
And the chips are only part of the plan. Musk's companies also train their own AI models: Tesla's self-driving software, and xAI's Grok ( xAI ).
Apple owns the design. Google owns the design and the models but leans on Broadcom and TSMC. Amazon owns the design, the cloud, and now a model, Ergo. Musk wants all of it, including the factory.
That's the boldest and riskiest version of vertical integration. It still has to be proven. But if it works, nobody else will own as much of the stack.
The renters: OpenAI and Anthropic
Now look at the two labs most people associate with AI. Both build world-class models. Neither owns the hardware those models run on.
OpenAI runs on other companies' machines. Stargate, announced in January 2025, is a $500 billion AI infrastructure project with SoftBank, Oracle, Microsoft, and Nvidia among its partners ( OpenAI ). In 2025 alone, OpenAI lined up at least 10 gigawatts of Nvidia systems ( Nvidia ), 6 gigawatts of AMD GPUs ( OpenAI ), a reported $300 billion cloud deal with Oracle ( NYT ), and CoreWeave contracts worth up to $22.4 billion ( Bloomberg ). Microsoft remains its primary cloud partner ( Microsoft ).
To be fair, OpenAI has started climbing. In October 2025, it announced a partnership with Broadcom to deploy 10 gigawatts of custom AI accelerators, with deployment expected to start in the second half of 2026 ( The Verge ). In June 2026, it unveiled Jalapeño, its first custom inference chip, designed with Broadcom, with initial deployment planned by the end of 2026 ( OpenAI ). In October 2026, OpenAI's hardware VP said having Jalapeño in production in the first half of 2027 was a stretch goal, and that Nvidia would remain part of OpenAI's fleet ( NeoTeo ). In December, OpenAI's CFO reportedly said chips will be a top investment for 2027 ( Crypto Briefing ).
So OpenAI isn't ignoring hardware. But it's late: Google announced its TPU in 2016, and OpenAI's first chip came in 2026. It's partner-built, with Broadcom doing the silicon implementation. And it's inference only, so training still leans on Nvidia ( TechCrunch ). That's step one, a decade after the leaders.
Anthropic is even more of a renter, by design. It describes its compute strategy as using three chip platforms: Google's TPUs, Amazon's Trainium, and Nvidia's GPUs ( Anthropic ). In October 2025, it expanded its Google Cloud TPU use to up to one million TPUs (same source). In April 2026, it committed more than $100 billion over ten years to AWS, securing up to 5 gigawatts, and said it uses over one million Trainium2 chips to train and serve Claude ( Anthropic ). In November 2025, it committed $30 billion to Microsoft Azure and up to one gigawatt of Nvidia capacity ( Microsoft ).
Anthropic is starting too. In August 2026, it confirmed it is building a team to design its own custom chips ( TechCrunch ), reportedly about 15 people ( Dealroom ). A chip team is not a chip.
Here's the risk. OpenAI and Anthropic rent from companies that compete with them. Google sells TPUs and builds Gemini. Amazon sells Trainium and now has Ergo. When compute is scarce, the landlord sets the terms. Renting is faster. Owning is leverage.
The counterargument is real. Custom chips cost billions and take years, and renting let both labs focus on models and scale fast. Anthropic's three-platform mix also gives it bargaining power. But bargaining power is not the same as owning the stack.
How they compare on the ladder
The lesson isn't "own everything on day one." It's climb the ladder in order.
Start with the part that makes you different. Apple designs its own chips because the chip is the product. Google kept partners for years and still shipped TPUs that changed its cost structure.
Then own the layer your customers touch. Amazon and Google built chips to save money, then sold access to them, and Amazon now runs its own model on them. That's step two.
Don't confuse designing with manufacturing. Apple designs. TSMC makes. Owning the factory is step three, a separate and much bigger bet. Musk is the one testing it.
If you rent, know who your landlord is. OpenAI and Anthropic depend on suppliers that build competing models. Dependence cuts both ways: Imagination got about half its revenue from Apple, and when Apple left, its stock fell more than 60% in a day.
Transitions are slower than headlines. Eight years in, Qualcomm still powers the modems in Apple's flagship iPhones. OpenAI's first chip is still working toward production. Climbing takes time, which is why starting late matters.
The serious companies are climbing, one step at a time.
People who are really serious about AI should make their own hardware. Apple, Google, Amazon, and Musk already are. OpenAI and Anthropic are only beginning to.
Alan Kay quote: Alan Kay, 1982; quoted by Steve Jobs at the iPhone launch keynote, Macworld 2007
BBC, Imagination shares plunge after Apple ends contract: https://www.bbc.com/news/business-39476898
Apple, M1 (Nov 10, 2020): https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/
Apple, iPhone 16e and C1 (Feb 2025): https://www.apple.com/newsroom/2025/02/apple-debuts-iphone-16e-a-powerful-new-member-of-the-iphone-16-family/
9to5Mac, N1 chip (Sep 9, 2025): https://9to5mac.com/2025/09/09/apple-iphone-17-bluetooth-wifi/
9to5Mac, why iPhone 17 Pro doesn't have C1X (Sep 24, 2025): https://9to5mac.com/2025/09/24/why-iphone-17-pro-doesnt-have-apples-new-c1x-modem/
WIRED, Google TPU (May 18, 2016): https://www.wired.com/2016/05/google-tpu-custom-chips/
Google Cloud, in-depth look at first

[truncated]

## Original Extract

Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.

People Who Are Really Serious About AI Should Make Their Own Hardware — Sahin Boydas
Skip to main content Sahin Boydas follow @sahin View Prompt Theme: ✦ Motion Random theme Select theme Navigation Overview About Startups Angel Investments Book Communities Press Coverage YouTube Social Media Spirituality Resources Infographic + more @sahin Home Resources AI Hardware and Infrastructure People Who Are Really Serious About AI Should Make Their Own Hardware Back to all articles AI Hardware and Infrastructure Opinion People Who Are Really Serious About AI Should Make Their Own Hardware
Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.
By Sahin Boydas · #1 Most Active Angel Investor in 2024, per Lenny's Newsletter
Published Dec 15, 2026 12 min read 2,387 words Share ai-hardware custom-chips vertical-integration apple google amazon openai anthropic From experience Table of Contents ( 9 sections) "People who are really serious about software should make their own hardware."
Alan Kay, 1982, quoted by Steve Jobs at the iPhone launch in 2007
Apple, Google, Amazon, and Elon Musk are all reaching the same conclusion: in AI, the chip is the strategy.
Alan Kay said it about software in 1982. Steve Jobs repeated it on stage when he introduced the iPhone. In AI, it's truer than ever. The most serious AI companies no longer want to buy someone else's chips.
I see three steps on this ladder:
Own the cloud and the model on top of it.
Own the factory that makes the chips.
Apple, Google, Amazon, and Musk are climbing it step by step. OpenAI and Anthropic mostly rent their way up. That's the gap this piece is about.
Step one: design your own chip. Apple's eight-year breakup with its suppliers
Over eight quiet years, Apple replaced supplier after supplier with chips of its own design:
2017: Apple told Imagination it would design its own iPhone graphics. Imagination's shares fell more than 60% that day, and Apple's royalties were about half of Imagination's revenue ( BBC ).
2020: The M1 became Apple's first chip designed specifically for the Mac ( Apple ), replacing Intel.
2025: The C1 became "the first cellular modem designed by Apple," in the iPhone 16e ( Apple ).
2025: The N1 took over Bluetooth, Wi-Fi, and Thread radios that Broadcom chips used to handle ( 9to5Mac ).
There's an honest caveat. Qualcomm still makes the modem in the iPhone 17, 17 Pro, and 17 Pro Max ( 9to5Mac ). And Apple doesn't manufacture these chips. It designs them, and a foundry like TSMC makes them.
Most people read this as a supply-chain story. I read it as a power story: when your biggest customer makes the part you sell, your leverage disappears. Apple climbed step one and stayed there. It designs chips, but it doesn't rent out cloud compute or run a fab. Google and Amazon climbed higher.
Google: its own chips, its own cloud, its own models
Google got into custom silicon early, and it trains its own Gemini models on its own chips. In 2016, it revealed the Tensor Processing Unit, a chip built for deep neural networks ( WIRED ). Google later said the first TPU delivered 15 to 30 times higher performance and 30 to 80 times higher performance per watt than contemporary CPUs and GPUs ( Google Cloud ).
In phones, Google dropped Qualcomm's Snapdragon for its own Tensor chip in the Pixel 6 in 2021 ( Google , Engadget ).
Here's the twist. Google didn't fully own either chip. Google works with Broadcom on its TPUs, and Broadcom is set to keep developing them with Google until 2031 ( DCD ). Broadcom is the same supplier Apple is pushing out of the iPhone. And according to Engadget, Tensor spent its first four generations as a heavily reworked Samsung Exynos design. Google only moved to a chip of its own base design with Tensor G5, made by TSMC.
So Google's "in-house" was really "in-house with a partner." That's a bet, not a weakness: own what differentiates you, let specialists handle the rest.
Then Google climbed the second step. It runs its own cloud, trains its own models, and is turning its internal chip into a product. In November 2026, Oracle Cloud was reported to become the first rival hyperscaler to offer TPUs, starting in 2027, and Alphabet named TPU system sales a meaningful revenue contributor ( RCR Tech ). Apple replaces suppliers. Google is becoming one.
Step two: own the cloud and the model. Amazon
Amazon bought its way in. It acquired Annapurna Labs, an Israeli chip startup, in January 2015 ( Wikipedia ). That team now builds Amazon's Nitro, Graviton, and Trainium chips.
Amazon's first target was itself: Nitro chips took over networking and storage inside AWS servers. Then Graviton went after Intel and AMD, and Trainium and Inferentia went after Nvidia in AI.
What makes Amazon different is that it sells the result. In its Q4 2025 results, Amazon said Trainium and Graviton had a combined annual revenue run rate of over $10 billion. Graviton was used by over 90% of the top 1,000 AWS customers. Trainium2 powers Project Rainier, with more than 500,000 Trainium2 chips ( Amazon ).
The bigger picture: AWS brought in $128.7 billion of Amazon's $716.9 billion in 2025 sales, but $45.6 billion of its $80.0 billion in operating income (same source). Custom chips make Amazon's most profitable business cheaper to run.
Now Amazon has its own model too. On December 1, 2026, it released Amazon Ergo, an open-weights model for coding and AI agents. It runs on Amazon Bedrock, served on AWS Trainium3. Amazon says Ergo's speed comes from "co-designing the model, hardware, and software" ( Amazon ). That's the Alan Kay line, updated for AI.
Amazon owns the chip design, the cloud, and now a model. It rents that stack to others, including Anthropic.
Step three: the factory. Tesla and Elon Musk
Tesla dropped Nvidia for its own self-driving computer back in 2019 ( Bloomberg ).
The road has been bumpy. In August 2025, Tesla disbanded the team behind Dojo, its in-house AI training supercomputer. Musk called Dojo 2 "an evolutionary dead end." Tesla shifted focus to its AI5 and AI6 chips, manufactured by TSMC and Samsung respectively ( TechCrunch ).
Then Tesla went further than Apple ever has. In August 2026, Tesla and SpaceX said they would build "Terafab," an advanced chip factory in Grimes County, Texas, with an initial investment of $16.8 billion ( TechCrunch ). Apple designs chips and lets TSMC make them. Tesla wants to design them and make them.
And the chips are only part of the plan. Musk's companies also train their own AI models: Tesla's self-driving software, and xAI's Grok ( xAI ).
Apple owns the design. Google owns the design and the models but leans on Broadcom and TSMC. Amazon owns the design, the cloud, and now a model, Ergo. Musk wants all of it, including the factory.
That's the boldest and riskiest version of vertical integration. It still has to be proven. But if it works, nobody else will own as much of the stack.
The renters: OpenAI and Anthropic
Now look at the two labs most people associate with AI. Both build world-class models. Neither owns the hardware those models run on.
OpenAI runs on other companies' machines. Stargate, announced in January 2025, is a $500 billion AI infrastructure project with SoftBank, Oracle, Microsoft, and Nvidia among its partners ( OpenAI ). In 2025 alone, OpenAI lined up at least 10 gigawatts of Nvidia systems ( Nvidia ), 6 gigawatts of AMD GPUs ( OpenAI ), a reported $300 billion cloud deal with Oracle ( NYT ), and CoreWeave contracts worth up to $22.4 billion ( Bloomberg ). Microsoft remains its primary cloud partner ( Microsoft ).
To be fair, OpenAI has started climbing. In October 2025, it announced a partnership with Broadcom to deploy 10 gigawatts of custom AI accelerators, with deployment expected to start in the second half of 2026 ( The Verge ). In June 2026, it unveiled Jalapeño, its first custom inference chip, designed with Broadcom, with initial deployment planned by the end of 2026 ( OpenAI ). In October 2026, OpenAI's hardware VP said having Jalapeño in production in the first half of 2027 was a stretch goal, and that Nvidia would remain part of OpenAI's fleet ( NeoTeo ). In December, OpenAI's CFO reportedly said chips will be a top investment for 2027 ( Crypto Briefing ).
So OpenAI isn't ignoring hardware. But it's late: Google announced its TPU in 2016, and OpenAI's first chip came in 2026. It's partner-built, with Broadcom doing the silicon implementation. And it's inference only, so training still leans on Nvidia ( TechCrunch ). That's step one, a decade after the leaders.
Anthropic is even more of a renter, by design. It describes its compute strategy as using three chip platforms: Google's TPUs, Amazon's Trainium, and Nvidia's GPUs ( Anthropic ). In October 2025, it expanded its Google Cloud TPU use to up to one million TPUs (same source). In April 2026, it committed more than $100 billion over ten years to AWS, securing up to 5 gigawatts, and said it uses over one million Trainium2 chips to train and serve Claude ( Anthropic ). In November 2025, it committed $30 billion to Microsoft Azure and up to one gigawatt of Nvidia capacity ( Microsoft ).
Anthropic is starting too. In August 2026, it confirmed it is building a team to design its own custom chips ( TechCrunch ), reportedly about 15 people ( Dealroom ). A chip team is not a chip.
Here's the risk. OpenAI and Anthropic rent from companies that compete with them. Google sells TPUs and builds Gemini. Amazon sells Trainium and now has Ergo. When compute is scarce, the landlord sets the terms. Renting is faster. Owning is leverage.
The counterargument is real. Custom chips cost billions and take years, and renting let both labs focus on models and scale fast. Anthropic's three-platform mix also gives it bargaining power. But bargaining power is not the same as owning the stack.
How they compare on the ladder
The lesson isn't "own everything on day one." It's climb the ladder in order.
Start with the part that makes you different. Apple designs its own chips because the chip is the product. Google kept partners for years and still shipped TPUs that changed its cost structure.
Then own the layer your customers touch. Amazon and Google built chips to save money, then sold access to them, and Amazon now runs its own model on them. That's step two.
Don't confuse designing with manufacturing. Apple designs. TSMC makes. Owning the factory is step three, a separate and much bigger bet. Musk is the one testing it.
If you rent, know who your landlord is. OpenAI and Anthropic depend on suppliers that build competing models. Dependence cuts both ways: Imagination got about half its revenue from Apple, and when Apple left, its stock fell more than 60% in a day.
Transitions are slower than headlines. Eight years in, Qualcomm still powers the modems in Apple's flagship iPhones. OpenAI's first chip is still working toward production. Climbing takes time, which is why starting late matters.
The serious companies are climbing, one step at a time.
People who are really serious about AI should make their own hardware. Apple, Google, Amazon, and Musk already are. OpenAI and Anthropic are only beginning to.
Alan Kay quote: Alan Kay, 1982; quoted by Steve Jobs at the iPhone launch keynote, Macworld 2007
BBC, Imagination shares plunge after Apple ends contract: https://www.bbc.com/news/business-39476898
Apple, M1 (Nov 10, 2020): https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/
Apple, iPhone 16e and C1 (Feb 2025): https://www.apple.com/newsroom/2025/02/apple-debuts-iphone-16e-a-powerful-new-member-of-the-iphone-16-family/
9to5Mac, N1 chip (Sep 9, 2025): https://9to5mac.com/2025/09/09/apple-iphone-17-bluetooth-wifi/
9to5Mac, why iPhone 17 Pro doesn't have C1X (Sep 24, 2025): https://9to5mac.com/2025/09/24/why-iphone-17-pro-doesnt-have-apples-new-c1x-modem/
WIRED, Google TPU (May 18, 2016): https://www.wired.com/2016/05/google-tpu-custom-chips/
Google Cloud, in-depth look at first

[truncated]
