# Tiger Knight Community Launcher

Unofficial fan project to play **Tiger Knight** (Steam) again on community servers. Not affiliated with NetDragon.

You need Tiger Knight in your Steam library. The game was removed from the Steam store in 2021, but if you ever
played it, it's still in your library, even uninstalled. Accounts that never had it can't download it anymore.

## How to play

You don't need a GitLab account, and there's nothing else on this page to download.

1. **Download the launcher:**
   **[⬇ TigerKnightLauncher.exe](https://gitlab.com/tiger-knight-revival/tiger-knight-launcher/-/releases/permalink/latest/downloads/TigerKnightLauncher.exe)**
   (always the latest version). It's a single file: no installation.
2. **Open it.** It isn't signed yet, so Windows warns about it the first time:
   - **Your browser** may say the file "isn't commonly downloaded": open the download list and choose **Keep**
     (in Edge: **⋯ → Keep → Show more → Keep anyway**).
   - **Windows** shows "Windows protected your PC": choose **More info**, then **Run anyway**.
3. **Press PLAY.** Your Steam account is your game account: no registration.

You only download it once: the launcher updates itself, without these warnings.

## Found a bug?

That's what the playtest is for: anything that doesn't work the way you remember.

- **In the launcher: Report a bug.** Write what you were doing just before and what went wrong (e.g. "my hero
  stopped attacking after I pressed F5"). It sends your Steam ID and your last battle with it, so we can see what
  happened. It works while the server is open.
- **Or on Discord:** https://discord.gg/vFjym3e — screenshots and videos help a lot.

One bug per report, please.

## Is it safe?

Windows trusts programs signed with a paid certificate, and warns about new unsigned ones. Windows Defender
doesn't block it. To check your download, compare its SHA-256 with the `sha256` in [manifest.json](manifest.json):
`certutil -hashfile TigerKnightLauncher.exe SHA256` in a command prompt.

## What it does

One button does everything:
1. Opens Steam and installs Tiger Knight if it's missing.
2. Points the game's server list to the community server, and applies the fixes you turn on in Settings.
3. Starts the game. Between playtests the server is closed: the button shows when it opens.

It changes only a few files of your install, and can undo every change. **Settings → Advanced → Restore** puts the
originals back. Steam's "Verify integrity of game files" does the same. No game files are distributed here.

It updates itself: it checks this page when it starts and every 10 minutes.

## Community

- Discord: https://discord.gg/vFjym3e — playtests and bug reports
- Development progress (what's done and what's next, on Trello): https://trello.com/b/6vR5Vnn3/tiger-knight-community-server-progress
