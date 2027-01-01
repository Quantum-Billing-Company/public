# Quantum Billing: public websites and downloads

Websites, privacy policies and downloads for the apps and games made by [Quantum Billing](https://www.quantum-billing.com/en).
Everything in this repo is served by GitHub Pages at <https://quantum-billing-company.github.io/public/>.

## 🎮 Download our games

**<https://quantum-billing-company.github.io/public/games/>**

This page has the latest version of every game for Android, Windows, Linux and macOS, plus Google Play links and install help, in English and Arabic.

| Game | Android | Windows | Linux | macOS | Web |
|---|:---:|:---:|:---:|:---:|:---:|
| [Quantum Slice](https://quantum-billing-company.github.io/public/ninja/): slice fruit with your body on camera | ✅ Play + APK | ✅ | ✅ tar.gz, .deb | | |
| [Quantum Dash](https://quantum-billing-company.github.io/public/dash/): endless runner you play by running | ✅ Play + APK | ✅ | ✅ tar.gz, .deb | | |
| [Quantum Wing](https://quantum-billing-company.github.io/public/wing/): body-motion space shooter | ✅ Play + APK | ✅ | ✅ tar.gz, .deb | | |
| [Quantum Airforce](https://quantum-billing-company.github.io/public/airforce/): tilt-to-fly fighter jets | ✅ Play + APK | | | | |
| [Happy Birds](https://quantum-billing-company.github.io/angery-nerds/): slingshot physics, 100 levels | ✅ Play + APK | ✅ installer, portable | ✅ AppImage | | ✅ |
| [Zama Sniper](https://codejq.github.io/zama-sniper-native/): open-world sniper (18+) | ✅ Play + APK | ✅ | ✅ | ✅ | |

The download links always point to the newest release. The files and their SHA-256 checksums are in [Releases](https://github.com/Quantum-Billing-Company/public/releases) (Zama Sniper: [its own releases](https://github.com/codejq/zama-sniper-native/releases)).

### Adding a new game version

Create a release in this repo with the tag `<game>-v<version>`, for example `wing-v1.0.2`. The game prefixes are `ninja`, `dash`, `wing`, `airforce` and `happy-birds`. Name the files so the page can find them:

- Android: `*.apk`
- Windows: `*windows*.zip` (Happy Birds: `*windows-setup.exe` and `*windows-portable.exe`)
- Linux: `*linux*.tar.gz` or `*.AppImage`, and `*.deb`

The games page reads the releases through the GitHub API and switches to the new files by itself. No change to the page is needed.

## App websites in this repo

| Folder | App |
|---|---|
| [games/](https://quantum-billing-company.github.io/public/games/) | Games download page |
| [ninja/](https://quantum-billing-company.github.io/public/ninja/) | Quantum Slice |
| [dash/](https://quantum-billing-company.github.io/public/dash/) | Quantum Dash |
| [wing/](https://quantum-billing-company.github.io/public/wing/) | Quantum Wing |
| [airforce/](https://quantum-billing-company.github.io/public/airforce/) | Quantum Airforce |
| [camera/](https://quantum-billing-company.github.io/public/camera/) | Quantum FX Camera |
| [expense/](https://quantum-billing-company.github.io/public/expense/) | Quantum Expense |
| [screen-recorder/](https://quantum-billing-company.github.io/public/screen-recorder/) | Quantum Screen Recorder |
| [stt/](https://quantum-billing-company.github.io/public/stt/) | Quantum STT |
| [voice/](https://quantum-billing-company.github.io/public/voice/) | Quantum Voice |
| [chimera/](https://quantum-billing-company.github.io/public/chimera/) | Chimera vocal synth |
| [ownbook-app/](https://quantum-billing-company.github.io/public/ownbook-app/privacy.html) | Ownbook Reader: privacy policy |
| [ownbook-extension/](https://quantum-billing-company.github.io/public/ownbook-extension/privacy.html) | Ownbook Post Copier: privacy policy |

Contact: [mali@qb-solutions.us](mailto:mali@qb-solutions.us) · [quantum-billing.com](https://www.quantum-billing.com/en)
