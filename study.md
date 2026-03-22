# Why `type-annotate` does not support functions

## Short answer

It was deliberately disabled in PR #1054. The code in
`ocaml-lsp-server/src/code_actions/action_type_annotate.ml` (lines 20–22)
explicitly rejects function bindings:

```ocaml
| (_, Pattern { pat_desc = Tpat_var _; _ })
  :: (_, Value_binding { vb_expr = { exp_desc = Texp_function _; _ }; _ })
  :: _ -> `Invalid
```

See CHANGES.md: *"Disable type annotation for functions (#1054)"*.

## Why it was disabled

The `type-annotate` code action works by wrapping the selected expression as
`(expr : type)`. For an ordinary value like `let x = 42` it produces
`let x = (42 : int)` — valid OCaml.

For a function binding such as `let f x = x + 1`, the cursor lands on the
name pattern `f` (typed-tree node `Tpat_var`), but the bound value is a
`Texp_function`. A naive wrapping would produce:

```ocaml
let (f : int -> int) = x + 1   (* needs fun-rewrite *)
(* or: *)
(let f x = x + 1 : int -> int) (* invalid syntax *)
```

Neither is a simple substitution of the original text. The correct
transformation would need to rewrite `let f x y = body` into
`let (f : tx -> ty -> tr) = fun x y -> body`, or annotate each parameter
individually. That rewrite is significantly more complex than the current
"wrap in parentheses" approach, so it was left unimplemented and the action
was disabled for this case.

## How the action works for non-functions

1. `check_typeable_context` walks the typed AST at the cursor position using
   Merlin's `Mbrowse.enclosing`. It returns `` `Invalid `` if:
   - the expression is already constrained (`Texp_constraint`, `Texp_coerce`),
   - the pattern is already constrained (`Tpat_constraint`),
   - **the binding is a function** (the case above).

2. For a `` `Valid `` position it issues the Merlin query
   `Query_protocol.Type_enclosing (None, pos, Some 0)` via
   `Query_commands.dispatch`.

3. The first result gives `(location, type_string)`. The action produces a
   `TextEdit` that replaces the original text with `(original_text : type_string)`.

## Relevant files

| File | Notes |
|------|-------|
| `ocaml-lsp-server/src/code_actions/action_type_annotate.ml` | Full implementation; function guard on lines 20–22 |
| `ocaml-lsp-server/src/code_actions/code_actions.ml` | Registers the action in `compute_ocaml_code_actions` |
| `ocaml-lsp-server/src/ocaml_lsp_server.ml` | Declares `"type-annotate"` in server capabilities |
| `CHANGES.md` line 276 | Changelog entry for the deliberate disabling |
| `ocaml-lsp-server/test/e2e-new/code_actions.ml` | Expect-tests covering type-annotate cases |
