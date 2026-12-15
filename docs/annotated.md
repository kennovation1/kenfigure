---
title: Kenfigure Schema Documentation
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com)

# Kenfigure Schema Documentation

This page is a detailed reference to the Kenfigure specification.
Please first see the overview [Kenfigure.com home page](./index.md).

## General background
- Kenfigure uses YAML format to define configuration objects. YAML is a format that is both
  human and machine readable. The [Wikipedia YAML page](https://en.wikipedia.org/wiki/YAML)
  provides a good overview of the syntax.
  However, you can figure out almost everything by looking at the examples in this repository.
- We define the specific structure (schema) of Kenfigure YAML files using a standard called
  JSON Schema. Yes, I know, it's a little weird that something called JSON Schema is used to
  define a YAML schema, but just go with it. You don't need to know anything about JSON Schema
  other than knowing the URL of the JSON Schema if you want syntax checking and typing completion
  in your Integrated Development Environment (IDE) as described in [Kenfigure.com home page](./index.md).
- The formal reference that defines the schema can be found in [reference.md](./reference.md).
  However, the information below is likely much more accessible compared to the machine generated
  reference.md file.
- Naming and organization of Kenfigure is meant to mirror the Benchling UI as much as possible.

## Directory structure
Kenfigure is designed such that you can specify a Benchling tenant configuration using any file structure
that is helpful to you. The recommended best practice is to keep each primary object
(e.g., each entity schema, result schema, or dropdown) in a discrete file. However, if you find the need
you can put multiple objects in a single file. Technically, you can put everything in a single file
but this is not recommended.

Additionally, you can put files in multiple directories to help organize your configuration information.
Typically I group all schema types under their own top-level directories (e.g., Entity schemas, Result schemas,
Dropdowns) and then within each of those, I create a directory for each logical grouping of objects
(e.g., In Vivo, In Vitro, NGS, Process Development, etc.).

A good alternative strategy is to swap the above hierarchy and make the local groupings be the top level
and the object type would be the subdirectories.

Pick whatever works for you.

A collected of files, however organized, is called a "Kenfiguration™".

## Common structures
All top-level object types are designated by a key for the configuration object type
followed by a list of objects of that type. For example, a dropdowns are defined as follows
```yaml
Dropdowns:
  - Name: ExampleDropdown  # Name of the dropdown
    ...
  - Name: A different dropdown  # The second dropdown
    ...
```

If you adhere to the one object per file model, then the above would like like this:

File: ExampleDropdown.yaml
```yaml
Dropdowns:
  - Name: ExampleDropdown  # Name of the dropdown
    ...
```

File: A different dropdown.yaml
```yaml
Dropdowns:
  - Name: A different dropdown  # The second dropdown
    ...
```

An example entity scheme would be:

File: CustomEntity.yaml
```yaml
Entity_schemas:
  - Name: CustomEntity  # Name of the entity schema
    ...
```

Often different configuration objects will have a very similar syntax with their peers, but may
have subtle differences since Benchling has difference (e.g., the fields types for entity schemas
and result schemas are not identical in Benchling).

Kenfigure defines some keys (attributes) that don't exist in Benchling. These are uniform
across all configuration object types. These include `Description` attributes for top-level
objects and for schema fields, and then `Diagram` object. Some of these keys are used by tooling
that makes use of the Kenfigure format
(e.g., Kenfigure Tool Export, Kenfigure Tool Import, Kenfigure Tool Diagram, Kenfigure Tool Lint).
These extended attributes are always optional unless your are using tooling that requires them.

### Diagram
The following defines how the common Diagram object works. Since it applies to all configuration
objects, it will not be included in other examples.
```yaml
Entity_schemas:
  - Name: CustomEntity  # Name of the entity schema
    # The Diagram object does not affect Benchling at all. This is used by tools that support
    # Kenfigure syntax to automatically create ER diagrams from Kenfigure specifications.
    Diagram:
      Group: In Vitro  # All entities that share this value will be grouped in the rendered
                       # diagram in a group of the same name.
      Color: yellow  # Color of table in diagram. Will override default if specified.
                     # May be a hex web color (e.g., '#0000FF' for blue) or certain well-known
                     # names are recognized. The default color schema is:
                     # Green for entity schemas, Red for result tables, Blue for dropdowns,
                     # Yellow for fieldsets, and Orange for study schemas
      X: 100  # X-coordinate of the table on the diagram. Normally layout tool (e.g., Kenfigure Layout) generated.
      Y: 200  # Y-coordinate of the table on the diagram. Normally layout tool (e.g., Kenfigure Layout) generated.
    ...
```

For those who are new to YAML, the above example illustrates several points about YAML
- Quotes are not needed around string values (there are exceptions)
- Decimal and integer numbers are accepted for certain fields
- The pound sign defines a comment. Comments are ignored by software that reads YAML format.
- Objects that are defined in other objects are indicated with indentation
- Lists are define by a leading dash character

The remainder of this page will document each top-level configuration object by showing
a commented example. This approach is more usable than the [full reference](./reference.md), though may not
explain all possible options and details. If you are unsure, please consult the full reference.
Also, the annotated examples below do not generally attempt to describe if a key is required or not.
As a general point of style, it's preferred to document most keys even if the default value is desired.
There are some exceptions (notably several attributes on schema fields are optional and are
traditionally omitted for the default state).

Most of the examples used below are derived from the RNA Therapeutics Bioresearch V3.1 scientific accelerator.
They have been changed, sometimes in artificial was, to help demonstrate more of the Kenfigure syntax
than would naturally be part of a real configuration.

## Dropdowns
File: Species.yaml

```yaml
Dropdowns:
- Name: Species  # Name of the dropdown
  Description: This is just a starter list for now.  # Used for internal documentation. Optional.
    # Not available in Benchling, though that might change in the future.
  Alphabetize: false  # This indicates if the list should be sorted. Optional. Defaults to false.
    # The Options list below need not be sorted if this value is true, but it is recommended to
    # keep in sorted for maintainability.
    # Boolean values in YAML may be true/false or yes/no. It is recommended that a single style
    # is consistently used.
  Options:  # This list of dropdown options. Note the use of the dash to define list items
    # As with other YAML strings, quotes are only necessary of there are embedded special characters
    # or symbols. Note that 'Yes' and 'No' need to be quoted since otherwise they will be interpreted
    # as Boolean values instead of strings. Strings with embedded ": " (colon space) will also need
    # to be enclosed in quotes.
  - Mouse
  - Rabbit
  - Human
  - Other
  Diagram: ...  # See Diagram discussion above
  API ID: sfs_pQitWWTI  # The API ID for the dropdown. Export tools (e.g., Kenfigure Tool) may set
    # this value. Generally, there is no need to use this field since it is not settable in Benchling
    # and since it is tenant-specific.
```

## Unit dictionary
Benchling unit types (e.g., Mass, Volume, Mass concentration) and the units that belong to each
type (e.g., Mass has kilogram, gram, milligram, ...). Units are almost always populated by
enabling entries from Benchling's built-in master list rather than hand-authored, so a
`Unit_dictionary` will typically originate from an export rather than being written from scratch.
A `Decimal` or `Integer` field assigns a unit by name using the field's `Unit` key (see Entity
schemas and Result Schemas below).

