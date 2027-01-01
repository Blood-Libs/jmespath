# jmespath

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/jmespath/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/jmespath/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/jmespath@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/jmespath/](https://blood-libs.github.io/jmespath/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.295 ms | 0.139 ms | Rust 2.12× faster |
| WASM32 `Oz` gz | 136.3 KiB | 56.5 KiB | +141% |
| Native ELF / RSS | 585.3 KiB / 2460 KiB | 501.1 KiB / 2236 KiB | +17% ELF |
| LLVM Tests | 122/122 passed (1.53s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of the full **JMESPath** query language for JSON.

- **Pure & portable:** `caps: []`, `0 unsafe`, zero external dependencies (only `std`), compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Direct on `std.json.Value`:** no custom JSON DOM duplication; queries operate directly over `std.json.Value` with exact RFC 8259 parsing and serialization.
- **Performance-first architecture:**
  - Single-pass `[u8]` lexer with fast paths for unescaped strings and ASCII identifiers.
  - Compact flat-arena AST (`Ast` with contiguous `nodes`, `child_ids`, `kvps`, and `literals` pools) — `Expression` is compiled once and borrowed across evaluations with zero AST cloning; `&expr` exprefs are 4-byte `NodeId` handles.
  - Borrow-first traversal (`eval_view_path` + `Expression.search_view`) navigates `a.b.c`, `[i]`, `@`, literals, filter predicates, and built-in function arguments via `view std.json.Value` without cloning intermediate subtrees.
  - HashDoS-resistant `std.SecureMap` (pure `SipKey`, `caps: []`) automatically engages for objects with more than 16 keys during `json_equal`, `merge`, `keys`, `values`, and multi-select hash construction.
  - Configurable recursion ceiling (`EvalOptions { max_depth: 128 }`) enforced in both parser and evaluator.
- **100% official compliance suite:** all **865 / 865** non-benchmark cases from the official JMESPath compliance suite pass.

## Installation

```sh
blood pkg add github:Blood-Libs/jmespath@v0.2.0
```

## Quick Start

### Compile Once, Query Repeatedly

```blood
let expr = jmespath.compile("locations[?state == 'WA'].name | sort(@) | {WashingtonCities: join(', ', @)}")?

let doc = std.json.Value.parse("""
{
  "locations": [
    {"name": "Seattle", "state": "WA"},
    {"name": "New York", "state": "NY"},
    {"name": "Bellevue", "state": "WA"},
    {"name": "Olympia", "state": "WA"}
  ]
}
""")?

let result = expr.search(doc)?
// {"WashingtonCities":"Bellevue, Olympia, Seattle"}
```

### Zero-Copy Borrowed Lookup (`search_view`)

```blood
let expr = jmespath.compile("foo.bar[0].baz")?
let doc = std.json.Value.parse("{\"foo\":{\"bar\":[{\"baz\":\"ok\"}]}}")?

if expr.is_view_only() {
    match expr.search_view(doc) {
        .Some(v) => assert v.as_str_view() == .Some("ok"),
        .None => (),
    }
}
```

### One-Shot JSON String Search (`search_json`)

```blood
let names = jmespath.search_json(
    "items[?active && price < `50`].name",
    "{\"items\":[{\"name\":\"pen\",\"active\":true,\"price\":3},{\"name\":\"desk\",\"active\":true,\"price\":200}]}"
)?
// ["pen"]
```

### Custom Functions via `service CustomFunctions`

Built-in queries require no capabilities or layers (`Expression.search` provides the zero-cost `NoCustomFunctions` layer internally). To register custom functions, implement a `layer` for `jmespath.CustomFunctions`:

```blood
pub layer MathExtras: jmespath.CustomFunctions {
    fn call(name: str, args: [std.json.Value]) -> Option<std.json.Value> fails { jmespath.RuntimeError } {
        if name == "double" {
            jmespath.validate_signature(args, [.Number], .None)?
            match args[0] {
                .Number { value } => match jmespath.number_to_f64(value.text) {
                    .Some(n) => return .Some(jmespath.value_from_f64_int_pref(n * 2.0)),
                    .None => fail .InvalidValue { message: "non-finite number" },
                },
                _ => return .None,
            }
        }
        .None
    }
}

let doc = std.json.Value.parse("{\"x\": 21}")?
provide { MathExtras } {
    let doubled = jmespath.search_with_custom("double(x)", doc)?
    // 42
}
```

## Public API Overview

| Item | Description |
|---|---|
| `compile(expr)` / `compile_with_options(expr, opts)` | Compiles a JMESPath expression string into a reusable `Expression` (`max_depth = 128` default). |
| `parse(expr)` / `parse_with_depth(expr, max_depth)` | Parses a JMESPath expression into a flat-arena `Ast`. |
| `tokenize(expr)` | Tokenizes a JMESPath expression into `Vec<SpannedToken>`. |
| `Expression.search(doc)` / `Expression.search_with_options(doc, opts)` | Evaluates a compiled expression against a borrowed `std.json.Value` using the 26 built-in functions. |
| `Expression.search_view(doc)` / `Expression.is_view_only()` | Zero-copy borrowed lookup (`Option<view std.json.Value>`) for pure path expressions. |
| `Expression.search_with_custom(doc)` / `Expression.search_with_custom_options(doc, opts)` | Evaluates with a caller-provided `CustomFunctions` service layer. |
| `Expression.search_json(json_str)` | Parses RFC 8259 JSON text and evaluates the compiled expression. |
| `search(expr, doc)` / `search_with_custom(expr, doc)` | One-shot compile + evaluate against `std.json.Value`. |
| `search_json(expr, json_str)` / `search_json_with_custom(expr, json_str)` | One-shot compile + JSON parse + evaluate. |
| `json_equal(a, b)` | JMESPath semantic JSON equality (order-independent objects, numeric equivalence). |
| `CustomFunctions` / `NoCustomFunctions` | Extensibility service and zero-cost default layer. |
| `check_arity` / `validate_signature` / `ArgumentType` | Helpers for strict JMESPath argument validation in custom functions. |
| `JmespathError` / `ErrorReason` / `RuntimeError` | Structured diagnostics with `(line, column)`, offset, error predicates, and caret `format()`. |

## Parity & Coverage Matrix vs `jmespath.rs` & JMESPath Spec

| Feature / Area | Status | Notes |
|---|---|---|
| **Lexer** | Complete | Unquoted/quoted identifiers (`\uXXXX` + UTF-16 surrogate pairs), raw strings (`'...'`), JSON literals (`` `...` ``), `i32` numbers, all operators & punctuation |
| **Pratt Parser** | Complete | Exact JMESPath binding power precedence, `max_depth = 128` guard, flat-arena `Ast` |
| **Identifiers & Subexpressions** | Complete | `foo.bar`, `"foo.bar"`, `@`, chained `.` and `\|` |
| **Indices & Slices** | Complete | Positive/negative indexing, `[start:stop:step]` incl. negative step, `step == 0` -> `InvalidSlice` (`invalid-value`) |
| **Projections & Wildcards** | Complete | List wildcard `[*]`, object wildcard `*` / `.*`, flatten `[]`, filter `[?cond]`, pipe `\|` projection stop |
| **Multi-Select** | Complete | Multi-select list `[a, b]` and multi-select hash `{k1: a, k2: b}` with null propagation |
| **Logical & Comparison Ops** | Complete | `\|\|`, `&&`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=` with strict JMESPath truthiness (`0` is truthy) and numbers-only ordering semantics |
| **26 Built-in Functions** | Complete | `abs`, `avg`, `ceil`, `contains`, `ends_with`, `floor`, `join`, `keys`, `length`, `map`, `max`, `max_by`, `merge`, `min`, `min_by`, `not_null`, `reverse`, `sort`, `sort_by`, `starts_with`, `sum`, `to_array`, `to_number`, `to_string`, `type`, `values` |
| **Custom Functions** | Complete | Pure Blood `service CustomFunctions` + `NoCustomFunctions` default layer + `validate_signature` |
| **Official Compliance Suite** | **865 / 865** | All 15 non-benchmark suites (`basic`, `boolean`, `current`, `escape`, `filters`, `functions`, `identifiers`, `indices`, `literal`, `multiselect`, `pipe`, `slice`, `syntax`, `unicode`, `wildcard`) |
| **Serde `ToJmespath` Bridge** | N/A (Blood idiom) | Replaced by direct `std.json.Value` support (any `@derive(std.Json)` type encodes to/from JSON via `std.json`) |

## Known Limitations

- Custom functions registered via `CustomFunctions` receive evaluated JSON arguments (`[std.json.Value]`); custom functions accepting raw `&expr` expression references are not exposed in `v0.1.0` (all four built-in expref functions — `map`, `sort_by`, `max_by`, `min_by` — are natively supported).
- `to_number` intentionally follows the strict JMESPath specification (only valid JSON number strings convert to numbers; strings like `"true"` or `"[1]"` return `null`, fixing a quirk in upstream `jmespath.rs`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`6445135626054684999`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 35-jmespath Benchmark Workload (JSON Parse + 20 JMESPath Queries + Canonical Result Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.295 ms/call | 0.139 ms/call | Rust 2.12× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2460 KiB | 2236 KiB | +10% |
| **Native ELF binary** (stripped release) | 585.3 KiB | 501.1 KiB | +17% |
| **Release build time** (cold) | 4.4s | 6.2s | 1.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.416 ms/call | 0.215 ms/call | Rust 1.93× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 491.7 KiB / **179.2 KiB** | 216.0 KiB / 81.2 KiB | +121% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 307.7 KiB / **136.3 KiB** | 134.0 KiB / 56.5 KiB | +141% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=122 executed=122 passed=122 failed=0 skipped=0 refused=0` (1.53s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **2.12×** natively (`0.295 ms` vs `0.139 ms`) and Rust leads **1.93×** in WASM32 (+141% `Oz` gz), with `0 unsafe`, `caps: []`, +17% native ELF, and +10% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Inspired by [jmespath/jmespath.rs](https://github.com/jmespath/jmespath.rs) (Copyright (c) 2015 Michael Dowling, MIT License) and the official [JMESPath Specification](https://jmespath.org/specification.html).
