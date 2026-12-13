# Changelog

All notable changes to the **Kenfigure** schema will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.24.1] - 2026-12-13

- A feature flag's `Default` is now optional, since some Benchling exports leave out the Default
  column.
- Feature flag `Current`, `Default` and `Planned` values may also be numbers.

## [1.24.0] - 2026-12-07

- Add `Protein_formats` for Benchling Biologics custom protein formats: each has a `Name`, the
  `VERITAS` string that defines it, and the structure Benchling derived from it
  (`Structure (do not hand-edit)`, copied from an export).
- A Protein entity schema's `Protein format` now takes `Custom format` (the name of a
  `Protein_formats` entry) as an alternative to `Built-in format`; exactly one is required. Any
  number of schemas may share a format.

## [1.23.0] - 2026-12-07

- Support Benchling Biologics:
  - Add `Protein` as an entity schema and fieldset `Entity type`. A Protein entity schema
    registers one protein format; every Protein schema implements the Protein fieldset.
  - Add `Protein component type` to entity schemas (`AA Chain`, `AA Domain`, `AA Sub-element` on
    AA Sequence schemas; `Variable Pair`, `Antigen` on Custom Entity schemas).
  - Add `Protein format` to Protein entity schemas: the built-in format and the component schema
    for each chain and domain.
  - Add field Type `AA part`, and the field Definition `Protein component: <component type>` for
    a link to every schema of a protein component type.
  - Add the `Protein structure` fieldset constraint.
  - Add the computed field formulas `antibody_format`, `antibody_chain`, `antibody_domain` and
    `protein_targets`, with `Schema`, `Fieldset`, `Chain`, `Domain type` and `Specificity`.

## [1.22.0] - 2026-11-10

- Support Benchling's Bioprocess module: add `Process Development` as a study schema
  `Study type`, and add `Recipe run name template` for naming the recipe runs of those studies.
- Study type values now match the Benchling UI's title case: `Custom` replaces `CUSTOM`, which is
  deprecated but still accepted.
- Add `Equipment` as an entity schema `Entity type`.

## [1.21.0] - 2026-10-22

- Add a `Denominators` list to Unit dictionary `Formula`, so a unit type can be divided by
  more than one unit (e.g., Pressure = kilogram / (second^2 · meter)). The single
  `Denominator` key is deprecated but still accepted; a Formula may not use both.
- Remove the 2-term limit on `Numerators`. The Benchling UI's limit varies by unit type, so
  no limit is enforced. `Power` must now be a positive integer.

## [1.20.0] - 2026-09-18

- Add an optional `Schema` key to entity-schema `Computed` → `Path` steps. When a path step
  follows a link to a fieldset (Category) that several schemas implement, `Schema` names the
  implementing schema that the next step — or `Property` — should be read from. It is required
  when that field is defined on one implementing schema rather than on the fieldset itself;
  without it the field cannot be resolved. Benchling stores the same information as a typecast
  on its computed-field path.

## [1.19.0] - 2026-09-05

- Add optional `Visibility` and `Editability` string keys to `Feature_flags` entries.

## [1.18.0] - 2026-09-01

- Add optional `Passthrough`, `evaluatorVersion`, and `condition` keys to entity-schema
  `Validation rules` entries. An export of a tenant that already has a rule now also records
  its compiled form so the rule round-trips on a later import. A rule written by hand omits
  these keys; on first import the tooling asks you to create it in the Benchling schema editor,
  then a re-export fills them in. To change a passthrough rule, delete these three keys so it
  is re-created from the formula.

## [1.17.0] - 2026-09-01

- Add `Validation rules` array to entity schemas for Benchling's formula-based advanced
  validation rules. Each rule has a `Name`, optional `Description`, a `Rule definition`
  formula that must evaluate to TRUE or FALSE, and an `Error message` (max 250 characters)
  shown when the rule is FALSE. Unlike a field's `Validation` object, a rule may reference
  multiple fields and traverse linked objects.

## [1.16.0] - 2026-08-30

- Add `solution` to the entity schema `Icon` enum.

## [1.15.0] - 2026-08-17

- Add `Validation` object for entity schema fields to support basic validation of field values (e.g., min, max, equal, not equal, contains, do not contain).
- Add `Validation` object for result schema fields to support min and max numeric values.
- Add `Display precision` for decimal fields on entity or result schemas
- Add `RegID random (deprecated)` to entity schemas. This maps to the UI schema setting:
      "Generate random Registry IDs (deprecated)". This is a deprecated capability and should only be used for schemas that already have this set.

## [1.14.0] - 2026-08-16

- Add support for `Result` schema field types on Result and Run schema fields.
  This means that the Definition of a field can be "Any result" or a reference to
  a named result schema.
  
