# Stoic forum archive

> 🤖 **Written with AI.** Drafted with Claude (Anthropic) for the community project. Nobody
> reviews a wiki page — if something here is wrong, please
> [open an issue](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues) or say so on
> [Discord](https://discord.gg/Jf3FNpV8gv).

The official Factions forums at `stoicstudio.com/forum` are gone. Years of strategy guides,
balance arguments, patch notes and community history went with them, and the links that pointed
at them now lead nowhere.

Copies survive in the [Internet Archive](https://web.archive.org/). This page is the home for
bringing the most-needed ones back into a form people can read and link to.

## Why these posts, and not the other 1,700

Around **1,750** forum threads have a copy in the Internet Archive. Almost all of them are
ordinary conversation. The ones worth rescuing first are the ones **people are still trying to
reach**: the [Banner Saga wiki](http://bannersaga.wikidot.com/) — still online, still read — links
out to the old forums in **33 separate links**, pointing at **28 threads** between them. Every one
of those links is currently a dead end for a reader.

That is the first batch, listed below.

## How a post is rescued

The old forum software kept a plain, printer-friendly copy of each thread at an address of the
form `…/forum/archive/index.php/t-<number>.html` — no scripting, and usually the whole thread on
one page. That is the copy to fetch from the Internet Archive, because converting it is
straightforward.

Two things to watch, both of which will quietly cost you material if you assume otherwise:

- **Long threads are split across several pages.** Thread 59, for instance, runs to eight:
  `t-59-p-2.html` through `t-59-p-8.html`, listed under a "Pages" heading at the top. A converter
  that fetches only `t-<number>.html` keeps the first page and loses the rest **without reporting
  an error**. Most threads in the batch below are single-page, which is exactly why this is easy
  to miss.
- **The printer-friendly copy is not the whole post.** It drops images, and it drops the
  formatting that shows who was quoting whom. Where either matters, the ordinary
  `showthread.php` capture has them and is worth fetching alongside.

From there it becomes a page here, with **every author's name kept as they wrote it**. These are
other people's words, preserved on their behalf; attribution is not optional and is not tidied
away.

## What is being preserved, and on whose behalf

These are Stoic's forums and the community's own writing. Keeping a readable copy of a site that
no longer exists is preservation, in the same spirit as keeping the game playable. Nothing here is
claimed as anyone's own work.

If you wrote one of these posts and would rather it were not here, say so on
[Discord](https://discord.gg/Jf3FNpV8gv) or
[open an issue](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues) and it will be
removed.

## The first batch

**Guides and discussion**

| Thread | Title |
|---|---|
| 263 | Your Guide to Combat (for both new players and experts) |
| 381 | Trev's high-concept The Banner Saga guide |
| 512 | Ranking / ELO |
| 519 | Trevor's getting-started guide and assorted videos |
| 868 | *(title not recorded in the link)* |
| 870 | Your General Guide to Combat |
| 871 | Your Guide to Strand — upgrading characters and building a team |
| 872 | Special Game Mechanics — Pillage! and The Horn |
| 873 | Your Guide to Units |
| 874 | Fan-made Guides — a library and submission area |
| 967 | Tirean the Klutz "how to" video series |
| 997 | New Vikings Start Here! — compilation of official and fan-made guides |
| 1010 | Calling all Streamers! |
| 1018 | The Banner Saga Factions is now Open to All! |
| 1036 | Slimsy's Compact Guide to Factions Strategy |
| 1125 | Factions Battle Planner (build calculator) |
| 1234 | Four Lenses for Thinking About Strength |
| 1309 | Terms and Abbreviations, or the Official TBS:F Jargon Thread |
| 1779 | Unit Familly Grid |

**Patch notes**

| Thread | Title |
|---|---|
| 768 | Build 1.5.7 |
| 815 | Build 1.5.35 |
| 853 | Build 1.5.59 |
| 975 | Build 1.5.92 |
| 1457 | Build 1.6.57 |
| 1532 | Build 1.7.43 |
| 1574 | Build 1.7.49 |
| 1664 | Build 1.8.95 |
| 1790 | Build 1.10.51 |

### Notes on the list

- **Thread 1309 has already been converted once.** pieloaf did it in 2022 as a proof that the
  approach works, and that conversion is the model the rest follow.
- **Thread 1664 covers two builds in one post.** It is titled "Build 1.8.95" and contains the
  release notes for 1.8.95 and 1.8.50 together, which is why the old wiki links to it twice under
  two different build numbers. Both links are correct.
- **Five threads are linked from more than one place** on the old wiki, which is why 33 links
  point at only 28 threads.
- **Four threads — 263, 381, 512 and 519 — have no printer-friendly copy in the archive's index.**
  All four do have an ordinary `showthread.php` capture, so the material is not lost; it simply
  has to be fetched a different way. Whether each converts cleanly will be recorded here once each
  has actually been tried, not guessed at.

## Earlier work

pieloaf began this in 2022 while reading the Banner Saga wiki and running into the dead links,
converting one thread by hand as a proof of concept and inviting others to add to it.

That work lived in a repository which has since been renamed and made private, so the links
recorded against it are no longer reachable. This page is where it continues.

---

*Tracked as [issue #31](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues/31).*
