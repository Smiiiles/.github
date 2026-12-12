# Security policy

## Supported versions

Only the latest release of each project gets fixes.

## Scope

This covers the code, scripts, packages and installers in each repository. Report vulnerabilities in upstream tools, libraries or container images to those projects instead, unless the issue comes from how a repository here wraps or installs them.

## Verifying releases

Standalone binaries are not code-signed. Release assets include GitHub build provenance attestations, and most releases also include a `SHA256SUMS` file.

- **Attestation:** `gh attestation verify <file> --owner Smiiiles`
- **Checksum:** compare the file's SHA-256 hash against `SHA256SUMS` on the release page

## Reporting a vulnerability

Please don't open a public issue. Use one of these instead:

- **GitHub:** open the repo's Security tab and click Report a vulnerability. This creates a private advisory that only you and I can see.
- **Email:** smiles.foil072@passinbox.com

Include what's affected, how to reproduce it and what an attacker could do with it. Confirmed issues get fixed in a new release, and you get credited in the advisory unless you'd rather stay anonymous.