## [1.13.0] - 2026-08-9

- Relax the regex on schema, dropdown, tempplate, etc. so that only a word character is required.
  Previously leading/trailing non-word characters (e.g., whitespace) were not allowed.
  Even though this is terrible practice, Benchling allows it, so we must too so that exports work.
  Kenfigure Tool programmatically disallows leading/trailing whitespace on import.
- Add `recipe` and `mortar-pestle` schema icons

## [1.12.0] - 2026-07-15

- Add **Entry** to fieldset `Entity type` enum.

## [1.11.0] - 2026-07-15

- Rename entity/fieldset field type `ft_translation_link` to first-class **`Translation`**
  (biointelligent translation link). With existing **`Part`** and **`Transcription`**, all three
  Benchling biointelligent link Types now use Kenfigure names. `Definition` must name a concrete
  entity schema (no generics): Part → same-modality DNA/RNA Sequence; Translation → AA Sequence;
  Transcription → RNA Sequence (DNA Sequence parents only).

## [1.10.0] - 2026-07-14

- Add optional `Container name template` on Entity schemas: ordered parts for Benchling
  container naming (`containerNameTemplate`). Part `Type` enum covers Text, Separator, Field,
  Contained entity name, Sample lot number, Registry ID number, Registry ID number (base 26),
  Barcode, Barcode number, Concentration value/units, Fill date/year, Parent storable
  barcode/name, Position, Project, Quantity value/units, and Restriction status. `Definition`
  holds literal text (Text/Separator) or a field display name (Field).

## [1.9.0] - 2026-07-12

- Add `Dimensional terms (do not hand-edit)` to Unit dictionary unit type entries: an opaque,
  Benchling-internal dimensional signature (e.g., `MASS^1, LENGTH^-3`) that is not shown in the
  Benchling UI and is not reliably derivable from `Formula`. Populated verbatim by export tooling
  and carried through unmodified on import; omitted entirely for hand-authored unit types.

## [1.8.0] - 2026-07-11

- Add support for a Unit dictionary (Benchling unit types and their units), and a `Unit` field key
  on Entity schema and Result schema Decimal/Integer fields to assign a unit from the dictionary.
- Add `Conversion_hints`, a global parameters object that adapts Kenfigure Tool import/export
  behavior to variations in the Benchling `.dat` format without requiring Kenfigure schema changes.
  Its first use records which JSON key a tenant/version uses for a unit type's formula
  (`formula` vs `original_formula`).

## [1.7.0] - 2026-06-13

- Add support for Benchling Connect: Instrument Gateways, Connection Schemas, and Connections.

## [1.6.0] - 2026-6-05

- Add support for Run schemas.  Input and output file configurations are
  represented as opaque passthrough objects and not explicitly defined in the JSON schema.
  To create file configurations, implement in Benchling first and then export to Kenfigure format.

## [1.5.0] - 2026-06-03

- Add support for Insights Dashboards
  
## [1.4.0] - 2026-05-22

- Add Boolean type support for Entity schema fields.

## [1.3.2] - 2026-01-13

- Change "Computed field" to "Computed" in Study schema fields (to match Entity and Fieldset schemas).
- Change "Formula name" to "Formula" in all computed fields (Entity, Fieldset, Schema). Result schema was already correct.
- Relax validation on enums for Formula values so that any string is allowed for now.
- Allow duplicate templates and sub-templates even in the same collection since Benchling allows this. This may change in the future.
- Allow duplicate template collections since Benchling allows this. This may change in the future.
- Add ft_assay_request_link as a valid data type for entity schemas, fieldsets, and result schemas.
- Add Batch to result schema field type (deprecated by Benchling, but exists in older tenants and need to support this for exports)

## [1.3.1] - 2025-12-08

- Add Template and Sub-template support for non-content attributes.
  Does not define content specification or default entry schema values.

## [1.2.1] - 2025-12-07

- Added 'Any inventory' as a valid generic object reference
- Added missing generic entity enums on Study and Result schema fields
- Minor documentation fixes related to generic object references

## [1.2.0] - 2025-09-01

- Added JSON schema support for Template collections

## [1.1.0] - 2025-07-04

- Added Height and Width keys to Plate schemas
- Removed Size key from Plate schemas
- Minor doc updates. Added Cursor support.

## [0.2.0] – 2025-05-30

### Added
- Fleshed out JSON Schema for Box schemas
- Fleshed out JSON Schema for Plate schemas
- Fleshed out JSON Schema for Container schemas
- Fleshed out JSON Schema for Location schemas

## [0.1.0] – 2025-04-20

### Added
- First public release of the **Kenfigure™** schema
