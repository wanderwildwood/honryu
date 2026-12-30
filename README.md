<img src="screenshots/icon-512.png" width="96" alt="">

# Torrents

A BitTorrent client in black and white, with nothing that slides. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 9 or later.

| | | | |
|---|---|---|---|
| ![Torrents](screenshots/1-torrents.png) | ![Adding a torrent](screenshots/2-add.png) | ![Details](screenshots/3-details.png) | ![Settings](screenshots/4-settings.png) |

## Features

- **Add torrents:** from magnet links or `.torrent` files, and choose which files to fetch.
- **Order and timing:** sequential download, a scheduler and speed limits.
- **Feeds:** follow RSS feeds.
- **Proxy:** set one, with a kill switch.
- **Make your own:** create torrents from your files.
- **E Ink look:** black on white or white on black, with no shadows, ripples or slides.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- Everyone else in a torrent can see your internet address. To hide it, use a VPN, or set a proxy and turn on **Require proxy for all connections**.

## Install

Download [honryu.apk](https://github.com/wanderwildwood/honryu/releases/latest/download/honryu.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium). Updates keep your torrents, and it installs beside LibreTorrent.

## Privacy

No account and no analytics. The trackers and the public DHT network learn what you are downloading, and links and RSS feeds you add are fetched from their sites. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleBaseRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

A fork of [LibreTorrent](https://gitlab.com/proninyaroslav/libretorrent) by Yaroslav Pronin, whose client this is. libtorrent by Arvid Norberg (BSD), libtorrent4j by Alden Torres (MIT), Lato by Łukasz Dziedzic (SIL Open Font License 1.1), inside Mudita's [MMD](https://github.com/mudita/MMD).

[GPL-3.0-or-later](LICENSE.md), as LibreTorrent is. Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
