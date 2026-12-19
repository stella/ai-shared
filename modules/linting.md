## Linting

Run the repository's `bun run lint` script and format with `bun fmt`. On Bun 1.5
or newer, use `bun lint --no-script --type-aware --type-check` in the script
to run native lint and type checking together. Use `bun lint --no-script --doctor`
to check which rules run natively and which need plugins. Suppressions name
the rule and a reason (`suppression-hygiene`).
