# Task: selection edges no longer snap

Users report that selections and bindings that touch an element
exactly at its boundary are no longer detected: overlap checks that
used to match at shared edges now come back empty.

Find the regression in the geometry helpers and fix it.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