File: Unit_dictionary.yaml

```yaml
Unit_dictionary:
- Unit type: Mass concentration  # Name of the unit type, as shown in the Benchling UI
  Description: Mass per unit volume  # Used for internal documentation. Optional.
    # Not available in Benchling, though that might change in the future.
  Allow as container quantity: false  # Controls if this type is in the dropdown for container
      # Quantity units.  # false if omitted.
  Allow as concentration: true  # Controls if this type is in the dropdown for container
      # Concentration units. false if omitted
  Formula:  # Defines this unit type as derived from other unit types. Omit for base/simple
      # unit types (e.g., pH, Percent) that have no formula. The Benchling UI limits the number
      # of terms on each side, but the limit varies by unit type, so none is enforced here.
    Numerators: [kilogram]  # Unit name(s) multiplied together in the numerator
    Denominators: [liter]  # Unit name(s) multiplied together in the denominator. Omit if none.
    # The older single 'Denominator: liter' form is still accepted but deprecated; a Formula
    # may not use both 'Denominator' and 'Denominators'.
    # Numerators/Denominators values are the Name (never the Symbol) of a unit defined elsewhere
    # in this Unit_dictionary, matched case-sensitively. 'kilogram' and 'liter' above are the
    # (lowercase) Names of the base units that would be defined under separate 'Mass' and
    # 'Volume' unit type entries elsewhere in the dictionary (not shown in this excerpt).
    # Base SI-style units tend to use lowercase Names (kilogram, liter, mole, second); compound
    # units tend to use descriptive Title Case Names (e.g., 'Kilograms per liter' below).
    # Some unit types raise a term to a positive power other than 1 (e.g., Volume =
    # decimeter^3, or Pressure = kilogram / (second^2 · meter)). Power defaults to 1 and is
    # normally omitted; which side a term is on comes from its list, never from a sign:
    #   Numerators: [kilogram]
    #   Denominators:
    #     - {Unit: second, Power: 2}
    #     - meter
  Dimensional terms (do not hand-edit):  # Opaque, Benchling-internal dimensional signature
      # (e.g., MASS^1, LENGTH^-3). This is never shown in the Benchling UI and is not reliably
      # derivable from Formula — Benchling's own data is not always internally consistent here.
      # Populated verbatim by export tooling; carried through unmodified on import. Omit this
      # key entirely for a hand-authored unit type (import proceeds without it).
  - Dimension: MASS
    Exponent: 1
  - Dimension: LENGTH
    Exponent: -3
  Units:  # Units belonging to this unit type. Exactly one must be the base unit.
  - Name: Kilograms per liter
    Symbol: kg/L  # Symbol as displayed in Benchling
    Conversion factor: Base unit  # Exactly one unit per unit type is the literal string
      # 'Base unit'; all others give a decimal conversion factor (as a string) relative to it.
  - Name: Grams per liter
    Symbol: g/L
    Conversion factor: '0.001'
  - Name: Micrograms per milliliter
    Symbol: ug/mL
    Conversion factor: '0.000001'
    Aliases: ['μg/mL']  # Optional alternate symbols/spellings (e.g., unicode variants)
- Unit type: pH  # A simple unit type has no Formula
  Units:
  - Name: pH units
    Symbol: pH
    Conversion factor: Base unit
```

