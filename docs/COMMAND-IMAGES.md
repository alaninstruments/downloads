# Adding COMMAND update images

Keep the customer Downloads page focused on Windows, Mac, version and Download. Images are optional supporting material. Use a real approved COMMAND screenshot; do not generate or invent product interfaces.

## Image in a GitHub release changelog

A publisher can add a short changelog and an approved screenshot to the release notes using GitHub’s editor. Keep screenshots free of private paths, account data and credentials. A release-note image stays on the GitHub release page: the Downloads website does not render release-note HTML or remote images automatically.

## Image on the Downloads website

The existing website has an optional local image slot, independent of the Releases API:

- Website repository: alaninstruments/customer-portal.
- Source file: downloads/assets/downloads/command-interface.webp.
- Recommended size: 1600 × 900 pixels (16:9), sRGB, optimized WebP. Use quality 80–90 as a starting point; inspect interface text and use lossless WebP if needed.
- Preserve the complete interface and aspect ratio. Do not crop important controls.
- Slot metadata and descriptive alt text: scripts/build-downloads.mjs, imageSlots.command.
- Built public location: /assets/downloads/command-interface.webp.

1. Obtain approval for the exact screenshot. Add or replace the file on a dedicated website feature branch.
2. Update alt text and dimensions if needed. Keep the file static and first-party; do not change the GitHub parser or security headers to load external images.
3. Run npm test and npm run preview:downloads (npm.cmd in PowerShell). Check desktop/mobile layouts, readable image text, keyboard activation, focus, Escape/Close and reduced motion.
4. Open a PR with a screenshot preview and obtain the required merge/deployment approval. Publishing an installer alone does not deploy static image changes.
5. After the approved site deployment, verify the live image and larger preview, plus both installer links. Record what image changed in the update handoff.

If no approved file exists, leave the slot empty: the build emits no image container. Removing the file and rebuilding disables it. If the request fails at runtime, the figure is hidden. The image opens in an accessible native modal and closes with Escape or Close preview; focus returns to the trigger.

For a fuller guide, read downloads/images documentation in the website repository at docs/DOWNLOADS-IMAGES.md. SpaceDrum and manual-cover slots are documented there as well. Adding a screenshot does not change release approval, installer hashes, manual versions, compatibility or authentication.
