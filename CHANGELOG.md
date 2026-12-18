# Changelog

## 1.0.8 - 2026-12-18

- Link the package homepage to the dedicated project guide.

## 1.0.7 - 2026-12-13

- Run the directory publisher independently after successful tag validation so it uses the configured WordPress.org environment. Verify the source against the triggering run.

## 1.0.6 - 2026-12-13

- Verify all six hosting results in the directory workflow. Exercise the same check before publishing a release.

## 1.0.5 - 2026-12-13

- Require Apache and nginx acceptance on WordPress 7.2 alongside the existing configurations.
- Add a WordPress.org publishing workflow that verifies the release package before submission when directory access is configured.

## 1.0.4 - 2026-11-02

- Normalize Git text to LF for deterministic Windows/Linux source and package hashes, retaining CRLF only for Windows command scripts.

## 1.0.3 - 2026-10-26

- Use Kieran Simkin's verified WordPress.org profile for the plugin Author URI, avoiding reliance on the project site's TLS availability during directory review.
- Keep the nginx configuration example in the source repository while excluding source-only server files from the WordPress.org distribution ZIP.
- Put the required nginx deny rule directly in the packaged hosting guide and make package verification reject server, `.conf` and `.example` entries.
- Preserve the plugin runtime, encrypted container format, keys, records, routes and stored files unchanged.

## 1.0.2 - 2026-10-24

- Rename the public plugin identity to CipherParcel and package it under the requested `cipherparcel` directory slug after fresh WordPress.org, GitHub and exact-web availability checks.
- Preserve the DanceVault encrypted container, PHP classes, database keys, record names, request actions, administrator route and storage directory so existing private records remain compatible.
- Align the WordPress text domain, directory readme, official Plugin Check target, release asset name and visual documentation with CipherParcel.
- Add a reusable project-local temporary-directory access preflight and identity regression test to the exact release checks.

## 1.0.1 - 2026-10-16

- Prepare the WordPress.org readme, privacy/retention disclosure, unique plugin metadata and complete GPLv2 licence text.
- Make the administrator and recipient interface translatable using the dancevault text domain, preserving escaped output.
- Gate publication on official Plugin Check of the exact built ZIP, in addition to all four hosting combinations and existing crypto/handler/package checks.
- Preserve the encryption format, existing keys/records and destination-host acceptance requirements. Directory submission and approval are separate from GitHub release publication and production installation.

## 1.0.0 - 2026-10-16

- Add real TLS/WordPress/Apache and nginx acceptance at the declared compatibility floor and current tested WordPress/PHP versions, using the exact packaged ZIP and synthetic fixtures.
- Reject array-valued passwords, labels and IDs without PHP warnings.
- Preserve private/no-store response headers through older WordPress error handling, without changing public-page cache policy.
- Gate stable publication on four complete hosting reports bound to the exact package hash; publish that tested artifact and a verification summary without rebuilding it.
- Include a reproducible hosting guide and retain the existing encrypted container format. Destination-host checks remain required before private assets; no automatic installation or independent security audit is implied.

## 0.1.3 - 2026-10-08

- Add explicit agent capability, improvement, validation and upstream PR guidance to the README and contributor instructions.

## 0.1.2 - 2026-10-08

- Add an original tool-specific vector logo and PNG companion in the shared DanceFlow visual style.
- Clarify package descriptions from reviewed documentation and KeywordMoves literal-source evidence, without claims of measured search demand.
- Link package descriptions and READMEs to Kieran Simkin’s website and retain branding files in installable packages.

