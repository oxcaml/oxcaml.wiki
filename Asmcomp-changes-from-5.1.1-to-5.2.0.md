## In progress

### Allowing displaying multi-line backtrace locations in the same way as errors (https://github.com/ocaml-flambda/flambda-backend/pull/2787)

xclerc is working on this.

- `10ff471466d590c5304b01f0ed4cc05f8cd4b70d | merge PR10111 |` [Allowing displaying multi-line backtrace locations in the same way as errors](https://github.com/ocaml/ocaml//pull/10111)

### Extend `[@untagged]` external attribute to all immediate types (https://github.com/ocaml-flambda/flambda-backend/pull/2785)

xclerc is working on this, but maybe should hand over to frontend devs.

- - `42035d062c712a3530766cc63efb277514d46af3 | non-merge     |` [Extend [@untagged] external attribute to all immediate types](https://github.com/ocaml/ocaml//commit/42035d062c712a3530766cc63efb277514d46af3) 

### Scheduling refactoring (https://github.com/ocaml-flambda/flambda-backend/pull/2774)

xclerc is working on this, but maybe we should just delete the scheduling pass from `backend/` since it doesn't apply for either of our supported platforms.  Update: we are doing the deletion (https://github.com/ocaml-flambda/flambda-backend/pull/2789).

- `0cdac0311f66e013e21647ce51b8714acfbf8b10 | merge PR12669 |` [Remove global state in asmcomp/schedgen](https://github.com/ocaml/ocaml//pull/12669) 

### ThreadSanitizer (https://github.com/ocaml-flambda/flambda-backend/pull/2769)

xclerc is working on this.

- `c717b6b47e8308c6ba7037590ac92bc81b53f9e5 | merge PR12114 |` [Add ThreadSanitizer support](https://github.com/ocaml/ocaml//pull/12114)  
- `bd1fb55edb511bc32a07e0301ca9e13b20b6ef6e | merge PR12634 |` [Simplify TSan backtrace bookkeeping upon raise](https://github.com/ocaml/ocaml//pull/12634)

### Make the module separator used in symbol names configurable

Just the `Emitaux` and `X86_proc` changes need doing, mshinwell has the rest in hand.

- `80ca7e797b44f85e579feafec190e07183c78ed7 | merge PR12640 |` [Make the module separator used in symbol names configurable](https://github.com/ocaml/ocaml//pull/12640) 

### Unit_info

mshinwell has done the `Asmpackager` parts (they are on the `mshinwell/merge-5.2` branch on flambda-backend) and will deal with the remainder of any middle/backend changes here, which are minor.

- `c2b87d8fad99f8b069a7164adf291457e29b3426 | merge PR12389 |` [Unified metadata for compilation files (or no more capitalize_ascii) ](https://github.com/ocaml/ocaml//pull/12389)  
- `df184c8e281373578e83df0e4e3e9adcecc30ffd | non-merge     |` [#12984: restore the filename computation for companion cmi (#12987)](https://github.com/ocaml/ocaml//commit/df184c8e281373578e83df0e4e3e9adcecc30ffd)  

### Extra argument to the "resume" primitive

mshinwell has made the flambda2 and Cmm changes for this.
Currently on the `mshinwell/merge-5.2` branch on flambda-backend.

- `c2476e3db91949fe1d4355ec69e2860623c860c1 | merge PR12735 |` [Store both ends of the stack chain in continuations](https://github.com/ocaml/ocaml//pull/12735)  

### Error message styling

mshinwell has done `Asmpackager` and Flambda 2 changes required for this.  mshinwell will also deal with `Compilenv`.  That just leaves three files in `backend/` by the look of it.

- `06de6bc73ffaf95b7cfee898dce649e50a490391 | merge PR12210 |` [compiler messages: a semantic tag for quoting inline code](https://github.com/ocaml/ocaml//pull/12210)  


## Merged

### Use tabs in generated asm (https://github.com/ocaml-flambda/flambda-backend/pull/2775)

xclerc is working on this.  PR merged.

- `e3c59ebd906c61e70e69343d1998090940c822a7 | non-merge     |` [asmcomp/*/emit.mlp: use tabs in generated asm where appropriate (#12607)](https://github.com/ocaml/ocaml//commit/e3c59ebd906c61e70e69343d1998090940c822a7)  

### Atomic loads (https://github.com/ocaml-flambda/flambda-backend/pull/2773)

xclerc is working on this.
PR merged.

- `3e326faa968a54425f8a76b3f6a5cb1561f15ae3 | merge PR12856 |` [Fix CSE across atomic loads again](https://github.com/ocaml/ocaml//pull/12856) 
- `0c963ceb4d02ea4b01aacf2c30dfdc9d61f28e6a | merge PR12715 |` [disable CSE for atomic loads](https://github.com/ocaml/ocaml//pull/12715)  
- `8d1af245ef46e40652be4509f03ab600405aef63 | non-merge     |` [Instruction scheduling: do not reorder atomic loads (#12248)](https://github.com/ocaml/ocaml//commit/8d1af245ef46e40652be4509f03ab600405aef63)

### 16-bit floats in bigarrays

mshinwell has made the flambda2 and Cmm changes for this.
Currently on the `mshinwell/merge-5.2` branch on flambda-backend.


PR merged.

- `08276afddb09dfe2d771bf1a70a2222165e9f6fb | non-merge     |` [Support 16-bit floating-point numbers as elements of bigarrays (#10775)](https://github.com/ocaml/ocaml//commit/08276afddb09dfe2d771bf1a70a2222165e9f6fb) 


## To do later

### stack frames

- `bde2dd692a1973f3fcbde4840c8f747b033e3a28 | non-merge     |` [Refactor the computation of stack frame parameters (#12242)](https://github.com/ocaml/ocaml//commit/bde2dd692a1973f3fcbde4840c8f747b033e3a28)

given the ongoing work on the port of selection to CFG, it seems better to delay the port of this change

we should also consider the interactions with the stack checks, in particular whether we should handle frames and checks through the same module


### arm64 backend

- `5f767ecff09c07d02180dbfb382e6fc0f72f5a9c | merge PR13079 |` [Save and restore frame pointer across Iextcall on ARM64](https://github.com/ocaml/ocaml//pull/13079) 
- `3a13fe6443aaac27007031e8affecf7a08342ddd | non-merge     |` [ARM64: emit stack reallocation code before the body of the function (#12277)](https://github.com/ocaml/ocaml//commit/3a13fe6443aaac27007031e8affecf7a08342ddd) 

## Not needed (already present)

- `ec375fe25d4e06433f64acc8fa1dcbcb0b6f9e13 | merge PR12505 |` [Initialize the block allocated by `caml_alloc_shr_check_gc`](https://github.com/ocaml/ocaml//pull/12505)  
- `a0bbd7c79f0a1e8b497efb8068782e809409dd8a | merge PR12181 |` [Simplify calls to caml_int_compare (and similar functions) (was #1809)](https://github.com/ocaml/ocaml//pull/12181) 

vlaviron confirmed we already have:
- `04e0e5dcbec8cbdfd250b9667b102673604bc869 | non-merge     |` [Propagate the classification from Rec_check (#12551)](https://github.com/ocaml/ocaml//commit/04e0e5dcbec8cbdfd250b9667b102673604bc869) 
- `7810957dec3137ad386bd529c32e61659102398c | merge PR12059 |` [Correct size for recursive values with branching](https://github.com/ocaml/ocaml//pull/12059)
- `45e6bd6f55004bc4a5e226f93d5825f28dcb397b | non-merge     |` [Compile recursive bindings in Lambda (#12596)](https://github.com/ocaml/ocaml//commit/45e6bd6f55004bc4a5e226f93d5825f28dcb397b)  
- `1537083e31490e0dbfebaf557ca0f8379099e271 | merge PR12608 |` [Add Constant and Class classifications for recursive bindings](https://github.com/ocaml/ocaml//pull/12608)   

## Not needed (build)

- `58024e014570ef6852eb92dda4720a5b0966069f | non-merge     |` [dune: check-typo](https://github.com/ocaml/ocaml//commit/58024e014570ef6852eb92dda4720a5b0966069f)  
- `d09c3a7661f58a9464649527c0a4c2ff4bb66869 | non-merge     |` [dune: fix some build errors](https://github.com/ocaml/ocaml//commit/d09c3a7661f58a9464649527c0a4c2ff4bb66869)  


## Not needed (unsupported backends and OSes)

- `3c141d0d8466d0ed441ea24c7d23d2afe6e03116 | merge PR12914 |` [s390x: allow builds with llvm/clang](https://github.com/ocaml/ocaml//pull/12914)  
- `2bc47925af69140ac38f46516269e9eaf00ef347 | merge PR12915 |` [ThreadSanitizer support for s390x](https://github.com/ocaml/ocaml//pull/12915)  
- `93328fa58c1a946d26995e9cc0c0e58b8c7e5fd0 | merge PR12876 |` [ThreadSanitizer support for POWER](https://github.com/ocaml/ocaml//pull/12876)  
- `dc41ba9321c482569332d4b2ffa7a52359059f5e | non-merge     |` [ThreadSanitizer support for Risc-V (#12907)](https://github.com/ocaml/ocaml//commit/dc41ba9321c482569332d4b2ffa7a52359059f5e)  
- `381111257965422f5093a029ecc62ca6c65c639d | merge PR12810 |` [ThreadSanitizer support for arm64](https://github.com/ocaml/ocaml//pull/12810)  
- `07a4cc354816e676f08c4f83664ab53807a4090c | merge PR12831 |` [Fix s390x stack reallocation code in PIC mode](https://github.com/ocaml/ocaml//pull/12831)  
- `82a04cfdd9785d2a0adfa9c0d28c4d7d4f71f8da | merge PR12667 |` [64-bit big endian PowerPC ABIv2 support](https://github.com/ocaml/ocaml//pull/12667)  
- `5b8651ba254bf382d588b10faad3b47ceb0f3575 | non-merge     |` [Implement leaf functions on POWER (#12601)](https://github.com/ocaml/ocaml//commit/5b8651ba254bf382d588b10faad3b47ceb0f3575) 
- `5558e63daf3213d6fc32bd4d6a2ec482e8e2ff89 | merge PR12540 |` [Remove the SIGTRAP-based bounds checking on POWER](https://github.com/ocaml/ocaml//pull/12540)
- `6ca0dfb4bbdafd70b4f0cca11665609497d2ac27 | merge PR12447 |` [Remove 32-bit targets from X86_proc.system](https://github.com/ocaml/ocaml//pull/12447)  
- `daac33b28fd01eac10428373a72e9978b1caf019 | merge PR12311 |` [POWER back-end: wrong compilation of FP32 stores](https://github.com/ocaml/ocaml//pull/12311) 
- `717d9ba2c84b047e0245c0e960ed5fce8a026f18 | non-merge     |` [Reduced stack alignment for x86-64 and RISC-V (#11239)](https://github.com/ocaml/ocaml//commit/717d9ba2c84b047e0245c0e960ed5fce8a026f18)  
- `5672ed602dbdc425b327bbadda1e75e6a5c9bad7 | merge PR12276 |` [Update the POWER port for OCaml 5](https://github.com/ocaml/ocaml//pull/12276)  
- `2700da256d0d7a52aca4e2bf342dc45fb35b867a | merge PR12261 |` [Minor improvements to the IBM Z / s390x port of OCaml 5](https://github.com/ocaml/ocaml//pull/12261)  
- `3fefff505f171e35ca46d66ccb1b1e567cb44ab0 | non-merge     |` [Reintroduce native compiler for s390x (#11712)](https://github.com/ocaml/ocaml//commit/3fefff505f171e35ca46d66ccb1b1e567cb44ab0)  
- `063894d3fa8f63fedf6959744510e1635dccb3ca | merge PR11846 |` [Simplify and fix the shadow store reservation on Win64](https://github.com/ocaml/ocaml//pull/11846)
