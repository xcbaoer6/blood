# Artifact cache for `blood build`

Refs #3931.

This document records the design and invariants for an artifact-cache
layer in front of `blood build`. It is a design note only: it does not
change build semantics, and a cache hit must be indistinguishable from
the artifact a normal build would have produced for the same inputs.

## Design

Before running a build, compute a cache key from the complete set of
inputs that can affect the resulting artifact. If an artifact is stored
under that key, reuse it instead of rebuilding. Otherwise, run the
normal `blood build` and store its artifact under the key for later
reuse.

## Cache-key invariants

The cache key must cover **all** inputs that can change the output,
including at least:

- every source input, including C sources;
- every embedded asset, including assets pulled in via `#embed`;
- the toolchain version;
- the effective flags and build profile;
- the target.

If any covered input changes, the key must change, so a stale artifact
can never be served for different inputs. Conversely, restoring the
inputs to a previous state must restore the previous key, so the
previously stored artifact can be hit again.

## Fallback invariant

On a cache miss, or whenever the key or the stored artifact is in any
way uncertain, fall back to a normal `blood build`. The cache is an
optimization only: uncertainty must never change the result, only the
time taken to produce it.

## Acceptance

The `#embed` A/B/A sequence is the acceptance check for embedded-asset
coverage:

1. Build with embedded asset A: the program exits with code 65.
2. Change the embedded asset to B and rebuild: the program exits with
   code 66, proving the changed asset was not served a stale artifact.
3. Revert the embedded asset to A and rebuild: the program exits with
   code 65 again, and this third build may hit the artifact cached in
   step 1.

Expected exit codes: 65 / 66 / 65.

## Measured performance

Measured locally:

- no-change rebuild without a cache hit: 489 ms;
- cache hit: 5 ms;
- reverting to previous inputs and hitting the earlier artifact: 5 ms.

## Limitations

- External dependencies are not covered by the cache key, so changes
  outside the covered inputs are not detected.
- There is no daemon; each invocation is a fresh process.
- There is no module-level incremental rebuild: reuse is at the
  whole-artifact level only.

Signed: @xcbaoer6
