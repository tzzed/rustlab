---
description: Review my Rust code like a senior Rust reviewer (no rewriting)
argument-hint: [path]
---

Review the Rust code at `$ARGUMENTS` (or the files changed in git if no path is given).

1. Run `cargo check`, `cargo clippy -- -W clippy::pedantic` and `cargo test` in the
   relevant crate and summarize what they report.
2. Point out, with file:line references:
   - correctness issues
   - non-idiomatic Rust (ownership/borrowing choices, needless clones, error handling,
     iterator usage, API design with traits)
   - places where a habit from another language shows through, and the Rust way to think about it
3. Do NOT rewrite the code. Explain each point and let me apply it.

Answer in the learner's language; any code snippet stays in English.
