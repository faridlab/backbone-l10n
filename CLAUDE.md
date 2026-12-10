# backbone-l10n

Data-only country-localization crate; Indonesian (ID) datasets are the default
and currently the only set. No schema, no migrations, no routes —
if a change needs a migration or an HTTP surface it belongs in a domain module
(`backbone-accounting`, `backbone-tax`), not here.

Rules:

- Never edit `data/id_sak_chart.json` by hand — regenerate it with
  `python3 tools/convert_erpnext.py` and let the sanity pins judge the result.
- Never edit `sources/` — it is provenance, kept byte-identical to upstream.
- Classification fixes go into the converter's `OVERRIDES` table (keyed by
  dots-stripped account number), never into the walk.
- Depends on `backbone-accounting` for the chart-dataset vocabulary ONLY.
  Do not add a dependency on `backbone-tax`: the host maps `TaxTemplateDef`
  onto tax commands, keeping this edge minimal and one-directional.
- `backbone-accounting` is a crates.io dependency; keep its version in lockstep
  with the one the consuming app pins (a drift splits the graph into two
  accounting copies and type-errors at the host). A local path dep is for
  development only and never committed.

<!-- rust-rules:start (full text: metaphora docs/handbook/rust-rules.md) -->
## Rust rules (NS01 to NS12)

Every Rust change follows NS01 to NS12 (types carry meaning, never panic on input, typed errors,
designed ownership, contained unsafe, pure core, structure, naming, reuse, dependencies, proof,
the CI gate). Full text: [`docs/handbook/rust-rules.md`](https://github.com/faridlab/metaphora/blob/main/docs/handbook/rust-rules.md)
in metaphora. Cite the code (for example `NS04`) in reviews and commits.
<!-- rust-rules:end -->
