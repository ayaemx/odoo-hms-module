# Hospital Management module for Odoo 18

A learning project from my ITI training: patients, doctors and departments inside Odoo,
linked to its CRM, with two access levels and a printable patient report.

## What it shows

| Odoo feature | Where |
|---|---|
| Computed and stored fields (age from birth date, full name) | `models/hms_patient.py` |
| Constraints in Python and SQL (valid and unique email, CR ratio required with a PCR test, no patients in a closed department) | `models/hms_patient.py` |
| Extending an existing model, without editing it | `models/res_partner.py` adds the patient link and a required tax ID, and blocks deleting a customer who is a patient |
| Automatic history: each change of state is logged with who and when | `models/hms_patient_log.py` |
| Access in three layers: model rights, record rules, menus and fields | `security/` |
| PDF report with QWeb | `reports/hms_patient_report.xml` |

**Access levels.** A *User* sees only the patients they created and can't delete them. A
*Manager* sees everything. The record rule enforces this in the ORM, so hiding a menu is
never the only protection.

## Run it

You need Odoo 18 and PostgreSQL.

```bash
git clone https://github.com/ayaemx/odoo-hms-module
# add the folder to addons_path in odoo.conf, then:
./odoo-bin -c odoo.conf -d hms -i hms
```

Then give your user the HMS User or HMS Manager group in Settings > Users.

## Known limits

- No automated tests yet.
- It is a training project, not a certified medical system: don't put real patients in it.
- The tax ID is required for every contact in the database, not only for patients.