## Entity schemas
The following assumes that you've read the above sections so that common topics are not
repeated below. The `Diagram` and `API ID` keys are valid here but are not shown for clarity.

File: Lipid.yaml

```yaml
Entity_schemas:
- Name: Lipid  # Schema name
  Description: A lipid concept entity used in formulating LNPs
  Entity type: Molecule  # The same entity types as seen in the Benchling UI: Custom Entity,
    # DNA Sequence, DNA Oligo, RNA Oligo, RNA Sequence, AA Sequence, Molecule, Entry, Mixture,
    # Equipment, Protein. Equipment is available only on tenants with the Bioprocess module; Benchling
    # requires it to have the fields "Serial number" (Text, required), "Model" (Entity,
    # required), and "Calibration due date" (Datetime). Protein is available only on tenants with
    # Benchling Biologics; see "Benchling Biologics (Protein)" below.
  Prefix: LIP  # Same as Benchling UI
  System name: lipid  # Formerly known as "Warehouse name". Must confirm to PostgreSQL naming standards.
  Naming options:  # At least one list item must be specified. The options may be provided as short
    # symbol name (e.g., NEW_IDS, DELETE_NAMES, etc.) or the fully spelled out definitions as shown
    # in the Benchling UI. See full list below.
  - NEW_IDS
  Name template: []  # The empty list shows that there is no name template. Details are shown below.
  Constraint: []  # The empty list shows that there are no constraints. If there are constraints,
    # Create a list item for each field (using the display name) included in the constraint.
    # In addition to field names, list items may include one of the following special names if supported
    # by the entity type:
    # - Bases (ignore case)
    # - Canonical SMILES
    # - Amino acids (exact match)
    # - Amino acids (ignore case)
  Containable type: None  # None or Entity as in UI
  Container name template: []  # Omit or use empty list of Containable type is None.
    # Optional if Containable type is Entity. Details are shown below.
  RegID display: false  # The sames as the UI checkbox: Use Registry ID as display label
  RegID chips: false  # The sames as the UI checkbox: Include Registry ID in chips 
  Access type: Registry-based  # One of Registry-based or Project-based
  Icon: small-molecule  # Name of icon to use for the schema 
  # Note that since this is a Molecule schema type, the chemical structure (SMILES) is a built-in field
  # provided to the API.
  Notify: Manually attach the Lipid Usage dashboard  # Used by tooling (e.g., Kenfigure Tool) to print a message
    # to the administrator. Usually this is used to prompt the user to perform a manual action that cannot
    # be automated. 
  Fieldsets:  # A list of fieldsets that the schema implements. Omit or set to [] if not applicable.
  - LNP Component
  # Protein component type: AA Chain  # Benchling Biologics only. Makes an AA Sequence or Custom Entity
    # schema a protein component. See "Benchling Biologics (Protein)" below.
  Fields:  # The list of fields on the schema. Use [] if there are no fields
  - Name: MW (g/mol)
    Description: Fields can have descriptions too
    System name: mw_g_mol
    Required: true  # Default is false, true if the field is required. Yes or No are equally valid
      # but you should select one style and stick to it.
    Type: Decimal  # See below for more type options.
    Unit: Grams per mole  # Optional. Only valid if Type is Decimal or Integer. Names a unit
      # from Unit_dictionary (see Unit dictionary section above).
  - Name: Notes
    Description: A freeform notes field
    System name: notes
    Type: Text
  - Name: CoA
    Description: The COA is part of the concept entity since it has concept-level
      information. However, it also includes lot-level information and therefore
      appears at the lot level too.
    System name: coa
    Type: Attachment
```

### Naming options
The following are the valid naming options, each added as a list item to the `Naming options` key.
The two values are each line are synonymous with each other.
- NEW_IDS, Generate new registry IDs
- IDS_FROM_NAMES, Generate registry IDs based on entity names
- DELETE_NAMES, Generate new registry IDs and replace name with registry ID
- SET_FROM_NAME_PARTS, Generate new registry IDs, rename according to name template, and keep old name as alias
- REPLACE_NAMES_FROM_PARTS, Generate new registry IDs, and replace name according to name template
- KEEP_NAMES, Keep existing entity names as registry IDs
- REPLACE_ID_AND_NAME_FROM_PARTS, Generate registry IDs and names according to name template

