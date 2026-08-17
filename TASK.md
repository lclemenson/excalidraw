# Task: pathfinding picks wrong routes

Priority-driven traversal (elbow arrow routing) intermittently expands
nodes in the wrong order: cheaper candidates are skipped and the
chosen routes get visibly worse on scenes with many obstacles.

Find the regression in the priority queue data structure and fix it.

## Acceptance

    yarn install --frozen-lockfile
    yarn vitest run packages/math packages/common

The suite must pass.
