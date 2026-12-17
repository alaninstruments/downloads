# Manual agent → Downloads website handoff

## Your output

Publish an approved, versioned owner’s manual PDF as a GitHub Release asset in alaninstruments/downloads. The website reads the Releases API; it does not read this Markdown as runtime configuration. This guide is the shared publishing contract for the manual agent. No new repository is needed.

## Version and content-change history

Keep the manual edition number visible on the customer download row. For each approved new PDF, update [MANUAL-CHANGELOG.md](MANUAL-CHANGELOG.md) with the actual additions/corrections, publication date, exact version, verified coverage and release/PDF link. Compare against the previous approved edition; do not substitute website changes for manual content changes. The website offers a Manual changes link without expanding a long changelog inline.

## Before preparing a release

Read AGENTS.md, README.md and PUBLISHING.md. Confirm the final manual edition, actual instrument/software coverage and public-distribution approval with the owner. Generate the PDF from the authoritative manual source, inspect the PDF contents and links, then independently hash the final bytes. Never treat an edition stamp or a successful PDF build as approval to publish.

## Exact release format

Example for a future edition 1.0.2 (illustration only; replace with the approved version):

- Tag: spacedrum-docs-v1.0.2
- Asset: SpaceDrum-Owners-Manual-v1.0.2-en.pdf
- Asset label: customer-download
- Stable publication: draft false and prerelease false; no prerelease suffix in the tag.
- Keep the previous manual release and its immutable bytes.
- GitHub digest must match the independent local SHA-256. An optional sidecar must be named exactly SpaceDrum-Owners-Manual-v1.0.2-en.pdf.sha256 and independently labeled customer-download.

A manual release body must contain exactly one fenced alan-downloads JSON block. The assets key must exactly match the filename. Example metadata below uses SD1.32 only as an example: replace covers with the actual verified coverage.

````text
Owner’s manual update.

```alan-downloads
{
  "schema": 1,
  "assets": {
    "SpaceDrum-Owners-Manual-v1.0.2-en.pdf": {
      "kind": "documentation",
      "covers": "SD1.32"
    }
  }
}
```
````

Optional sections metadata may record actual chapter numbers under quickStart, connections, command, updating and midi. Omit it if unverified. Do not copy page numbers or software coverage from an older edition. The simplified customer page just offers the PDF; retained metadata still supports validation and future use.

The accepted document types are Owners-Manual, Quick-Start, Setup-Guide and MIDI-Reference. A tag version and filename version must match exactly. Language is a two-letter lowercase code, optionally followed by a country, such as en-US. The bundled fallback currently uses en; use en for the primary English owner’s manual if it should replace that fallback. Do not publish internal drafts or unrelated PDFs under an approved name.

## Publishing steps

1. Prepare the final PDF, hash, truthful metadata and a draft release. Review the contents, filename, source provenance and coverage.
2. Obtain explicit publication approval for that exact PDF. Upload it and apply its exact customer-download label only within that approval.
3. Verify the draft’s API fields, digest, filename and metadata; publish the release as stable.
4. Check the public API, then the Manual section on https://downloads.alaninstruments.com/ after up to five minutes. A fresh browser profile avoids an existing catalog cache. Confirm the button targets the new PDF and the downloaded bytes match the approved hash.
5. Report the release URL, PDF URL, version, coverage, approval, SHA-256 and live website result to the owner. If blocked, report the exact missing approval or invalid field rather than weakening validation.

## Deployed website behavior

The production website recognizes properly formatted approved documentation releases without a site build. Customer-portal PR #3 was merged and deployed with explicit owner approval on December 17, 2026. Its manual section now replaces the bundled fallback when a stable approved English owner’s manual at the same or newer version exists, avoiding two current manuals. Production source: 2e50f0e1e43a1e4b62048f0849fc34e81fc39c7e; deployment 9559230d-4349-4a80-a046-04d6bcb30154. No new manual has been published by this handoff.

A newer approved manual is selected from GitHub automatically. Prereleases, unapproved PDFs and malformed metadata do not replace the bundled current manual. On an API failure, the existing bundled PDF remains available. Ordinary publication requires no change to Cloudflare, frontend code or the bundled manual source.

If the expected PDF is absent, check draft/prerelease status, exact tag and filename, customer-download label, valid metadata, direct GitHub asset URL, digest and API rate-limit response. New metadata should appear after the five-minute cache expires. Do not move the PDF to website assets or modify compatibility/security rules as a workaround.
