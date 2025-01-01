# Практический пример: русский язык

### Overview
The [Digital Pali Dictionary (DPD)](https://github.com/digitalpalidictionary/dpd-db/blob/main/docs/dpd_headwords_table.md)
is the sole source for MS-DPD EN definitions.
Indeed, the EN DPD definitions are the basis for other MS-DPD languages whose translations are in progress (DE, PT, ES, FR).

However, the DPD is itself also multilingual and provides data tables for other languages (Russian, Sinhala).

This document addresses change management and translation issues related to one of those languages that may affect DPD or MS-DPD:

* How do we get RU DPD definitions into MS-DPD?
* How do we update RU DPD when EN DPD definitions are updated or added?
* How do we update RU MS-DPD when EN DPD definitions are updated or added?

### DPD Database
MS-DPD uses the DPD SQLite database as the exclusive source for DPD information.
The tables currently used comprise:

* lookup
* dpd_headwords
* inflection_templates
* (other tables may be included as needed)

DPD stores definition translations in other tables with similar but not identical schemas.
For this document, we will focus on the RU translations.
DPD stores Russian translations in a separate table tied to `dpd_headwords`:

```
CREATE TABLE russian (
        id INTEGER NOT NULL, 
        ru_meaning VARCHAR NOT NULL, 
        ru_meaning_raw VARCHAR NOT NULL, 
        ru_meaning_lit VARCHAR NOT NULL, 
        ru_notes VARCHAR NOT NULL, 
        PRIMARY KEY (id), 
        FOREIGN KEY(id) REFERENCES dpd_headwords (id)
);
```

To illustrate, let us examine the first definition for "dhamma".
For EN, we have:

```
> select id, meaning_1, meaning_2, meaning_lit from dpd_headwords where id = 34626
id|meaning_1|meaning_2|meaning_lit
34626|nature; character|nature|
```

And for RU, we have:
```
> select id, ru_meaning, ru_meaning_raw, ru_meaning_lit, ru_notes from russian  where id = 34626
id|ru_meaning|ru_meaning_raw|ru_meaning_lit|ru_notes
34626|характер; качество; природа|||

```
From DeepL, we have the round-trip translation of RU &rArr; EN (note the subtle differences):
```
character; quality; nature|||
```

