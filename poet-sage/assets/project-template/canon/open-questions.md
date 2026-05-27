# Open Questions

## Purpose
- Store unresolved or candidate facts that may affect canon.
- Do not use anything in this file as confirmed truth.
- Promote a candidate into canon only after explicit user confirmation.

## Status Lifecycle

```text
new
> in-review
> approved
> promoted
```

Alternative end states:

```text
rejected / deferred / superseded
```

Conflict resolution states:

```text
merge-needed
> merge-plan
> merge-approved
> merged-promoted
```

## Required Candidate Fields

Every canon candidate should have:

- ID: `OQ-YYYYMMDD-001`
- Type: character / relationship / timeline / location / world-rule / mechanism / prop / hook / tone / other
- Proposed fact
- Source: user request / draft / episode / final / assistant proposal
- Why it matters
- Affected files
- Conflict check
- Conflict group, if it conflicts with another open question or canon fact
- Merge intent, if the user wants to override one candidate while preserving parts of another
- User decision needed
- Status

## Canon Candidate Registry

| ID | Type | Proposed fact | Source | Affected files | Conflict group | Merge intent | Decision needed | Status |
|---|---|---|---|---|---|---|---|---|
| OQ-YYYYMMDD-001 |  |  |  |  |  |  |  | new |

## Candidate Detail Template

### OQ-YYYYMMDD-001 - Short title

#### Type
- 

#### Proposed fact
- 

#### Source
- 

#### Why it matters
- 

#### Affected files
- 

#### Conflict check
- Canon conflicts:
- Continuity conflicts:
- Style conflicts:
- Episode/final conflicts:
- Open question conflicts:

#### Conflict group
- Group ID:
- Conflicts with:
- Relationship: replaces / partially-replaces / contradicts / depends-on / duplicates / refines

#### Merge intent
- Use this candidate as primary:
- Override from:
- Preserve from older version:
- Discard from older version:
- Needs rewrite in affected files:

#### User decision needed
- 

#### If approved, update
- `canon/...`
- `continuity/...`
- `meta/change-log.md`
- `meta/decision-log.md` if rationale matters

#### Status
- new / in-review / approved / promoted / rejected / deferred / superseded / merge-needed / merge-plan / merge-approved / merged-promoted

#### Decision notes
- 

## Conflict Group Template

Use this when two or more candidates, or one candidate and existing canon, overlap.

### CG-YYYYMMDD-001 - Short title

#### Conflict members
| Item | Source | Summary | Status |
|---|---|---|---|
| OQ-YYYYMMDD-001 | open-question |  |  |
| OQ-YYYYMMDD-002 | open-question |  |  |
| canon/... | canon |  | confirmed |

#### User instruction
- Example: Use OQ-002 to overwrite OQ-001, but preserve OQ-001's visual rule and emotional motivation.

#### Primary version
- 

#### Preserve map
| Preserve from | Field/detail to keep | Target file/section | Reason |
|---|---|---|---|
| OQ-YYYYMMDD-001 |  |  |  |

#### Override map
| Override target | New value from | Target file/section | Notes |
|---|---|---|---|
| OQ-YYYYMMDD-001 | OQ-YYYYMMDD-002 |  |  |

#### Discard map
| Discard from | Detail to discard | Reason |
|---|---|---|
|  |  |  |

#### Resulting merged fact
- 

#### Files to update
- `canon/...`
- `continuity/...`
- `episodes/...` if working files must be reconciled
- `final/...` if confirmed deliverables become inconsistent
- `meta/change-log.md`
- `meta/decision-log.md` if rationale matters

#### Status
- merge-needed / merge-plan / merge-approved / merged-promoted

## Promotion Rules

- `approved` means the user has confirmed the candidate.
- `promoted` means all required files have been updated.
- Do not remove promoted items immediately; mark them promoted and link the target canon files.
- If a candidate replaces old canon, record both old value and new value in `../meta/change-log.md`.
- If a candidate is rejected, mark it rejected and do not reuse it unless the user explicitly revives it.
- If a candidate partially replaces another candidate or canon fact, create a conflict group and merge plan before promotion.
- Do not collapse two conflicting candidates into one canon fact without a preserve/override/discard map.