### Name template
A name template is define as a list of name components such as:
```yaml
Name template:
- Type: Field  # Component is a field from the current schema. The specific field is in the Definition.
  Definition: Lipid  # The field within the current schema to use as the name component
- Type: Separator  # A separator string. The actual string appears in the Definition.
  Definition: '-'  # The separator string.
                   # Dash, underscore, colon, and other special characters should be in quotes
- Type: Text  # A text name template component. The Definition key defines the specific text string.
  Definition: lot  # The text string for the component.
- Type: Parent lot number  # A parent lot number component. The field pointing to the parent entity
                           # (must have type "Parent") is specified in the Definition field.
  Definition: Lipid  # The field on the current entity that points to the parent entity.
```

The available special `Type` values are:
- Types that require a `Definition` field:
  - Text
  - Separator
  - Field
  - Parent lot number
  - Registry ID of field
- Types that do not require a `Definition` field:
  - Registry ID number
  - Creation year
  - Creation date
  - Project

### Container name template
Optional template for naming **containers** created for entities of this schema.
Omit the key, or use `[]`, when the schema has no container
name template. Structure mirrors `Name template`: an ordered list of parts with `Type` and,
when needed, `Definition`.

```yaml
Container name template:
- Type: Text
  Definition: ZXLOT            # Literal prefix text
- Type: Separator
  Definition: "@"              # Quote special characters
- Type: Contained entity name  # Built-in field. No Definition key is used.
- Type: Field                  # Value of a field on this entity schema
  Definition: Cycle            # Field display name (not system name)
```

The available `Type` values are:
- Types that require a `Definition` field:
  - Text — literal string
  - Separator — literal separator string
  - Field — display name of a field on the current entity schema
- Types that do not require a `Definition` field:
  - Contained entity name
  - Sample lot number
  - Registry ID number
  - Registry ID number (base 26)
  - Barcode
  - Barcode number
  - Concentration value
  - Concentration units
  - Fill date
  - Fill year
  - Parent storable barcode
  - Parent storable name
  - Position
  - Project
  - Quantity value
  - Quantity units
  - Restriction status

### Entity schema fields
Above shows some simple example fields. Here we shows the full specification for an
entity schema field (some keys shown would not normally coexist, but are shown here
to describe the schema).
```yaml
Name: Lipid  # Field display name
Description: Parent concept for this lot
Tool tip: Reference to an existing registered Lipid entity
System name: lipid  # Field PostgreSQL-compatible system (Warehouse) name
Type: Entity  # May be any of the following types:
 # Date, Datetime, Decimal, Integer, Long text, Dropdown, Text, Attachment, Entry, Entity, Category, Part,
 # Inventory, Transcription, Translation, Boolean, ft_assay_run_link, Batch, AA part (Benchling Biologics).
 # (The ft_ types will have new names in the future.)
Definition: Lipid  # Name of a Benchling object applicable to the Type. Omit if not applicable for the Type.
  # May also be one of the "generic" entities:
  # Any entity, Custom entity, AA sequence, DNA sequence, Molecule, Mixture, Any inventory
  # Benchling Biologics: "Protein component: <component type>" links to every schema of that
  # protein component type, e.g. "Protein component: AA Domain".
Required: true  # or false
Multi-select: true  # or false
Parent-link: true  # or false
Display precision: 2  # Optional. Only valid if Type is Decimal. Number of decimal places to display (0-15).
Computed:  # This section is only partially documented and defined in the Kenfigure schema.
  # This is still converging and can be quite complicated. The current recommendation is to
  # not worry too much about the formality of computed fields and just document your understanding
  # of how the field is computed. The Kenfigure Tool does have a defined format, but it varies
  # quite a bit depending on the formula.
  Formula: molecule_molecular_weight
  ...
Validation:
  Min value: 0      # Value must be greater than or equal. Integer or Decimal only.
  Max value: 200    # Value must be less than or equal. Integer or Decimal only.
  Cannot equal: 100   # Data matching this value is rejected. Integer, Decimal, Text, or Long text.
  Contains: include_substring       # Data must contain this substring. Text or Long text only.
  Does not contain: exclude_substring # Data must not contain this substring. Text or Long text only.
  Must equal: true  # Value must equal this boolean. Boolean only.
```

#### Computed fields that read through a fieldset link

When a `Computed` field's `Path` step follows a link to a **fieldset** (a Category link), the
link can point at any schema that implements that fieldset. If the field you want is defined on
one of those implementing schemas rather than on the fieldset itself, name that schema with
`Schema` on the path step:

