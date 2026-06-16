## Things to do before releasing the resulting compiler

- **Bump the magic number.** The magic number was not changed during the merge.
- **Delete or clean up auxiliary scripts** At least the patdiff4 script.
- **Remove CRs** Search through the diff and remove CRs that are pointless after the merge.
- **Add tests for effect-matching and layouts** The merge pulled in support for match statements with effect handlers. We require every layout involved to be value, and we should add tests for the errors for the unsupported ones.
- **Check that Merlin works** There were some changes to the shapes mechanism, including in `cmt_format.ml`

## Loose ends

- [#5357](https://github.com/oxcaml/oxcaml/pull/5357) backported Format_doc from upstream. There are two things that need tiding up:
   - [ ] Three places in the compiler now use the deprecated printer to keep the old evaluation order. We should switch these over and investigate.
   - [ ] We use `Location.print_loc` in lots of places where we shouldn't capitalize. The diff in this PR is an example. We should investigate where else we can improve error messages here.
- [ ] Warning 189 is now 75 - any use of the number (either explicitly `-w +189` or in a range of warning numbers, e.g. to turn on all OxCaml warnings) will silently be ignored. Expect most uses to be a warning name. (separately: we should harden the parsing of warning numbers so that invalid numbers are rejected, as upstream)
- [ ] bytecomp overhauled the detection of link order errors and added utils/linkdeps.ml. This should be plumbed into optcomp in the same way. - cf. [5460](https://github.com/oxcaml/oxcaml/pull/5460)

- [ ] We should plumb in 5.1's compressed marshalling even if only to disable - the conflicts in the compiler are an unnecessary papercut - [#5533](https://github.com/oxcaml/oxcaml/pull/5533)
- [x] Type of `Env.set_current_unit` differs from upstream (OxCaml takes `Unit_info.t option`) - I don't think it's ever called with `None`, so it'd be better to match upstream (which has introduced this function)
- [x] In `gc.mli`, upstream changed verbose flags from 3-digit to 4-digit hex and added two new flags (GC debugging messages and Address space reservation changes). We have already changed this format, but we should check whether our flags are still accurate.
- [ ] Sort the errors in typecore.mli to reduce future merge conflicts.
- [ ] Unify handling of mutability + atomicity with upstream.
- [x] Upstream's implementation of `match f x with effect .. -> ..` optimises for simple function application. We haven't kept that because we can't be certain about the layout, but it should be possible to annotate `Lapply` with the required information and so enable the optimisation for value layouts (cf. comment in lambda/translcore.ml in `transl_handler`)
- [ ] We've deleted the root `.depend` file, but there are various others which remain. There's no purpose to these - we can't keep them up to date with our changes, so it would be better to remove them all. They are trivial to (re-)generate upstream.
- [x] Check whether the ramp_up and ramp_down externals in Gc can marked @@ portable rather than @@ nonportable.
- [ ] Apply https://github.com/ocaml/ocaml/pull/12888 to ocamlnat properly (separated files) - this is very awkward to test. Wondering if this should be re-checked when the bytecode and native toplevels are unified to match upstream's implementation more closely.
- [ ] We encountered an issue `caml_uniform_array_gather` had a missing `else` on a series of ifs. This definitely resulted in a call to the  allocator for a zero-size block, which isn't (??) permitted, or could be caught by additional assertions. While chewing over what happened, we also wonder if the debug runtime (possibly with ocamlopt's assistance) could synthesize a checker for noalloc C calls such that allocating, raising or calling back triggers a fatal exception (though we're now less convinced that we were seeing this as well).

## Backporting the format doc PRs

The PRs are #13169 (main one), #13311, #13487, and #13365. 
- #13169 changes error reporting in linkdeps.mli and linkdeps.ml, which are only introduced in #12084. We are missing them, but it should only be small formatting changes. There were also very minor formatting changes in files we do not have (asmlibrarian.ml, asmpackager.ml, polling.ml, rawprinttyp.ml) ~~and that no longer apply in (emitaux.ml, emitaux.mli)~~. emitaux has moved. But the corresponding PR updates the error reporting.
- #13311 reverts some of the original changes for `report_error` functions. It's situation is similar about files where it applies (including linkdeps related changes).

cf. Notes in https://github.com/oxcaml/oxcaml/pull/5357#pullrequestreview-3756136455 - some of the formatting changes (to use inline code styling more) are accidentally missing in OxCaml. These should be perfectly safe to restore when resolving conflicts in the main 5.4 merge.

**If/when we port over the linkdeps changes, we should remember to update the error reporting to the Format_doc version where appropriate.**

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



# Things we deleted that had changes upstream
This list is already trimmed down a bit to those files that are potentially relevant.

**Deleted during the merge:** Note the dynlink one:
```
    deleted:    otherlibs/unix/nanosecond_stat.h
    deleted:    stdlib/hashbang
    deleted:    otherlibs/dynlink/dynlink_compilerlibs/Makefile.copy-sources
```

**Deleted upstream, but modified by us:**
```
    deleted by them: otherlibs/dynlink/Makefile
```

**Deleted by us, but modified upsteam:**
```
    deleted by us:   driver/optcompile.ml
    deleted by us:   toplevel/native/topeval.ml
```

The relevant upstream commits are 23e84b8c4d (previous version) and
2a5ed46dd2 (new version). You can access the diff between both versions
with `git diff 23e84b8c4d 2a5ed46dd2 -- path/to/file`. The diff of the
upstream modifications is below:

```
diff --git a/driver/optcompile.ml b/driver/optcompile.ml
index 1638951fbb..5278e5bfe7 100644
--- a/driver/optcompile.ml
+++ b/driver/optcompile.ml
@@ -24,7 +24,8 @@ let with_info =
   Compile_common.with_info ~native:true ~tool_name

 let interface ~source_file ~output_prefix =
-  with_info ~source_file ~output_prefix ~dump_ext:"cmi" @@ fun info ->
+  let unit_info = Unit_info.make ~source_file Intf output_prefix in
+  with_info ~dump_ext:"cmi" unit_info @@ fun info ->
   Compile_common.interface info

 let (|>>) (x, y) f = (x, f y)
@@ -108,7 +109,8 @@ let implementation ~backend ~start_from ~source_file ~output_prefix =
     then flambda info backend typed
     else clambda info backend typed
   in
-  with_info ~source_file ~output_prefix ~dump_ext:"cmx" @@ fun info ->
+  let unit_info = Unit_info.make ~source_file Impl output_prefix in
+  with_info ~dump_ext:"cmx" unit_info @@ fun info ->
   match (start_from:Clflags.Compiler_pass.t) with
   | Parsing -> Compile_common.implementation info ~backend
   | Emit -> emit info
diff --git a/toplevel/native/topeval.ml b/toplevel/native/topeval.ml
index 241849bd60..194e8e06ca 100644
--- a/toplevel/native/topeval.ml
+++ b/toplevel/native/topeval.ml
@@ -106,7 +106,7 @@ let load_lambda ppf ~module_ident ~required_globals phrase_name lam size =
 (* Print the outcome of an evaluation *)

 let pr_item =
-  Printtyp.print_items
+  Out_type.print_items
     (fun env -> function
       | Sig_value(id, {val_kind = Val_reg; val_type}, _) ->
           Some (outval_of_value env (toplevel_value id) val_type)
@@ -129,7 +129,7 @@ let name_expression ~loc ~attrs exp =
    in
    let sg = [Sig_value(id, vd, Exported)] in
    let pat =
-     { pat_desc = Tpat_var(id, mknoloc name);
+     { pat_desc = Tpat_var(id, mknoloc name, vd.val_uid);
        pat_loc = loc;
        pat_extra = [];
        pat_type = exp.exp_type;
@@ -139,7 +139,7 @@ let name_expression ~loc ~attrs exp =
    let vb =
      { vb_pat = pat;
        vb_expr = exp;
-       vb_rec_kind = Not_recursive;
+       vb_rec_kind = Dynamic;
        vb_attributes = attrs;
        vb_loc = loc; }
    in
@@ -163,16 +163,7 @@ let execute_phrase print_outcome ppf phr =
       incr phrase_seqid;
       let phrase_name = "TOP" ^ string_of_int !phrase_seqid in
       Compilenv.reset ?packname:None phrase_name;
-      Typecore.reset_delayed_checks ();
-      let (str, sg, names, shape, newenv) =
-        Typemod.type_toplevel_phrase oldenv sstr
-      in
-      if !Clflags.dump_typedtree then Printtyped.implementation ppf str;
-      let sg' = Typemod.Signature_names.simplify newenv names sg in
-      ignore (Includemod.signatures oldenv ~mark:Mark_positive sg sg');
-      Typecore.force_delayed_checks ();
-      let shape = Shape.local_reduce shape in
-      if !Clflags.dump_shape then Shape.print ppf shape;
+      let (str, sg', newenv) = typecheck_phrase ppf oldenv sstr in
       (* `let _ = <expression>` or even just `<expression>` require special
          handling in toplevels, or nothing is displayed. In bytecode, the
          lambda for <expression> is directly executed and the result _is_ the
@@ -232,7 +223,10 @@ let execute_phrase print_outcome ppf phr =
                             outval_of_value newenv (toplevel_value id)
                               vd.val_type
                           in
-                          let ty = Printtyp.tree_of_type_scheme vd.val_type in
+                          let ty =
+                            Out_type.prepare_for_printing [vd.val_type];
+                            Out_type.tree_of_typexp Type_scheme vd.val_type
+                          in
                           Ophr_eval (outv, ty)
                       | _ -> assert false
                     else
```

## Runtime C primitives changed between upstream 5.2 and 5.4
- [ ] [#13617](https://github.com/ocaml/ocaml/pull/13617) - removed `caml_alloc_dummy_function` and `caml_alloc_dummy_infix` (dead code - looks to be true for OxCaml as well)
- [ ] [#13933](https://github.com/ocaml/ocaml/pull/13933) - added `caml_alloc_dummy_lazy` and `caml_update_dummy_lazy`
- [x] [#13003](https://github.com/ocaml/ocaml/pull/13003) - renamed (old names kept for compatibility) **downstreamed in [#5339](https://github.com/oxcaml/oxcaml/pull/5339)**
	- `caml_make_vect` => `caml_array_make`
	- `caml_make_float_vect` => `caml_array_create_float`
	- `caml_make_array` => `caml_array_of_uniform_array`
- [x] [#13404](https://github.com/ocaml/ocaml/pull/13404) - added `caml_atomic_load_field`, `caml_atomic_exchange_field`, `caml_atomic_cas_field` and `caml_atomic_fetch_add_field` **downstreamed in [#4138](https://github.com/oxcaml/oxcaml/pull/4138)**
- [ ] [#13543](https://github.com/ocaml/ocaml/pull/13543) - added `caml_blake2_bytes` and `caml_md5_bytes`
- [ ] [#13361](https://github.com/ocaml/ocaml/pull/13361) - added `caml_floatarray_append`, `caml_floatarray_fill`, `caml_floatarray_fill_unboxed`, `caml_floatarray_make`, `caml_floatarray_make_unboxed`, `caml_floatarray_sub`, `caml_uniform_array_append`, `caml_uniform_array_blit`, `caml_uniform_array_fill`, `caml_uniform_array_make` and`caml_uniform_array_sub`
- [ ] [#13362](https://github.com/ocaml/ocaml/pull/13362) - added `caml_floatarray_concat` and `caml_uniform_array_concat`
- [ ] [#12994](https://github.com/ocaml/ocaml/pull/12994) - removed `caml_drop_continuation`
- [x] [#13171](https://github.com/ocaml/ocaml/pull/13171) - added `caml_ml_domain_index` **downstreamed in [#2942](https://github.com/oxcaml/oxcaml/pull/2942)**
- [ ] [#13861](https://github.com/ocaml/ocaml/pull/13861) - added `caml_ml_gc_ramp_down` and `caml_ml_gc_ramp_up`
- [ ] [#13419](https://github.com/ocaml/ocaml/pull/13419) - added `caml_ml_runtime_events_path` **downstreamed in [#3596](https://github.com/oxcaml/oxcaml/pull/3596)**
- [x] [#13047](https://github.com/ocaml/ocaml/pull/13047) - added `caml_process_pending_actions_with_root` **downstreamed in [#2942](https://github.com/oxcaml/oxcaml/pull/2942)**
- [ ] [#13843](https://github.com/ocaml/ocaml/pull/13843) - added `caml_sys_convert_signal_number` and `caml_sys_rev_convert_signal_number`
- [x] [#13727](https://github.com/ocaml/ocaml/pull/13727) - added `caml_sys_getenv_opt` **downstreamed in [#5076](https://github.com/oxcaml/oxcaml/pull/5076)**
- [x] [#13589](https://github.com/ocaml/ocaml/pull/13589) - added `caml_sys_io_buffer_size` **downstreamed in [#5078](https://github.com/oxcaml/oxcaml/pull/5078)**
- [ ] [#13435](https://github.com/ocaml/ocaml/pull/13435) - added `caml_sys_temp_dir_name`