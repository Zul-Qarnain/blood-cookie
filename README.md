# blood-cookie

[![CI](https://github.com/Zul-Qarnain/blood-cookie/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-cookie/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-26%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-cookie.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-cookie/)

**HTTP cookie parsing, building and cookie-jar management for
[Blood](https://github.com/anomalyco/blood)** — ported from the
Rust [`cookie`](https://crates.io/crates/cookie) crate (0.18.4)
with the same parsing rules, attribute order, error kinds and
test vectors, including signed and private (encrypted) jars
that are wire-compatible with Rust.

Pure Blood, `caps: []` — no filesystem, network, clock or
randomness. Blood's `http` package can read a cookie header
value, but has no cookie type, parser or jar; that is what
this package adds.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to
> Blood **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-cookie@v0.1.1 --name cookie
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/cookie):

```sh
blood pkg add zul-qarnain/cookie
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Quick start

```blood
let session = cookie.Cookie.build("session", "fake-token")
    .http_only(true).secure(true).same_site(.Lax)
    .path("/").max_age(3600).build()
session.to_string()
// "session=fake-token; HttpOnly; SameSite=Lax; Secure; Path=/; Max-Age=3600"

let parsed = cookie.Cookie.parse("theme=dark; Path=/; SameSite=Lax")?
parsed.name_value()          // ("theme", "dark")

let jar = cookie.CookieJar.new()
jar.add_original(cookie.Cookie.new("session", "fake-token"))
jar.add(cookie.Cookie.new("theme", "dark"))
jar.delta()                  // cookies to send as Set-Cookie
jar.header_value()           // "session=fake-token; theme=dark"

let received = cookie.parse_header("a=1; b=2; lang=bn")
```

Run the full example (all data fake):

```sh
blood run cookie.examples.session_cookie.main
```

## API

| Area | Surface |
|------|---------|
| Build | `Cookie.new`, `Cookie.named`, `Cookie.build(name, value)` builder (`.path/.domain/.secure/.http_only/.same_site/.partitioned/.max_age/.expires/.session/.permanent(now)/.removal(now)/.build`), `Cookie.build_from` |
| Parse | `Cookie.parse`, `Cookie.parse_encoded`, `split_parse`, `split_parse_encoded`, `parse_header`, `parse_header_encoded` |
| Access | `name`, `value`, `value_trimmed`, `name_value`, `http_only`, `secure`, `same_site`, `partitioned`, `max_age`, `path`, `domain`, `expires`, `expires_datetime`, setters/unsetters, `make_permanent(now)`, `make_removal(now)`, `eq` |
| Serialize | `to_string` (Set-Cookie), `stripped`, `encoded`, `stripped_encoded`, `percent_encode`, `percent_decode` |
| Dates | `format_expires(unix)`, `parse_expires(str)` (IMF-fixdate, RFC 850, asctime, dashed) |
| Jar | `CookieJar.new/get/contains/add/add_original/remove/remove_named/force_remove/reset_delta/delta/iter/len/is_empty/header_value` |
| Prefix | `add_prefixed/add_original_prefixed/get_prefixed/remove_prefixed` with `.Host` / `.Secure` |
| Signed | `Key.from_bytes`, `Key.derive_from`, `sign_cookie`, `verify_cookie`, `add_signed`, `add_original_signed`, `get_signed`, `remove_signed` |
| Private | `encrypt_cookie(key, cookie, nonce)`, `decrypt_cookie`, `add_private_with_nonce`, `add_original_private_with_nonce`, `get_private`, `remove_private` |

Semantics match Rust, including the sharp edges:

- Attribute order is HttpOnly, SameSite, Partitioned, Secure,
  Path, Domain, Max-Age, Expires. `Secure` is implied by
  `Partitioned`, and by `SameSite=None` unless explicitly set
  false.
- Unknown attributes are ignored; invalid `SameSite`/`Max-Age`
  values are ignored; negative `Max-Age` becomes 0; a leading
  `.` on Domain is stripped on read.
- `Path`/`Domain` set through the builder or setters are
  truncated at the first `;` or control character, so they
  cannot inject extra attributes.
- Cookie-prefix protection: a name that gains a `__Host-`
  style prefix only after percent-decoding is rejected
  (`EncodedPrefix`), and leading whitespace before a prefix
  is handled exactly as upstream.
- Equality mirrors Rust `PartialEq`: Path/Domain compare
  case-insensitively and SameSite is not compared.
- Signed values are `base64(HMAC-SHA256(value)) ++ value`;
  private values are `base64(nonce ++ AES-256-GCM(value) ++
  tag)` with the cookie name as associated data. Both
  interoperate with the Rust crate given the same `Key`
  (64 bytes, or `Key.derive_from` a 32+ byte master key).

## Honest limits

- **No clock, no randomness (`caps: []`).** `make_permanent`,
  `make_removal`, builder `permanent`/`removal` and jar
  `remove` take `now_unix` (Unix seconds) instead of reading
  the time. Private-jar encryption takes a caller-supplied
  12-byte nonce — supply a fresh random nonce per cookie and
  never reuse one with the same key. `Key.generate()` is not
  ported; bring key material from your secret store.
- **Expiration is Unix seconds**, not a calendar type.
  `parse_expires` accepts the four formats Rust accepts;
  weekday names are not checked against the date, and a
  full weekday is accepted where Rust's IMF-fixdate wants
  the short form.
- **Jar order is insertion order.** Rust iterates a hash set,
  so its `delta()`/`iter()` order is unspecified; ours is
  deterministic: originals in received order (delta
  replacements in place), then newly added cookies.
- **No borrowed sub-jar views.** Rust's `jar.signed(&key)`
  view becomes `jar.add_signed(key, cookie)` /
  `jar.get_signed(key, name)` operations on the jar, same for
  private and prefixed jars.
- Trimming uses the Unicode White_Space set like Rust, which
  is wider than Blood std trim.

## Attribution

Behaviour and test vectors are ported from the Rust
[cookie](https://github.com/SergioBenitez/cookie-rs) crate,
version 0.18.4, licensed MIT OR Apache-2.0 (Copyright (c)
2014-2016 Alex Crichton, Sergio Benitez and contributors).
This is an independent Blood implementation written from the
crate's documented semantics; see [LICENSE](LICENSE) and
[NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust
crates to Blood, one by one, only where nobody else has made
them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run cookie.examples.session_cookie.main
```

26 offline tests: Rust vectors plus Bangla, jar delta,
prefix, signed/private and edge cases. `blood-lint.json`
allows `unwired_export` because this is a library API surface.

## Contributing

Issues and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). A star is appreciated if
this package helped you, but it is never required.

## License

MIT — see [LICENSE](LICENSE).
