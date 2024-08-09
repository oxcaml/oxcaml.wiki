## GC

* Locals (stack allocation)

* Support for registering closures in caml_globals (needed by Flambda 2)

* Mixed blocks

* Unboxed values in closures

* Long frames

## Exceptions

* Asynchronous exception handling via `Sys.with_async_exns`

## Effects

* No-stack-checks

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

* Improved implementation of reachable words algorithm (c.f. `Obj.reachable_words`)

* Fixes for timestamp printing

* Flambda 2 invalid trap
