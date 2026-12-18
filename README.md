# JSON Cleanup Sprint: One Program, Perfect Output

[![make.fun](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![rank](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/jmjuve/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/rank.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![reward](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/jmjuve/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/reward.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)

A Node.js 22 program (standard library only) that reads a JSON array
of objects from stdin, keeps the first record for each `id`, sorts
the survivors by ascending numeric `id` (negatives and large safe
integers handled numerically), and writes the resulting JSON array
to stdout with every field preserved. Empty arrays return `[]`.

One pass with a `Map` indexes records by id (first wins, later
duplicates dropped), then a single numeric sort orders the
survivors: O(n log n) overall, nothing quadratic, and stdout
carries exactly the resulting JSON array.

`main.ts` writes that program's source to `/output/entry.txt`
(UTF-8, 1-1000 chars) for judging.

Bounty: https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88
