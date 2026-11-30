# FabricQ Payroll LV

Latvian payroll and tax reporting, kept current with changes in the law.

Part of [FabricQ](https://github.com/FabricQ-ERP/fabricq), an open-source ERP distribution built on the unmodified Odoo Community 19.0 core.

## Modules

| Module | Name | Scope | Status |
| --- | --- | --- | --- |
| `fabricq_payroll_lv` | Payroll calculation | Salaries, bonuses, allowances, sick pay, vacation pay and averages under Latvian law. | Planned |
| `fabricq_payroll_lv_tax` | Taxes & contributions | Personal income tax and social contributions, with rates as versioned rule packages. | Planned |
| `fabricq_payroll_lv_eds` | VID EDS reporting | Monthly employer reports and annual declarations prepared for the State Revenue Service EDS. | Planned |
| `fabricq_vat_lv` | VAT return | VAT declaration and annexes generated from accounting, with VAT payer register checks. | Planned |
| `fabricq_payroll_lv_time` | Time & schedules | Shift schedules, summarised working time and overtime. | Planned |

Modules marked *Planned* have a manifest and description only and are set to `installable: False` until they are implemented and tested.

## Installation

1. Install Odoo Community 19.0 (official [odoo/odoo](https://github.com/odoo/odoo), branch `19.0`).
2. Add this repository to the Odoo `--addons-path`.
3. Install the modules from Apps.

## Licence

LGPL-3.0. Odoo is a trademark of Odoo S.A.; FabricQ is not affiliated with Odoo S.A.
