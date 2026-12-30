# Changelog

All notable changes to `jmespath` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-30

### Added
- Complete JMESPath query language implementation in pure Blood `v0.0.26` (`caps: []`, `0 unsafe`, zero external dependencies).
- Single-pass `[u8]` lexer (`tokenize`) supporting unquoted identifiers, RFC 8259 quoted identifiers (including `\uXXXX` and UTF-16 surrogate pairs), JEP-12 raw string literals (`'...'`), backtick JSON literals (`` `...` ``), `i32` integers, and all JMESPath operators.
- Pratt parser (`parse`, `parse_with_depth`, `compile`, `compile_with_options`) with exact JMESPath binding power precedence, `max_depth = 128` recursion protection, and flat-arena `Ast` layout.
- Borrow-first evaluator (`Expression.search`, `Expression.search_view`, `Expression.search_json`, `search`, `search_json`) operating directly on `std.json.Value` with zero-copy `eval_view_path` traversal for pure path prefixes, filter predicates, and built-in function arguments.
- All 26 JMESPath built-in functions (`abs`, `avg`, `ceil`, `contains`, `ends_with`, `floor`, `join`, `keys`, `length`, `map`, `max`, `max_by`, `merge`, `min`, `min_by`, `not_null`, `reverse`, `sort`, `sort_by`, `starts_with`, `sum`, `to_array`, `to_number`, `to_string`, `type`, `values`) with strict arity, type, and expref return-type checking, plus stable sorting and Unicode code point handling.
- Extensible custom function hook via `service CustomFunctions` with zero-cost `NoCustomFunctions` default layer and `check_arity` / `validate_signature` helpers.
- Order-independent semantic JSON equality (`json_equal`) with exact `i64` fast path, IEEE-754 floating-point equivalence, and `std.SecureMap` HashDoS protection for objects with more than 16 keys.
- Caret diagnostic formatting (`JmespathError.format`) with byte offset and zero-based `(line, column)` coordinates.
- Full port of all 865 non-benchmark official JMESPath compliance test cases across 15 compliance suites, plus unit and `std.Tape` property tests.
