# Third-Party Notices and Attribution

This package (`jmespath`) is an independent, clean-room implementation of the
JMESPath query language for JSON written in pure Blood (`v0.0.26`).

## Upstream Reference Studied

### `jmespath/jmespath.rs`
- **Repository:** <https://github.com/jmespath/jmespath.rs>
- **Commit Studied:** `47e9215f32bb5d853287e577940ff65309bf888b`
- **License:** MIT License
- **Original Copyright:** Copyright (c) 2015 Michael Dowling
- **Scope Studied:** JMESPath Pratt parser precedence table, AST structure, lexer token rules, evaluator semantics, 26 built-in function signatures, caret error formatting, and the official JMESPath compliance test suite (`tests/compliance/*.json`).

## Standards & Specifications Implemented

- **JMESPath Specification** (<https://jmespath.org/specification.html>) including JEP-12 raw string literals and all 26 built-in functions.
- **RFC 8259** — The JavaScript Object Notation (JSON) Data Interchange Format (via Blood `std.json.Value`).

## Independent Port Notice

All Blood source files in this repository are authored natively in pure Blood
(`caps: []`, `0 unsafe`, zero FFI, zero external dependencies beyond `std`).
No Rust source code or compiled artifacts from the upstream repository are
included in this package.
