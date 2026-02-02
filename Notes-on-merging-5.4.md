## Backporting the format doc PRs

The PRs are #13169 (main one), #13311, #13487, and #13365. 
- #13169 changes error reporting in linkdeps.mli and linkdeps.ml, which are only introduced in #12084. We are missing them, but it should only be small formatting changes. There were also very minor formatting changes in files we do not have (asmlibrarian.ml, asmpackager.ml, polling.ml, rawprinttyp.ml) and that no longer apply in (emitaux.ml, emitaux.mli). 

## Backporting the removal of dynlink_compilerlibs

The PRs are [#11996](https://github.com/ocaml/ocaml/pull/11996) (main one), as well as some/all of [#12031](https://github.com/ocaml/ocaml/pull/12031), [#12599](https://github.com/ocaml/ocaml/pull/12430), [#12599](https://github.com/ocaml/ocaml/pull/12599), [#12602](https://github.com/ocaml/ocaml/pull/12602), [#12611](https://github.com/ocaml/ocaml/pull/12611), [#12652](https://github.com/ocaml/ocaml/pull/12652) and [#13562](https://github.com/ocaml/ocaml/pull/13562).
- The subsequent PRs were all split off the first - it'd just go in as one PR

## ppxlib - parsetree changes
_To be investigated further_: highlighting [ocaml-ppx/ppxlib#618](https://github.com/ocaml-ppx/ppxlib/issues/618) related to parsetree changes coming from [ocaml/ocaml#13302](https://github.com/ocaml/ocaml/pull/13302) which is a Merlin-related, not OxCaml, change. IIUC ppxlib is still using the 5.2 AST internally.

# Things it would have been useful to have upstreamed already
- https://github.com/oxcaml/oxcaml/pull/753 - conflicts with dynlink\_compilerlibs stuff in #12031 especially
- https://github.com/oxcaml/oxcaml/pull/871
- https://github.com/oxcaml/oxcaml/pull/896
- https://github.com/oxcaml/oxcaml/pull/1036 - same