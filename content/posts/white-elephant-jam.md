---
title: "I vibecoded an online White Elephant game that tries to feel like the real thing"
date: 2026-12-17
draft: false
slug: "white-elephant-jam"
tags:
  - white-elephant
  - games
  - cloudflare
  - durable-objects
  - quint
  - claude
  - ai-assisted
image: "/images/white-elephant-jam-demo.webp"
---

{{< figure src="/images/white-elephant-jam-demo.webp" alt="White Elephant Jam demo game: a 3D table covered in wrapped gifts of different shapes and wrapping papers, with a turn order bar across the top, a player list and activity feed on the right, and Point, React and camera controls along the bottom." caption="A demo game with bots. Remy is up, and one of the gifts on the table is the one I brought." link="/images/white-elephant-jam-demo.webp" >}}

I vibecoded a White Elephant (a.k.a. Dirty Santa) organizer for work, and I'm sharing it, free and open source: [White Elephant Jam](https://whiteelephantjam.com/).

Never played? Everyone brings a wrapped gift, then players take turns either opening a new one or stealing one that's already been opened. [Wikipedia](https://en.wikipedia.org/wiki/White_elephant_gift_exchange) has the full rundown, and my [How to Play](https://whiteelephantjam.com/how-to-play) page walks you through it with narration.

Full disclosure: my hosted version adds Amazon affiliate links to gifts. If you'd rather skip that, the code is yours to self-host.

I first ran into online White Elephant tools during the pandemic, when everyone working in an office went remote. I've changed jobs since then, and both places played White Elephant online using different tools, like [whiteelephantonline.com](https://whiteelephantonline.com) and [playwhiteelephant.com](https://web.archive.org/web/20260211234701/https://playwhiteelephant.com/how-to-play) (RIP), with very mixed results. My current team is still partly remote, so we played online again this year. The existing tools work, but they leave a lot to be desired. Online will never match a room full of people fighting over a mystery box, but I wanted something that gets a lot closer. I think it'd work great for remote teams, Discord parties, and families spread across time zones too.

## What I felt was missing

Most online White Elephant games are basically a list of cards you click. They lose the physical part, which for me is half the fun:

- The pile of gifts sitting haphazardly on a table, everyone walking around it to get a better look, and pointing at the one they're eyeing.
- Picking a gift up, feeling how heavy it is, and giving it a shake. The groups I've played with allow it and I love it, though I know some house rules don't (more on that below).
- Actually tearing the wrapping paper off.

## What White Elephant Jam does

