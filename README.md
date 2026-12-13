# VALOR example customer workspace

A customer workspace on top of `valor-example-company`. It fills the blanks
the company layer leaves: people and their roles, credentials (as
`secret://` references only), targets, and its own data. It also owns a copy
of the company's `vendor-rfq` play, changed to suit it.

| Path | What it is |
| --- | --- |
| `valor.yaml` | This workspace, and the company layer it builds on |
| `access.yaml` | People in the company's roles |
| `goals/q1-boxes/` | A goal with an owner and filled-in targets |
| `plays/vendor-rfq/` | The customer's own copy of the company play (see `origin`) |
| `agents/` | Its agent account, credentials by reference |
| `data/erp.json` | A fictional ERP standing in for a real one: vendors and purchase requisitions (`.test` domains only) |
| `records/` | Readable copies of records VALOR wrote |

History (what actually happened) is not in this repo: it lives in VALOR's
append-only event log.

## Licence

Apache License 2.0. See `LICENSE`.
