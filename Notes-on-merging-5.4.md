**Backporting the format doc PRs**

The PRs are #13169 (main one), #13311, #13487, and #13365. 
- #13169 changes error reporting in linkdeps.mli and linkdeps.ml, which are only introduced in #12084. We are missing them, but it should only be small formatting changes. There were also very minor formatting changes in files we do not have (asmlibrarian.ml, asmpackager.ml, polling.ml, rawprinttyp.ml) and that no longer apply in (emitaux.ml, emitaux.mli). 