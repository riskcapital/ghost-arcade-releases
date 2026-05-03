# Ghost Arcade — Releases

Signed Windows installers + notarized macOS DMGs for **Ghost Arcade Pro**, the professional projection mapping + VJ software.

This repo holds the binary artifacts only — no source. Source lives at:
- **Pro** (closed): [github.com/riskcapital/ghost-arcade](https://github.com/riskcapital/ghost-arcade) (private)
- **Community** (open): [github.com/riskcapital/ghost-arcade-community](https://github.com/riskcapital/ghost-arcade-community) (AGPL-3.0)

## Download

Visit [ghostarcade.live/download](https://ghostarcade.live/download) for the latest stable release with installation instructions, or grab directly from the [Releases page](https://github.com/riskcapital/ghost-arcade-releases/releases) on this repo.

| Platform | File |
|---|---|
| Windows 10+ | `Ghost-Arcade-Setup-{version}.exe` |
| macOS 12+ Apple Silicon | `Ghost-Arcade-{version}-arm64.dmg` |
| macOS 12+ Intel | `Ghost-Arcade-{version}-x64.dmg` |

## Verifying signatures

- **Windows**: signed via Azure Trusted Signing under publisher *Risk Capital Media LLC*. Right-click the `.exe` → Properties → Digital Signatures.
- **macOS**: notarized via Apple notarization service. `spctl --assess --verbose Ghost\ Arcade.app` should return `accepted`.

## License

The installers in this repo are distributions of Ghost Arcade Pro, governed by the [Ghost Arcade Pro EULA](https://ghostarcade.live/terms). The Community edition is separately distributed under AGPL-3.0 — see the [community repo](https://github.com/riskcapital/ghost-arcade-community).
