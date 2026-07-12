# Tastefy Odoo 19 migration layer

This branch starts from OCA `19.0` at
`2ed0be20adc9bf9e7d0b3969cb050b5db65a9d06` and temporarily carries selected
upstream migration snapshots that are not merged yet.

| Addon | Upstream source | Snapshot |
| --- | --- | --- |
| `l10n_br_stock` | OCA PR #4546 | `2cb0a9f329599e454f800fa6d1bd059c1c116291` |
| `l10n_br_base_l10n_br_compat` | OCA PR #4551 | `14b842f038e911e5afc781a79218e6673211f421` |
| `l10n_br_fiscal` | OCA PR #4552 | `ecbf08a77208944bde573340664a88709213935b` |
| `l10n_br_fiscal_certificate` | OCA PR #4553 | `6bedd84a8509ac6531ecac2105841ad4477702ab` |
| `l10n_br_account` | closed OCA PR #4585 | `2c2cdb3f13634959196999fc9cd0c73c78f34a40` |
| `l10n_br_coa_generic` | OCA PR #4605 | `029e4bc604b7c0113e747e2a29b51be732c888dd` |
| `l10n_br_coa_simple` | OCA PR #4606 | `32a763bfaf51af840c66845da728d6c3c5eb336e` |
| `l10n_br_mis_report` | OCA PR #4607 | `dc8d20c1ed55315d6b819000d3509663604afb91` |

Tastefy-specific business rules do not belong in this repository. Changes here
are restricted to migration compatibility, tests, and fixes intended to be
proposed upstream. Every imported snapshot must be removed when the equivalent
addon is merged into OCA `19.0`.