- A 3D table with a real pile of gifts, plus cute little characters for every player. Your character walks around the table as you move between gifts, just like circling the pile in person.
- Weigh and shake gifts before you commit. What a shake reveals is something only the giver sees, so nobody else gets a sneak peek.
- A generous selection of wrapping options so your gift looks the way you want on the table.
- A proper unboxing: you rip the paper, it's not just a reveal animation.
- Real-time everything: you see other players' avatars follow their cursors as they poke around and inspect gifts. And they see faint dots for your cursor, so be careful what you're eyeing.
- Stealing, obviously. The best part of White Elephant is snatching the gift someone just fell in love with, and that drama plays out right at the table. The thief literally rips the gift out of the other player's hands, synced live so everyone sees the tug happen.
- Automatic gift setup: paste a link to your gift and it fills in the physical details and guesses a shape. Buying a poster? It becomes a tube. This works great with Amazon links (I was surprised Amazon lets this through from Cloudflare, since their official API is heavily rate-limited, and I don't even need prices, just the physical details), but some sites (like Etsy) block it, so for those you'll just enter the details manually. It also suggests an icon for your gift from its description.
- Go-around mode: an optional reverse pass at the end so players who went last get a fair shot at matching earlier choices.
- Built for flaky connections: if someone drops out, the group can vote on their moves, there's an optional turn timer, and the host can undo. Every player gets a personal secret link, so rejoining is one click with no name to retype. If someone loses theirs, the host can grab it and send it over.
- Host tools: moderate the game as it runs, run it without playing ("Just host"), and pick a table background.
- A watcher view you can screen-share into your video meeting so everyone can follow along. Tip: keep that window at least a little visible on screen, or your OS may put it to sleep and the shared view will freeze.
- Little touches: everyone readies up before a 5-second countdown starts the game, the sound effects are synthesized, and it works on phones too.
- Short retention: games are stored for 30 days, then they're gone for good.

## About the rules

White Elephant rules vary a lot from group to group. Some people play with a no-touching rule. I didn't add that, partly because my group doesn't need it and partly because touching the gifts is the whole point of a lot of what I made.

That said, it's open source (MIT), so you're welcome to fork it and add whatever rules or features your group wants, including no touching: [github.com/yrenia-nelson/white-elephant-jam](https://github.com/yrenia-nelson/white-elephant-jam). It's designed to deploy on Cloudflare, so it scales to zero when nobody's playing and doesn't care much about regions.

## How I vibecoded it

- **Mostly Claude Opus 5.5.** I had some Gemini, Grok, and Codex usage to burn, so Opus launched them as advisors, QA agents, and extra reviewers. Nothing fancy: Opus just called their CLIs. I also added a prompt capping how much it used them, so those tools stayed available even when I switched into quota-burning mode.
- **Yes, it's really vibecoded.** It took a week or two, with a few false starts after the Firebase debacle. Current models get you 80% of the way there very fast. I genuinely haven't read much of the code, or even the specs. It's probably gross in there, starting with one huge `gameState.ts` file.
- **Lessons from a failed attempt.** About a year ago a manager tried vibecoding the same idea on Google Firebase. It tested fine locally, but in the real game, state issues ended it extremely early. Some of that was probably architecture, and models have improved a lot since then, but it soured me on Firebase for this. I knew I didn't want a synced document model. I wanted an explicit client-server protocol.
- **Cloudflare Workers.** I picked the project back up a month ago, targeting Cloudflare. I was impressed by [PartyKit](https://www.partykit.io/) years ago, and its live multiplayer cursors inspired the ones in this game. I also like how thoughtful Cloudflare's API is. It deploys in seconds and leaves the protocol up to you.
- **Durable Objects are the real star.** Each game lives in its own Durable Object: one stateful instance that every player connects to, with its own SQLite storage built in. That gives the game a single source of truth, so there's no fighting between copies of the state, which is exactly what killed the Firebase version. State survives restarts, there's no database to provision, and when nobody's playing it costs nothing. It's regionless, too: I never pick a region, because Cloudflare spins up each game's Durable Object near where it starts. An office in Seattle and a Discord group in Berlin each get a game close to them, with zero config from me. For a real-time multiplayer game, where latency decides whether it feels smooth or janky, it's about as perfect a fit as I've seen.
- **WebSockets that scale to zero.** This game is heavily real-time, and with hibernation, players can sit in a lobby between turns without me paying for idle connections. I don't think other scale-to-zero platforms handle real-time with the same gusto.
- **Extras for free.** DDoS protection out of the box, and AI built into the platform to help with gift-link scraping. All told, hosting costs me basically $0.
- **More control over networking.** Because I define the protocol, I decide exactly what the server sends to each client and when. That's what a real-time game with secrets (who's holding what, what's inside the box) really needs. The Firebase failure may well have been a skill issue, but I still think a socket connection is easier to reason about than an opaque document blob tossed back and forth, and probably more efficient too.
- **Formal specs with Quint.** [Quint](https://quint-lang.org/) is a language for writing executable specs: you describe how a system is supposed to behave, and its tools simulate and check that description for bugs. I had Opus write Quint specs for the game's rules, turns, and client-server communication, and they helped a lot. The specs also point directly back to the source code they describe. That link isn't machine-checked, but it still helps keep the two in step.
- **Tests, with mixed results.** Vitest tests run in workerd, Cloudflare's own runtime, so they match production closely. The browser tests were another story: they stayed flaky, and I'm not sure I ever got them fully stable. 3D graphics are tough to test.
- **A dev room.** I added a separate dev route with a UI styled after Dear ImGui, and it was a huge help for visualizing what the game was doing. I'd recommend a dev path like this to anyone vibecoding something stateful: it gives both you and your agents a quick way to see what's actually going on without playing through a whole game, especially for rare scenarios.

Want to see it before your party? There are plenty of demo options, including games with up to 24 bots, so you can try everything on your own first. Bigger games should work too, though things might get a bit slow at that scale. There's also a [How to Play](https://whiteelephantjam.com/how-to-play) page with text-to-speech narration that walks you through a game. If you try it at your party, I'd love to hear how it goes, and what broke.

Fair warning: our office game has already wrapped up, and it was mostly bug-free for us. My team plans to use it again next year, so we'll likely pick it back up and refine it then. Until that happens, expect it to go unmaintained, so forks are your best bet for fixes or new features.
