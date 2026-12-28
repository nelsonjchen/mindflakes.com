---
title: "AI and I got Katamari Damacy REROLL running natively on the Mac, by way of a pretend Unity"
date: 2026-12-28
draft: false
slug: "rock-and-reroll"
tags:
  - katamari
  - games
  - godot
  - unity
  - rust
  - mac
  - reverse-engineering
  - claude
  - codex
  - ai-assisted
image: "/images/rocknreroll-mac-window.webp"
---

{{< figure src="/images/rocknreroll-mac-window.webp" alt="An ultrawide Mac window titled Rock and Reroll for Katamari Damacy. The Prince pushes a purple katamari with striped bumps across a field of flowers, with cows around it and a giant octopus in the sea behind." caption="Katamari Damacy REROLL in an ultrawide Mac window. Screenshot from a testing build." link="/images/rocknreroll-mac-window.webp" >}}

[Rock and Reroll](https://rocknreroll.mindflakes.com) is a fan port that turns your own Steam copy of Katamari Damacy REROLL for Windows into a native Mac app. No Wine, no CrossOver, no Rosetta. You need to [own REROLL on Steam](https://store.steampowered.com/app/848350/); none of the game is in the download.

Billing first: this is a lot of AI, and me. Claude and GPT models wrote most of the code, the tools and the docs, and drafted this post. I chose what to build, played it, and said "no, not like that" a lot. Nobody has read every line of it.

The [project page](https://rocknreroll.mindflakes.com) has the downloads, the feature tour and my rant about why the first Katamari is the best one. This post is about the strange way it works.

## Why

REROLL never came out for the Mac. It's a Windows game on Unity 2018.1, and apart from one small security patch in 2025, it hasn't been updated in years. Katamari Damacy is my favorite of the series, and I wanted it to feel like it belongs on the computer I use every day.

## There's no Unity in there

This isn't a remake, and it isn't an emulator. REROLL's own game code is running, and it still thinks it's inside Unity.

Most of REROLL's game code is C#. The first time you open the app, setup finds your copy, turns the compiled code back into source, applies our edits, and compiles it again, all on your own computer. That's about 330 files.

That code expects Unity to be there. So we gave it a pretend one: about 12,000 lines that answer whenever the game asks Unity for an object, an animation, a menu, a sound or a controller. Behind that, more of our code passes the work on to [Godot](https://godotengine.org/), which opens the window, draws the picture and plays the sound.

The models, pictures and music stay in your REROLL folder. The game reads them from there.

## The katamari is Rust now

The rolling, the picking up and the bumping into things live in a separate Windows library, `PS2KatamariSimulation.dll`. There's no C# in that one to turn back into source, so we have a new one in Rust: [Cleanroll](https://github.com/nelsonjchen/cleanroll).

It was made clean-room style, with agents on both sides of the wall. One group studied the original and wrote down what it does. Another group wrote the Rust from those descriptions and from recorded test results, without ever seeing the original's code. One supervising agent did see both sides, and [the provenance notes](https://github.com/nelsonjchen/cleanroll/blob/main/docs/PROVENANCE.md) say so.

The version in the app matches the original DLL down to the last bit on everything we recorded: 977 test cases, 515 targeted rule tests, and 22 whole missions from real play sessions. That doesn't make it perfect. It means the faults that are left are somewhere the recordings don't go.

[OpenKDSim](https://github.com/graftss/OpenKDSim) by graftss got here before us, and early versions of the port ran on it. It has no license and isn't finished, so Cleanroll was written from scratch and takes no code from it.

## REROLL is the test

If nobody reads all the code, something else has to do the checking. For us that was REROLL itself: set up the same scene in both games, then compare. We did that with 37 scenes and more than 2,500 screenshots of the real thing. And I played it, because a machine can't tell you when something feels off.

## Fixing REROLL along the way

Some things REROLL got wrong itself, or lost on the way from the PlayStation 2:

- **The missing song.** The Eternal levels pick a random song, but never *Que Sera Sera*. There are ten songs on the list, and REROLL only picks from the first nine. A classic off-by-one.
- **The wrong turkey.** In the German version, the country Turkey was called *Truthahn*. That's the bird.
- **Two Ghanas.** Guyana was called Ghana, and the real Ghana was there too. That one goes all the way back to the US PS2 game.
- **The shadow.** On the PS2, the katamari's shadow falls over whatever is under it. In REROLL, it's a flat blob.

{{< figure src="/images/rocknreroll-shadow.webp" alt="Two pictures of the Prince rolling a katamari off the edge of a low stone wall. On the left, a small faint blob on the ground. On the right, a dark shadow that runs down the side of the wall and onto the ground." caption="Both are from Rock and Reroll. The left one has REROLL's flat blob switched back on." link="/images/rocknreroll-shadow.webp" >}}

The missing background blur is back too. Credit to The0x539's [KatamariMods](https://github.com/The0x539/KatamariMods) for documenting what happened to the shadow and the blur. Those mods have their own fixes for REROLL on Windows. Ours are separate.

If you still have the US PS2 disc, setup can also read a disc image of it and bring back the US voices and the English size signs.

{{< figure src="/images/rocknreroll-us-signs.webp" alt="Size signs behind traffic cones. In the top row, REROLL's signs say 10 cm or more in Japanese. In the bottom row, the same signs say over 10 cm in English." caption="REROLL's signs on top, and the same signs with a US PS2 disc added." link="/images/rocknreroll-us-signs.webp" >}}

## Little things

I don't know much about the technical internals. What I pay close attention to is how things look and feel. So there's autosave. The window can be nearly any shape, from 4:3 to ultrawide. The tutorial shows the controller you're actually holding, or your own Mac keyboard, in your own layout, with keys that light up as you press them.

{{< figure src="/images/rocknreroll-keyboard.webp" alt="The tutorial, with a small light blue Mac keyboard at the bottom of the screen. The W and I keys are lit up in yellow, and the Roll forward panel is highlighted." caption="Rolling forward with W and I." link="/images/rocknreroll-keyboard.webp" >}}

A fun find: the PC version ships with the Switch version's HD Rumble data and never uses it. So on a Mac, we play it through a DualSense.

## The Godot patch that will probably never go upstream

One crash wasn't in the game at all. Godot's C# library sometimes hands the engine the address of an object without holding on to it. If .NET's garbage collector moves that object at the wrong moment, the engine writes over whatever lives there now, and the game falls over later, seemingly at random.

Our fix is a hack: the build takes Godot's finished library and rewrites those few spots so the object stays put. There's [a report that explains the bug](https://github.com/godotengine/godot/issues/125385), but it was closed because AI wrote it. Our fix was made with AI too, so I don't expect it to end up in Godot.

## Take it, if you want it

The port is GPL-3.0, and Cleanroll is LGPL-3.0. The pretend Unity and the drawing code are MIT, so other Godot projects can borrow them. I know a lot of the Godot community doesn't want AI code, and that's fair. I'm just leaving it here in case anyone changes their mind.

It's an alpha. It needs an Apple silicon Mac and macOS 15 or later, and we've only tested it on 27. There's a Windows version, but it's far less polished and may not even run.

It already does what I wanted, so consider it abandoned. The good news is that you never have to worry about the quality of the support. There is none! 😄

- [Project page and downloads](https://rocknreroll.mindflakes.com)
- [Rock and Reroll on GitHub](https://github.com/nelsonjchen/rocknreroll)
- [Cleanroll on GitHub](https://github.com/nelsonjchen/cleanroll)
