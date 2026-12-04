# ADR 0006: Norm information is aggregated into one embedded Specification entity per material/surface

Status: accepted (amended for Release 3.0, see "Amendment")

## Context and Problem Statement

VDA 231-300 describes a regulation reference (for a material or a surface) as a set of
individual, flat JT attributes: regulation type (MAT_02/SUR_02), regulation number
(MAT_03/SUR_03), legal authority (MAT_04/SUR_04), issue date (MAT_05/SUR_05),
short name (MAT_06/SUR_06), features according to the regulation (MAT_07/SUR_07)
and further applicable regulations (MAT_11/SUR_11).

In the source systems these values are not stored field by field: the CAD material list
(and the surface database) keep the regulation as a **combined string** in a single column,
e.g. `DIN EN 10263-4` or `OEMSPEC 4104.00`. The issue date and legal authority are usually
not present in these lists at all.

The question arose how this normative information should be represented in the generic
schema v3.0.0: as flat attributes mirroring the JT fields, or aggregated into a dedicated
structure, and where the parsing/derivation of the combined string should happen.

## Decision Drivers

- One material or surface can reference several regulations (a basic standard plus further
  applicable ones, MAT_11/SUR_11), so the model must support multiplicity.
- The regulation reference must stay machine-readable and queryable (type, number, subnumber),
  not a free-text blob, so downstream systems can resolve and validate it.
- The mapping from a combined source string to the individual fields must be reproducible and
  documented (see parsing rules), not implicit.
- Mandatory VDA 231-300 fields (_04 authority, _05 issue date) must have a defined target.
- Definitions should not be duplicated; the same pattern must work for materials and surfaces.

## Considered Options

1. Keep the flat JT attributes one-to-one as individual fields on the referencing entity.
2. Store the regulation reference as a single free-text string (as in the source list).
3. Aggregate all regulation fields into one embedded `Specification` entity and reference it
   from the referencing entities (list of specifications), populated via defined parsing rules.

## Decision Outcome

Chosen option: "Aggregate the norm information into one embedded `Specification` entity per
material/surface", because it is the only option that keeps the reference machine-readable,
supports several regulations per material/surface, and reuses one consistent structure for
both materials and surfaces.

The target schema baseline is the generic schema v3.0.0. The embedded entity
`Specification` comprises the attributes:

| Attribute | Required | Note |
|---|---|---|
| `Authority` | no | legal authority (_04), see below |
| `Type` | yes | regulation type |
| `Number` | yes | regulation number |
| `SubNumber` | no | part / execution / issue status |
| `IssueDate` | yes | issue date |
| `Title` | no | title of the norm itself |
| `FeatureText` | no | features as text |
| `FeatureList` | no | features as list |
| `CharacteristicRequirements` | no | list of `InformationPoint` (see ADR 0007) |
| `DOI` | no | |
| `ReferencedSpecifications` | no | self-reference (see ADR 0005) |

`Specification` is embedded wherever a norm reference is needed, e.g.
`EngineeringMaterial.Specifications`, `ComponentMaster.Specifications` and
`MaterialSource.Specification`.

The norm information is aggregated as follows:

| VDA 231-300 | Target |
|---|---|
| MAT_02/SUR_02 (regulation type) | `Specification.Type` |
| MAT_03/SUR_03 (regulation number) | `Specification.Number` (+ `SubNumber`) |
| MAT_04/SUR_04 (legal authority) | `Specification.Authority` (optional; see below) |
| MAT_05/SUR_05 (issue date) | `Specification.IssueDate` |
| MAT_06/SUR_06 (short name) | `EngineeringMaterial.MaterialClass` (see ADR 0008); `Specification.Title` holds the title of the norm itself, not the material short name |
| MAT_07/SUR_07 (features) | `Specification.FeatureText` / `FeatureList`; quantitative or qualitative characteristics are read out to `Specification.CharacteristicRequirements` (see ADR 0007) |
| MAT_11/SUR_11 (further regulations) | `Specification.ReferencedSpecifications` |

The MAT_01/SUR_01 internal identifier is not part of the `Specification`; it is held as a
typed identifier (`MaterialSpecificationIdentifier` / `SurfaceSpecificationIdentifier`,
see ADR 0009), together with norm-defined identifiers such as the steel material number.

The split of the combined source string into `Type` / `Number` / `SubNumber` follows the
documented parsing rules (longest-known-prefix match; `.` = internal execution/issue status,
`-` = part of a DIN/EN standard). The issue date (_05) maps directly to the mandatory
`Specification.IssueDate` field.

The legal authority (_04) is stored as an **optional** attribute `Specification.Authority`
(type `string`, not listed in `required`):

- **Precedence rule:** If a value is present, `Specification.Authority` is authoritative (leading).
- **Fallback:** If the field is empty, the authority MAY be derived from `Specification.Type`
  via a maintained lookup table (e.g. `DIN` -> DIN e.V., `DIN EN` -> DIN e.V./CEN, `ISO` -> ISO).
  A derived value is not written back as if it had been provided by the source.

The pattern shall be applied consistently: any regulation-like reference (material or surface)
is aggregated into `Specification`, and a material/surface that cites several regulations is
represented by one primary `Specification` plus entries in `ReferencedSpecifications`.

## Consequences

- Good, because the regulation reference stays machine-readable and validatable
  (type/number/subnumber/issue date/authority), enabling downstream resolution and completeness checks.
- Good, because several applicable regulations per material/surface are supported through
  one reusable structure shared by materials and surfaces.
- Good, because the derivation from the combined source string is reproducible and documented,
  and all mandatory VDA 231-300 fields have a defined target.
- Good, because the payload is self-contained for the legal authority: consumers do not need
  a shared lookup table when the value is provided, and ambiguous regulation types
  (e.g. `DIN EN`) can be stated explicitly.
- Good, because ADR 0006, the norm-string parsing rules
  (`LEGAL_AUTHORITY -> Specification.Authority`) and the reference implementation describe
  the same output contract for the legal authority.
- Neutral, because `Specification.Authority` is partly derivable from `Type` and therefore
  partly redundant; the precedence rule resolves conflicts.
- Neutral, because a parsing/derivation step is still required at import time; unknown prefixes
  must be caught and reported rather than silently mapped, and the authority lookup must be
  maintained for the fallback case.

## Amendment (Release 3.0)

**Original decision:** The legal authority (_04) was not stored as a separate field but
derived from the regulation type via a maintained lookup table.

**Change:** `Authority` is added as an optional attribute of `Specification`. An explicitly
stored value is authoritative; the lookup derivation remains an optional fallback for empty fields.

**Reason:** The review of PR #41 revealed inconsistent output contracts between this ADR,
the norm-string parsing rules and the schema. In addition, the derivation is not unambiguous
for all regulation types (e.g. `DIN EN` -> DIN e.V./CEN), so a pure derivation is not lossless.
An explicit field keeps the exchange payload self-contained.

**Affected artifacts:** ERM Release 3.0 (done), JSON schema `Specification`,
`docs/Parsing-Regeln_Norm-Strings.md` (mapping remains valid), reference implementation and examples.

## More Information

Related: ADR 0005 (self-reference for `ReferencedSpecifications`), ADR 0007 (read-out of
characteristics into `CharacteristicRequirements`), ADR 0008 (short name to `MaterialClass`),
ADR 0009 (typed identifiers, no duplication), the norm-string parsing rules
(`Parsing-Regeln_Norm-Strings.md`) and PR #41.
