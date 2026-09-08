This document captures the current architecture, the gap in the onboarding process, and the target design for a generic UI-driven index onboarding platform.

I’m turning the onboarding architecture into a concrete internal wiki: scope, current state, generic design, route/API contract, data model, validation rules, and rollout plan.

## Index Onboarding Wiki

This document captures the current architecture, the gap in the onboarding process, and the target design for a generic UI-driven index onboarding platform.

---

## 1. Purpose

The current system expects every new index to be manually coded into the daily index generation pipeline. This is especially visible in:
- `utils.py`
- `dataworks_indices.py`
- `lambda_function.py`

For ICIS, the existing flow depends on hard-coded mappings like:
- `ICIS_NAME_MAP`
- `ICIS_SERIES_LIST`
- `price_type` variants such as High, Mid, and Low

This makes every new index a developer task instead of a configuration task.

The goal is to move from “add code manually” to “configure metadata in a UI and let the system onboard it.”

---

## 2. Current State of the System

### 2.1 Index generation is code-driven

The daily pipeline loads the existing index metadata from the S3 label file and then appends new index definitions as it processes provider-specific logic.

The key behavior is in:
- `lambda_function.py`: sequential provider dispatch
- `utils.py`: code generation and metadata write-back
- `dataworks_indices.py`: ICIS-specific logic

### 2.2 Metadata is centralized into S3 labels

The code writes metadata into:
- `indices_description.csv`
- `dim_indices/indices_new.csv`
- `dim_baselines/baselines.csv`

This is done in `utils.py`.

### 2.3 Cache layer builds Athena tables from those CSVs

The cache layer uses Athena table definitions such as:
- `indices.js`
- `indices-labels.js`
- `indices-labels-region-added.js`

This confirms that the downstream consumption model is already based on metadata + data tables rather than custom code-per-index.

---

## 3. What “High / Mid / Low” Means

In this business domain, High, Mid, and Low are not separate products; they are price variants of the same underlying index family.

Example:

- Base Oil Index – High
- Base Oil Index – Mid
- Base Oil Index – Low

They differ by:
- `price_type`
- same or related external source series
- same source unit and currency
- same business meaning, but different value assumptions

The current code already reflects this in the ICIS mapping logic. The matching is based on:
- `series_code`
- `update_frequency`
- `price_type`
- `currency_code`
- `unit`

This is visible in `dataworks_indices.py`.

So the onboarding model must support a field called:

- `price_type` with allowed values: `High`, `Mid`, `Low`

This should be part of the metadata contract and validation rules.

---

## 4. Core Problem

Today, the onboarding workflow is effectively:

1. Identify a new source index
2. Hard-code its external series ID and name in Python
3. Add provider-specific mapping logic
4. Regenerate the daily pipeline
5. Push updated labels and data to S3
6. Trigger cache refresh

This is fragile and not scalable.

The real issue is not index codes; the index codes are already generated automatically through `get_index_code` in `utils.py`.

The issue is that the “business definition” of the index is embedded in code instead of stored as metadata.

---

## 5. Target Design: Generic Index Onboarding Platform

### 5.1 Principles

The new model should follow these principles:

- Metadata-driven onboarding
- Provider-agnostic configuration
- Validation before publish
- Automatic code assignment
- Auditability and rollback
- Support for High / Mid / Low variants
- Reusable adapters for each source type

### 5.2 System Components

#### A. Index Management UI
A frontend screen or admin console with:
- index name
- source provider
- external series ID
- type: Material / Non-material
- currency
- unit
- frequency
- price type
- region / bucket / subbucket
- status: draft / active / inactive
- effective date

#### B. Index Metadata Store
A database table such as:
- `index_onboarding_config`

Fields should include:
- `id`
- `provider`
- `external_code`
- `external_name`
- `nova_code`
- `display_name`
- `type`
- `category`
- `currency`
- `unit`
- `price_type`
- `frequency`
- `source_table`
- `source_field_date`
- `source_field_value`
- `is_active`
- `created_by`
- `created_at`
- `updated_at`

#### C. Provider Adapters
Each source type should implement a common contract:

- `fetch`
- `normalize`
- `validate`
- `map_to_nova_index`

Examples:
- ICIS adapter
- Eurostat adapter
- OANDA adapter
- Argus adapter
- Custom CSV upload adapter
- API adapter
- S3 file adapter

#### D. Ingestion Orchestrator
A service that:
- loads metadata
- validates source data
- creates index records
- writes to S3
- triggers cache refresh
- logs errors

---

## 6. Proposed Data Model

### 6.1 Index definition

```json
{
  "provider": "ICIS",
  "externalCode": "8004026",
  "externalName": "Base Oils Group II N500 FOB Asia NE Assessment Spot 2-6 Weeks Full Market Range Weekly (Mid) : USD/tonne",
  "displayName": "Base Oils Group II N500 FOB Asia NE Assessment Spot 2-6 Weeks Full Market Range Weekly (Mid)",
  "novaType": "Material",
  "novaCode": "M_500",
  "currency": "USD",
  "unit": "tonne",
  "frequency": "Weekly",
  "priceType": "Mid",
  "region": "GAM",
  "bucket": "base_oil",
  "subbucket": "group-II",
  "isActive": true
}
```

### 6.2 Validation rules

The system must validate uniqueness using:

```text
provider + externalCode + priceType + unit + currency + frequency
```

If a record already exists, the UI should:
- show duplicate match
- block creation
- propose mapping to the existing index instead

### 6.3 Allowed values

