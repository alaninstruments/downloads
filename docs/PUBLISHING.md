# Downloads publishing contract

## One distribution repository, one website

- This repository (alaninstruments/downloads) owns customer release assets and their approval metadata.
- alaninstruments/customer-portal owns the Downloads frontend. Source: downloads/releases.mjs and downloads/catalog.mjs.
- Customer website: https://downloads.alaninstruments.com/.
- No additional repository, manual service, database, webhook, or per-release deployment is needed.

The site requests the public GitHub Releases API and refreshes on a five-minute interval, including expiry on return to an open tab. Approved additions, withdrawals, and new versions are reflected on that refresh. A Markdown edit alone is not catalog input. Draft releases do not appear. API failures show a retry state; the bundled manual remains available as a fallback.

## COMMAND uploads

The customer UI was simplified to Windows and macOS only in customer-portal PR #3, merged and deployed with explicit owner approval on December 17, 2026. Linux files in historical releases remain preserved; the live customer UI does not list them. Production source: 2e50f0e1e43a1e4b62048f0849fc34e81fc39c7e; Cloudflare deployment 9559230d-4349-4a80-a046-04d6bcb30154. Windows, Mac and manual links were verified on the public hostname.

For a future stable version such as 1.0.1 (example, not an approval):

| Item | Required example |
| --- | --- |
| Release tag | command-v1.0.1 |
| Windows asset | COMMAND-1.0.1-x64.exe |
| Universal Mac asset | COMMAND-1.0.1-universal.dmg |
| Each installer label | customer-download (exact, case-sensitive) |
| Release flags | draft false; prerelease false; no prerelease version suffix |

Per-platform releases command-windows-v1.0.1 and command-mac-v1.0.1 are also supported. The filename version must exactly match the tag version. The website independently selects the newest approved stable installer for each platform; an old Mac installer stays current if only a newer Windows installer is published. A prerelease does not replace an available stable installer. Never disguise a candidate as stable without explicit publisher approval.

1. Obtain final Windows/Mac binaries and approval for public distribution.
2. Independently compute SHA-256 locally; compare with the approved source digests. Record the exact approved bytes.
3. Create a draft release with the correct tag, concise notes and checksums. Upload installer assets. With gh release upload, append #customer-download to each local filename to set its label.
4. Re-read the draft through the API (drafts may need the numeric release endpoint rather than the tag endpoint). Check names, labels, sizes and GitHub SHA-256 digests.
5. Once publication is authorized, publish the draft. Preserve all historical files and tags.
6. Verify https://api.github.com/repos/alaninstruments/downloads/releases?per_page=100&page=1 and the live Downloads page after cache expiry. Check the selected version for each platform and the exact link. Do not publish another copy just because a browser has an old cache.

Label changes control catalog visibility; they do not revoke a publicly shared direct download URL. Do not use firmware or authentication changes to troubleshoot an installer listing.

## COMMAND images

See [COMMAND-IMAGES.md](COMMAND-IMAGES.md) for optional screenshot requirements, real paths and the difference between release-note images and the static website image slot.

## Manual updates

Follow [MANUAL-AGENT-HANDOFF.md](MANUAL-AGENT-HANDOFF.md). It defines the versioned PDF filename and required release-body metadata. Future approved manuals use the same API and refresh path as installers.

## Current publication record

On December 17, 2026, the owner explicitly approved the existing Windows and universal Mac 1.0.0 binaries unchanged for final stable publication. Published tag: command-v1.0.0; draft false; prerelease false. Both assets carry customer-download:

- COMMAND-1.0.0-x64.exe — b8865b058ee1efcf323c6943ea0d18b62a1ac86185f11588972f8d2df31670b9
- COMMAND-1.0.0-universal.dmg — 46f1b43b456a93f3b8bdb7e68854756fef20644be73feab1f7607e94091df2c6

Both local hashes matched the source release and the destination GitHub asset digests. Existing RC1 and 0.9.2 releases were preserved. This approval applies to those two final binaries; it does not approve future installers or manuals.
