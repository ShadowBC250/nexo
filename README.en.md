<p align="center">
  <img src="marca/gerado/banner-readme.jpg" alt="Nexo" width="100%">
</p>

<p align="center">
  <b>The community's recomps, ports and emulators in one place.</b><br>
  Discover, install, update and play — straight from each developer's GitHub.
</p>

<p align="center">
  <a href="https://github.com/nexolauncher-glitch/nexo/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/nexolauncher-glitch/nexo?label=version&color=3b7bff"></a>
  <img alt="Windows and Linux" src="https://img.shields.io/badge/Windows%20%7C%20Linux-x64-555">
  <a href="LICENSE"><img alt="Free" src="https://img.shields.io/badge/use-free-2ea44f"></a>
</p>

<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

---

![Nexo home](docs/capturas/inicio.jpg)

## What is Nexo

Over the last few years the community has turned classic console games into programs that run
**natively on PC**: static recompilations (*recomps*) and *ports* — Zelda 64, Sonic Unleashed,
Bloodborne, Tears of the Kingdom and many more. Each one lives in its own repository, with its own way
to install, update and set up the game.

**Nexo** brings all of that together in a lightweight launcher for Windows and Linux:

- a **catalog of 2,800+ projects for 1,700+ games** and 20+ emulators, with covers, banners and stars;
- **one-click install and updates**, always downloaded from the official release of each project;
- **SHA-256 checks** on every file, and it **never deletes your saves**;
- a **TV mode** with full controller support, for the couch or the Steam Deck.

### Add any project, without waiting for anyone

A new recomp or an emulator that isn't in the catalog yet? **Paste the repository link into "Add game"
(or "Add emulator") and you're done**: Nexo installs, updates and organizes it like any other, right on
your machine, without waiting for the Nexo admins to add it. Works with GitHub, Codeberg and other
Forgejo/Gitea hosts, for recomps, ports and emulators.

> Nexo **does not ship games, keys, firmware or BIOS files**. Catalog projects ask for your own copy
> of the game; Nexo only downloads what the developer published and keeps it organized for you.

## Features

**Discover and organize**
- Two universes: **PC** (recomps and ports) and **Emulators**, each with its own Home, Library,
  Favorites and Discover.
- Search, filters by console, platform and genre, sorting by popular, recent or A–Z.
- **One card per game**: the many recomps and ports of the same game stay together. On the game page
  they're listed from most to least recommended (downloadable and most-starred first), with each
  one's source console and systems.
