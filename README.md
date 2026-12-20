# slate-wine

> **SlateOS is a fork of [Raye Linux](https://github.com/Raye-Linux) 2.0.** This repository comes from [Raye-Linux/wine](https://github.com/Raye-Linux/wine), renamed and restyled for SlateOS (grey accent, SlateOS logo). Raye Linux's copyright notices and licences are kept as they were; SlateOS's own changes are under the same licences.

The layer that runs Windows programs on SlateOS: a Wine release with
Slate's patches, built as the `slate-wine` package and installed in
`/opt/slate-wine`, out of the way of any other copy on the system.

- `UPSTREAM` the release it is built from
- `patches/` Slate's patches, applied in order
- `capture/`, `audio/` screen capture and audio helpers
- `release/` what the package installs next to it
- `docs/` which games and programs work, and how that was checked
- `tests/` the tests

The French texts come from the release's own catalog: `tools/po-rename.py
tools/names-fr.tsv po/fr.po` applies Slate's names to it when the release
moves.

## Build

    ./build.sh --check    # every patch applies to the release
    ./build.sh            # the .deb lands in out/

## Test

    python3 -m pytest tests

## License

Slate's own code is GPL-3.0-or-later; the patches are LGPL-2.1-or-later,
like Wine. See `LICENSE`.

## Links

- Website: https://slateinside.com
- Discord: https://www.slateinside.com/discord (questions, bug reports, news)
