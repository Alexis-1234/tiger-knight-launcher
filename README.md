# Tiger Knight Community Launcher

Unofficial fan project to play **Tiger Knight** (Steam) again on community servers. Not affiliated with NetDragon.

You need Tiger Knight in your Steam library. The game was removed from the Steam store in 2021, so only accounts
that already had it can download it.

## Download

Get `TigerKnightLauncher.exe` from the latest release: **[Releases](../../releases/latest)**.

The launcher isn't signed yet, so Windows warns about it the first time:
- **Your browser** may say the file "isn't commonly downloaded" and block it: open the download list, choose **Keep**
  (in Edge: **⋯ → Keep → Show more → Keep anyway**).
- **Windows** shows "Windows protected your PC": choose **More info**, then **Run anyway**.

Why: Windows trusts programs signed with a paid certificate, and warns about new unsigned ones. Windows Defender
doesn't block it. Updates come through the launcher itself and don't show these warnings again.
To check your download, compare its SHA-256 with the `sha256` in [manifest.json](manifest.json):
`certutil -hashfile TigerKnightLauncher.exe SHA256` in a command prompt.

## What it does

One button does everything:
1. Opens Steam and installs Tiger Knight if it's missing.
2. Points the game's server list to the community server, and applies the fixes you turn on in Settings.
3. Starts the game. Between playtests the server is closed: the button shows when it opens.

It changes only a few files of your install, and keeps a backup of each one. **Settings → Advanced → Restore** puts the
originals back. Steam's "Verify integrity of game files" does the same. No game files are distributed here.

It updates itself: it checks this page when it starts and every 10 minutes.

## Community

- Discord: https://discord.gg/vFjym3e — playtests and bug reports
- Development progress (what's done and what's next, on Trello): https://trello.com/b/6vR5Vnn3/tiger-knight-community-server-progress
