---
name: blood-cookie
description: HTTP cookies in Blood — cookie.Cookie.build/parse/to_string, CookieJar delta tracking, split_parse/parse_header for Cookie headers, SameSite/Secure/HttpOnly/Partitioned attributes, __Host-/__Secure- prefixes, signed (HMAC-SHA256) and private (AES-256-GCM) jars, caps []. Use when a Blood program sets, reads or manages HTTP cookies or sessions.
---

# blood-cookie

Package `cookie` (repo `Zul-Qarnain/blood-cookie`), pinned to
Blood 0.0.26. Pure Blood, `caps: []`. Port of Rust `cookie`
0.18.4 semantics and test vectors; signed/private wire formats
interoperate with Rust.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-cookie@v0.1.1 --name cookie
blood pkg lock
```

No caps or grants lines needed.

## API

```blood
let c = cookie.Cookie.build("session", "fake-token")
    .http_only(true).secure(true).same_site(.Lax)
    .path("/").max_age(3600).build()
c.to_string()   // Set-Cookie value, Rust attribute order
c.stripped()    // "session=fake-token"
c.encoded()     // percent-encoded name/value + attributes

let p = cookie.Cookie.parse("theme=dark; Path=/; SameSite=Lax")?
let e = cookie.Cookie.parse_encoded("a=hello%20world")?
let all = cookie.parse_header("a=1; b=2")        // Vec<Cookie>
let enc = cookie.parse_header_encoded("a=hello%20world")
let raw = cookie.split_parse("a=1; =bad; b=2")   // Vec<Result<..>>

let jar = cookie.CookieJar.new()
jar.add_original(cookie.Cookie.new("session", "fake"))
jar.add(cookie.Cookie.new("theme", "dark"))
jar.delta()          // send these as Set-Cookie headers
jar.get("theme")     // Option<Cookie>
jar.contains("theme") // bool
jar.remove_named("session", now_unix)
jar.header_value()   // Cookie request header value

jar.add_prefixed(.Host, cookie.Cookie.new("csrf", "fake"))
jar.get_prefixed(.Host, "csrf")

let key = cookie.Key.from_bytes(key_bytes_64)?
jar.add_signed(key, cookie.Cookie.new("theme", "dark"))
jar.get_signed(key, "theme")        // None when tampered
jar.add_private_with_nonce(key, cookie.Cookie.new("s", "v"), nonce_12)?
jar.get_private(key, "s")
```

## Rules an agent must not get wrong

- No clock/randomness: `remove`, `make_removal`,
  `make_permanent`, builder `permanent`/`removal` take
  `now_unix` (Unix seconds). Private encryption takes a
  caller-supplied 12-byte nonce; it must be fresh random per
  cookie, never reused with the same key. There is no
  `Key.generate()`; supply 64 key bytes or
  `Key.derive_from(master_32_plus)`.
- Serialization order is fixed: HttpOnly, SameSite,
  Partitioned, Secure, Path, Domain, Max-Age, Expires.
  `Secure` is implied by Partitioned and by SameSite=None
  unless explicitly set false.
- Parsing is permissive like Rust: unknown attributes and
  invalid SameSite/Max-Age values are ignored, negative
  Max-Age becomes 0, only missing `=`, empty name and
  prefix-protection violations fail (`ParseError`).
- Path/Domain set via builder/setters truncate at `;` or
  control characters (anti-injection); Domain's leading `.`
  is stripped on read.
- Jar delta is what you send back: originals are what the
  client sent, `add`/`remove` record changes, removal of an
  original emits an expired cookie. Order is insertion order.
- Signed/private values are wire-compatible with Rust
  `cookie` given the same Key; tampered or wrong-key values
  read as absent (`.None`), never as errors.
- Expiration datetimes are Unix seconds (`i64`);
  `format_expires`/`parse_expires` handle the IMF-fixdate
  string and Rust's other accepted formats.
- Example/test data must be clearly fake; never commit real
  session tokens or keys. Docs and examples in English.
