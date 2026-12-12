<h1 align="center">NitNotch</h1>

> [!NOTE]
> NitNotch is a modified fork of [Boring Notch](https://github.com/TheBoredTeam/boring.notch) by [TheBoredTeam](https://github.com/TheBoredTeam), distributed under the [GNU GPL v3](LICENSE). Changes from the original are recorded in this repository's git history.

NitNotch turns your MacBook's notch into a dynamic music control center with a visualizer and playback controls, plus calendar integration, a file shelf with AirDrop support, and a macOS HUD replacement.

## Installation

**System Requirements:**
- macOS **14 Sonoma** or later
- Apple Silicon or Intel Mac

There are no prebuilt releases yet. Build from source (below).

## Usage

- Launch the app and hover over the notch to expand it.
- Use the controls to manage playback.
- Click the menu bar icon to customize the notch.

## Building from Source

### Prerequisites

- **macOS 15.6 or later**
- **Xcode 26 or later**

### Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Nahom101-1/boring.notch.git
   cd boring.notch
   ```

2. **Open the project in Xcode**:
   ```bash
   open boringNotch.xcodeproj
   ```

3. **Build and run**: press `Cmd + R`.

## TODO before a public release

- [ ] Replace the app icon (`boringNotch/Assets.xcassets/AppIcon.appiconset`) and the original's logo images (`logo`, `logo2`, `theboringteam`) with NitNotch artwork.
- [ ] Set up a release pipeline and, if wanted, a Sparkle update feed with a new EdDSA key (updates are currently disabled).

## 🎉 Acknowledgments

- **[Boring Notch](https://github.com/TheBoredTeam/boring.notch)**: the project NitNotch is forked from, by TheBoredTeam and its contributors.
- **[MediaRemoteAdapter](https://github.com/ungive/mediaremote-adapter)**: Now Playing support on macOS 15.4+.
- **[NotchDrop](https://github.com/Lakr233/NotchDrop)**: instrumental in the first version of the Shelf feature.

For a full list of licenses and attributions, see [THIRD_PARTY_LICENSES](./THIRD_PARTY_LICENSES).
