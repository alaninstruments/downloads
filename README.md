# SpaceDrum downloads

Official downloads for SpaceDrum owners. Everything here is signed by SpaceDrum.

## COMMAND app

The COMMAND app is the companion app for your SpaceDrum.

| Computer | File |
|---|---|
| Mac (Apple Silicon and Intel) | the `.dmg` on the latest release |
| Windows (64-bit) | the `.exe` on the COMMAND release |

Open [ALAN Downloads](https://downloads.alaninstruments.com/) and choose Windows or Mac. The website selects the latest approved installer for each platform.

## SpaceDrum software updates

Software updates for the instrument are `.spd` files. They are encrypted and signed: only a SpaceDrum can open one, and a changed file is refused.

1. Download the `.spd` file from the latest release marked **Instrument update**.
2. Copy that one file onto a USB drive.
3. Plug the drive into your SpaceDrum and switch it off and on again.
4. The update installs while the instrument starts. Remove the drive when it finishes.

Install one update at a time, and keep the previous version's file in case you want to go back.

## Check your download

Each release lists a checksum for every file. On a Mac or Linux computer run `shasum -a 256 <file>` and compare the result with the release notes.

## Help

Questions or problems: info@alaninstruments.com

## Manual

[Download the manual PDF](https://downloads.alaninstruments.com/#documentation) · [Manual versions and changes](docs/MANUAL-CHANGELOG.md)

## Publishing and agent handoff

- [Publishing contract](docs/PUBLISHING.md): how approved installer uploads reach the website.
- [COMMAND image instructions](docs/COMMAND-IMAGES.md): how approved screenshots are added to release notes or the website.
- [Manual agent handoff](docs/MANUAL-AGENT-HANDOFF.md): how to publish an updated manual PDF so it appears on Downloads.

Use GitHub Releases for customer files. Editing this README alone does not update the website catalog. No new repository is needed.