```yaml
Computed:
  Formula: set_union_file_link
  Path:
  - Type: Field
    Definition: Bioreactor Batch      # A Category link to the "Upstream PD Material" fieldset
    Schema: PDVU Bioreactor Culture   # Read the next step / Property from this implementing schema
  Property:
    Type: Field
    Definition: Virus Seed Stock      # Defined on PDVU Bioreactor Culture, not on the fieldset
```

Omit `Schema` when the field is defined on the fieldset itself, which is the common case.

### Benchling Biologics (Protein)
Benchling Biologics adds protein component schemas (chains, domains, sub-elements, variable pairs,
antigens), a Protein fieldset, and one Protein entity schema per protein format. Kenfigure
describes them with `Entity type: Protein`, `Protein component type`, `Protein format`, the field
Type `AA part`, the `Protein structure` fieldset constraint, and top-level `Protein_formats` for
custom protein formats. See
[Benchling Biologics (Protein)](./annotated_protein.md) for annotated examples.

### Entity schema validation rules
`Validation rules` is an optional schema-level list of Benchling's **advanced validation
rules** — formula-based conditions checked at registration. It is separate from a field's
`Validation` object: a field's `Validation` covers simple single-field checks, while a
`Validation rules` entry can reference several fields and follow links to other entities.

Each rule mirrors the fields of Benchling's "Create rule" dialog:

```yaml
Validation rules:  # Optional. Entity schemas only.
- Name: pH in range                 # Required. Shown in the schema's Validation rules list.
  Description: pH must be within the safe handling range  # Optional. Saved to Benchling.
  Rule definition: AND(this.fields.ph > 6, this.fields.ph < 9)  # Required.
    # A formula that evaluates to TRUE or FALSE. If FALSE, the Error message is shown.
    # Field references use system names, and may traverse links, e.g.
    #   this.fields.freezer.fields.set_temp
  Error message: pH must be between 6 and 9  # Required. Max 250 characters.
- Name: Ultra-frozen samples need a cold freezer
  Rule definition: >-
    IF(this.fields.freeze_type = "ultra frozen",
       this.fields.freezer.fields.set_temp < -80,
       this.fields.freezer.fields.set_temp < -10)
  Error message: Ultra-frozen samples must be stored below -80C
```

