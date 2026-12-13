<p align="center">
  <a href="https://ocy.damt.xyz/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/brand-kit/logo/ocy-sprout-dark.svg" />
      <img src="assets/brand-kit/logo/ocy-sprout-light.svg" width="80" height="80" alt="Ocy logo, a green sprout" />
    </picture>
  </a>
</p>

<h1 align="center">Ocy</h1>

<p align="center">A calm eye break reminder for Windows.</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9P0JGC2QK1P9"><strong>Microsoft Store</strong></a> ·
  <a href="https://github.com/damt-xyz/ocy/releases/latest">Download</a> ·
  <a href="https://ocy.damt.xyz/">Website</a> ·
  <a href="docs/README.md">Docs</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/break-card-dark.webp" />
    <img src="assets/readme/break-card-light.webp" alt="Ocy's short break card on screen: Look left and right, with the sprout character looking left and right and a progress bar" />
  </picture>
</p>

Long screen sessions dry and tire your eyes. About every 25 minutes Ocy shows one illustrated eye exercise for
fifteen seconds, and every hour it asks for a real five-minute break. In between, it stays quiet in the tray.

## What you get

- **Breaks where you are looking.** Breaks appear on the monitor you are working on. The other monitors get a soft
  coloured frame.
- **A natural moment.** When a break is due, Ocy waits up to a minute for a pause in your typing or mouse use. It
  never steals focus.
- **Quiet when it matters.** Presentations and fullscreen videos hold breaks until you are done. In games, a break
  comes as a small card in a calm moment, never mid-fight.
- **Time away counts as rest.** Step away, lock the PC or put it to sleep, and Ocy counts it as a break.
- **Hand-drawn exercises.** Twelve original exercises, gently animated, each described in a sentence or two.
- **Gentle first, firm when you want it.** Start, postpone or skip a long break from its warning, or turn on strict
  mode to keep to the schedule.
- **Light and at home in Windows.** About 3.7 MB of memory while it waits, light and dark themes, Narrator support
  and 40 languages.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/exercises-dark.webp" />
    <img src="assets/readme/exercises-light.webp" width="100%" alt="Ocy's hand-drawn exercises in motion: blinking, looking left and right, rolling the eyes, tracing a figure eight, palming and stretching the arms" />
  </picture>
</p>

## Install

Windows 10 or 11, 64-bit.

- **[Microsoft Store](https://apps.microsoft.com/detail/9P0JGC2QK1P9):** signed, updates itself, and supports
  development. It is a one-time purchase after a 15-day free trial.
- **[GitHub release](https://github.com/damt-xyz/ocy/releases/latest):** download `Ocy-<version>-win-x64.zip`, unzip
  it anywhere and run `Ocy.exe`. Nothing to install.

Ocy appears in the tray as a small green sprout. Click it for settings; right-click to pause, take a break now or
quit. [Install and uninstall](docs/user/install.md) covers the first run, where your settings live and how to
remove Ocy. macOS and Linux are planned; see the [roadmap](ROADMAP.md).

## Privacy

No account and no ads. Ocy works fully offline and keeps its files on your PC. It sends nothing unless you say yes:
an optional anonymous daily summary of its break counts and settings, and a crash report only after it asks.
[Privacy](docs/user/privacy.md) has the details.

## Documentation

- [Install and uninstall](docs/user/install.md)
- [Features and screenshots](docs/user/features.md)
- [The exercises](docs/user/exercises.md)
- [How Ocy decides when to remind you](docs/user/how-it-works.md)
- [Privacy](docs/user/privacy.md)
- [FAQ](docs/user/faq.md)

[All docs](docs/README.md) has the full list, including building from source.

## Contributing

- Issues and ideas are welcome. Before a larger change, open an issue so we can agree on the approach.
- The build must stay at 0 warnings, and new behaviour needs tests.
- [Build from source](docs/development/build-from-source.md) has the steps; project conventions are in
  [AGENTS.md](AGENTS.md).

## Development & AI disclosure

Ocy is designed, directed and maintained by [damt.xyz](https://damt.xyz) with extensive use of generative AI tools, from start to finish: most of the application code and tests, the documentation, the translations, the website, the store listing and other marketing materials, and ongoing maintenance.

This applies only to how Ocy is made and marketed. At runtime Ocy uses no AI model.

Throughout, a real person steers the work and decides what is released.

## License

Licensed under the [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`); see [NOTICE](NOTICE). Ocy is built with [Slint](https://slint.dev) under its Royalty-Free Desktop License v2.0 (with "Made with Slint" attribution) or GPL-3.0 option. Third-party licenses ship in `THIRD-PARTY-NOTICES.txt`; see also [docs/rust/LICENSES.md](docs/rust/LICENSES.md).

Copyright © 2026 [damt.xyz](https://damt.xyz) and contributors. The license covers the code. It doesn't cover the Ocy and damt.xyz
names and logos, so forks should use their own.
