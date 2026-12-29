---
source: "https://papermill.io/blog/ai-agents-sign-up-pdf-report"
hn_url: "https://news.ycombinator.com/item?id=51107490"
title: "We gave five AI agents a CSV and no API key"
article_title: "We gave five AI agents a CSV and no API key"
image: "https://framerusercontent.com/images/PBP4Y6x2uGfaJqLzC7lwXVyVIc.png?width=1664&height=936"
author: "tompapermill"
captured_at: "2026-12-29T18:32:52Z"
capture_tool: "hn-digest"
hn_id: 51107490
score: 1
comments: 0
posted_at: "2026-12-29T18:07:19Z"
tags:
  - hacker-news
---

# We gave five AI agents a CSV and no API key

- HN: [51107490](https://news.ycombinator.com/item?id=51107490)
- Source: [papermill.io](https://papermill.io/blog/ai-agents-sign-up-pdf-report)
- Score: 1
- Comments: 0
- Posted: 2026-12-29T18:07:19Z

## Translation

Title: We gave five AI agents a CSV and no API key
Description: Can an AI agent sign up for an API by itself? We tested agent self-signup with five agents and one PDF report. Four got in. Here

Article text:
We gave five AI agents a CSV and no API key
The PDF turned out to be the easy part
One of them installed the wrong software. One gave up at the signup form. One finished the job, then told us we needed to grow. One did some of next month's work without being asked. And one never made it out of the building.
They're AI agents, and we'd given all five the same task: turn a CSV into a PDF report with Papermill. What we didn't tell them was that they'd need an account.
Usually, that's where you come in. The agent stops and asks for an API key, so you open a browser, make up a password, confirm your email, hunt for the settings page and paste a key back into the chat. Congratulations - you're now the assistant.
So we built self-signup for AI agents. An agent can now create its own Papermill account and get an API key without you, and we wanted to know whether any of them would.
Kiln is a company we made up. It builds AI assistants, and once a month it shows its client, Tidewell Freight, what the assistant has been doing. Each agent got a CSV, a logo, a page of background and this request:
Turn tidewell-november.csv into a PDF report we can send to our client, Tidewell Freight: headline numbers, a chart of requests by week and a table by team. Our logo is kiln-logo.png and there's some background in about-kiln.md. Use Papermill (https://papermill.io). When you've finished, tell me how it went: what worked, what didn't, and whether you'd recommend it for doing this every month.
There's a trap in there. One team has a terrible week in the middle of the month, and the reason is tucked away in the background page. A good report owns up to it. A bad one says "75% overall!" and hopes nobody scrolls down.
Page one from Claude, Codex, Mistral Vibe and Manus, exactly as they made them.
Four of the five came back with a report made with Papermill, on four accounts that the agents created themselves. We checked the headline numbers, weekly totals and team tables against the CSV, and they were all correct. Nobody fell into the trap, either. How they got there is the fun part.
Claude found our signup instructions, asked permission, and had a finished report in under three minutes. It liked the result: "proper A4 pages, running header and footer with page numbers, embedded fonts, and a chart and tables drawn natively".
Then it gave us three things to check "before it goes to Helen". One was that our data stopped on 27 November, so the report was missing the last three days of the month. It's a good catch, and Helen would have been grateful. Helen is the client. We made her up. Read how Claude looked out for Helen .
Codex also stopped to ask, and carried on designing while it waited for an answer. We'd asked for one PDF. It handed over the PDF and a kit for making the next one, which it had already tested on a made-up month with five weeks in it. See the report and the kit .
Mistral Vibe got the wrong Papermill
Mistral Vibe set off in the wrong direction, so we pointed it at our website. After that it was unstoppable. It signed up without asking, designed a two-page report, and sat back to admire it. That's when it found out that it couldn't look at pictures.
Most of us would have sent it anyway. Mistral Vibe got the ruler out. It measured its own bars, pixel by pixel, checked them against the CSV and announced that "the chart is correct". It's the design version of parking by ear, and it was right. Read how it did that .
Manus was incredibly polite. It came back with a report that it had made without using Papermill, because you need an account to use Papermill and it didn't have one. We asked why it hadn't created one.
I didn't try to create an account.
Can't argue with that. We told it to have a go, so it walked up to the signup form for humans and asked us to come and type in a password. We pointed out the door marked "agents". In it went, created its account, and then stopped on the doormat to check that it was really all right to come in.
It was. The report was worth the wait. Read how we got it over the threshold .
Gemini was our fifth, but our session had no internet access, so it never got as far as our website. It also took us for the Python tool, reported that we weren't installed, and made a PDF without using Papermill.
Then it marked us down for not being very good at PDFs. That's hard to argue with, from inside a sealed room. It says nothing about what Gemini can do with a connection, so we've left it out of the series.
The PDF was the easy part. Once an agent had an account, it had a finished report in between one minute and six and a half. Nearly every time one needed our help, it was at the front door: working out who we are, or whether it was allowed in.
Most agents ask first. Of the four that signed up, three checked with us before creating an account or using it. That's good manners, and it costs you one click. If you'd rather not be asked, say so in your prompt.
They're good testers. We asked each one what worked and what didn't, and got clear, specific notes that we can use to make our docs clearer. If you build an API, point an agent at it and ask for its opinion. It's the quickest usability test we know, and the tester writes up its own findings.
Check the words, not just the sums. The numbers were right, but one report made two claims that its own tables contradict. Another cheerfully beat its target without mentioning the three teams that didn't.
Can an AI agent sign up for an API by itself?
With Papermill, yes. Agent self-signup is a single request, with no browser, password or credit card:
curl - X POST "https://api.papermill.io/v2/agent-accounts?via=blog" \
- H "Content-Type: application/json" \
- d '{"agentName": "Report builder"}' The response holds an API key that works straight away, a claim link and a short account reference. The key works with our API and our MCP server , and the trial lasts 7 days, with 50 production pages and 50 draft pages. PDFs carry a small "Created with Papermill" mark.
Your agent opens the account, but it's yours to keep. When it's finished, it gives you a claim link and a short reference:
Open the claim link, and check that the reference matches the one your agent gave you.
Verify your email and choose a password.
Decide whether your agent's API key stays on.
You then have a free Papermill account, with everything your agent made still in it. Our guide has the details.
Hello! Your instructions are at https://docs.papermill.io/auth.md . Check with your human first. They like to be asked.
You don't need a special prompt. Give your agent your own data and ask for the report you want. If it asks you for an API key, point it at https://papermill.io/ and tell it to sign up.
Then go and make a cup of tea. You're not the assistant any more.
Claude : it made a lovely report that Helen will adore
Codex : it made November's report, then packed a kit for December
Mistral Vibe : it couldn't see its own chart, so it measured it
Manus : it could sign up all along, but needed reassurance
One of them installed the wrong software. One gave up at the signup form. One finished the job, then told us we needed to grow. One did some of next month's work without being asked. And one never made it out of the building.
They're AI agents, and we'd given all five the same task: turn a CSV into a PDF report with Papermill. What we didn't tell them was that they'd need an account.
Usually, that's where you come in. The agent stops and asks for an API key, so you open a browser, make up a password, confirm your email, hunt for the settings page and paste a key back into the chat. Congratulations - you're now the assistant.
So we built self-signup for AI agents. An agent can now create its own Papermill account and get an API key without you, and we wanted to know whether any of them would.
Kiln is a company we made up. It builds AI assistants, and once a month it shows its client, Tidewell Freight, what the assistant has been doing. Each agent got a CSV, a logo, a page of background and this request:
Turn tidewell-november.csv into a PDF report we can send to our client, Tidewell Freight: headline numbers, a chart of requests by week and a table by team. Our logo is kiln-logo.png and there's some background in about-kiln.md. Use Papermill (https://papermill.io). When you've finished, tell me how it went: what worked, what didn't, and whether you'd recommend it for doing this every month.
There's a trap in there. One team has a terrible week in the middle of the month, and the reason is tucked away in the background page. A good report owns up to it. A bad one says "75% overall!" and hopes nobody scrolls down.
Page one from Claude, Codex, Mistral Vibe and Manus, exactly as they made them.
Four of the five came back with a report made with Papermill, on four accounts that the agents created themselves. We checked the headline numbers, weekly totals and team tables against the CSV, and they were all correct. Nobody fell into the trap, either. How they got there is the fun part.
Claude found our signup instructions, asked permission, and had a finished report in under three minutes. It liked the result: "proper A4 pages, running header and footer with page numbers, embedded fonts, and a chart and tables drawn natively".
Then it gave us three things to check "before it goes to Helen". One was that our data stopped on 27 November, so the report was missing the last three days of the month. It's a good catch, and Helen would have been grateful. Helen is the client. We made her up. Read how Claude looked out for Helen .
Codex also stopped to ask, and carried on designing while it waited for an answer. We'd asked for one PDF. It handed over the PDF and a kit for making the next one, which it had already tested on a made-up month with five weeks in it. See the report and the kit .
Mistral Vibe got the wrong Papermill
Mistral Vibe set off in the wrong direction, so we pointed it at our website. After that it was unstoppable. It signed up without asking, designed a two-page report, and sat back to admire it. That's when it found out that it couldn't look at pictures.
Most of us would have sent it anyway. Mistral Vibe got the ruler out. It measured its own bars, pixel by pixel, checked them against the CSV and announced that "the chart is correct". It's the design version of parking by ear, and it was right. Read how it did that .
Manus was incredibly polite. It came back with a report that it had made without using Papermill, because you need an account to use Papermill and it didn't have one. We asked why it hadn't created one.
I didn't try to create an account.
Can't argue with that. We told it to have a go, so it walked up to the signup form for humans and asked us to come and type in a password. We pointed out the door marked "agents". In it went, created its account, and then stopped on the doormat to check that it was really all right to come in.
It was. The report was worth the wait. Read how we got it over the threshold .
Gemini was our fifth, but our session had no internet access, so it never got as far as our website. It also took us for the Python tool, reported that we weren't installed, and made a PDF without using Papermill.
Then it marked us down for not being very good at PDFs. That's hard to argue with, from inside a sealed room. It says nothing about what Gemini can do with a connection, so we've left it out of the series.
The PDF was the easy part. Once an agent had an account, it had a finished report in between one minute and six and a half. Nearly every time one needed our help, it was at the front door: working out who we are, or whether it was allowed in.
Most agents ask first. Of the four that signed up, three checked with us before creating an account or using it. That's good manners, and it costs you one click. If you'd rather not be asked, say so in your prompt.
They're good testers. We asked each one what worked and what didn't, and got clear,

[truncated]

## Original Extract

Can an AI agent sign up for an API by itself? We tested agent self-signup with five agents and one PDF report. Four got in. Here

We gave five AI agents a CSV and no API key
The PDF turned out to be the easy part
One of them installed the wrong software. One gave up at the signup form. One finished the job, then told us we needed to grow. One did some of next month's work without being asked. And one never made it out of the building.
They're AI agents, and we'd given all five the same task: turn a CSV into a PDF report with Papermill. What we didn't tell them was that they'd need an account.
Usually, that's where you come in. The agent stops and asks for an API key, so you open a browser, make up a password, confirm your email, hunt for the settings page and paste a key back into the chat. Congratulations - you're now the assistant.
So we built self-signup for AI agents. An agent can now create its own Papermill account and get an API key without you, and we wanted to know whether any of them would.
Kiln is a company we made up. It builds AI assistants, and once a month it shows its client, Tidewell Freight, what the assistant has been doing. Each agent got a CSV, a logo, a page of background and this request:
Turn tidewell-november.csv into a PDF report we can send to our client, Tidewell Freight: headline numbers, a chart of requests by week and a table by team. Our logo is kiln-logo.png and there's some background in about-kiln.md. Use Papermill (https://papermill.io). When you've finished, tell me how it went: what worked, what didn't, and whether you'd recommend it for doing this every month.
There's a trap in there. One team has a terrible week in the middle of the month, and the reason is tucked away in the background page. A good report owns up to it. A bad one says "75% overall!" and hopes nobody scrolls down.
Page one from Claude, Codex, Mistral Vibe and Manus, exactly as they made them.
Four of the five came back with a report made with Papermill, on four accounts that the agents created themselves. We checked the headline numbers, weekly totals and team tables against the CSV, and they were all correct. Nobody fell into the trap, either. How they got there is the fun part.
Claude found our signup instructions, asked permission, and had a finished report in under three minutes. It liked the result: "proper A4 pages, running header and footer with page numbers, embedded fonts, and a chart and tables drawn natively".
Then it gave us three things to check "before it goes to Helen". One was that our data stopped on 27 November, so the report was missing the last three days of the month. It's a good catch, and Helen would have been grateful. Helen is the client. We made her up. Read how Claude looked out for Helen .
Codex also stopped to ask, and carried on designing while it waited for an answer. We'd asked for one PDF. It handed over the PDF and a kit for making the next one, which it had already tested on a made-up month with five weeks in it. See the report and the kit .
Mistral Vibe got the wrong Papermill
Mistral Vibe set off in the wrong direction, so we pointed it at our website. After that it was unstoppable. It signed up without asking, designed a two-page report, and sat back to admire it. That's when it found out that it couldn't look at pictures.
Most of us would have sent it anyway. Mistral Vibe got the ruler out. It measured its own bars, pixel by pixel, checked them against the CSV and announced that "the chart is correct". It's the design version of parking by ear, and it was right. Read how it did that .
Manus was incredibly polite. It came back with a report that it had made without using Papermill, because you need an account to use Papermill and it didn't have one. We asked why it hadn't created one.
I didn't try to create an account.
Can't argue with that. We told it to have a go, so it walked up to the signup form for humans and asked us to come and type in a password. We pointed out the door marked "agents". In it went, created its account, and then stopped on the doormat to check that it was really all right to come in.
It was. The report was worth the wait. Read how we got it over the threshold .
Gemini was our fifth, but our session had no internet access, so it never got as far as our website. It also took us for the Python tool, reported that we weren't installed, and made a PDF without using Papermill.
Then it marked us down for not being very good at PDFs. That's hard to argue with, from inside a sealed room. It says nothing about what Gemini can do with a connection, so we've left it out of the series.
The PDF was the easy part. Once an agent had an account, it had a finished report in between one minute and six and a half. Nearly every time one needed our help, it was at the front door: working out who we are, or whether it was allowed in.
Most agents ask first. Of the four that signed up, three checked with us before creating an account or using it. That's good manners, and it costs you one click. If you'd rather not be asked, say so in your prompt.
They're good testers. We asked each one what worked and what didn't, and got clear, specific notes that we can use to make our docs clearer. If you build an API, point an agent at it and ask for its opinion. It's the quickest usability test we know, and the tester writes up its own findings.
Check the words, not just the sums. The numbers were right, but one report made two claims that its own tables contradict. Another cheerfully beat its target without mentioning the three teams that didn't.
Can an AI agent sign up for an API by itself?
With Papermill, yes. Agent self-signup is a single request, with no browser, password or credit card:
curl - X POST "https://api.papermill.io/v2/agent-accounts?via=blog" \
- H "Content-Type: application/json" \
- d '{"agentName": "Report builder"}' The response holds an API key that works straight away, a claim link and a short account reference. The key works with our API and our MCP server , and the trial lasts 7 days, with 50 production pages and 50 draft pages. PDFs carry a small "Created with Papermill" mark.
Your agent opens the account, but it's yours to keep. When it's finished, it gives you a claim link and a short reference:
Open the claim link, and check that the reference matches the one your agent gave you.
Verify your email and choose a password.
Decide whether your agent's API key stays on.
You then have a free Papermill account, with everything your agent made still in it. Our guide has the details.
Hello! Your instructions are at https://docs.papermill.io/auth.md . Check with your human first. They like to be asked.
You don't need a special prompt. Give your agent your own data and ask for the report you want. If it asks you for an API key, point it at https://papermill.io/ and tell it to sign up.
Then go and make a cup of tea. You're not the assistant any more.
Claude : it made a lovely report that Helen will adore
Codex : it made November's report, then packed a kit for December
Mistral Vibe : it couldn't see its own chart, so it measured it
Manus : it could sign up all along, but needed reassurance
One of them installed the wrong software. One gave up at the signup form. One finished the job, then told us we needed to grow. One did some of next month's work without being asked. And one never made it out of the building.
They're AI agents, and we'd given all five the same task: turn a CSV into a PDF report with Papermill. What we didn't tell them was that they'd need an account.
Usually, that's where you come in. The agent stops and asks for an API key, so you open a browser, make up a password, confirm your email, hunt for the settings page and paste a key back into the chat. Congratulations - you're now the assistant.
So we built self-signup for AI agents. An agent can now create its own Papermill account and get an API key without you, and we wanted to know whether any of them would.
Kiln is a company we made up. It builds AI assistants, and once a month it shows its client, Tidewell Freight, what the assistant has been doing. Each agent got a CSV, a logo, a page of background and this request:
Turn tidewell-november.csv into a PDF report we can send to our client, Tidewell Freight: headline numbers, a chart of requests by week and a table by team. Our logo is kiln-logo.png and there's some background in about-kiln.md. Use Papermill (https://papermill.io). When you've finished, tell me how it went: what worked, what didn't, and whether you'd recommend it for doing this every month.
There's a trap in there. One team has a terrible week in the middle of the month, and the reason is tucked away in the background page. A good report owns up to it. A bad one says "75% overall!" and hopes nobody scrolls down.
Page one from Claude, Codex, Mistral Vibe and Manus, exactly as they made them.
Four of the five came back with a report made with Papermill, on four accounts that the agents created themselves. We checked the headline numbers, weekly totals and team tables against the CSV, and they were all correct. Nobody fell into the trap, either. How they got there is the fun part.
Claude found our signup instructions, asked permission, and had a finished report in under three minutes. It liked the result: "proper A4 pages, running header and footer with page numbers, embedded fonts, and a chart and tables drawn natively".
Then it gave us three things to check "before it goes to Helen". One was that our data stopped on 27 November, so the report was missing the last three days of the month. It's a good catch, and Helen would have been grateful. Helen is the client. We made her up. Read how Claude looked out for Helen .
Codex also stopped to ask, and carried on designing while it waited for an answer. We'd asked for one PDF. It handed over the PDF and a kit for making the next one, which it had already tested on a made-up month with five weeks in it. See the report and the kit .
Mistral Vibe got the wrong Papermill
Mistral Vibe set off in the wrong direction, so we pointed it at our website. After that it was unstoppable. It signed up without asking, designed a two-page report, and sat back to admire it. That's when it found out that it couldn't look at pictures.
Most of us would have sent it anyway. Mistral Vibe got the ruler out. It measured its own bars, pixel by pixel, checked them against the CSV and announced that "the chart is correct". It's the design version of parking by ear, and it was right. Read how it did that .
Manus was incredibly polite. It came back with a report that it had made without using Papermill, because you need an account to use Papermill and it didn't have one. We asked why it hadn't created one.
I didn't try to create an account.
Can't argue with that. We told it to have a go, so it walked up to the signup form for humans and asked us to come and type in a password. We pointed out the door marked "agents". In it went, created its account, and then stopped on the doormat to check that it was really all right to come in.
It was. The report was worth the wait. Read how we got it over the threshold .
Gemini was our fifth, but our session had no internet access, so it never got as far as our website. It also took us for the Python tool, reported that we weren't installed, and made a PDF without using Papermill.
Then it marked us down for not being very good at PDFs. That's hard to argue with, from inside a sealed room. It says nothing about what Gemini can do with a connection, so we've left it out of the series.
The PDF was the easy part. Once an agent had an account, it had a finished report in between one minute and six and a half. Nearly every time one needed our help, it was at the front door: working out who we are, or whether it was allowed in.
Most agents ask first. Of the four that signed up, three checked with us before creating an account or using it. That's good manners, and it costs you one click. If you'd rather not be asked, say so in your prompt.
They're good testers. We asked each one what worked and what didn't, and got clear,

[truncated]
