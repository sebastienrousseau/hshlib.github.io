---
name: "hsh"
short_name: "hsh"
title: "hsh: password hashing for Rust, with rehash on login"
description: "hsh is a password hashing library for Rust: Argon2id, bcrypt, scrypt and PBKDF2 behind one policy, with rehash on login and a FIPS 140-3 mode."
keywords: "hsh, Rust password hashing, Argon2id, bcrypt, scrypt, PBKDF2, PHC string, password pepper, FIPS 140-3, rehash"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "index"
language: "en-GB"
schema: "page"
changefreq: "weekly"
eyebrow: "Open-source Rust library"
headline: "Password hashing for Rust that upgrades old hashes as users sign in"
lead: "hsh hashes passwords with Argon2id, bcrypt, scrypt or PBKDF2 under one policy, and when a stored hash falls behind that policy, the next successful sign-in replaces it."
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
hero_fact_1_term: "OWASP 2025 preset"
hero_fact_1_value: "Argon2id, m\u003d19456,t\u003d2,p\u003d1"
hero_fact_2_term: "Old bcrypt hash, right password"
hero_fact_2_value: "Rehashed, $2b$ to $argon2id$"
hero_fact_3_term: "hsh verify, wrong password"
hero_fact_3_value: "invalid, exit code 1"
hero_fact_4_term: "Platforms"
hero_fact_4_value: "Linux, macOS, Windows"
features_title: "Password storage that keeps up with its own policy"
features_lead: "Each card opens its section on the features page. hsh runs on Linux, macOS and Windows, from the command line, and with the AWS-LC FIPS module."
card_1_title: "One policy, four algorithms"
card_1_text: "Argon2id, bcrypt, scrypt and PBKDF2 behind one Policy. New hashes use its algorithm; any of the four verifies."
card_1_spec_1: "Argon2id: 19,456 KiB of memory, 2 passes, 1 lane. Memory-hard, the recommended choice for new systems."
card_1_spec_2: "bcrypt at cost 10 with a 72-byte limit; scrypt at N \u003d 2<sup>17</sup>, r \u003d 8, p \u003d 1."
card_1_spec_3: "PBKDF2: HMAC-SHA-256 with 600,000 iterations. The only one of the four with FIPS-validated implementations."
card_1_anchor: "hash-and-verify-with-one-policy"
card_1_link: "How a policy works"
card_1_anchor_2: "four-algorithms"
card_1_link_2: "Compare the algorithms"
card_2_title: "Rehash on login"
card_2_text: "When a stored hash is weaker than the policy, a successful verify returns a fresh hash to save in its place."
card_2_anchor: "rehash-on-login"
card_2_link: "How upgrades happen"
card_3_title: "A pepper with key rotation"
card_3_text: "An HMAC-SHA-256 pepper with numbered keys, so a stolen database alone cannot be cracked offline."
card_3_anchor: "a-pepper-with-key-rotation"
card_3_link: "How the pepper works"
card_4_title: "FIPS 140-3 mode"
card_4_text: "A FIPS policy hashes only with PBKDF2 through the AWS-LC FIPS module, and refuses to hash at all in a build that cannot."
card_4_anchor: "fips-140-3-mode"
card_4_link: "What the mode guarantees"
card_5_title: "Safety rails"
card_5_text: "bcrypt input over 72 bytes is rejected, not truncated; comparisons are constant time; secrets are wiped from memory."
card_5_anchor: "safety-rails"
card_5_link: "See the rails"
card_6_title: "A command-line tool"
card_6_text: "hsh hashes, verifies, rehashes and inspects from the shell, and calibrates the cost to your hardware."
card_6_anchor: "command-line-tool"
card_6_link: "Use it from the shell"
install_title: "Hash, verify and upgrade in one call"
install_lead: "Hash with a policy, then verify with the same policy: a hash that has fallen behind comes back upgraded. The library needs Rust 1.89 or newer. Add it with <code>cargo add hsh</code>, or install the command with <code>cargo install hsh-cli</code>."
install_file: "src/main.rs"
install_code: "use hsh::\u007bapi, Outcome, Policy\u007d;\n\nfn main() -&gt; Result&lt;(), hsh::Error&gt; \u007b\n    let policy \u003d Policy::owasp_minimum_2025();\n    let stored \u003d api::hash(&amp;policy, \"correct horse\")?;\n\n    match api::verify_and_upgrade(&amp;policy, \"correct horse\", &amp;stored)? \u007b\n        Outcome::Valid \u007b rehashed: Some(new) \u007d \u003d&gt; \u007b /* save new */ \u007d\n        Outcome::Valid \u007b rehashed: None \u007d \u003d&gt; \u007b /* signed in */ \u007d\n        Outcome::Invalid \u003d&gt; \u007b /* deny */ \u007d\n    \u007d\n    Ok(())\n\u007d"
trust_title: "Fails closed, and says so"
trust_lead: "hsh refuses rather than degrades: no silent truncation, no silent fallback from a FIPS policy, no peppered hash accepted without its key."
trust_text: "hsh is at 0.0.x and has not had a third-party audit. The security page lists what is checked, what is a stub, and what is not promised."
trust_fact_1_term: "Unsafe code"
trust_fact_1_value: "Forbidden"
trust_fact_2_term: "Fuzz targets"
trust_fact_2_value: "5"
trust_fact_3_term: "Release signing"
trust_fact_3_value: "Keyless cosign"
trust_fact_4_term: "Build provenance"
trust_fact_4_value: "SLSA"
scale_title: "What the workspace ships"
scale_lead: "Counted from hsh 0.0.14, the latest release of the library on crates.io."
scale_fact_1_term: "Password algorithms"
scale_fact_1_value: "4"
scale_fact_2_term: "Default Argon2id memory"
scale_fact_2_value: "19 MiB"
scale_fact_3_term: "PBKDF2 iterations"
scale_fact_3_value: "600,000"
scale_fact_4_term: "Crates on crates.io"
scale_fact_4_value: "5"
scale_list_label: "Crates in the hsh workspace"
scale_item_1: "hsh: the library"
scale_item_2: "hsh-cli: the hsh command"
scale_item_3: "hsh-kms: the pepper"
scale_item_4: "hsh-digest: SHA-2, SHA-3, BLAKE3"
scale_item_5: "hsh-backend-awslc: the FIPS route"
---
## What is hsh?

hsh, the Hash (HSH) project, is a free, open-source password hashing library
for Rust. You describe how passwords should be stored in a `Policy`; `api::hash`
turns a password into a PHC string to store, and `api::verify_and_upgrade`
checks a password against a stored hash and, when the hash was made under an
older or weaker policy, returns a new one to save. It supports Argon2id,
bcrypt, scrypt and PBKDF2, an optional pepper and a FIPS 140-3 mode, and is
dual-licensed under Apache-2.0 or MIT.

## Is it quantum-resistant?

The old version of this site said so; it is not a claim hsh makes. hsh stores
passwords with the established password-hashing functions above. For
post-quantum key exchange or signatures, use a library built for them.

## Which version should I use?

0.0.14, published on 26 November 2026: the latest release, and the first
since 0.0.10 to put all five crates on crates.io. Use 0.0.14 of each. The
[changelog](/changelog/) has the detail.

## Who makes it?

hsh is written by [Sebastien Rousseau](https://sebastienrousseau.com/) and
its contributors. The source, the issue tracker and every release are on
[GitHub](https://github.com/sebastienrousseau/hsh); the crates are on
[crates.io](https://crates.io/crates/hsh). Read more on the
[about page](/about/).
