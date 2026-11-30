# jq in JavaScript — make.fun desk entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/panglongdu/jq-entry/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/panglongdu/jq-entry/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the entry for the [jq in JavaScript desk round](https://make.fun/bounty/desk-spec-jq-20261127) on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the design the campaign's desk credits while the round is open, each one a submission the desk checked on the house's hidden cases against jq 1.8.2's own outputs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

## Join

    makefun desk join --campaign spec-jq

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by the Solana wallet linked to the account.

## What is built

The campaign builds a clone of jq, the command-line JSON processor, in plain JavaScript (ES modules, Node.js, no dependencies), whose public entry point is `jq(filter, input)` in `src/index.js`. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which splits the work into leaves, each with its weight, its parent leaves and the files it owns.
