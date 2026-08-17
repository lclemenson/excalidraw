# Task: dark mode colors regressed

After a recent change, canvas colors in dark mode no longer match the
documented transformation: black/white and the primary palette map to
different hex values than the design system specifies, breaking theme
snapshots downstream.

Find the regression and restore the specified dark mode color
transformation.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
