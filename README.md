# jmespath

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/jmespath@v0.1.0` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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
blood pkg add github:Blood-Libs/jmespath@v0.1.0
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

## Credits & License

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Inspired by [jmespath/jmespath.rs](https://github.com/jmespath/jmespath.rs) (Copyright (c) 2015 Michael Dowling, MIT License) and the official [JMESPath Specification](https://jmespath.org/specification.html).