#### provider
Examples:
- ICIS
- EUROSTAT
- OANDA
- ARGUS
- CUSTOM_CSV
- API

#### type
- Material
- Non-Material

#### priceType
- High
- Mid
- Low

#### frequency
- Daily
- Weekly
- Monthly
- Quarterly
- Yearly

#### unit
- Tonne
- US gal
- EUR
- USD
- Index
- Percent

---

## 7. Suggested API Design

This is a proposed API layer, not a current implementation.

### 7.1 Create index config

`POST /indices-onboarding`

Request body:
```json
{
  "provider": "ICIS",
  "externalCode": "8004026",
  "externalName": "Base Oils Group II N500 FOB Asia NE Assessment Spot 2-6 Weeks Full Market Range Weekly (Mid) : USD/tonne",
  "displayName": "Base Oils Group II N500 FOB Asia NE Assessment Spot 2-6 Weeks Full Market Range Weekly (Mid)",
  "novaType": "Material",
  "currency": "USD",
  "unit": "tonne",
  "frequency": "Weekly",
  "priceType": "Mid",
  "region": "GAM",
  "bucket": "base_oil",
  "subbucket": "group-II"
}
```

Response:
```json
{
  "id": "idx_123",
  "novaCode": "M_501",
  "status": "draft"
}
```

### 7.2 Preview source data

`POST /indices-onboarding/preview`

Used to:
- fetch data from source
- validate mapping
- show sample rows
- check transformations

### 7.3 Publish / onboard

`POST /indices-onboarding/{id}/publish`

Used to:
- generate code if missing
- write metadata
- generate data file
- trigger pipeline
- update labels

### 7.4 List existing index configs

`GET /indices-onboarding`

### 7.5 Search by provider or name

`GET /indices-onboarding?provider=ICIS&status=active`

---

## 8. Validation Flow

The validation process should happen before index publication.

### Validation checklist

- source code exists
- external series is resolvable
- date column is valid
- value column is numeric
- unit matches expected format
- currency matches configured value
- frequency matches source
- price type is allowed
- no duplicate combination
- code assignment is unique
- region/bucket is valid
- transformation logic is valid

If any fail:
- return validation errors
- block publish
- include sample failed rows

---

## 9. Business Rules

### 9.1 Material vs Non-material
The current system already distinguishes:
- `Material` => `M_`
- `Non-material` => `N_`

This is visible in `README.md` and `utils.py`.

### 9.2 Price variants
A source series can produce multiple variants:
- High
- Mid
- Low

The system should not collapse them into a single row.

### 9.3 Duplicate handling
If the same business index exists with same provider + code + variant:
- do not create another row
- update existing metadata if allowed
- require admin override if historical data exists

---

## 10. Migration Strategy

### Phase 1: Replace hard-coded ICIS mappings
Move current ICIS mapping data from Python constants into a managed configuration table.

This is the easiest first win because the code already understands the pattern.

### Phase 2: Add generic onboarding UI
Use the UI to configure:
- external name
- provider
- series code
- frequency
- price type
- unit and currency

### Phase 3: Add provider adapters
Add common adapters for:
- ICIS
- Eurostat
- Exchange rates
- Argus
- custom CSV

### Phase 4: Add approval and audit
Require:
- preview
- validation
- approver
- publish confirmation
- rollback support

### Phase 5: Add scheduled refresh
Allow:
- daily update
- weekly refresh
- monthly refresh
- manual publish

---

## 11. Example Workflow

1. User opens onboarding screen
2. Selects provider: ICIS
3. Enters external series code: `8004026`
4. Selects `Type`: Material
5. Selects `Price Type`: Mid
6. Chooses `Unit`: tonne
7. Chooses `Currency`: USD
8. Chooses `Frequency`: Weekly
9. Reviews preview data
10. Validates uniqueness
11. Clicks Publish
12. Backend assigns `M_501`
13. Writes metadata to the index config table
14. Writes data to S3
15. Updates labels file
16. Triggers cache-data refresh
17. Athena table reflects the new index

---

## 12. Recommended Governance

The onboarding platform should have:

- admin-only creation rights
- role-based approval
- audit trail of changes
- preview before publish
- “deactivate and reactivate” instead of delete
- rollback if data fails quality checks

---

## 13. Risks and Mitigations

### Risk: duplicate code assignment
Mitigation:
- central code allocator or sequence table
- lock per prefix type

### Risk: inconsistent data across variants
Mitigation:
- enforce uniqueness by provider + series + price type + unit + currency + frequency

### Risk: drift from manual code
Mitigation:
- keep the generic metadata as the source of truth
- reduce direct Python constant changes

### Risk: new provider requires custom logic
Mitigation:
- keep provider adapters isolated and reusable
- define a standard adapter interface

---

## 14. Final Recommendation

The right end state is:

- no manual coding for each new index
- metadata-driven onboarding
- provider adapter framework
- UI-based configuration and validation
- automatic generation of NOVA index code
- support for High / Mid / Low as standard price variants

This is practical with the current architecture because the system already has:
- metadata tables
- S3 label publishing
- Athena cache generation
- trigger flow to refresh tables

The main change is to move the data that is presently hard-coded in `utils.py` into a config database and onboarding workflow.

---

## 15. Short summary

If I had to summarize the solution in one line:

“Turn onboarding from a code change into a metadata configuration + validation + publish workflow, with High/Mid/Low modeled as first-class price variants.”

If you want, I can turn this into:
1. a more formal product spec,
2. a backend API spec,
3. a DB schema design,
4. or a React/admin UI wireframe.