# Changelog

All notable changes to `jmespath` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Performance
- **Zero-clone borrowed sequence pipeline (`eval.blood`, `functions.blood`):** Added `eval_on_seq` and `eval_pipe_stages` threading `(base: [std.json.Value], indices: [u64], use_idx: bool)` through `Pipe`, filters (`[?...]`), `Slice`, `ObjectValues` (`.*`), `Flatten`, `sort_by`, `sort`, `reverse`, `max_by`, `min_by`, `length`, `map`, `join`, `MultiList`, and `MultiHash` — eliminating intermediate deep object/array clones across multi-stage queries.
- **0-byte error sentinels (`eval.blood`, `parser.blood`):** Replaced per-call `Result<T, JmespathError>` (`136 B` `sret`) with 0-byte `EvalErr`/`ParseErr` sentinels storing cold error details in `EvalCtx`/`Parser`, keeping hot parser and truthy/comparison calls in 8-byte registers.
- **Zero-alloc streaming Pratt parser + inline `AstMeta` (`parser.blood`, `ast.blood`, `lexer.blood`):** Replaced `Vec<SpannedToken>` buffering with 2-token `MiniTok` streaming, `CHAR_CLASS` 256-byte byte classification, `TOK_LBP` O(1) precedence table, stack `[NodeId; 8]` argument buffers, direct `.Function` parsing, fast scalar JSON literal parsing, and single-pass `node_meta` (`flags | (builtin_id << 8)`) + pre-parsed `LitInfo` computation.
- **Exact Clinger decimal `f64` & unrolled `i64` fast paths (`compare.blood`):** Added exact IEEE-754 `parse_fast_f64` (`POW10_F64[0..22]`) and 1..4-digit unrolled `parse_fast_i64` (also accelerating `number_to_f64` and pre-parsed scalar literal comparisons), plus bit-exact integer-first accumulation for both `sum` and `avg`.
- **Bounds-check-free template-key O(1) slot extraction (`compare.blood`, `eval.blood`, `functions.blood`):** Added duplicate-key-verified `keys_are_unique` + `keys_match_template` (0 bounds traps in LLVM IR) with graceful heterogeneous fallback, accelerating multi-field filters, `MultiList`/`MultiHash` projections, `map(&not_null(...))`, and sibling `MultiHash` aggregate fusion (`try_eval_multihash_fused_aggs`).
- **Loop-invariant hoisting, Top-K partial sort & zero-closure merge sort (`eval.blood`, `functions.blood`):** Hoisted filter predicates (`FastPred`), view paths, and field names out of inner loops; added stable Top-K selection (`sort_by_topk_indices` with stack `[IntSortKey; 16]`) for `sort_by(...) | [:K]` and zero-closure stable bottom-up merge sort (`sort_int_keys`/`sort_num_keys`).
- **100% API compatibility:** Preserved all `v0.1.0` public types, functions, traits/services, error formats, `caps: []`, `0 unsafe`, and all 865 official compliance tests.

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
