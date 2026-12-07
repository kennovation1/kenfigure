---
title: Benchling Biologics (Protein) in Kenfigure
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com)

# Benchling Biologics (Protein)

This page extends the [Kenfigure documentation](./annotated.md) for tenants with Benchling
Biologics. Read the Entity schemas and Fieldset Schemas sections there first; only the
Biologics-specific keys are explained here. Available from schema version 1.23.0.

Biologics configuration has three layers, and Benchling needs them created in this order:

1. **Protein component schemas**: AA Sequence or Custom Entity schemas, each with a
   `Protein component type`.
2. **The Protein fieldset**: `Entity type: Protein`. Every Protein entity schema implements it.
3. **Protein entity schemas**: `Entity type: Protein`, one per protein format.

## Protein component schemas

A protein component schema is an ordinary entity schema with a `Protein component type`:

| Protein component type | Entity type |
|---|---|
| AA Chain | AA Sequence |
| AA Domain | AA Sequence |
| AA Sub-element | AA Sequence |
| Variable Pair | Custom Entity |
| Antigen | Custom Entity |

When you create a component schema in the Benchling UI, Benchling adds the fields that the
component type needs. Keep them in the YAML as Benchling exports them.

File: Biologics_AA_Domain.yaml

```yaml
Entity_schemas:
- Name: Biologics AA Domain
  Description: Antibody domains, as amino acid sequences
  Entity type: AA Sequence
  Protein component type: AA Domain  # One of the component types in the table above
  Prefix: AAD
  System name: biologics_aa_domain
  Containable type: None
  Name template: []
  Constraint:
  - Domain type
  - Amino acids (ignore case)
  Naming options:
  - DELETE_NAMES
  Icon: protein
  Fields:
  - Name: Domain type
    Required: true
    System name: domain_type
    Type: Dropdown
    Definition: Domain type  # One of the dropdowns that Benchling creates (see Dropdowns below)
  - Name: Target
    Multi-select: true
    System name: target
    Type: Entity
    Definition: 'Protein component: Antigen'  # Links to every schema whose component type is Antigen
  - Name: Sub-elements
    Multi-select: true
    System name: sub_elements
    Type: AA part  # Links an AA sequence to the AA sequences of its parts
    Definition: 'Protein component: AA Sub-element'
  # ... CDR1, CDR2, CDR3, V gene, J gene and the other fields Benchling adds
```

A field `Definition` of the form `Protein component: <component type>` links to every schema of
that component type, rather than to one named schema. Use it with `Type: Entity` or `Type: AA part`.
Quote the value, since it contains a colon.

## The Protein fieldset

File: Biologics_Protein.yaml

```yaml
Fieldset_schemas:
- Name: Biologics Protein
  Entity type: Protein
  Prefix: PROT  # Every Protein schema uses the fieldset's prefix
  System name: biologics_protein
  Constraint:
  - Protein structure  # A protein is unique by the combination of all its chains and domains
  Naming options:  # Every Protein schema uses the fieldset's naming options
  - REPLACE_NAMES_FROM_PARTS
  Name template:
  - Type: Field
    Definition: Protein name
  Category: true
  Fields:  # Fields every Protein schema inherits
  - Name: CoA
    System name: coa
    Type: Attachment
  - Name: Notes
    System name: notes
    Type: Long text
  - Name: Protein name
    System name: protein_name
    Type: Text
```

## Protein entity schemas

A Protein schema registers proteins of one format. `Protein format` names the format and the
component schema that each of its chains and domains is registered with.

File: Biologics_Protein_-_IgG.yaml

