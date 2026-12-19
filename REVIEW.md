<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/3FS

## What matters

- A change under `src/**` keeps CRAQ strong-consistency semantics; `src/lib/api/UsrbIo.md` is the owner of the USRBIO contract and `specs/` of the P specifications (README, Documentation).
- A build change keeps `-DSHUFFLE_METHOD` explicit so binaries from different compiler versions stay compatible (README, Build 3FS).
- A submodule change keeps the checkout flow complete: submodules init plus `./patches/apply.sh` (README, Check out source code).

## Blocking

- A change that removes the `-DSHUFFLE_METHOD` requirement or silently changes the shuffle algorithm blocks the merge unless the PR names the migration for existing clusters.
- A change that adds a build dependency without updating the README install lists (Ubuntu/openEuler/OpenCloudOS) blocks the merge.
- A change that adds or moves a submodule patch without keeping `./patches/apply.sh` correct blocks the merge.

## Accepted

- Known issue: `std::shuffle` output differs across g++10 versus g++11+ builds; the README resolves it by requiring `-DSHUFFLE_METHOD`, not by a code fix.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++-14 -DCMAKE_C_COMPILER=clang-14 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DSHUFFLE_METHOD=<method>` then `cmake --build build -j 32` passes on the change.
- The README names no standalone test command; verification is the build plus the test-cluster setup in the deploy guide the README links.
