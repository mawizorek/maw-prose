---
id: uritp-people-next-build
title: URITP People build sheet
type: page
status: unlisted
revised: 2026-12
summary: What gets built in URITP People this cycle, in order. Overwritten each build cycle.
---

# URITP People build sheet

## Done

The schema baseline, 2026-10-23. Every table and relationship on the [README](@uritp-people) is in the file and was checked against three schema exports.

The ClickUp pull, in URITP Utilities. `run | pull clickup` pages the source view and lands each task's raw JSON in `xt_RECORD::xt_Payload`, keyed `clickup:<task id>`, with diff, tombstone and session handling. People does not pull; it adopts from the hub.

## Rulings this cycle, 2026-12-05

No relationship data comes from ClickUp. Relationships are built in FileMaker. An adopt carries person facts only: the fields that have a URITP People sync_RULE, by mapKey.

Three entry paths stay live: API into the hub, CSV into the hub, and CSV straight into People.

Every path writes the same XTERNAL_JOIN key, `clickup:<Task ID>`. The transport is recorded on the event or session, never in the key.

Every path ends at one script, `PERSON | create from map`. A direct CSV import goes through a staging table and that script, never a bare import into PEOPLE.

## The map contract

One flat JSON object per person: mapKey to normalized value, plus `xt_Key` and `xt_Version`. Text trimmed, dates as ISO dates, dropdowns as labels, emails and phones as arrays. Each adapter produces this shape. `PERSON | create from map` never reads a raw payload or a raw CSV row.

## Before any paste (Michael)

1. Copy the json-params custom functions into People.
2. Strip the October layer.
3. Give each of the 10 existing PEOPLE rows a join row, so the first adopt claims them instead of duplicating them.
4. Fresh DDRs of People and Utilities.
5. One full pull in Utilities. LastSeenSession is empty on every hub row.

## This cycle

1. `PERSON | create from map`. Find by `xt_Key` in XTERNAL_JOIN, never a uniqAuto_ key. Update or create PEOPLE, write emails and phones to CONTACTS without duplicating a value, write the join row on create.
2. `hub MAP | PEOPLE`. One hub payload to one map JSON, reading custom fields by xt_FIELD id under the sync_RULEs.
3. `hub ADOPT | PEOPLE`. Driver over every hub PEOPLE record. Checkpoint: PEOPLE count matches the hub, and a second run creates nothing.
4. `people_IMPORT` staging table (every field text, names match the CSV headers) and `import | clickup csv`: each row to a map JSON, then `PERSON | create from map`, then empty the staging table.
5. CSV into the hub. A CSV adapter on the folder source: each row to an xt_RECORD keyed `clickup:<Task ID>`, then the same adopt.
6. Push for name, status, primary email and primary phone.
7. Layouts, built against the adopted data.
8. Field access on the token for Full Access only.

## CSV rules

Fields match by a header alias, since a CSV carries no field ids. A missing or unknown header fails loudly; it never skips silently.

The CSV adapter cleans by field type: dropdown labels, formatted date strings, comma-joined multi-values.

Version is the Date Updated column, or a row hash when the export has none. An undated CSV fills blanks and never wins a conflict. No CSV overwrites a newer API version.

A CSV tombstones nothing unless the import is declared full.

The export is PII. Delete it after import.

## Open

Where the header aliases live: a column on xt_FIELD, or their own table.

Which export columns are required. Task ID always; Date Updated strongly preferred.

## Retired

The D-042 `10_IMPORT` scripts in `z_RETIRED` can go: the hub pull replaced them. The October names `ADAPTER_ClickUp_Pull` and `PERSON_Upsert_From_xtRecord` are superseded by the Utilities pull and `PERSON | create from map`.

## Belongs to other files

PRODUCTIONS and its contact card hookup, production roles, assignments, contact-sheet rows and printed credits; employment; enrollments; seasons and departments.
