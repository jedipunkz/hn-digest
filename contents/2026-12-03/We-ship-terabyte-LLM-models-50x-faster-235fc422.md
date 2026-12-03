---
source: "https://www.databricks.com/blog/how-we-ship-terabyte-llm-models-50x-faster"
hn_url: "https://news.ycombinator.com/item?id=50740540"
title: "We ship terabyte LLM models 50x faster"
article_title: "How we ship terabyte LLM models 50x faster | Databricks Blog"
image: "https://www.databricks.com/sites/default/files/2026-08/databricks-og-universal.png"
author: "Jasonsf737"
captured_at: "2026-12-03T04:38:20Z"
capture_tool: "hn-digest"
hn_id: 50740540
score: 1
comments: 0
posted_at: "2026-12-03T03:56:19Z"
tags:
  - hacker-news
---

# We ship terabyte LLM models 50x faster

- HN: [50740540](https://news.ycombinator.com/item?id=50740540)
- Source: [www.databricks.com](https://www.databricks.com/blog/how-we-ship-terabyte-llm-models-50x-faster)
- Score: 1
- Comments: 0
- Posted: 2026-12-03T03:56:19Z

## Translation

Title: We ship terabyte LLM models 50x faster
Article title: How we ship terabyte LLM models 50x faster | Databricks Blog
Description: How Databricks made frontier-model upload and replication up to 50x faster by switching from HTTP/2 to HTTP/1.1 and copying files in parallel.

Article text:
How we ship terabyte LLM models 50x faster | Databricks Blog Skip to main content Login Why Databricks Discover For App Developers
Partners Partner Overview Explore the Databricks partner ecosystem
Partner Spotlight Featured partner announcements
Partner Program Explore benefits, tiers and how to become a partner
Cloud Providers Databricks on AWS, Azure and GCP
Find a Partner Discover Databricks partners for your needs
Partner Solutions Find custom industry and migration solutions
Product Databricks Data + AI Platform Platform Overview A unified platform for data, analytics and AI
Data Engineering ETL and orchestration for batch and streaming data
AI Assistant Agentic coworker for business users
Data Warehousing Serverless data warehouse for SQL analytics
Application Development Quickly build secure data and AI apps
Database Postgres for data apps and AI agents
Artificial Intelligence Build and deploy ML and GenAI applications
Governance Unified governance for all data, analytics and AI assets
Business Intelligence Intelligent analytics for real-world data
Security Open agentic SIEM built for the AI era
Customer Data Platform Agentic CDP embedded in Databricks
Sharing Open data sharing for data, analytics and AI
Integrations and Data Marketplace Open marketplace for data, analytics and AI
IDE Integrations Build on the Lakehouse in your favorite IDE
Partner Connect Discover and integrate with the Databricks ecosystem
Pricing Databricks Pricing Explore product pricing, DBUs and more
Cost Calculator Estimate your compute costs on any cloud
Open Source Open Source Technologies Learn more about the innovations behind the platform
Solutions Databricks for Industries Telecommunications
Cross Industry Solutions AI Agents
Migration & Deployment Data Migration
Solution Accelerators Explore Accelerators Move faster toward outcomes that matter
Resources Learning Training Discover curriculum tailored to your needs
Databricks Academy Sign in to the Databricks learning platform
Certification Gain recognition and differentiation
Free Edition Learn professional Data and AI tools for free
University Alliance Want to teach Databricks? See how.
Blog and Podcasts Databricks Blog Explore news, product announcements, and more
AI Blog Explore our AI research and engineering work
Data Brew Podcast Let’s talk data!
Security and Trust Security and Trust
How a model reaches production
Why it all went through one connection
How a model reaches production
Why it all went through one connection
How we ship terabyte LLM models 50x faster
How switching from a shared connection to many cut frontier-model uploads and their global replication from days to minutes.
by Tian Ouyang , James Scott and Cindy Zou
Models served by Databricks Unity Gateway are distributed by the Databricks Artifact Registry’s Model Delivery Network. Every model is uploaded once and replicated to all regions. That pipeline took hours to days, and was effectively unusable for frontier models like Kimi-K3 (1.56 TB).
Benchmarks and instrumentation ruled out network bandwidth, memory, and CPU, and pointed at a connection bottleneck: all transfers were multiplexed onto a single HTTP/2 connection, whose flow-control window capped the throughput no matter how much bandwidth was free.
Moving to parallel connections, and copying a model's files concurrently, took throughput from ~15 MB/s to ~800 MB/s. Kimi-K3 now uploads in about 32 minutes and reaches every region in about 3 hours.
Databricks Unity Gateway provides capacity for frontier LLMs such as Kimi, GLM, and Qwen, hosted on our own inference services and GPUs. We operate at a massive scale, serving more than 125T tokens per year across all our models.
To make new frontier models available on day zero, the weights have to be uploaded and replicated to all regions within a few hours of release. As models grew past a terabyte, this has become increasingly challenging: a 600 GB model took more than 12 hours to upload and up to three days to reach every region, and the 1.56 TB Kimi-K3 was effectively too large to ship.
The bottleneck was not the network. It was that our HTTP/2 client multiplexed all concurrent transfers onto a single connection, whose shared flow-control window capped throughput no matter how much bandwidth was free. We fixed it by giving each transfer its own connection and window, first by switching the client to HTTP/1.1, and by replicating a model's files in parallel. Throughput rose from about 15 MB/s to about 800 MB/s: Kimi-K3 now uploads in about 32 minutes and reaches every region in a few hours.
How a model reaches production
A model goes through three stages before it serves traffic. First, upload: the weights are copied once into a central "leader" region of the Artifact Registry. Second, replication: the registry copies the model out to every serving region. Third, runtime download: when a serving node starts, it pulls the model and loads it to begin answering requests.
We had previously invested heavily in making the runtime download fast, using our image-acceleration technology and optimized "fast puller" ( How Superhuman and Databricks built a 200K QPS inference platform together ). This post is about the first two stages, the upload and the replication.
The problem grew with the model size. Kimi-K2.7 (600 GB) took more than 12 hours to upload. Replicating it to every region took about 3 days, because these long-running cross-region transfers dropped from time to time and had to restart. Kimi-K3 (1.56 TB) was projected roughly a day to upload and a week to replicate worldwide on the old path.
Those durations limited the pace at which the Unity Gateway team could ship. A model can't serve traffic in a region until it has been uploaded and replicated there, so this pipeline sits on the critical path of every launch and every update. When it takes days and can fail partway through, ordinary work like validating a new checkpoint, shipping a fix, or rolling out a new version turns into a multi-day operation someone has to watch. At Kimi-K3's size it was effectively unusable, and because each new frontier model is larger than the last, compounding the problem with every release.
Upload ran at about 15 MB/s, far below the network bandwidth limit. Using AI agents, we benchmarked each stage of the pipeline, ran experiments, and compared the results to find the bottleneck.
We started with the cross-region network and found ample headroom. Next, we tested the object storage on the receiving end; it could accept data much faster than we were sending it. Then we checked CPU, memory, and local disk. They were all far from saturated, and upload stayed at about 15 MB/s.
The clue was that running more transfers in parallel over HTTP/2 didn't help. Throughput stayed flat at about 15 MB/s no matter how many we ran at once. So we measured throughput per connection and tried switching the client to HTTP/1.1, which unexpectedly sent throughput into the hundreds of MB/s. A single connection topped out at about 17–18 MB/s, but spreading the transfers across separate connections scaled almost linearly, past 200 MB/s. The limit wasn't the number of transfers, but that they were all sharing one connection.
Replication had its own bottleneck on top of the connection limit. Each model was replicated by a single job that copied its files one at a time, utilizing one shared connection. For Kimi-K3, over a hundred large files had to be copied sequentially. Held to the single-connection rate, and with transient errors occasionally resetting a file, this would have taken days to complete.
Why it all went through one connection
Both upload and replication used HTTP/2. HTTP/2 is designed to carry many concurrent requests over a single reused connection, which is the right choice for the many small requests a web page makes. But a single connection has one flow-control window (a limit on how much data can be in flight before the receiver acknowledges it), and over long cross-region round trips that window, not the network, sets the ceiling. So every transfer, both the pusher's parallel uploads and the replication job's file copies, ran over one connection and was capped by its window; adding more transfers added no capacity.
Once we knew the shared connection was the ceiling, the fix was simple: give each transfer its own connection instead of sharing one enforced by HTTP/2. HTTP/1.1, unlike HTTP/2, does not enforce multiplexing, so the client uses separate connections with their own flow-control windows for concurrent transfers. We switched our client to HTTP/1.1, and throughput jumped into the hundreds of MB/s.
We also implemented a worker pool for cross-region replication. Each worker copies a file independently, over its own connection, so a model's files are copied in parallel.
Larger transfer chunks, to cut per-request overhead in cloud storage
A larger server-side flow-control window, so each connection can keep more data in flight
Together, these changes raised throughput from about 15 MB/s to about 800 MB/s and removed the retries and mid-transfer failures.
The results are dramatic: upload is about 50x faster and replication about 20x, across models from hundreds of gigabytes to over a terabyte. The pipeline also became far more reliable, as the connection resets and retries that used to stretch a run out over days are gone.
1 Replication "X / Y": X for one region, Y to reach all regions (some require multiple hops).
Upload throughput was improved from about 15 MB/s to 600–800 MB/s, and replication from 18 MB/s to 340–420 MB/s. Kimi-K3 (1.56 TB), which we projected would take about a day to upload and a week to replicate everywhere, now uploads in 32 minutes and reaches all regions in about 3 hours. A new model can now be in production worldwide the same day.
HTTP/2 is excellent for what it was built for: many small, concurrent requests sharing one reused connection, as in a web page load or service-to-service RPCs. But that same default, multiplexing everything onto a single connection, is a poor fit for bulk transfer, where many very large transfers over long round trips are all throttled by that one connection's flow-control window.
AI coding agents are well-suited to performance investigations. Much of the work (running benchmarks, adding instrumentation, sweeping configurations, and evaluating bottleneck candidates) is systematic and measurement-heavy, and an agent can drive those experiments and summarize the results far faster than doing it by hand.
When product infrastructure is evolving quickly, performance is easy to overlook: a path that works rarely gets a second look. Bottlenecks end up sitting in defaults no one revisited, where the fix often turns out to be simple relative to the gain.
Even though the throughput has been significantly improved, it's still well below the network bandwidth available. The remaining ceiling is structural: an OCI registry is content-addressed (every object is identified by the digest of its bytes), so each object's bytes must pass through the registry server sequentially for it to compute that digest. The registry sits in the data path, and adding more connections can't move it out of the way. The further improvements being considered are:
Direct upload to storage. Clients write files to object storage through short-lived, checksum-locked URLs; storage verifies each file's digest and the registry records only metadata.
Cloud-native copy. For replication between regions in the same cloud, the object store can copy a file server-side rather than streaming it through our services.
We're always looking for engineers who enjoy tackling gnarly performance and distributed systems challenges. If problems like these excite you, we'd love to hear from you, please check out open roles at databricks.com/careers!
Learn more about serving models on Databricks Mosaic AI Model Serving and Unity Gateway .
Get the latest posts in your inbox
Subscribe to our b

[truncated]

## Original Extract

How Databricks made frontier-model upload and replication up to 50x faster by switching from HTTP/2 to HTTP/1.1 and copying files in parallel.

How we ship terabyte LLM models 50x faster | Databricks Blog Skip to main content Login Why Databricks Discover For App Developers
Partners Partner Overview Explore the Databricks partner ecosystem
Partner Spotlight Featured partner announcements
Partner Program Explore benefits, tiers and how to become a partner
Cloud Providers Databricks on AWS, Azure and GCP
Find a Partner Discover Databricks partners for your needs
Partner Solutions Find custom industry and migration solutions
Product Databricks Data + AI Platform Platform Overview A unified platform for data, analytics and AI
Data Engineering ETL and orchestration for batch and streaming data
AI Assistant Agentic coworker for business users
Data Warehousing Serverless data warehouse for SQL analytics
Application Development Quickly build secure data and AI apps
Database Postgres for data apps and AI agents
Artificial Intelligence Build and deploy ML and GenAI applications
Governance Unified governance for all data, analytics and AI assets
Business Intelligence Intelligent analytics for real-world data
Security Open agentic SIEM built for the AI era
Customer Data Platform Agentic CDP embedded in Databricks
Sharing Open data sharing for data, analytics and AI
Integrations and Data Marketplace Open marketplace for data, analytics and AI
IDE Integrations Build on the Lakehouse in your favorite IDE
Partner Connect Discover and integrate with the Databricks ecosystem
Pricing Databricks Pricing Explore product pricing, DBUs and more
Cost Calculator Estimate your compute costs on any cloud
Open Source Open Source Technologies Learn more about the innovations behind the platform
Solutions Databricks for Industries Telecommunications
Cross Industry Solutions AI Agents
Migration & Deployment Data Migration
Solution Accelerators Explore Accelerators Move faster toward outcomes that matter
Resources Learning Training Discover curriculum tailored to your needs
Databricks Academy Sign in to the Databricks learning platform
Certification Gain recognition and differentiation
Free Edition Learn professional Data and AI tools for free
University Alliance Want to teach Databricks? See how.
Blog and Podcasts Databricks Blog Explore news, product announcements, and more
AI Blog Explore our AI research and engineering work
Data Brew Podcast Let’s talk data!
Security and Trust Security and Trust
How a model reaches production
Why it all went through one connection
How a model reaches production
Why it all went through one connection
How we ship terabyte LLM models 50x faster
How switching from a shared connection to many cut frontier-model uploads and their global replication from days to minutes.
by Tian Ouyang , James Scott and Cindy Zou
Models served by Databricks Unity Gateway are distributed by the Databricks Artifact Registry’s Model Delivery Network. Every model is uploaded once and replicated to all regions. That pipeline took hours to days, and was effectively unusable for frontier models like Kimi-K3 (1.56 TB).
Benchmarks and instrumentation ruled out network bandwidth, memory, and CPU, and pointed at a connection bottleneck: all transfers were multiplexed onto a single HTTP/2 connection, whose flow-control window capped the throughput no matter how much bandwidth was free.
Moving to parallel connections, and copying a model's files concurrently, took throughput from ~15 MB/s to ~800 MB/s. Kimi-K3 now uploads in about 32 minutes and reaches every region in about 3 hours.
Databricks Unity Gateway provides capacity for frontier LLMs such as Kimi, GLM, and Qwen, hosted on our own inference services and GPUs. We operate at a massive scale, serving more than 125T tokens per year across all our models.
To make new frontier models available on day zero, the weights have to be uploaded and replicated to all regions within a few hours of release. As models grew past a terabyte, this has become increasingly challenging: a 600 GB model took more than 12 hours to upload and up to three days to reach every region, and the 1.56 TB Kimi-K3 was effectively too large to ship.
The bottleneck was not the network. It was that our HTTP/2 client multiplexed all concurrent transfers onto a single connection, whose shared flow-control window capped throughput no matter how much bandwidth was free. We fixed it by giving each transfer its own connection and window, first by switching the client to HTTP/1.1, and by replicating a model's files in parallel. Throughput rose from about 15 MB/s to about 800 MB/s: Kimi-K3 now uploads in about 32 minutes and reaches every region in a few hours.
How a model reaches production
A model goes through three stages before it serves traffic. First, upload: the weights are copied once into a central "leader" region of the Artifact Registry. Second, replication: the registry copies the model out to every serving region. Third, runtime download: when a serving node starts, it pulls the model and loads it to begin answering requests.
We had previously invested heavily in making the runtime download fast, using our image-acceleration technology and optimized "fast puller" ( How Superhuman and Databricks built a 200K QPS inference platform together ). This post is about the first two stages, the upload and the replication.
The problem grew with the model size. Kimi-K2.7 (600 GB) took more than 12 hours to upload. Replicating it to every region took about 3 days, because these long-running cross-region transfers dropped from time to time and had to restart. Kimi-K3 (1.56 TB) was projected roughly a day to upload and a week to replicate worldwide on the old path.
Those durations limited the pace at which the Unity Gateway team could ship. A model can't serve traffic in a region until it has been uploaded and replicated there, so this pipeline sits on the critical path of every launch and every update. When it takes days and can fail partway through, ordinary work like validating a new checkpoint, shipping a fix, or rolling out a new version turns into a multi-day operation someone has to watch. At Kimi-K3's size it was effectively unusable, and because each new frontier model is larger than the last, compounding the problem with every release.
Upload ran at about 15 MB/s, far below the network bandwidth limit. Using AI agents, we benchmarked each stage of the pipeline, ran experiments, and compared the results to find the bottleneck.
We started with the cross-region network and found ample headroom. Next, we tested the object storage on the receiving end; it could accept data much faster than we were sending it. Then we checked CPU, memory, and local disk. They were all far from saturated, and upload stayed at about 15 MB/s.
The clue was that running more transfers in parallel over HTTP/2 didn't help. Throughput stayed flat at about 15 MB/s no matter how many we ran at once. So we measured throughput per connection and tried switching the client to HTTP/1.1, which unexpectedly sent throughput into the hundreds of MB/s. A single connection topped out at about 17–18 MB/s, but spreading the transfers across separate connections scaled almost linearly, past 200 MB/s. The limit wasn't the number of transfers, but that they were all sharing one connection.
Replication had its own bottleneck on top of the connection limit. Each model was replicated by a single job that copied its files one at a time, utilizing one shared connection. For Kimi-K3, over a hundred large files had to be copied sequentially. Held to the single-connection rate, and with transient errors occasionally resetting a file, this would have taken days to complete.
Why it all went through one connection
Both upload and replication used HTTP/2. HTTP/2 is designed to carry many concurrent requests over a single reused connection, which is the right choice for the many small requests a web page makes. But a single connection has one flow-control window (a limit on how much data can be in flight before the receiver acknowledges it), and over long cross-region round trips that window, not the network, sets the ceiling. So every transfer, both the pusher's parallel uploads and the replication job's file copies, ran over one connection and was capped by its window; adding more transfers added no capacity.
Once we knew the shared connection was the ceiling, the fix was simple: give each transfer its own connection instead of sharing one enforced by HTTP/2. HTTP/1.1, unlike HTTP/2, does not enforce multiplexing, so the client uses separate connections with their own flow-control windows for concurrent transfers. We switched our client to HTTP/1.1, and throughput jumped into the hundreds of MB/s.
We also implemented a worker pool for cross-region replication. Each worker copies a file independently, over its own connection, so a model's files are copied in parallel.
Larger transfer chunks, to cut per-request overhead in cloud storage
A larger server-side flow-control window, so each connection can keep more data in flight
Together, these changes raised throughput from about 15 MB/s to about 800 MB/s and removed the retries and mid-transfer failures.
The results are dramatic: upload is about 50x faster and replication about 20x, across models from hundreds of gigabytes to over a terabyte. The pipeline also became far more reliable, as the connection resets and retries that used to stretch a run out over days are gone.
1 Replication "X / Y": X for one region, Y to reach all regions (some require multiple hops).
Upload throughput was improved from about 15 MB/s to 600–800 MB/s, and replication from 18 MB/s to 340–420 MB/s. Kimi-K3 (1.56 TB), which we projected would take about a day to upload and a week to replicate everywhere, now uploads in 32 minutes and reaches all regions in about 3 hours. A new model can now be in production worldwide the same day.
HTTP/2 is excellent for what it was built for: many small, concurrent requests sharing one reused connection, as in a web page load or service-to-service RPCs. But that same default, multiplexing everything onto a single connection, is a poor fit for bulk transfer, where many very large transfers over long round trips are all throttled by that one connection's flow-control window.
AI coding agents are well-suited to performance investigations. Much of the work (running benchmarks, adding instrumentation, sweeping configurations, and evaluating bottleneck candidates) is systematic and measurement-heavy, and an agent can drive those experiments and summarize the results far faster than doing it by hand.
When product infrastructure is evolving quickly, performance is easy to overlook: a path that works rarely gets a second look. Bottlenecks end up sitting in defaults no one revisited, where the fix often turns out to be simple relative to the gain.
Even though the throughput has been significantly improved, it's still well below the network bandwidth available. The remaining ceiling is structural: an OCI registry is content-addressed (every object is identified by the digest of its bytes), so each object's bytes must pass through the registry server sequentially for it to compute that digest. The registry sits in the data path, and adding more connections can't move it out of the way. The further improvements being considered are:
Direct upload to storage. Clients write files to object storage through short-lived, checksum-locked URLs; storage verifies each file's digest and the registry records only metadata.
Cloud-native copy. For replication between regions in the same cloud, the object store can copy a file server-side rather than streaming it through our services.
We're always looking for engineers who enjoy tackling gnarly performance and distributed systems challenges. If problems like these excite you, we'd love to hear from you, please check out open roles at databricks.com/careers!
Learn more about serving models on Databricks Mosaic AI Model Serving and Unity Gateway .
Get the latest posts in your inbox
Subscribe to our b

[truncated]
