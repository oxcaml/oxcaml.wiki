## Frontend, driver, etc

* Need to merge `Oxcaml_args` and `Oxcaml_flags` into `Clflags`, there is no need for these to be separate now.  Good job for AI **oxcaml - @mshinwell**

* `Symbol`, `Compilation_unit` etc - these really all formed part of a single item of work spread out over time.  There was preliminary upstream approval for part of this, via https://github.com/ocaml/RFCs/pull/13.  This work means one user-facing change: you need to specify `-pack` when building a `.cmi` file. **@mshinwell / @dra27 to define the outline scope for this**

* `Target_system` is absent upstream

## Lambda / middle end

* `Debuginfo.t` is very different in oxcaml.  We should probably make an Flambda-specific version of this, although changes will likely still be needed in the existing one

* Translation from upstream `Lambda` to oxcaml `Lambda` to avoid changing `Lambda_to_flambda` too much.  AI should be able to produce a pretty decent initial attempt at this **oxcaml - @mshinwell**

### Frontend types propagating further

* `Scalar` (probably ties into `Cmm_helpers` changes)

* Probably more here, maybe things relating to local modes

## Backend

* Representation of exceptions **upstream - @lthls**

* Many changes (including formatting) in `Cmm_helpers`

## Runtime

* Asynchronous exceptions **design document from @mshinwell / @stedolan**
  - Including fixing known packaging issues (Alt-Ergo / Frama-C?)

## Build system

* Problems with name clashes (e.g. with `Name` in `ocamldoc`).  Should we do the namespacing hack?
