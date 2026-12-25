# Cell compatibility files

The `Cell-latest.dmg` asset in the latest GitHub Release is the stable public
macOS download: `https://github.com/p10q/cell-releases/releases/latest/download/Cell-latest.dmg`.
`/cairn/Cairn-latest.dmg` remains an identical compatibility download.
`/cell/CHANGELOG.md` is the
release history. `appcast.xml` remains a compatibility bridge for Cairn
versions released before 2.5.0.

Cell for macOS is free to download and use, but remains proprietary. Cell
Remote is a separate $19.99 App Store purchase for iPhone and iPad.

Current app builds use the signed Sparkle channel configured in the private
Cell source repository. Versioned artifacts and deltas live in the opaque
Sparkle directory; this directory exposes only the stable latest download and
compatibility files.
