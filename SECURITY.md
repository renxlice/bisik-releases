# Security Policy

## Official Distribution Channels

Only download **Bisik.** installers from our official channels:
- **Desktop Installers (Windows & macOS):** https://github.com/renxlice/bisik-releases/releases/latest
- **Installer Checksums (`SHA256SUMS.txt`):** https://github.com/renxlice/bisik-releases/releases/latest/download/SHA256SUMS.txt
- **Chrome Extension:** https://chromewebstore.google.com/detail/gplopjghkoaokdkboilkjchlpmbgblga
- **Official Website:** https://usebisik.com

## Verifying Downloads

Every release on `renxlice/bisik-releases` publishes a `SHA256SUMS.txt` file containing SHA-256 digests for all Windows and macOS installers. Bisik. Desktop's built-in updater verifies this checksum fail-closed before executing any installer, and users can verify downloads manually via `Get-FileHash` (PowerShell) or `shasum -a 256` (macOS).

## Reporting a Vulnerability

If you discover a security issue in Bisik. Desktop, Bisik. Chrome Extension, or our web/API services, please report it responsibly rather than opening a public issue:
- **Email:** hello@usebisik.com
- **RFC 9116 Security Contact:** https://usebisik.com/.well-known/security.txt
- Please include steps to reproduce, affected version, and potential impact.

We review all security reports promptly and issue patches through our automated release pipeline.
