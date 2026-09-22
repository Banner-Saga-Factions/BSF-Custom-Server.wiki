# Project history

> 🤖 **Written with AI.** Drafted with Claude (Anthropic) for the community project. Nobody
> reviews a wiki page — if something here is wrong, please
> [open an issue](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues) or say so on
> [Discord](https://discord.gg/Jf3FNpV8gv).

Where this project came from, and what it was rebuilt out of.

> This page is history. It does not describe how the server works today — for that, read the
> [documentation index](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/blob/main/bsf-server/docs/README.md),
> which sits next to the code and is kept honest by it.

## What Stoic ran

The official Factions service ran until 9 February 2021. What it was built from:

| Part | What Stoic used |
|---|---|
| Language | Java |
| Operating system | Linux |
| Database | MySQL |
| Passing messages around | RabbitMQ |

The replacement aims at **protocol parity, not implementation parity**. That means the
conversation between the game and the server is reproduced faithfully — the game cannot tell the
difference — while the insides look nothing like the original. It is written in TypeScript on
Node.js (a widely used programming language and the system that runs it), and keeps its data in
SQLite — a database that is simply a file, with no separate program to run.

RabbitMQ deserves a note, because it is the one piece with no counterpart. Stoic used it to push
events out to players — queue updates, things happening in a battle — the moment they occurred.
The replacement asks for them over plain HTTP instead. That is a fair trade at this community's
size; it would not be at Stoic's.

## Why a revival was possible at all

Two things had to be true, and both were, for reasons that had nothing to do with this project.

**The game was never welded to Steam.** Stoic's forum software doubled as a login system, and the
game could sign in through either that or Steam. Stoic said as much publicly while Factions was
still running. A game that could only ever have authenticated one way would have been a far
harder thing to bring back.

**Adobe AIR outlived Adobe's interest in it.** Factions is built on Adobe AIR — the app engine it
runs inside. Adobe wound the technology down, which is part of what made the game hard for anyone
to keep alive. It was then taken over by HARMAN, a Samsung subsidiary, which released a
maintained kit that is free for non-commercial use. Without that handover there would have been
no supported way to rebuild the game program at all.

In February and March 2022, a group of Factions players worked through both of these on Discord,
along with much else, and established that a revival was worth attempting. Their conclusions are
the foundation this project still stands on. That conversation was a private one, so it is
summarised here rather than quoted.

## How it was rebuilt

The work began with no server source code at all, so the protocol — the fixed set of questions
and answers the game and server exchange — was recovered the long way round: by **recording a
real conversation between the game and a Stoic server**, and then writing something that answers
the same way.

Those recordings are a single afternoon's work: every request in them was made on **15 March
2022**, against one of Stoic's *development* servers rather than the public service, which had
already closed thirteen months earlier. It is a narrow window onto the real thing, and it remains
the authority on what actually goes over the wire. The recordings are a separate download rather
than part of the code, because of their size — see the
[reference captures release](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/releases/tag/reference-captures).

**Stoic later shared the [2013-era source](https://github.com/stoicstudio/tbs-factions-2013/blob/master/LICENSE.md)** of both the original Java server and the game itself.
The shared code is a reference (as noted in the repository's LICENSE.md: "...repository, including code and examples, are for reference and research only. No commercial use is permitted." ) rather than something to copy wholesale — but it answers questions no recording
can, because a recording shows what the server *said* and never why. Several pieces have since
been ported from it properly rather than guessed at: the rating maths that decides how far your
rank moves after a match, much of the renown awarded at the end of a battle, and the rules that
decide who gets paired with whom.

The game itself was treated as a sealed box, and the goal has always been that an unmodified copy
should work — so the server bends to fit the game, not the other way round. (Some later work does
patch the game, but that is a separate effort with its own
[repository](https://github.com/Banner-Saga-Factions/BSF-Client).)

## One thing the game does for itself

During a battle the two copies of the game check what just happened against each other, and a
disagreement stops the match. This was found by experiment in 2022, by a player who altered an
ability's damage and watched the game halt a moment later.

It is worth knowing because of what it means for fair play: a single altered copy cannot quietly
rewrite what took place, because it has to convince the other side too.

## The one decision worth recording

**MySQL gave way to SQLite, in May 2026.** The first version mirrored Stoic's MySQL database
closely. It was replaced because the server lives on a free virtual machine with a gigabyte of
memory, and MySQL is a poor tenant in that space. The planning notes behind both that change and
the deployment that followed were kept privately and are not in the public repository.

---

*Moved here from the server's documentation on 2026-09-19, where it had started to collect
descriptions of current behaviour that belong beside the code.*
