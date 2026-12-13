---
source: "https://j11g.com/im-still-faster-than-an-llm-i-think"
hn_url: "https://news.ycombinator.com/item?id=50874278"
title: "I'm still faster than AI (I think)"
article_title: "I'm still faster than AI (I think) - Jan van den Berg"
image: "https://j11g.com/content/images/cern-resized.jpg"
author: "CarlitosHighway"
captured_at: "2026-12-13T09:27:52Z"
capture_tool: "hn-digest"
hn_id: 50874278
score: 1
comments: 0
posted_at: "2026-12-13T09:21:55Z"
tags:
  - hacker-news
---

# I'm still faster than AI (I think)

- HN: [50874278](https://news.ycombinator.com/item?id=50874278)
- Source: [j11g.com](https://j11g.com/im-still-faster-than-an-llm-i-think)
- Score: 1
- Comments: 0
- Posted: 2026-12-13T09:21:55Z

## Translation

Title: I'm still faster than AI (I think)
Article title: I'm still faster than AI (I think) - Jan van den Berg

Article text:
I'm still faster than AI (I think)
I have a bunch of small apps living in /apps . I decided it was time to move them to their own subdomain: apps.mydomain.com .
Creating a vhost in Apache with a FQDN to point to this dir as a DocumentRoot
Run certbot to generate a SSL certificate and Apache config
That is it. I love Apache and I love certbot .
I could ask an AI agent to do this. Of course.
But how many words would I need to prompt it and give context? Or hook up the agent to my VPS?
But I think I know what I am doing. I could just do it myself?
43509 2026-11-14 09:41:36 cd /etc/apache2/sites-available/
43510 2026-11-14 09:41:36 ll
43511 2026-11-14 09:41:48 cp books.j11g.com.conf apps.piks.nl.conf
43512 2026-11-14 09:41:49 vi apps.piks.nl.conf
43513 2026-11-14 09:42:44 grep books *
43514 2026-11-14 09:42:55 vi j11g.com-le-ssl.conf
43515 2026-11-14 09:43:49 vi apps.piks.nl.conf
43516 2026-11-14 09:45:03 a2ensite
43517 2026-11-14 09:45:11 systemctl reload apache2
43518 2026-11-14 09:45:31 history |grep certbot
43519 2026-11-14 09:45:41 certbot --apache -d apps.piks.nl
43520 2026-11-14 09:46:24 ll
43521 2026-11-14 09:46:28 cat apps.piks.nl-le-ssl.conf
Less than 5 minutes. Still, as you may notice, I made a couple of mistakes. And I had to double-check a couple of other files since I copied part of the config of another subdomain.
So without mistakes, it could've been this, a minimum of 4 commands:
43509 2026-11-14 09:41:36 vi /etc/apache2/sites-available/apps.piks.nl.conf
43516 2026-11-14 09:45:03 a2ensite
43517 2026-11-14 09:45:11 systemctl reload apache2
43519 2026-11-14 09:45:41 certbot --apache -d apps.piks.nl
And this would have been ... 2 minutes?
And I know exactly what happened and I know how it works.
That still counts for something, right?
⬅ Previous post
The checks of Donald Knuth

## Original Extract

I'm still faster than AI (I think)
I have a bunch of small apps living in /apps . I decided it was time to move them to their own subdomain: apps.mydomain.com .
Creating a vhost in Apache with a FQDN to point to this dir as a DocumentRoot
Run certbot to generate a SSL certificate and Apache config
That is it. I love Apache and I love certbot .
I could ask an AI agent to do this. Of course.
But how many words would I need to prompt it and give context? Or hook up the agent to my VPS?
But I think I know what I am doing. I could just do it myself?
43509 2026-11-14 09:41:36 cd /etc/apache2/sites-available/
43510 2026-11-14 09:41:36 ll
43511 2026-11-14 09:41:48 cp books.j11g.com.conf apps.piks.nl.conf
43512 2026-11-14 09:41:49 vi apps.piks.nl.conf
43513 2026-11-14 09:42:44 grep books *
43514 2026-11-14 09:42:55 vi j11g.com-le-ssl.conf
43515 2026-11-14 09:43:49 vi apps.piks.nl.conf
43516 2026-11-14 09:45:03 a2ensite
43517 2026-11-14 09:45:11 systemctl reload apache2
43518 2026-11-14 09:45:31 history |grep certbot
43519 2026-11-14 09:45:41 certbot --apache -d apps.piks.nl
43520 2026-11-14 09:46:24 ll
43521 2026-11-14 09:46:28 cat apps.piks.nl-le-ssl.conf
Less than 5 minutes. Still, as you may notice, I made a couple of mistakes. And I had to double-check a couple of other files since I copied part of the config of another subdomain.
So without mistakes, it could've been this, a minimum of 4 commands:
43509 2026-11-14 09:41:36 vi /etc/apache2/sites-available/apps.piks.nl.conf
43516 2026-11-14 09:45:03 a2ensite
43517 2026-11-14 09:45:11 systemctl reload apache2
43519 2026-11-14 09:45:41 certbot --apache -d apps.piks.nl
And this would have been ... 2 minutes?
And I know exactly what happened and I know how it works.
That still counts for something, right?
⬅ Previous post
The checks of Donald Knuth
