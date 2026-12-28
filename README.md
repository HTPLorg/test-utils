# test-utils

Assertion helpers for HTPL test files.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install test-utils
htpl pm install test-utils@0.1.1
```

## Usage

```html
<import src="gadgets/test-utils/gadget.htpl" />
```

## API

- `assert_contains(haystack, needle)`
- `assert_starts_with(s, prefix)`
- `assert_ends_with(s, suffix)`
- `assert_type(v, expected)`
- `assert_gt(a, b)`
- `assert_lt(a, b)`
- `assert_matches(s, pattern)`
- `assert_err_contains(code, substring)`

## Notes from the source

test-utils - assertion helpers for HTPL test files
      (HTPL v1.0 Phase 12). Self-contained: builtins only, no <import>.

      Every helper is built on the real assert builtins, so a failure
      aborts the test file exactly the way a builtin assert does: the
      message is "assertion failed: <helper message>" with the
      helper's file:line. A passing helper counts one assertion,
      like assert_eq.

      Public API (each fails with a clear message when the check fails):
      - assert_contains(haystack, needle)
          Fails unless haystack contains needle as a substring.
      - assert_starts_with(s, prefix)
          Fails unless s starts with prefix.
      - assert_ends_with(s, suffix)
          Fails unless s ends with suffix.
      - assert_type(v, expected)
          Fails unless type(v) is expected, where expected is one of
          "string" | "number" | "bool" | "array" | "object" | "null".
          Known runtime divergence, normalised here: type(true) is
          "boolean" in the TS runtime and "bool" in the Rust runtime,
          so expected "bool" accepts BOTH spellings. (Pass "bool",
          never "boolean" - "boolean" only matches in TS.)
      - assert_gt(a, b)
          Fails unless a > b.
      - assert_lt(a, b)
          Fails unless a < b.
      - assert_matches(s, pattern)
          Fails unless regex_match(s, pattern) is true. pattern uses
          the common regex subset both runtimes share (SPEC §17.2):
          no lookaround, no backreferences.
      - assert_err_contains(code, substring)
          Fails unless evaluating code (an HTPL source string) raises
          an error whose FIRST line contains substring. The first line
          is "file:line: message", so substring normally names part
          of the message. Delegates to the assert_err builtin.

      SNIPPET RULE (assert_err, read first): assert_err evaluates its
      code in a FRESH interpreter with no access to the caller's
      variables or functions - a snippet that uses a helper must
      re-import this gadget inside the snippet string, e.g.
      assert_err_contains('<htpl><import src="../registry/test-utils/0.1.1/gadget.htpl" />...',
      '...'). The import path resolves relative to the MAIN program's
      directory, exactly like a top-level import.

      OWNERSHIP (SPEC §16): string/array/object arguments passed to
      these helpers are MOVED into the helper (user-function arguments
      move). Pass literals, or a fresh value - and do not use the
      variable afterwards. Note the TS runtime cannot parse &x as a
      call argument at all (it only honours a bare &x as a whole
      <var>/<assign>/<return> value), so there is no borrow spelling
      for call arguments in TS; the Rust runtime accepts it.

## License

MITNC-1.0. See [LICENSE](LICENSE).
