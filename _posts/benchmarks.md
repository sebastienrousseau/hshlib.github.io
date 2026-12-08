---
name: "hsh"
short_name: "hsh"
title: "Performance: calibrating the cost of a password hash | hsh"
description: "How long hsh takes to hash a password depends on the parameters and the machine: measure it with hsh calibrate and the Criterion benchmarks."
keywords: "hsh benchmark, Argon2id cost, password hashing performance, hsh calibrate"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Performance"
headline: "How slow should a password hash be?"
lead: "Slow enough to hurt an attacker, fast enough for your sign-in page. Measure it on your own hardware."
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
## Why are there no headline numbers?

Password hashes are slow on purpose, and how slow depends on the memory and
CPU of the machine running them. The repository's
[doc/BENCHMARKS.md](https://github.com/sebastienrousseau/hsh/blob/main/doc/BENCHMARKS.md)
describes the benchmarks and keeps a table for published results, but no
results are filled in yet. Measure on a machine like the one you will deploy
to.

## How do I measure it?

`hsh calibrate` hashes with increasing Argon2id memory settings and marks the
one closest to a time budget:

```bash
hsh calibrate --algorithm argon2id --target-ms 250
```

One run on an Apple A18 Pro Mac, with hsh-cli 0.0.10, printed:

```text
argon2id m=8192 t=2 p=1 → 13 ms (off by 237 ms)
argon2id m=19456 t=2 p=1 → 34 ms (off by 216 ms)
argon2id m=32768 t=2 p=1 → 53 ms (off by 197 ms)
argon2id m=65536 t=2 p=1 → 107 ms (off by 143 ms)
* argon2id m=131072 t=2 p=1 → 270 ms (off by 20 ms)
```

So on that machine the OWASP 2025 minimum, 19,456 KiB, took about 34 ms, and
a 250 ms budget allows about seven times the memory. Your numbers will
differ.

## What do the Criterion benchmarks cover?

From a clone of the repository, `cargo bench --bench benchmark` times
`api::hash` and `api::verify_and_upgrade` for Argon2id, bcrypt and scrypt at
the OWASP 2025 minimums, plus a group with deliberately weak parameters used
by the tests. `--quick` gives a smoke run.

## How do I choose?

Pick the largest parameters your sign-in latency and server memory allow,
and raise them later: with `verify_and_upgrade`, existing hashes move to the
new parameters as users sign in.
