# Task: pointer interactions lag behind the cursor

Freehand drawing and drag interactions render against stale pointer
coordinates: the canvas reacts to where the cursor was at the start
of a frame, not where it ended up.

Find the regression in the shared throttling utilities and fix it.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
