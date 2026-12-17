# Downloads publishing agents

Read README.md and docs/PUBLISHING.md before preparing a customer release. For manuals, also read docs/MANUAL-AGENT-HANDOFF.md and maintain docs/MANUAL-CHANGELOG.md. For COMMAND update images, read docs/COMMAND-IMAGES.md.

This repository distributes approved public files through GitHub Releases. The website lives in alaninstruments/customer-portal; do not add a second website, new hosting, authentication, credentials, or a database here. Keep customer UI simple: platform/version/download, and a manual PDF.

Prepare files and a draft first. Publishing and customer-download labels require explicit approval of the final content; an editing or documentation request alone is not publication approval. Never infer approval from an existing filename or old release. Preserve historical releases and do not replace bytes silently. Firmware publication and compatibility remain under their existing separate process.

After an authorized publication, verify the public API, approved asset label, digest, and website link. Ordinary future approved releases require no website deployment. Changes to website code still require PR review and explicit merge/deployment authorization.
