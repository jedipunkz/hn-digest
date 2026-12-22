---
source: "https://losslesslocker.com/help/connect-an-assistant"
hn_url: "https://news.ycombinator.com/item?id=51010640"
title: "Show HN: Play and fix your music collection via MCP with Claude or ChatGPT"
article_title: "Connect Claude, ChatGPT or another assistant · Lossless Locker Help"
image: "https://losslesslocker.com/og-image.png?v=2026-11-26b"
author: "bobbydotdesign"
captured_at: "2026-12-22T18:50:26Z"
capture_tool: "hn-digest"
hn_id: 51010640
score: 3
comments: 0
posted_at: "2026-12-22T18:05:35Z"
tags:
  - hacker-news
---

# Show HN: Play and fix your music collection via MCP with Claude or ChatGPT

- HN: [51010640](https://news.ycombinator.com/item?id=51010640)
- Source: [losslesslocker.com](https://losslesslocker.com/help/connect-an-assistant)
- Score: 3
- Comments: 0
- Posted: 2026-12-22T18:05:35Z

## Translation

Title: Show HN: Play and fix your music collection via MCP with Claude or ChatGPT
Article title: Connect Claude, ChatGPT or another assistant · Lossless Locker Help
Description: Let an AI assistant search your library, make playlists, play mixes in the chat and fix tags, without giving it your files.
HN text: Because I'm both a music nerd and using agents most of my work day, I built an MCP connection you can use to both clean up your music library, play music and create playlists directly in both Claude and ChatGPT. Enter something like give play a focus playlist from my Lossless library. Or say, fix all missing genre tags in my library. It saved me tons of time! It requires an account but it's free. Have fun fellow music nerds.

Article text:
Connect Claude, ChatGPT or another assistant · Lossless Locker Help
Liner Notes 2026 Your year in music : top artists, songs and a card to share mylinernotes.com → Lossless Locker, LLC Locker Discover Tools CD Ripper Rip CDs on Mac and Windows
Player Sync Your music on your MP3 player or DAP
Converter Convert files in your browser
Liner Notes Your year in music
01 Locker Your music, in original quality
02 Discover Where to buy the albums you want
05 Download iPhone, Mac and Windows
Download for iPhone 25 GB free. No card needed. About
Connect Claude, ChatGPT or another assistant
Let an AI assistant search your library, make playlists, play mixes in the chat and fix tags, without giving it your files.
You can connect Claude, ChatGPT or any other assistant that supports MCP (Model Context Protocol) to your Locker. Then you can ask it things like:
"Make a dinner party playlist from my jazz albums."
"Which of my albums are missing covers?"
"The artist is spelled three ways on my Beatles albums. Fix it."
"What did I play most this year?"
It works with the music in your Locker. The assistant never gets your music files, so it can't download or share your music. In Claude and ChatGPT it can show a small player that plays a mix for you, and only you.
Every assistant needs the same address:
You'll also find it in Settings > Connections > Assistants , with a copy button.
Claude on the web, Mac, Windows or phone
On claude.ai or in the Claude desktop app, open Customize > Connectors .
Click + Add , then Add custom connector .
Name it Lossless, paste the address and click Continue .
Keep the recommended settings and click Add .
When the Lossless page opens, sign in if you're asked, choose what Claude may do, and click Allow .
You only do this once. Lossless then works in Claude everywhere you're signed in, including the phone app. To use it in a chat, click + at the bottom left, then Connectors , and turn on Lossless.
Claude asks before every use at first. To stop it asking just to look at your library, open the Lossless connector in Customize > Connectors and set Read-only tools to Always allow . Leave the other tools asking, so Claude checks with you before it changes anything.
On Claude's free plan you can add one custom connector.
If you added Lossless in Claude (above) and Claude Code is signed in with the same Claude account, it's already there. Otherwise, run this in a terminal (or in the Code tab of the Claude desktop app), then type /mcp in Claude Code and follow the sign-in:
claude mcp add --transport http lossless https://lossless.website/mcp
ChatGPT
On chatgpt.com, open Plugins in the sidebar.
Click Add at the top right, then Add custom MCP server .
For Icon , you can add the Lossless icon (save it first). ChatGPT only takes an icon here, not later.
Name it Lossless and paste the address under Connection . Leave Authentication on OAuth .
Tick I understand and want to continue and click Create as a plugin .
Click Connect Lossless . When the Lossless page opens, sign in if you're asked, choose what ChatGPT may do, and click Allow .
To use it, type @Lossless at the start of a message. ChatGPT asks before it changes anything and looks at your library without asking.
If you don't see Add custom MCP server , your ChatGPT plan may not offer it.
gemini mcp add -s user -t http lossless https://lossless.website/mcp
Then start gemini , type /mcp auth lossless and sign in on the Lossless page that opens.
The Gemini app (gemini.google.com) doesn't let you add your own connectors yet.
Look for connectors, apps or MCP servers in the assistant's settings, add one with the address above, and sign in when the Lossless page opens.
When you connect, Lossless asks what the assistant may do. Seeing your library is always on. The others you can turn off.
See your library : search your music and playlists, see your listening stats, and find albums missing covers, years or genres.
Play in the chat : show a player in the chat that plays a mix of your songs. See below.
Organize : make and change your playlists, and add songs, albums and artists to Favorites.
Fix tags : change titles, artists, album names, years and genres, give albums a cover from Apple Music or MusicBrainz, or fill in an album from MusicBrainz. These are the same fixes as Clean up in the app. The assistant shows you the changes first and applies them only after you agree. Earlier versions of your files are kept, as with any edit.
It can't delete anything, upload, download, export, or change your plan, account or household.
Music your household shares with you shows up too, for listening only. The assistant can't change it.
Ask Claude or ChatGPT to play something, like "Play me something upbeat" or "Play my road trip playlist". It picks the songs and a player shows in the chat. Tap play. In ChatGPT, start the message with @Lossless .
Full screen (Claude) or Pop out (ChatGPT) gives the player more room. Back in the chat puts it back.
The player stops when you open another chat. To keep listening, click Keep playing in Lossless : the mix goes on in Lossless from the same song and second. Your browser may ask you to tap play once more.
Only you can play it. Each song gets its own link that works for a few minutes, for you only. The assistant gets the song names, never the music.
The player counts as one of the 2 devices that can play at once on your account.
The mix is also saved in Lossless for 30 days, with Save as playlist to keep it. Open in Lossless in the player takes you there.
Assistants that can't show a player give you that link instead.
Connected before November 13, 2026? Remove the assistant in Settings > Connections > Assistants , then connect again from the assistant and keep Play in the chat on.
What the assistant reads from your library, like album names and your playlists, goes to the company that makes the assistant, under their terms. When it plays in the chat, its app gets a link to each song as it plays, good for a few minutes and only for you. Lossless doesn't send them anything else.
Open Settings > Connections > Assistants and click Remove . It stops working right away. You can connect it again later.
Check the address is exactly https://lossless.website/mcp .
If the Lossless page says the request has expired, go back to the assistant and connect again.
An account can have 10 assistants connected. Remove one you no longer use.
Still stuck? Send me a message .
The iPhone and iPad app Offline albums, CarPlay, the Apple Watch and uploading from your phone.
Lossless for Mac and Windows The desktop app: your whole library, music on your computer, offline albums and adding folders to your Locker.
Use Substreamer and other Subsonic apps Connect Substreamer, Feishin and other Subsonic apps with an app password.
Use your own music server Play your Navidrome, Jellyfin or other Subsonic server in the Lossless apps, free and with no account.
Scrobble to Last.fm or ListenBrainz Send what you play in any Lossless or Subsonic app to your own Last.fm or ListenBrainz, and bring your past plays in.
Rip CDs Rip CDs in Lossless for Mac and Windows: checked rips, formats, and getting your rips into your Locker.
Sync to an MP3 player or DAP Copy albums and playlists to a portable player or Rockbox iPod, converted only when it needs to be.
Send me a message from Support , or from Help in the Lossless app. I read every one.
Album data from MusicBrainz , cover art from the Cover Art Archive .

## Original Extract

Let an AI assistant search your library, make playlists, play mixes in the chat and fix tags, without giving it your files.

Because I'm both a music nerd and using agents most of my work day, I built an MCP connection you can use to both clean up your music library, play music and create playlists directly in both Claude and ChatGPT. Enter something like give play a focus playlist from my Lossless library. Or say, fix all missing genre tags in my library. It saved me tons of time! It requires an account but it's free. Have fun fellow music nerds.

Connect Claude, ChatGPT or another assistant · Lossless Locker Help
Liner Notes 2026 Your year in music : top artists, songs and a card to share mylinernotes.com → Lossless Locker, LLC Locker Discover Tools CD Ripper Rip CDs on Mac and Windows
Player Sync Your music on your MP3 player or DAP
Converter Convert files in your browser
Liner Notes Your year in music
01 Locker Your music, in original quality
02 Discover Where to buy the albums you want
05 Download iPhone, Mac and Windows
Download for iPhone 25 GB free. No card needed. About
Connect Claude, ChatGPT or another assistant
Let an AI assistant search your library, make playlists, play mixes in the chat and fix tags, without giving it your files.
You can connect Claude, ChatGPT or any other assistant that supports MCP (Model Context Protocol) to your Locker. Then you can ask it things like:
"Make a dinner party playlist from my jazz albums."
"Which of my albums are missing covers?"
"The artist is spelled three ways on my Beatles albums. Fix it."
"What did I play most this year?"
It works with the music in your Locker. The assistant never gets your music files, so it can't download or share your music. In Claude and ChatGPT it can show a small player that plays a mix for you, and only you.
Every assistant needs the same address:
You'll also find it in Settings > Connections > Assistants , with a copy button.
Claude on the web, Mac, Windows or phone
On claude.ai or in the Claude desktop app, open Customize > Connectors .
Click + Add , then Add custom connector .
Name it Lossless, paste the address and click Continue .
Keep the recommended settings and click Add .
When the Lossless page opens, sign in if you're asked, choose what Claude may do, and click Allow .
You only do this once. Lossless then works in Claude everywhere you're signed in, including the phone app. To use it in a chat, click + at the bottom left, then Connectors , and turn on Lossless.
Claude asks before every use at first. To stop it asking just to look at your library, open the Lossless connector in Customize > Connectors and set Read-only tools to Always allow . Leave the other tools asking, so Claude checks with you before it changes anything.
On Claude's free plan you can add one custom connector.
If you added Lossless in Claude (above) and Claude Code is signed in with the same Claude account, it's already there. Otherwise, run this in a terminal (or in the Code tab of the Claude desktop app), then type /mcp in Claude Code and follow the sign-in:
claude mcp add --transport http lossless https://lossless.website/mcp
ChatGPT
On chatgpt.com, open Plugins in the sidebar.
Click Add at the top right, then Add custom MCP server .
For Icon , you can add the Lossless icon (save it first). ChatGPT only takes an icon here, not later.
Name it Lossless and paste the address under Connection . Leave Authentication on OAuth .
Tick I understand and want to continue and click Create as a plugin .
Click Connect Lossless . When the Lossless page opens, sign in if you're asked, choose what ChatGPT may do, and click Allow .
To use it, type @Lossless at the start of a message. ChatGPT asks before it changes anything and looks at your library without asking.
If you don't see Add custom MCP server , your ChatGPT plan may not offer it.
gemini mcp add -s user -t http lossless https://lossless.website/mcp
Then start gemini , type /mcp auth lossless and sign in on the Lossless page that opens.
The Gemini app (gemini.google.com) doesn't let you add your own connectors yet.
Look for connectors, apps or MCP servers in the assistant's settings, add one with the address above, and sign in when the Lossless page opens.
When you connect, Lossless asks what the assistant may do. Seeing your library is always on. The others you can turn off.
See your library : search your music and playlists, see your listening stats, and find albums missing covers, years or genres.
Play in the chat : show a player in the chat that plays a mix of your songs. See below.
Organize : make and change your playlists, and add songs, albums and artists to Favorites.
Fix tags : change titles, artists, album names, years and genres, give albums a cover from Apple Music or MusicBrainz, or fill in an album from MusicBrainz. These are the same fixes as Clean up in the app. The assistant shows you the changes first and applies them only after you agree. Earlier versions of your files are kept, as with any edit.
It can't delete anything, upload, download, export, or change your plan, account or household.
Music your household shares with you shows up too, for listening only. The assistant can't change it.
Ask Claude or ChatGPT to play something, like "Play me something upbeat" or "Play my road trip playlist". It picks the songs and a player shows in the chat. Tap play. In ChatGPT, start the message with @Lossless .
Full screen (Claude) or Pop out (ChatGPT) gives the player more room. Back in the chat puts it back.
The player stops when you open another chat. To keep listening, click Keep playing in Lossless : the mix goes on in Lossless from the same song and second. Your browser may ask you to tap play once more.
Only you can play it. Each song gets its own link that works for a few minutes, for you only. The assistant gets the song names, never the music.
The player counts as one of the 2 devices that can play at once on your account.
The mix is also saved in Lossless for 30 days, with Save as playlist to keep it. Open in Lossless in the player takes you there.
Assistants that can't show a player give you that link instead.
Connected before November 13, 2026? Remove the assistant in Settings > Connections > Assistants , then connect again from the assistant and keep Play in the chat on.
What the assistant reads from your library, like album names and your playlists, goes to the company that makes the assistant, under their terms. When it plays in the chat, its app gets a link to each song as it plays, good for a few minutes and only for you. Lossless doesn't send them anything else.
Open Settings > Connections > Assistants and click Remove . It stops working right away. You can connect it again later.
Check the address is exactly https://lossless.website/mcp .
If the Lossless page says the request has expired, go back to the assistant and connect again.
An account can have 10 assistants connected. Remove one you no longer use.
Still stuck? Send me a message .
The iPhone and iPad app Offline albums, CarPlay, the Apple Watch and uploading from your phone.
Lossless for Mac and Windows The desktop app: your whole library, music on your computer, offline albums and adding folders to your Locker.
Use Substreamer and other Subsonic apps Connect Substreamer, Feishin and other Subsonic apps with an app password.
Use your own music server Play your Navidrome, Jellyfin or other Subsonic server in the Lossless apps, free and with no account.
Scrobble to Last.fm or ListenBrainz Send what you play in any Lossless or Subsonic app to your own Last.fm or ListenBrainz, and bring your past plays in.
Rip CDs Rip CDs in Lossless for Mac and Windows: checked rips, formats, and getting your rips into your Locker.
Sync to an MP3 player or DAP Copy albums and playlists to a portable player or Rockbox iPod, converted only when it needs to be.
Send me a message from Support , or from Help in the Lossless app. I read every one.
Album data from MusicBrainz , cover art from the Cover Art Archive .
