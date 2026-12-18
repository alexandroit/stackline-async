# Stackline changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `css-what` 8.1.0 (CVE-2026-141401), `elliptic` removed from the dependency tree (CVE-2025-14505), `glob` 14.0.9 (CVE-2026-137196, CVE-2026-144291), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008), `terser` 5.51.4 (CVE-2026-140012).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 30).

## 1.0.5 - 2026-11-04

- Make npm select the Stackline README by giving upstream documentation a distinct filename.
- Check the README selected by the actual npm publication parser before release.

## 1.0.4 - 2026-11-04

- Publish the Stackline README with the correct package version.
- Preserve the original upstream README separately; runtime files remain unchanged.
- Verify the README inside the exact npm artifact before publication.

## 1.0.3

- Replace Babel 6 and obsolete minification tooling with Babel 7 and Terser, update Mocha and documentation tooling, and preserve the runtime payload and module-format tests.
- Publish accurate development dependency metadata and use patched Node.js 24.22.2 in CI.

## 1.0.0

- Adopt maintenance from `async@3.2.6` with preserved source history and license.
- Maintenance adoption with preserved runtime payload. No runtime defect correction is claimed. Reports remain visible for subsequent targeted reproduction.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.
