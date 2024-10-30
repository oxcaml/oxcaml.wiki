Primitives that allocate in Lambda will be equipped with uniqueness information, c.f. [this PR](https://github.com/anfelor/flambda-backend/pull/1/):
```
type uniqueness_mode = private
  | Alloc_unique (* Might be reused *)
  | Alloc_aliased (* No reuse *)

type alloc_mode = locality_mode * uniqueness_mode
```
This new mode information will be added to `Alloc_mode` in Flambda 2.

The uniqueness mode will be used to:
- disable CSE
- disable static allocation

Block projections will be marked as `Reads_vary` by the frontend.  This will in particular prevent Flambda 2 from inferring block approximations from them, thus in turn disabling the optimization that elides re-allocation of immutable blocks, if the contents would be the same.

During Cmm translation, the reuse primitives will be treated as full barriers, in the same way as `End_region` is.  In due course we will refine the effect system used by this pass to more properly handle locals and overwriting.

The type checker should mark the minimum number of things as being unique, otherwise degradation of optimization is likely to be widespread.