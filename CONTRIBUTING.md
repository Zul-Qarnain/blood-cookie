# Contributing to blood-cookie

Thanks for your interest in contributing! Issues and pull
requests are welcome.

## Getting started

Pick an open issue (the `good first issue` label is a friendly
starting point), or open one describing what you want to change.
A star is appreciated if this package helped you, but it is
never required to contribute.

## Before you push

- Keep all example and test data obviously fake. Never commit
  real session tokens, keys or personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  blood run cookie.examples.session_cookie.main
  ```

- Behaviour must keep matching Rust `cookie` 0.18.4 semantics,
  including edge cases and the signed/private wire formats.
  If you change behaviour, add or update tests (prefer the
  Rust crate's own vectors) and note it in `CHANGELOG.md`.
- Blood is pre-alpha: pin versions and expect breakage. This
  package is pinned to Blood 0.0.26 and declares `caps: []` —
  keep it that way; no host access, clock or randomness.
- Write examples, tests and docs in English so everyone can
  follow.
