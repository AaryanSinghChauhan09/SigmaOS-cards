# SigmaOS cards

> Forked from SigmaOS/cards (MIT). See `SIGMAOS_FORK.md`.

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

MIT
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-cards) - Full Wiki documentation for all SigmaOS components

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — SigmaOS-aether
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — SigmaOS-aether.nvim
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — SigmaOS-amiga-screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — SigmaOS-app-env
- [SigmaOS-archs](https://github.com/AaryanSinghChauhan09/SigmaOS-archs) — SigmaOS-archs