- Automatic covers and banners from [SteamGridDB](https://www.steamgriddb.com), with no setup; or your own.
- Add any project from a GitHub, Codeberg or other Forgejo/Gitea link.

**Install and update safely**
- Picks the right file for your system automatically; you can choose another.
- Resumable downloads with the published SHA-256 checked.
- Each version lives in its own folder. The previous one stays until you decide to delete it, so you
  can roll back or **pin** a version.
- Your saves and files are carried to the new version; anything an update would overwrite is backed up
  first.
- **Automatic recipes** for projects that need setup: Nexo runs the setup, builds shaders and can even
  **assemble the game from your Switch NSP/NSZ files**, with no external tools.
- **Stable and test versions side by side**: when a project publishes nightlies, install both. Each
  has its own folder and updates (the test one only gets nightlies), on the same card, with
  **Stable** and **Testing** badges.

**Play**
- Play directly or through the project's own launcher, with play time tracked.
- **Automatic save backups** (before every update and on uninstall), with restore.
- **Add to Steam** with the game's cover: the shortcut opens through Nexo, keeping version, Proton and
  play time.
- On Linux, Windows-only games run through **Proton, umu-run or Wine**.

**Disk space**
- **Storage** tab: how much Nexo takes up on each drive, game by game and version by version, with
  each folder's path. A bar per drive splits PC games, emulators, old versions, saves, downloads and
  other programs.
- **Details of any folder**, like a disk analyzer: largest first, down to the file.
- **Cleanup suggestions** that never touch saves: old versions that can go without losing anything of
  yours, kept downloads and install leftovers. Before deleting, a list of what will go.
- Before downloading, it checks the game fits on the drive.

**Collections and news**
- **Collections by franchise**: 130+ series (Zelda, Mario, Sonic, Resident Evil...), each with its
  games and, for each game, the recomps and ports that exist.
- **News** tab with highlights from 20 Brazilian gaming sites; you choose which to follow, and each
  story opens on its site.

**Community**
- 1–5 ratings and comments from players, on each project page and in the Community tab.
- Sign in with Discord; it's optional and nothing is posted there. [Privacy](docs/privacidade.md).

**Look and comfort**
- Dark or light theme, Portuguese or English.
- **TV mode**: fullscreen, larger UI and complete controller navigation. Turns on by itself in Steam
  Deck's Game Mode, or with one click on the TV button.
- Nexo updates itself from this repository's releases, always asking first, and only accepts
  versions signed by Nexo.

## Update from Game Mode (optional, Linux only)

In Steam's Game Mode (Steam Deck, BC-250, Bazzite, SteamOS...) you can see that a Nexo game has a new
version and update it right there, with just the controller, without going to the desktop:

1. The game's card shows an **Update** badge when a new version is out.
2. The game's options get an **Update** button. Nexo downloads, checks and switches the version in the
   background, and the TV shows only a progress bar.
3. At the end you see **Game updated**, and the Steam shortcut already opens the new version. You can
   **Cancel** midway: the previous version stays in use.

What each combination gives you:

| Installed | What happens |
|---|---|
| Nexo only | Same as always: update from the Nexo window. |
| Nexo + [BCOS Temas](https://github.com/ShadowBC250/bcos-temas) | The theme works as usual, with no badge or update button. |
| Nexo + BCOS Temas + [nexo-ponte](https://github.com/ShadowBC250/nexo-ponte) | **Update** badge, **Update** button and progress bar in Game Mode. |

nexo-ponte is a Decky Loader plugin and needs Nexo 1.7.0 or newer. On Windows none of this shows up,
and Nexo stays the same.

**Switch version and delete old versions from the TV.** Each Nexo game's "•••" menu also gets:
- **Switch version**: go back to a kept version (or forward again); saves move along.
- **Delete old versions**: shows how much space it frees and deletes versions not in use. The version
  in use is never deleted, and this can't be undone.

Only one operation runs at a time: if another update is running (TV, window or `nexo-cli`), Nexo says so
and waits. Needs nexo-ponte 0.2.0 or newer.

| Update badge | Update | Game updated |
|---|---|---|
| ![Update badge](docs/capturas/gamemode-selo-update.png) | ![Update](docs/capturas/gamemode-atualizar.png) | ![Game updated](docs/capturas/gamemode-atualizado.png) |

## Screenshots

| Discover | Game page |
|---|---|
| ![Discover](docs/capturas/descobrir.jpg) | ![Game page](docs/capturas/jogo.jpg) |
| **Library** | **Downloads** |
| ![Library](docs/capturas/biblioteca.jpg) | ![Downloads](docs/capturas/downloads.jpg) |
| **Collections** | **News** |
| ![Collections](docs/capturas/colecoes.jpg) | ![News](docs/capturas/noticias.jpg) |
| **Emulators** | **TV mode** |
| ![Emulators](docs/capturas/inicio-emuladores.jpg) | ![TV mode](docs/capturas/modo-tv.jpg) |

**Every project for a game, from most to least recommended**

![Projects for a game](docs/capturas/projetos.jpg)

**Stable and test versions of the same project, each with its own updates**

![Stable and test versions](docs/capturas/canais.jpg)

**Storage: how much each game takes up and what you can free**

![Storage](docs/capturas/armazenamento.jpg)

![Storage, game by game](docs/capturas/armazenamento-jogos.jpg)

## Install

Get the latest version from **[Releases](https://github.com/nexolauncher-glitch/nexo/releases/latest)**.

### Windows 10/11 (64-bit)
1. Download `Nexo-…-Instalador-Windows.zip` and **extract it** (right-click → **Extract All**).
2. Run **`Instalar Nexo ….exe`** and follow the steps.
3. The first time, Windows may show **"Windows protected your PC"**, because Nexo does not have a paid
   code-signing certificate yet. Click **More info → Run anyway**.

### Linux (any x64 distro)
1. Download `Nexo-…-Instalador-Linux.tar.gz` and **extract it** (right-click → **Extract here**).
2. Run **`Instalar-Nexo-…`** and follow the steps. From a terminal:
   ```bash
   tar -xzf Nexo-*-Instalador-Linux.tar.gz && ./Instalar-Nexo-*
   ```
3. For games that only have a Windows build, install **Proton** (through Steam) or **umu-launcher**.

The same package runs on Ubuntu, Fedora, Arch, Mint, SteamOS, Bazzite, CachyOS and others, with nothing
to install first.

The installer asks where the program, PC games, emulators, your emulator games and save backups go
(everything in one folder is recommended) and creates the shortcuts:

![Nexo installer](docs/capturas/instalador-en.jpg)

On the Steam Deck and other systems with Steam's Game Mode, use **Settings → Add Nexo to Steam** to open
it in TV mode straight from Game Mode.

### Updates
Nexo checks for new versions when it opens and every few hours. When one is out, it shows what's new and
asks before updating. The download comes from this repository's releases; Nexo checks the version's signature and the
package's SHA-256 before replacing any file.

## FAQ

**Is Nexo piracy?** No. It doesn't host or download commercial games. Catalog projects are free
programs published by their authors on GitHub, and each one asks for game files you already own.

**Where are the games stored?** In the folders you pick in the installer or under **Settings →
Folders**: one for PC games and one for emulators (by default `Nexo/Jogos/PC` and
`Nexo/Jogos/Emuladores` in your home folder). Each game gets one folder per version.

**How do I uninstall Nexo?** On Windows, **Settings → Apps → Nexo**; on Linux, right-click Nexo in the
applications menu → **Uninstall Nexo**. Only the program and shortcuts go away: games, emulators and
saves stay where they are.

**Does uninstalling a game delete my saves?** No. Nexo only deletes files it installed itself, and shows
you what will go first.

**I found a project that isn't in the catalog.** Use **Add game** (or **Add emulator**) with the
repository link: it works right away, in your Nexo. If you'd like it in everyone's catalog, open an
*issue* here.

## Command line

Nexo ships with `nexo-cli` for scripts and servers: `nexo-cli ajuda` lists everything. The main commands
are `lista`, `instalar <id>`, `verificar`, `atualizar`, `jogar <id>`, `remover <id>` and `espaco`.

## Credits and license

- Catalog built by Nexo's own curation from public sources on the internet; art from
  [SteamGridDB](https://www.steamgriddb.com).
- UI made with [Slint](https://slint.dev).
- [Inter](https://rsms.me/inter/), [Sora](https://github.com/sora-xor/sora-font) and
  [Lora](https://github.com/cyrealtype/Lora-Cyrillic) fonts (SIL OFL).
- [Lucide](https://lucide.dev) (ISC) and [Simple Icons](https://simpleicons.org) (CC0) icons.
- Each catalog project belongs to its authors, and the games to their companies.
- The libraries used and their licenses ship in `TERCEIROS.txt`, inside every package.

Nexo is **free and closed source**: use it and share the official package as you like, without
modifying or selling it (see the [license](LICENSE)). What changed in each version is in the
**[CHANGELOG](CHANGELOG.md)**.

<p align="center"><a href="https://slint.dev"><img alt="Made with Slint" src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" height="40"></a></p>
