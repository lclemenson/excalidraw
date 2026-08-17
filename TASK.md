# Task: queued jobs run in the wrong order

Autosave and export jobs that are queued while another job is running
now complete out of order — later requests are processed before
earlier ones, so stale data can overwrite fresh data.

Find the regression in the shared job queue and restore correct
ordering guarantees.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