The formula grammar (operators, functions such as `AND`/`OR`/`IF`/`ISPRESENT`/`HASSCHEMA`,
`@api_id` object references, list functions) is documented by Benchling in
[Validation rules syntax](https://help.benchling.com/hc/en-us/articles/47935854263181-Validation-rules-syntax).
Kenfigure does not parse or validate the formula — use Benchling's "Check syntax" button.

#### Round-tripping and the `Passthrough` keys

(This sub-section is related to Kenfigure Tool features and thus is not purely tool agnostic
like most of the rest of the standard.)

Benchling stores each rule as a compiled expression, and only the compiled form can be
imported — a bare formula string cannot. So an **export** of a tenant that already has a rule
adds three more keys, which you do not write or edit by hand:

```yaml
- Name: pH in range
  Description: pH must be within the safe handling range
  Rule definition: AND(this.fields.ph > 6, this.fields.ph < 9)
  Error message: pH must be between 6 and 9
  Passthrough: true       # this rule carries its compiled form and is replayed as-is on import
  evaluatorVersion: v1
  condition:              # opaque compiled tree, environment-specific IDs removed
    function: { ... }
```

A rule you **author by hand** has only the first four keys. On the first import the tooling
cannot create it (the compiled form does not exist yet); instead it prints a `Notify` message
asking you to add the rule in the Benchling schema editor's Validation tab. After you do that,
**export the schema again** — the export fills in `Passthrough` / `evaluatorVersion` /
`condition`, and from then on every import re-creates the rule automatically.

To **change** a passthrough rule, delete its `Passthrough`, `evaluatorVersion`, and `condition`
keys (and edit `Rule definition`); it then goes back through the author-once flow. Editing only
`Rule definition` while those keys remain has no effect — the stored `condition` is what gets
imported.

## Fieldset Schemas
Setting some attributes versus leaving them unspecified alters the behavior in significant ways.
See Benchling documentation for now to configure fieldsets.

File: Test Substance.yaml
```yaml
Fieldset_schemas:
- Name: Test Substance  # Name of the fieldset
  Description: A generic fieldset that in intended to be applied batch entities
    that might be used as test samples.
  Entity type: None  # "None" or one of: Custom Entity, Entry, DNA Sequence, DNA Oligo,
    # RNA Oligo, RNA Sequence, AA Sequence, Molecule, Mixture, Protein (Benchling Biologics; see
    # "Benchling Biologics (Protein)" under Entity schemas)
  System name: test_substance
  Prefix: TS
  Constraint: []  # Protein fieldsets may use the special name "Protein structure".
  Category: true  # Always true for now
  Naming options: []
  Name template: []
  Fields: []  # List of fields in the fieldset. May be an empty list or omitted.
```

## Result Schemas
File: LNP_Characterization.yaml
```yaml
Result_schemas:
- Name: LNP Characterization  # Result schema name
  Description: Captures LNP characterization measures after formulation
  System name: lnp_characterization
  Fields:
  - Name: Sample
    Description: The sample entity being characterized
    Tool tip: The sample entity being characterized  # If tool tip and description are the same
      # then it is common to omit the Description. Sometimes the description will have more detail.
    Required: true  # By convention we only include the required attribute when it is true
    Multi-select: false  # Normally if false, the attribute is not shown. Shown here just for
      # documentation purposes.
    System name: sample
    Type: Entity
    Definition: LNP Batch  # The specific entity. Only required for some Type values`
  - Name: LNP
    Description: The LNP concept for the provided LMP Batch provided in the Sample field.
      Caution that snapshot fields fields don't update if the operands changes.
    Tool tip: The LNP concept for the provided LMP Batch provided in the Sample field.
      This is a a computed snapshot field.
    System name: lnp
    Type: Entity
    Snapshot:  # This section is only partially documented and defined in Kenfigure schema.
      # This is still converging and can be quite complicated. The current recommendation is to
      # not worry too much about the formality of computed fields and just document your understanding
      # of how the field is computed. The Kenfigure Tool does have a defined format, but it varies
      # quite a bit depending on the formula.
      Formula: identity_fn
      Arguments: ...
  - Name: EE (%)
    Description: Encapsulation Efficiency percent
    Tool tip: The encapsulation efficiency as a percentage (i.e., 0 to 100) 
    System name: ee_pct
    Type: Decimal
      # The valid types for result fields are
      # Date, Datetime, Decimal, Integer, Long text, Dropdown, Text, Attachment,
      # Entry, Entity, Category, Part, Inventory, JSON, Boolean, Result, Run
    Display precision: 1  # Optional. Only valid if Type is Decimal. Number of decimal places to display (0-15).
    Validation:  # Optional. Only supports Integer or Decimal fields.
      # Only Min value and Max value are supported for result schema fields.
      # One or both of Min value and Max value may be provided.
      Min value: 0  # Value must be greater than or equal to
      Max value: 100  # Value must less than or equal to
```

## Run Schemas
File: Flow Panel Run.yaml
```yaml
Run_schemas:
- Name: Flow Panel Run
  Description: Captures results from a flow cytometry panel run
  System name: flow_panel_run
  # At least one of the following "Notebook preference" flags must be true. Either may be omitted if false.
  Allow creating new runs: true  # Corresponds to "Allow creating new runs from the notebook"
    # in the Benchling UI. 
  Allow inserting runs from inbox: true  # Corresponds to "Allow inserting runs from inbox in the notebook"
    # in the Benchling UI.
  Fields:
  - Name: Sample
    Tool tip: The sample entity associated with this run
    Required: true
    System name: sample
    Type: Entity
    Definition: Cell Line
  - Name: Prior Run
    System name: prior_run
    Type: Run
    Definition: Flow Panel Run
      # The valid types for run schema fields are:
      # Date, Datetime, Decimal, Integer, Long text, Dropdown, Text, Attachment,
      # Entry, Entity, Inventory, JSON, Boolean, Run, Result

  # Input file configurations and Output file configurations are stored as "passthrough" objects.
  # Their full structure is preserved from Benchling and round-tripped faithfully using
  # Kenfigure tooling, but the contents are not individually documented or validated
  # by the Kenfigure schema due to their high complexity and variability.
  Input file configurations:  # Omit if there are no input file configurations
  - Passthrough: true  # The rest of this entry is an opaque passthrough blob
  Output file configurations:  # Omit if there are no output file configurations
  - Passthrough: true  # See Input file configurations note above.

  # Notes on "Connection schema" and "Analysis template" fields in the UI:
  # Even though the settings for the "Connection schema" and "Analysis template" values
  # appear in the edit Run schema UI in Benchling, these attributes are not actually part
  # of the Run schema and not supported by Configuration Migration. Therefore, you will
  # need to manually set these values in the UI.
  # The best practice recommendation is therefore to add a Notify key to guide administrators
  # to do this manually. For example:
  Notify: Manually set the Connection schema to "Benchling FileWatcher"
```

## Study Schemas
File: In Vivo Study.yaml
```yaml
Study_schemas:
- Name: v2_In Vivo Study
  Description: Any sort of in vivo scientific activity
  Prefix: VIVO
  System name: in_vivo_study
  Study type: Custom  # Custom or Process Development. Process Development is available only
    # on tenants with the Bioprocess module. The older CUSTOM is deprecated but still accepted.
  Name template: []
  Entry templates: []  # Applies only to Custom. The UI hides this for Process Development.
  Approval required: True  # Require approval of study design before proceeding to execution.
    # Applies only to Custom. The UI hides this for Process Development.
  # Recipe run name template applies only to Process Development; omit it for Custom. It names
  # the recipe runs created under the study. Changing it does not rename existing recipe runs.
  # Separator requires a Definition (the separator text); the other types take none.
  # Recipe run name template:
  # - Type: Creation date  # One of: Creation date, Separator, Recipe name, Recipe run ID
  # - Type: Separator
  #   Definition: '-'
  # - Type: Recipe name
  # - Type: Separator
  #   Definition: '-'
  # - Type: Recipe run ID
  Fields:
  - Name: Program
    Tool tip: Program study is associated with
    System name: program
    Type: Dropdown
    Definition: Programs
```

## Location Schemas
```yaml
Location_schemas:
  - Name: Freezer
    Prefix: FR
    Description: A generic freezer location. Use this for all freezers and refrigerators.
      By convention, the name should include the temperature of the freezer (e.g., "Arctic -80C")
    System name: freezer
    Icon: fridge  # Name of an existing icon to use
    Fields: []
```

## Container Schemas
```yaml
Container_schemas:
  - Name: Vial
    Prefix: VIAL
    Description: A generic vial container schema. Use this for all vials.
      Optionally, users may set the type of vial.
    System name: vial
    Icon: tube  # Name of an existing icon to use
    Fields:
      - Name: Vial type
        System name: vial_type
        Description: The type of vial (e.g., Eppendorf 1.5 mL, ...)
        Tool tip: Select the vial type if applicable.
        Multi-select: false  # Normally omitted if false
        Type: Dropdown
        Definition: Vial Types  # The name of the dropdown or entity depending on the Type.
        # Omit if the Type does not require a Definition.
```

## Box Schemas
```yaml
Box_schemas:
  - Name: Vial box 9x9
    System name: vial_box_9x9
    Description: A 9x9 box that is restricted to holding vials.
    Prefix: 9x9VBOX  # Note that prefixes may not end with a digit
    Height: 9  # Number of rows
    Width: 9  # Number of columns
    Container schema: Vial  # May be omitted. If present, specifies a container schema that must be used for filled positions.
    Icon: box  # Name of an existing icon to use
    Fields: []
```

## Plate Schemas
```yaml
Plate_schemas:
  - Name: 96 Well Plate
    System name: plate_96_well
    Description: Any sort of 96 well microtiter plate
    Prefix: 96WELL
    Height: 8  # Number of lettered rows
    Width: 12  # Number of columns
    Type: Well plate  # May also be "Matrix plate"
    Container schema: null  # May be omitted if not needed
    Icon: plate  # Name of an existing icon to use
    Fields: []
```

## Feature Flags
The initial version of the feature flags file is typically created from Benchling's feature flag
export using a tool (e.g., Kenfigure Tool, or
[from your AI coding assistant](mcp_feature_flags.html)). Once initialized, it may then be
maintained in Git and updated from each fresh export. The export includes all attributes
including `Description`. You can add `Planned` to a flag to record a value you want Benchling to
set.

File: feature_flags.yaml
```yaml
Feature_flags:  # Top-level key for Feature Flags object
  MOLBIO:  # Second level is a general Benchling-defined category
    MOLBIO_ALIGNMENT_CAPITALIZATION_QUALITY_THRESHOLD:  # A feature flag in the current category
      Current: '20'  # The current value of the feature flag
      Default: '20'  # The Benchling-defined default for this feature
      # The Benchling-provided description for the feature flag
      Description: 'This value configures the Phred score threshold for DNA alignments.
        When users choose to display ''quality base capitalization'' in the visibility
        options dropdown on an alignment, bases at or above this score will be rendered
        in uppercase, and bases below will be rendered in lowercase. '
    MOLBIO_ALIGNMENT_TRIM_STRINGENCY:  # A different feature flag in the current category
      Current: '0.05'  # Numeric values are treated as strings
      Default: '0.05'
      Visibility: CUSTOMER  # Optional: who can see this flag
      Editability: INTERNAL_ADMIN_WITH_APPROVAL  # Optional: who can change it
      Description: This value dictates the strategy for trimming a DNA alignment with
        trace data. The ends of each read are trimmed to exclude bases where the probability
        of an incorrect base call rises above the configured value. (renamed from
        ALIGNMENT_TRIM_STRINGENCY)
    MOLBIO_ENABLE_EXTERNAL_BLAST:
      Current: false  # Many feature flags are Booleans
      Default: false
      Planned: true  # Optional: a value you've asked Benchling to set
      Description: If enabled, users can select a region of a sequence or oligo in
        Benchling and send that sequence to the NCBI BLAST public website. Disabling
        the flag hides this feature and prevents Benchling data from being sent to
        NCBI BLAST. (renamed from MOLBIO_ENABLE_BLAST)
    # Other data types includes strings and lists
```

## Template Collections

File: template_collections.yaml
```yaml
Template_collections:  # Top-level key for Template Collections object
  - Name: Manufacturing Analytics
    Description: Templates for the manufacturing analytics team
    Owner: biotech_r_us  # Organization name (optional if there is only one organization)
```

## Templates
```yaml
Templates:  # Top-level key for Template object
  - Name: qPCR
    Description: Simple generic qPCR assay template
    Collection: Manufacturing Analytics
    Schema: MA Entry  # An entry schema reference
    Fill-in only: false  # Set to true for a non-modifiable fill-in only type of template
    # Template content is not currently defined.
```

## Sub-templates
```yaml
Sub_templates:  # Top-level key for Sub_template object
  - Name: dPCR
    Description: Simple generic dPCR assay sub-template
    Collection: Manufacturing Analytics
    # Sub-template content is not currently defined.
```

## Instrument Gateways

File: Primary_Lab.yaml
```yaml
Instrument_gateways:
- Name: Primary Lab
  Type: S3 Cloud  # Required. One of "S3 Cloud" or "Local Windows".
  Bucket: my-aws-s3-bucket-name  # S3 Cloud only. The AWS S3 bucket name.
  Bucket policy: |  # S3 Cloud only. The JSON bucket policy generated by Benchling
    {                # (Feature Settings > Instrument Gateways > Generate Policy).
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "BenchlingConnect",
          "Effect": "Allow",
          "Principal": {"AWS": "arn:aws:iam::123456789012:role/benchling-connect-role"},
          "Action": ["s3:ListBucket", "s3:GetObject", "s3:PutObject"],
          "Resource": [
            "arn:aws:s3:::my-aws-s3-bucket-name",
            "arn:aws:s3:::my-aws-s3-bucket-name/*"
          ]
        }
      ]
    }
  # For a Local Windows gateway, omit Bucket and Bucket policy.
