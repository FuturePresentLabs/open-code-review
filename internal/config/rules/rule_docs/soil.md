#### Soil Forms and Macro Safety
- A Soil form is Lisp data; distinguish quoted data from evaluated code and check that `eval`, `read`, `load`, and `macroexpand` are not reachable from untrusted input.
- `defmacro` expansions must be deterministic and should expand once at compile time; check hygiene, repeated-evaluation of arguments, and quoted forms that are accidentally evaluated.
- Check `defun`, `let`, `cond`, `if`, `begin`, `lambda`, `quote`, and package/export declarations against their actual compiler/runtime support; do not assume Common Lisp or Scheme semantics that Soil does not implement.
- Host capabilities are explicit imports. A Soil change must not widen grants, invent a native host call, or bypass `soil:records`, `soil:unibus`, `soil:vfs`, or other WIT contracts through string dispatch.
- State changes need CAS/version checks, bounded retries, idempotency/effect keys, and terminal error paths; flag silent failure, ignored `(err ...)` results, and retries without bounds.
- Tests must exercise missing/empty/malformed values, non-matching schema/collection records, fresh isolated state, and crash/restart replay. A test that only checks a happy path is insufficient.
- Keep first-party workflow/application logic in Soil. Rust is reserved for host/runtime primitives; flag new JS/TS/Python/Lua/shell orchestration or a second evaluator.
- For live-image or Director changes, verify same-instance identity, generation, authorized eval, and independent review binding; do not claim compiled-code hot editing without actual indirection.
