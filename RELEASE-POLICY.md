# SATELLA release channel

This public repository is for distributable release artifacts and update metadata only.

- Publish tested macOS builds as GitHub Release assets, with unique version/build tags.
- Publish the matching Sparkle appcast at `macos-x64/appcast.xml` only after the referenced asset is available and its digest has been checked.
- Preserve the existing Sparkle public-key trust chain; never commit signing keys, credentials, personal settings, memory or private source code here.
- Do not overwrite an existing published installer with different bytes.
- Keep unattended installation disabled until a signed end-to-end update and recovery procedure have been verified on Monterey.

HyperFlow may observe release metadata; Sparkle remains responsible for update signature verification and installation.