```yaml
Entity_schemas:
- Name: Biologics Protein - IgG
  Entity type: Protein
  Prefix: PROT  # Same as the fieldset
  System name: biologics_protein_igg
  Containable type: None
  Name template:  # Same as the fieldset
  - Type: Field
    Definition: Protein name
  Constraint: []  # The fieldset holds the Protein structure constraint
  Naming options:  # Same as the fieldset
  - REPLACE_NAMES_FROM_PARTS
  Icon: antibody
  Fieldsets:
  - Biologics Protein
  Protein format:
    Built-in format: IgGmono  # Benchling's ID for a built-in format, without its "builtinabfmt_" prefix
    Chains:  # One item per chain of the format
    - Label: Heavy
      Schema: Biologics AA Chain  # An AA Chain component schema. Use Fieldset instead of Schema
                                  # to allow any schema that implements a fieldset.
    - Label: Light
      Schema: Biologics AA Chain
    Domains:  # One item per domain of the format, in the format's order
    - Domain type: VH
      Schema: Biologics AA Domain
    - Domain type: CH1
      Specificity: (Heavy)  # Benchling's position and chain qualifier. Omitted when Benchling omits it.
      Schema: Biologics AA Domain
    - Domain type: ELEMENT  # N-terminal, mid-chain and C-terminal elements
      Specificity: A(Heavy)
      Schema: Biologics AA Domain
    # ... one item for each remaining domain
  Fields:
  # Fields inherited from the fieldset come first, in the fieldset's order, with no tooltips.
  - Name: CoA
    System name: coa
    Type: Attachment
  - Name: Notes
    System name: notes
    Type: Long text
  - Name: Protein name
    System name: protein_name
    Type: Text
  # Benchling generates a computed field for the format, each chain, each domain, and the targets.
  - Name: Format
    System name: format
    Type: Text
    Computed:
      Formula: antibody_format
  - Name: Heavy
    System name: heavy
    Type: Entity
    Definition: Biologics AA Chain
    Computed:
      Formula: antibody_chain
      Chain: Heavy  # Matches a Chains Label in Protein format
      Schema: Biologics AA Chain
  - Name: CH1(Heavy)
    System name: ch1heavy
    Type: Entity
    Definition: Biologics AA Domain
    Computed:
      Formula: antibody_domain
      Schema: Biologics AA Domain
      Domain type: CH1  # Matches a Domains item in Protein format
      Specificity: (Heavy)
  - Name: Target
    Multi-select: true
    System name: target
    Type: Entity
    Definition: 'Protein component: Antigen'
    Computed:
      Formula: protein_targets
  # ... one computed field for each remaining chain and domain
```

| Formula | Keys | Generated for |
|---|---|---|
| `antibody_format` | none | The format name |
| `antibody_chain` | `Chain`, `Schema` (or `Fieldset`) | Each chain |
| `antibody_domain` | `Domain type`, `Specificity` (optional), `Schema` (or `Fieldset`) | Each domain |
| `protein_targets` | none | The targets of all components |

## Importing with Configuration Migration

- **The fieldset must exist before the first Protein schema.** When the destination has no
  Protein fieldset yet, import twice: on the first pass skip the Protein schemas, so the
  component schemas and the fieldset are created; then import the same file again for the
  Protein schemas. Once the fieldset exists, one pass is enough.
- **Inherited fields must match the fieldset exactly**: in the fieldset's order and without
  tooltips (fieldset fields have none). Otherwise Configuration Migration refuses to create the
  Protein schema with "failed to satisfy its fieldsets". Benchling's UI may let you edit these
  fields after creation, but an export of such a schema will not import to a tenant where the
  schema is new.
- **Name template timing.** Benchling's training advises adding the fieldset's name template
  only after the first Protein schema exists. If an import that creates the first Protein schema
  fails, try it with the fieldset's name template removed and `DELETE_NAMES`, then add the name
  template in a later import.

## Dropdowns

Enabling Biologics creates five dropdowns: Chain type, Domain type, Light chain type,
Sub-element type and Species. Bring them into your Kenfigure files like any other dropdown.

- Only Species may be renamed. The other four must keep Benchling's names.
- Benchling adds options to these dropdowns over time, and a tenant enabled later may have more.
  Configuration Migration refuses a component schema whose dropdown in the import file lacks any
  of the destination tenant's options. Take these dropdowns from the destination tenant, not
  from the tenant where the configuration was designed.
