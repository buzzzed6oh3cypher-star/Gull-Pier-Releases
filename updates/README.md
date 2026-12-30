# Gull Pier for Windows

[Published builds](https://github.com/buzzzed6oh3cypher-star/Gull-Pier-Releases/releases) · [Stable channel configuration](windows.json)

The channel is empty until the first stable release is published. A missing release leaves the installed game playable.

## Publishing

1. Create a draft release tagged `vMAJOR.MINOR.PATCH` matching the game version.
2. Attach the installed Windows x64 game as `GullPier.exe` and the complete installer as `GullPier-Setup.exe`. Leave player data and local development files out.
3. Confirm the file sizes and SHA-256 digests against the tested builds before publishing as the latest stable release.

## Launcher contract

Check once at launch while the game is closed. Use the latest stable release from this repository. Ignore drafts, prereleases, older versions and incomplete releases. Require the expected asset name, size and SHA-256 digest from GitHub. Download over HTTPS to a temporary file, verify it and replace the game atomically while holding the same exclusive lock as the game. Leave saves untouched. If the check fails, keep the installed version.
