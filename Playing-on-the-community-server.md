# Playing on the community server

> 🤖 **Written with AI.** Drafted with Claude (Anthropic) for the community project. Nobody
> reviews a wiki page — if something here is wrong, please
> [open an issue](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues) or say so on
> [Discord](https://discord.gg/Jf3FNpV8gv).

> ### ⚠️ There is no download right now
>
> The community game files have been taken down while the build is reworked. This page explains
> what playing involves and what it needs, but **you cannot install the game from here today**.
> Ask on [Discord](https://discord.gg/Jf3FNpV8gv) for where things stand.

> This is a community project. It is not run by Stoic Studio, and nothing here is official.

## What you will need

- **A Windows PC.** There is no Mac or Linux version — the game was only ever built for Windows.
- **The Steam program, installed and running.** You do *not* need to own Factions, and you can no
  longer buy it. But the game still asks Steam who you are as it starts, so if Steam is not
  running it stops with a "Steam was unable to initialize" message and goes no further.
- **The game files.** Not available at the moment — see the notice above.

## Starting it

Launching game if you have it on Steam? See these [steps on Discord](https://discord.com/channels/286580746200678400/319914462893047810/1553847058169864383)

Launching game if you do not have it on Steam:

Download a [copy of the game here](https://github.com/Banner-Saga-Factions/BSF-Client/releases).

The game is started by a small script that points it at the community server instead of Stoic's
old one. Run by hand, that is a single line typed into PowerShell — the Windows command-line
tool — from inside the folder holding the game:

```powershell
& '.\The Banner Saga Factions.exe' --server https://bsf-server.duckdns.org/ --steam true --factions
```

On Windows 11, the folder holding the game is likely:
"C:\Program Files (x86)\Steam\steamapps\common\The Banner Saga Factions\win32"

The address has to end in a slash. Without it the game joins the address and the page name
together wrongly and never reaches the server.

> **Read a script before you run it.** That applies here as much as anywhere — open it in Notepad
> first and check it does what this page says it does.

**Do not unpack the game files over a copy of Factions installed from Steam.** Put them in a new
folder of their own, for example `Factions-testing`, so your Steam copy is left alone and you can
delete this one at any time. The two do share a single settings folder, so settings and cached
data carry across between them.

Windows may also warn you the first time, because these files are not signed by a recognised
publisher. Your antivirus may object for the same reason.

## Finding an opponent

Factions is two players against each other, so you need somebody to play with — and the player
base is small. **Arrange a game before you sit down to play**:
**[join the Discord](https://discord.gg/Jf3FNpV8gv)** and say you are looking for one. Queueing on
your own and hoping works far less often than asking.

Your first sign-in creates your account automatically — there is nothing to register. You start
fresh: the original rosters went down with Stoic's servers and could not be recovered.

## If something goes wrong

Ask on [Discord](https://discord.gg/Jf3FNpV8gv), or
[open an issue](https://github.com/Banner-Saga-Factions/BSF-Custom-Server/issues). Say what you
did, what happened, and what you expected instead.

See also **[[Player FAQ]]**.

## What works, and what is coming

Deliberately not listed here, because it changes and this page would go stale:

- **What works today** — the
  [server's README](https://github.com/Banner-Saga-Factions/BSF-Custom-Server#readme).
- **What is being worked on** — the
  [roadmap board](https://github.com/orgs/Banner-Saga-Factions/projects/3/views/8).