```

## Connection Schemas

File: Benchling_FileWatcher.yaml
```yaml
Connection_schemas:
- Name: Benchling FileWatcher
  System name: benchling_filewatcher
  Prefix: fwa  # Required
  Integration adapter: Benchling FileWatcher  # Required. The Benchling Connect adapter
    # that parses files for connections using this schema.
  Fields:
  - Name: Default Timezone
    System name: default_timezone
    Required: true
    Type: Text
```

## Connections

File: BD_FACSLyric.yaml
```yaml
Connections:
- Name: BD FACSLyric
  Benchling gateway: Primary Lab  # Required. Name of the instrument gateway.
  Benchling location: Instrument Data  # Required. Benchling folder where files are stored.
  Instrument type: Benchling FileWatcher  # Required. Name of the connection schema.
    # Available instrument types are determined by the type of gateway selected.
  Default timezone: UTC  # Optional. Added to timestamps in an instrument file if they are not already set.
    # Use "UTC" or an IANA region/zone string such as "US/Eastern" or "Europe/London".
    # This is a picklist in Benchling but defined as a plain string in Kenfigure.
  File extensions:  # Optional. List of file extensions to monitor, without a leading dot.
  - csv
  Output directory: \\Lab Data\INST123_BD_FACSLyric\TO_benchling
    # Path to a local directory to monitor and retrieve files coming into Benchling
  Input directory: \\Lab Data\INST123_BD_FACSLyric\FROM_benchling
    # Path to a local directory to send files from Benchling
