# Pingal Machas — OpenArena 0.8.8 assets

This repository hosts the `baseoa` game data used by the Pingal Machas WebRTC
client. It is not a standalone game distribution; it exists so the browser
client can fetch the pk3 files from a CORS-enabled URL.

## Source

The files are extracted from the official **OpenArena 0.8.8** package:

- Download: <https://download.tuxfamily.org/openarena/rel/088/openarena-0.8.8.zip>
- SHA-256 of the full zip: `5a8faf7f5b51f351b0a1618c06b6b98a5f1a6758f1d39818de2c87df2a0bac4a`
- OpenArena source and game code: <https://github.com/OpenArena>

Only the following stock `baseoa` pk3s are included:

```text
pak0.pk3
pak1-maps.pk3
pak2-players.pk3
pak4-textures.pk3
pak6-misc.pk3
pak6-patch085.pk3
pak6-patch088.pk3
```

The mature player models and Team Arena extras are intentionally omitted.

## License

OpenArena is licensed under the GNU General Public License, version 2. The
included `COPYING` file is the license distributed with the official 0.8.8
package. OpenArena's game data and code are free software; see
<https://openarena.ws> and <https://github.com/OpenArena>.

## Usage

The Pingal Machas client fetches these files from `raw.githubusercontent.com`:

```text
https://raw.githubusercontent.com/anshuman-ecc-eth/pingal-machas-assets/main/baseoa/pak0.pk3
...
```

`SHA256SUMS` records the integrity of each pk3.
