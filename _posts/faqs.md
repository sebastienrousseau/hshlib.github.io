---
name: "hsh"
short_name: "hsh"
title: "Frequently asked questions about hsh | hsh"
description: "Answers about hsh: quantum resistance, choosing an algorithm, migrating hashes, FIPS 140-3, peppers, long bcrypt passwords, no_std and the licence."
keywords: "hsh faq, hsh FIPS, hsh quantum, hsh bcrypt 72 bytes, hsh pepper KMS"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "FAQ"
headline: "Frequently asked questions"
lead: "Short answers first; each links to the page with the detail where there is one."
nav_faqs: "true"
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
## What is hsh?

hsh is a free, open-source password hashing library for Rust. It hashes passwords with Argon2id, bcrypt, scrypt or PBKDF2 under one policy, stores them as PHC strings, and rehashes old ones as users sign in. See the [features](/features/).

## Is hsh quantum-resistant?

hsh does not claim to be. It uses the established password-hashing functions Argon2id, bcrypt, scrypt and PBKDF2. The old version of this site said otherwise; that claim was not supported.

## Which algorithm should I use?

Argon2id, the default in `Policy::owasp_minimum_2025()`. Use PBKDF2 if you need FIPS 140-3, and bcrypt or scrypt to keep compatibility with existing systems. See [the algorithms](/features/#four-algorithms).

## Do I have to migrate existing hashes in a batch?

No. `verify_and_upgrade` verifies existing bcrypt, scrypt, PBKDF2 and Argon2 hashes, and returns a new hash under your policy when a user signs in, which you save. See the [migration guide](/migration/).

## Is hsh FIPS 140-3 validated?

No. With the `fips` feature, a FIPS policy hashes with PBKDF2 inside the AWS-LC FIPS module through `aws-lc-rs`; the validation belongs to that module. Without the feature, a FIPS policy refuses to hash. See the [FIPS mode](/features/#fips-140-3-mode).

## Can the pepper live in a cloud KMS?

Not yet. The AWS, Google Cloud, Azure and HashiCorp Vault providers are stubs in 0.0.14. `LocalPepper`, which keeps the keys in your process, works today.

## Why does a long bcrypt password fail?

bcrypt only reads 72 bytes. Rather than hash a truncated password, hsh rejects it, unless you turn on pre-hashing in the bcrypt parameters.

## Does it work without the standard library?

No. hsh needs std for the operating system's random-number generator.

## Why did 0.0.12 and 0.0.13 not reach crates.io in full?

Publishing stopped at hsh-backend-awslc, which had no crates.io trusted publisher, so only hsh-kms and hsh-digest were published at those versions. 0.0.14 publishes all five crates; use 0.0.14 of each.

## What does it cost, and under which licence?

Nothing. hsh is free software under the Apache License 2.0 or the MIT licence, at your option.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is hsh?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "hsh is a free, open-source password hashing library for Rust. It hashes passwords with Argon2id, bcrypt, scrypt or PBKDF2 under one policy, stores them as PHC strings, and rehashes old ones as users sign in."
      }
    },
    {
      "@type": "Question",
      "name": "Is hsh quantum-resistant?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "hsh does not claim to be. It uses the established password-hashing functions Argon2id, bcrypt, scrypt and PBKDF2. The old version of this site said otherwise; that claim was not supported."
      }
    },
    {
      "@type": "Question",
      "name": "Which algorithm should I use?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Argon2id, the default in Policy::owasp_minimum_2025(). Use PBKDF2 if you need FIPS 140-3, and bcrypt or scrypt to keep compatibility with existing systems."
      }
    },
    {
      "@type": "Question",
      "name": "Do I have to migrate existing hashes in a batch?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. verify_and_upgrade verifies existing bcrypt, scrypt, PBKDF2 and Argon2 hashes, and returns a new hash under your policy when a user signs in, which you save."
      }
    },
    {
      "@type": "Question",
      "name": "Is hsh FIPS 140-3 validated?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. With the fips feature, a FIPS policy hashes with PBKDF2 inside the AWS-LC FIPS module through aws-lc-rs; the validation belongs to that module. Without the feature, a FIPS policy refuses to hash."
      }
    },
    {
      "@type": "Question",
      "name": "Can the pepper live in a cloud KMS?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not yet. The AWS, Google Cloud, Azure and HashiCorp Vault providers are stubs in 0.0.14. LocalPepper, which keeps the keys in your process, works today."
      }
    },
    {
      "@type": "Question",
      "name": "Why does a long bcrypt password fail?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "bcrypt only reads 72 bytes. Rather than hash a truncated password, hsh rejects it, unless you turn on pre-hashing in the bcrypt parameters."
      }
    },
    {
      "@type": "Question",
      "name": "Does it work without the standard library?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. hsh needs std for the operating system's random-number generator."
      }
    },
    {
      "@type": "Question",
      "name": "Why did 0.0.12 and 0.0.13 not reach crates.io in full?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Publishing stopped at hsh-backend-awslc, which had no crates.io trusted publisher, so only hsh-kms and hsh-digest were published at those versions. 0.0.14 publishes all five crates; use 0.0.14 of each."
      }
    },
    {
      "@type": "Question",
      "name": "What does it cost, and under which licence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nothing. hsh is free software under the Apache License 2.0 or the MIT licence, at your option."
      }
    }
  ]
}
</script>