```

## Metadata
The `Metadata` object is mostly only used by Kenfigure tooling, but you might find
it useful for record keeping as well.

```yaml
Metadata:
  Organization: biotech_r_us  # Organization name
  Description: RNA Therapeutics Bioresearch V3.1 scientific accelerator model
  Model version: 3.1.0  # The version of the data model represented by the Kenfigure files
  Created: '2025-05-09T13:50:59+00:00'  # The datetime when the model was first created
  Modified: '2025-05-09T13:50:59+00:00'  # The datetime when the model was last modified
  Schema version: 0.1.0  # The Kenfigure schema version
```

## Conversion hints
`Conversion_hints` is a global parameters object, similar in spirit to `Metadata`, that lets
Kenfigure Tool adapt its import/export behavior to variations in the underlying Benchling `.dat`
format without requiring changes to the Kenfigure schema itself. It is optional; tools apply
sensible defaults when a hint is absent. Its first use is recording which JSON key a given
Benchling tenant/version uses for a unit type's formula (see Unit dictionary above) — Benchling has
been observed to use both `formula` and `original_formula` for the same concept across
tenants/versions. Future `.dat`-format conditionals are expected to be added here rather than as
new top-level Kenfigure sections.

```yaml
Conversion_hints:
  # Recorded on export, consumed on import, so the Unit dictionary's Formula round-trips using
  # the same key the source tenant/version expects.
  Unit type formula key: original_formula  # 'formula' or 'original_formula'
```
