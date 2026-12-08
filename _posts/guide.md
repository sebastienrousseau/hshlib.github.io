---
name: "hsh"
short_name: "hsh"
title: "API guide: policies, builder, features and crates | hsh"
description: "A guide to hsh's API: the two calls, the policy presets and builder, the outcomes, errors, every Cargo feature and the crates in the workspace."
keywords: "hsh api, hsh Policy, PolicyBuilder, verify_and_upgrade, hsh cargo features"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "API guide"
headline: "How the hsh API fits together"
lead: "The calls, presets and features you choose between, with the full reference on docs.rs."
nav_docs: "true"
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
## Two calls

| Call | What it does |
| :--- | :--- |
| `api::hash(&policy, password)` | Returns a new hash string under the policy |
| `api::verify_and_upgrade(&policy, password, &stored)` | Returns `Outcome::Valid { rehashed }` or `Outcome::Invalid` |

`rehashed` is `Some(new_hash)` when the stored hash no longer meets the
policy. `Outcome::is_valid()` gives a plain yes or no.

## Presets

| Preset | Primary algorithm |
| :--- | :--- |
| `Policy::owasp_minimum_2025()` | Argon2id at the OWASP 2025 minimums |
| `Policy::rfc9106_first_recommended()` | Argon2id at RFC 9106's first recommended option |
| `Policy::fips_140_pbkdf2()` | PBKDF2, FIPS mode |

## The builder

`PolicyBuilder::new()` or `PolicyBuilder::from_preset(&preset)`, then
`.primary(..)`, `.backend(..)`, `.argon2(..)`, `.bcrypt(..)`, `.scrypt(..)`,
`.pbkdf2(..)` and, with the `pepper` feature, `.pepper(..)`; finish with
`.build()`. A built policy reports its settings through `primary()`,
`backend()`, `argon2_params()`, `bcrypt_params()`, `scrypt_params()`,
`pbkdf2_params()` and `has_pepper()`.

## Errors

`api::hash` returns an error rather than a weak hash: for a bcrypt password
over 72 bytes, for a FIPS policy in a build without the `fips` feature, and
for a FIPS policy whose primary algorithm is not PBKDF2. Each error message
says what to change.

## Cargo features

| Feature | Crate | What it adds |
| :--- | :--- | :--- |
| `pepper` | `hsh` | `Policy::with_pepper`, through `hsh-kms` |
| `fips` | `hsh` | PBKDF2 through the AWS-LC FIPS module, through `hsh-backend-awslc` |
| `compat-v0_0_x` | `hsh` | The pre-0.0.9 API, deprecated, for migration only |
| `aws-kms`, `gcp-kms`, `azure-key-vault`, `hashicorp-vault` | `hsh-kms` | Pepper providers; stubs that return an error in 0.0.14 |
| `sha2`, `sha3`, `blake3` | `hsh-digest` | The digest families, on by default |
| `k12`, `ascon` | `hsh-digest` | Reserved; not implemented |

## Crates in the workspace

| Crate | What it is | Latest on crates.io |
| :--- | :--- | :--- |
| [`hsh`](https://crates.io/crates/hsh) | The library | 0.0.14 |
| [`hsh-cli`](https://crates.io/crates/hsh-cli) | The `hsh` command | 0.0.14 |
| [`hsh-kms`](https://crates.io/crates/hsh-kms) | The `Pepper` trait and `LocalPepper` | 0.0.14 |
| [`hsh-digest`](https://crates.io/crates/hsh-digest) | SHA-2, SHA-3 and BLAKE3, not for passwords | 0.0.14 |
| [`hsh-backend-awslc`](https://crates.io/crates/hsh-backend-awslc) | PBKDF2 through `aws-lc-rs`, for the `fips` feature | 0.0.14 |

Use the same version, 0.0.14, of every crate.

## Where is the full reference?

The rendered reference is on [docs.rs/hsh](https://docs.rs/hsh). The
repository's [doc/](https://github.com/sebastienrousseau/hsh/tree/main/doc)
folder has the FIPS and KMS guides, the operations runbook and the
architecture decision records.
