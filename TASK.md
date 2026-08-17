# Task: wrong element resolved when several match

Lookups that resolve an element from a collection now return the
wrong entry when several candidates match, and hot paths got slower
on large scenes.

Find the regression in the shared lookup helpers, fix the behavior,
and leave the helper in a clean state consistent with the codebase
standards.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
