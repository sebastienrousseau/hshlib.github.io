---
name: "hsh"
short_name: "hsh"
title: "Contributing to hsh | hsh"
description: "How to contribute to hsh: filing a useful issue, the checks a pull request passes, the commit style and the rules on unsafe code and random sources."
keywords: "contribute to hsh, hsh pull request, hsh contributing guide"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Contributing"
headline: "Contributing to hsh"
lead: "A summary of the project's contributing guide; the guide in the repository is the reference."
logo_url: "https://cloudcdn.pro/hsh/v1/logos/hsh.svg"
brand_badge: "0.0.14"
cta_label: "Get hsh"
footer_note: "Password hashing for Rust that upgrades old hashes as users sign in."
foot_feature_1_anchor: "hash-and-verify-with-one-policy"
foot_feature_1_label: "One policy"
foot_feature_2_anchor: "rehash-on-login"
foot_feature_2_label: "Rehash on login"
foot_feature_3_anchor: "four-algorithms"
foot_feature_3_label: "Algorithms"
foot_feature_4_anchor: "a-pepper-with-key-rotation"
foot_feature_4_label: "Pepper"
foot_feature_5_anchor: "fips-140-3-mode"
foot_feature_5_label: "FIPS 140-3 mode"
foot_feature_6_anchor: "command-line-tool"
foot_feature_6_label: "Command-line tool"
api_docs_url: "https://docs.rs/hsh"
api_docs_label: "API reference on docs.rs"
registry_url: "https://crates.io/crates/hsh"
registry_label: "hsh on crates.io"
repo_url: "https://github.com/sebastienrousseau/hsh"
repo_label: "Source on GitHub"
copyright_year: "2026"
copyright_url: "https://sebastienrousseau.com/"
copyright_holder: "Sebastien Rousseau"
licence_note: "hsh is free software under the Apache License 2.0 or the MIT licence, at your option."
footer_made_in: "Made with ❤️ in London."
form_origin: "https://formspree.io"
software_id: "hsh"
software_description: "Password hashing library for Rust: Argon2id, bcrypt, scrypt and PBKDF2 behind one policy, PHC strings, rehash on login, a versioned pepper and a FIPS 140-3 mode."
software_os: "Linux, macOS, Windows"
software_language: "Rust"
software_license: "[\"https://www.apache.org/licenses/LICENSE-2.0\", \"https://opensource.org/licenses/MIT\"]"
author_name: "Sebastien Rousseau"
author_url: "https://sebastienrousseau.com/"
author_same_as: "https://github.com/sebastienrousseau"
---
## Filing an issue

Search the [issue tracker](https://github.com/sebastienrousseau/hsh/issues)
first. A useful report says what you were doing, what you expected, what
happened, the version (`hsh --version` or the one in your `Cargo.toml`) and
the smallest input that reproduces it. Security reports go through the
private channel on the [security page](/security/), never the public
tracker.

## Sending a pull request

```bash
git clone https://github.com/sebastienrousseau/hsh.git
cd hsh
make ci   # fmt, clippy, tests and docs, as CI runs them
```

- Use Conventional Commits, such as `fix(api): ...` or `feat(cli): ...`, and
  keep each pull request focused.
- New behaviour comes with a regression test next to it, under
  `crates/*/tests/`.
- Read the repository's API stability document before changing a public
  item.
- `rustfmt` and `clippy -D warnings` must pass; an `#[allow(...)]` needs a
  comment explaining it.
- `#![forbid(unsafe_code)]` applies to every crate, and `clippy.toml` bans
  random sources other than the operating system's.
- Do not skip hooks or CI.

The full guide is
[CONTRIBUTING.md](https://github.com/sebastienrousseau/hsh/blob/main/CONTRIBUTING.md).

## Improving this website

The source of hshlib.com is in the
[hshlib.github.io repository](https://github.com/sebastienrousseau/hshlib.github.io).
Report a mistake on the site there, or through the [contact page](/contact/).
