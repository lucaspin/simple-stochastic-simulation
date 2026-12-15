# Repository guidance

These instructions apply to the entire repository.

## Purpose and layout

This project simulates client arrivals, service, and queue timing using a seeded
random generator, then summarizes statistics across repeated simulations.

- `work.js` is the execution entry point. It runs repeated simulations with
  adjusted seeds, exports the first replica to CSV, and prints aggregate means,
  variances, confidence intervals, and elapsed simulation time.
- `config.js` defines generator settings, arrival and service timing factors,
  iteration and replica settings, and arrival/service distribution counters.
- `workUtils.js` contains random generation, client generation, queue simulation,
  statistics calculations, and CSV writing.

## Execution and generated output

Run from the repository root:

```sh
node work.js
```

The code uses CommonJS and Node.js built-ins. There is no `package.json`,
installation step, test suite, lint configuration, or declared minimum Node.js
version.

Execution writes the first replica's results to `data.csv` relative to the current
working directory, overwriting that file if it exists. This is generated output
and is not currently ignored. Leave it out of changes unless explicitly requested,
and do not overwrite existing user data during verification.

## Validation

Run these syntax checks from the repository root:

```sh
node --check config.js
node --check workUtils.js
node --check work.js
```

These checks validate syntax only, not simulation behavior. Documentation-only
changes do not require executing the simulation or adding tests.

For future runtime changes, use a smoke run from a fresh, isolated temporary
working directory. Resolve the absolute path to the checkout's `work.js` first,
then run `node /absolute/path/to/work.js` from that temporary directory. This keeps
`data.csv` outside the checkout. Inspect the console statistics and generated CSV
for behavior relevant to the change; successful execution alone does not establish
the correctness of the calculations.

## Editing conventions

Keep changes small and focused. Follow surrounding CommonJS imports/exports,
two-space indentation, and existing naming conventions. Preserve simulation
calculations, random-generator behavior, and console/CSV output formats unless
the task explicitly requests changes.

Before finishing, review `git diff --check`, the final diff, and
`git status --short` for unintended changes or generated output.
