# SigmaOS cards

![Cards in the Baize series](share/screenshots/baize.png)

Klondike solitaire for SigmaOS, built with C++ and Qt Quick. Draw three, no limit on passes, in four card series.

| | |
| --- | --- |
| ![Phosphor](share/screenshots/phosphor.png) **Phosphor** follows your SigmaOS theme | ![Baize](share/screenshots/baize.png) **Baize** is felt, ivory, and brass |
| ![Riso](share/screenshots/riso.png) **Riso** prints two inks on paper | ![Nocturne](share/screenshots/nocturne.png) **Nocturne** is gold on a night sky |

## Play

Click a card, then where it goes, or drag it. A double click sends a card to the best place it can go. Once nothing is hidden and the stock is spent, the rest of the cards go home by themselves. The game saves after every move.

| Key | Action |
| --- | --- |
| Arrow keys | Move around the table |
| Space / Enter | Pick up or put down |
| F | Send to the best place |
| D | Draw from the stock |
| Escape | Put the cards back |
| H | Hint |
| Ctrl+Z | Undo |
| N | New game |
| 1–4 | Card series |
| ? | Show shortcuts |
| Q | Quit |

## Build

Needs CMake, a C++17 compiler, and Qt 6 base, declarative, SVG, and Wayland.

```bash
bin/build
bin/test
build/cards open
```

`cards inspect` prints the saved game and `cards deal [SEED]` prints a fresh one, both without a display and with `--json` if asked.

## License

GPL-3.0-or-later
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-cards) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer
