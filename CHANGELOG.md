# Changelog

## 0.1.1 — 2026-12-29

### Added

- `SameSite.parse(text)` (case-insensitive, `.None` on invalid),
  `parse_header_encoded`, and `CookieJar.contains(name)`.
- `SecureError.EncryptionFailed` for AEAD seal failures that are
  not nonce-length problems (previously misreported as
  `BadNonceLength`).
- Tests for the above plus ASCII-only comparisons, jar order
  and Expires year padding (26 tests total).

### Fixed

- CI was red: `blood pkg fetch` failed because no
  `package.lock` was committed. The (empty-dependency)
  lockfile is now in the repo.
- README/CONTRIBUTING claimed a star-gate merge check that
  does not exist. Removed; starring is appreciated, never
  required.
- Case-insensitive comparisons (Path/Domain equality, cookie
  prefix detection, attribute names) now fold ASCII only,
  exactly like Rust `eq_ignore_ascii_case`; previously Unicode
  lowercasing folded e.g. `Ä`/`ä`, which upstream treats as
  different.
- `CookieJar.iter()`/`header_value()` now follow true
  insertion order (originals in received order with delta
  replacements in place, then new cookies) as documented;
  previously delta cookies were emitted before originals.
- `format_expires` zero-pads years below 1000 to four digits
  (`0999`), as IMF-fixdate requires.
- `KeyError` message no longer claims `>= 64` bytes for
  `derive_from`, which needs `>= 32`.

## 0.1.0 — 2026-12-29

First release. Swap-in #10 of the Rust to Blood pilot series
(replacing `clap`, which Blood's first-party `cli` already
covers), completing the pilot at 10 built packages.

### Added

- Full port of the Rust `cookie` 0.18.4 core API to pure Blood
  (`caps: []`, pinned to Blood 0.0.26): `Cookie` build/parse/
  serialize with all attributes (Secure, HttpOnly, SameSite,
  Partitioned, Path, Domain, Max-Age, Expires), percent
  encoding/decoding, `split_parse` for `Cookie` headers, and
  the four `Expires` date formats.
- `CookieJar` with original/delta tracking, removal cookies,
  `force_remove`, `reset_delta`, deterministic insertion order
  and a `header_value` convenience.
- `__Host-` / `__Secure-` prefix jar operations with Rust's
  conform rules, plus parser prefix protection
  (`EncodedPrefix`, `InvalidControl`).
- Signed jar (HMAC-SHA256) and private jar (AES-256-GCM)
  wire-compatible with Rust, including `Key.from_bytes` and
  HKDF `Key.derive_from` with the upstream info string.
  Private encryption takes a caller-supplied nonce and
  time-dependent operations take `now_unix`, because the
  package declares no clock/randomness capabilities.
- 23 offline tests: Rust vectors plus Bangla, jar, prefix,
  signed/private and edge cases.
- `examples/session_cookie.blood`: fake shop login, signed
  preference, prefix cookie, header parsing and logout.
