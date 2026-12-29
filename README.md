# Apps Store Releases

Public release assets and update manifests for **Apps Store**, an
independent personal fork based on Aurora Store 4.8.5 with an
iOS-inspired interface.

Apps Store is not an official Aurora Store build. It is not affiliated
with or endorsed by Aurora OSS, Google, or Apple, and official Aurora
Store builds are never offered as updates through this repository.

## Status: no signed release yet

**No signed release has been published yet, and no binary is
distributed through this repository at this time.**

Profile, debug, and unsigned test builds are not published here. This
repository currently contains only the release-channel documentation
and manifests described below, so the update and catalog endpoints can
be prepared and verified before the first signed release exists.

## Purpose

This repository is the public release channel for Apps Store. It will
contain only:

- Signed release APKs, once a signed release is published.
- `SHA256SUMS.txt` checksums for each release.
- The `update.json` update manifest and `catalog.json` catalog
  manifest.
- Release notes, the license, and attribution notices.
- The corresponding-source archive for each signed binary release
  (see "GPL source offer" below).

It does not contain signing keys, passwords, tokens, or private
development material.

## Update channel

`update.json` is the machine-readable update manifest. Its fields
include `status`, `versionName`, `versionCode`, `apkSize`, `sha256`,
`certificateSha256`, `changelog`, `publishedAt`, and `yanked`. When a
signed release is available, it will also carry the signed APK's
download URL.

The manifest currently reports `status: "no_signed_release"`,
`versionCode: 0`, and `yanked: true`, with no APK download URL.
Clients must not offer an update from this manifest in its current
state. A `yanked` release must never be offered again; a fix is always
published as a new release with a higher `versionCode`.

## Catalog

`catalog.json` is the static manifest for the personal
**Koleksi Saya** ("My Collection") catalog MVP. It lists only the
owner's own applications. Apps Store is currently listed with
`status: "unavailable"` and no download, matching the update
manifest: there is no signed release to download yet.

## Verification

When a signed release is published, verify it before installing:

1. Check the APK's SHA-256 against `SHA256SUMS.txt` and the `sha256`
   field in `update.json`.
2. Confirm the package name is `com.aurora.store` and the
   `versionCode` is higher than the installed build.
3. Confirm the signing-certificate SHA-256 fingerprint matches the
   `certificateSha256` field in `update.json` and, for updates, the
   certificate of the already installed build. Android refuses an
   update signed with a different key, and so should you.
4. If any check fails, do not install the file.

The signing-certificate fingerprint will be published here with the
first signed release. Until then, any APK claiming to be an Apps
Store release from this channel should be treated as untrusted.

## GPL source offer

Apps Store is distributed under GPL-3.0-or-later; see `LICENSE` and
`NOTICE.md`.

No binary is distributed yet. When a signed binary release is
published here, the corresponding source for that exact release will
be published as a source archive alongside the signed binary release,
so every recipient of the binary can obtain the complete
corresponding source under the GPL.

## Attribution

Based on Aurora Store 4.8.5 by Aurora OSS. See `NOTICE.md` for
attribution and upstream links. Aurora Store, Google Play, and Apple
are trademarks of their respective owners; no approval, sponsorship,
or affiliation is implied.
