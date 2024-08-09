## GC

* Locals (stack allocation)

* Mixed blocks (including new size macros)

* Unboxed values in closures

* Support for registering closures in `caml_globals` (needed by Flambda 2)

* Long frames

## Exceptions

* Asynchronous exception handling via `Sys.with_async_exns`

## Effects

* No-stack-checks

* Integration of effects and locals (not yet merged)

## Multi-domain

* New safepoints strategy (not yet merged)

## Dynlink

* Check to prevent duplicate root registration

## Systhreads

* Ability to swap out the runtime lock

* Implementation of the master lock without using pthread condvars

## Misc

* float32 runtime support

* SIMD runtime support e.g. for array operations

* Various other array / boxed number primitives

* Improved implementation of reachable words algorithm (c.f. `Obj.reachable_words`)

* Flambda 2 invalid trap

* Compression in `Marshal` is not supported (to avoid a `zlib` dependency)

* Various minor bug fixes (e.g. timestamp printing)
