(The markdown has `+` for done and `-` for still-to-do, but the rendering loses that distinction.)

# Done

+ clean up expand-block
+ clean up payloads (remove spurious datum->syntax)
  + enter-block; enter-list, exit-list;
  + block-renames, lambda-renames, let-renames, letrec-syntaxes-renames
+ clean up letrec-values, etc
+ clean up let-renames etc
+ clean up error order in primitives
+ clean up check vs expand -- removed CheckImmediate
+ clean up resolve -- maybe done?
+ clean up module lifting (see simulation funs at end)
+ in syntax browser, mark armed syntax (🔒,🔑,etc), mark tainted syntax (🔥,💥,💔)
  - see https://www.fileformat.info/info/unicode/block/miscellaneous_symbols_and_pictographs/list.htm
+ expand/module.rkt: remove pass2 define-values simulation (has fake syntax)
+ instrument lifts, get scope-flipped stx (expr, module, end) -- req, prov eh
+ mark synthetic syntax nodes with property, display in stepper details window?
+ use vt to apply renames in hidden mode; use stx->datum, S-expression approx to prune search
+ fix vt-seek performance
+ UI: w/ hiding, shows final result as tainted!, eg `(pid1 'a)`
+ test on collections!
  - errors on scribble/html-render, xml/private/writer
+ fixed UI: lock/bang gets color, clickback of surrounding term, not term it describes

# To do (maybe)

- analyze core form final simplifications eg, stratified body, letrec-values, etc
- clean up step types and descriptions
  - clean up tests: specify in tests what steps are interesting
- do-renames, VT, etc: sort out when Stx vs Syntax, equal vs eq
  - maybe mark, unmark, and sync should be special?
- add tests
  - expand vs ecte
  - modules: lifts (new kinds), submodules, tagging, ...
  - rename-transformers
  - remove mzscheme module tests?
  - syntax-local-*
  + add to test helpers: macros with protection
- UI: macro steps with armed init stx don't get redex highlighting!
  - problem: rearm-frame in vctx gets applied to term but not foci
- UI: show list of all steps, mark hidden (and why)...
- UI: make state available to syntax property display, indicate is-binder, is-reference, etc
- UI: options menu -> preferences frame?
- maybe change T != (T . T), but sync converts (T . T) -> T?
- reduction language
  - add milestones? (module passes, ...)
- v is non-authoritative (wrt syntax); describe in detail what v contains, invariants, etc
- check every #:walk; should be independent of any any rename/track parts
- performance
  - add hack to skip all phase > 0 sub-derivs?

# To do (long-term, maybe)

- fine-grained block/letrec steps?
- move to free-form Actions system
- remove ListDeriv entirely -- eh, don't want to touch begin-for-syntax code
- use honesty masks for frontier too? (separate param, F=frontier, T=cleared)


# Other thoughts

- Why isn't `λ` just a rename-transformer?
- Note: #%app is weird, does two stages of rebuilding
- Is prepare-env no longer needed?
  - local-expand should unset expand-ctx continuation mark!

Bug: expand-once doesn't work if head macro is rename-transformer
