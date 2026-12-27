<div align="center">
  <img src="readme/icon.png" alt="Starkfin app icon" width="128" height="128">
  <h1>Starkfin for Samsung TVs</h1>
  <p>A <a href="https://jellyfin.org">Jellyfin</a> app for Samsung TVs, built on <a href="https://github.com/MoazSalem/litefin">litefin</a> by Moaz Talaat. It looks and works like <a href="https://github.com/Starker3/Starkfin">Starkfin</a> for Apple TV.</p>
  <p><a href="https://starkfin.app/samsung-tv/"><b>Install guide</b></a> · <a href="https://github.com/Starker3/Starkfin-other/releases/latest/download/Starkfin-Samsung.wgt">Download</a> · <a href="https://starkfin.app">starkfin.app</a> · <a href="https://starkfin.app/support/">Support</a></p>
</div>

<p align="center"><img src="readme/tv-home.jpg" alt="Starkfin's Home screen on a Samsung TV: a large picture of the episode in focus, with Continue Watching underneath" width="100%"></p>

This repository is called Starkfin-other. On the TV, the app is called **Starkfin**. The repository holds two things:
- **Update files:** the signed files the app downloads to update itself, served from GitHub Pages under `updates/`.
- **Source code:** each [release](https://github.com/Starker3/Starkfin-other/releases) has the installable package and an archive of the code it was built from.

Most development happens in a private repository, and each release is published here. Issues and pull requests are welcome. Accepted changes go into the next release. For help with the app, see [starkfin.app/support](https://starkfin.app/support/).

## What it adds to litefin

<table>
  <tr>
    <td width="50%"><img src="readme/tv-whos-watching.jpg" alt="Who's Watching on a Samsung TV, with a profile picture for each person"></td>
    <td width="50%"><img src="readme/tv-film.jpg" alt="A film's page on a Samsung TV, with its artwork, details and Play button"></td>
  </tr>
  <tr>
    <td><b>Profiles.</b> A Who's Watching screen, with optional PINs. A profile is Full or Restricted, and a Restricted profile only sees titles at or under its rating limit.</td>
    <td><b>The Starkfin look.</b> Home, title pages, Settings and pop-ups are laid out like the Apple TV app, with a side menu and full-width artwork.</td>
  </tr>
  <tr>
    <td><img src="readme/tv-show.jpg" alt="A show's page on a Samsung TV, with its seasons and episodes"></td>
    <td valign="middle"><b>Requests.</b> Find titles that aren't in the library and request them through Seerr (Jellyseerr or Overseerr). This goes through the <a href="https://github.com/n00bcodr/Jellyfin-Enhanced">Jellyfin Enhanced</a> plugin, so the app needs only your Jellyfin sign-in.<br><br><b>The player.</b> Long-press a poster for a menu. The app remembers the quality you last picked, tells you when the stream stalls, and turns subtitles back on when you skip back.<br><br><b>Updates inside the app.</b> See <a href="#updates">Updates</a>.</td>
  </tr>
</table>

Everything else comes from litefin, including playback, subtitles, Live TV, music and the plugins. Its [README](https://github.com/MoazSalem/litefin#readme) lists all of it.

## Installing

The app isn't in the Samsung or LG store. You install it once from a computer with [Apps2Samsung](https://apps2samsung.com/), using the latest [Starkfin-Samsung.wgt](https://github.com/Starker3/Starkfin-other/releases/latest/download/Starkfin-Samsung.wgt). The [install guide](https://starkfin.app/samsung-tv/#install) on starkfin.app has the steps. From then on, the app keeps itself up to date from this site.

It has been tested on Samsung TVs running Tizen 6 and Tizen 9. The source also has litefin's builds for other devices (LG webOS, Android TV and desktop), but they haven't been tested as Starkfin-other.

## Updates

The app checks this site for new versions. You can change how it updates under **Settings › Updates**.

- **Channel:**
  - **Stable** gets releases that have passed testing.
  - **Test** also gets newer builds before they're ready.
- **Automatic updates:**
  - On: a new version downloads in the background and starts the next time the app opens.
  - Off: use **Check now**.
- **Older versions:** go back to a recent release, or to the version that came with the install.

Each update has a list of its files, signed with Ed25519. Before it uses anything, the app checks the signature and every file's SHA-256 fingerprint. If an update fails to start, the app goes back to the version it was using before.

Only Samsung TVs get updates for now.

## Licence

Starkfin-other's code is licensed under the [Mozilla Public License 2.0](LICENSE), like litefin. Changes made for Starkfin-other are Copyright (c) 2026 Starkfin contributors.

The MPL doesn't cover the Starkfin name, logo, icons, screenshots or other artwork. They are Copyright (c) 2026 Starker3, all rights reserved. [ARTWORK.md](ARTWORK.md) lists them, along with the images that come from someone else.

The fonts and libraries it bundles keep their own licences. They're listed in the app under **Settings › Open-source licences** and in each source archive.

The films and shows in the screenshots are made up, for illustration only. Jellyfin is a trademark of the Jellyfin project. This app isn't affiliated with Jellyfin, Samsung or litefin.
