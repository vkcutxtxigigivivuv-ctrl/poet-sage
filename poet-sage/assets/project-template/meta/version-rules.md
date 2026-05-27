# Version Rules

## File Authority

Execution priority:

```text
00-current-task.md
> 00-active-brief.md
> canon/
> continuity/
> style/
> final/
> episodes/
> drafts/
```

Fact priority:

```text
canon/
> continuity/
> final/
> episodes/
> drafts/
```

`00-current-task.md` controls what to do now. It does not silently override canon.

## Content States

### draft-only
- Temporary text.
- Not fact authority.

### episode-working
- Usable inside the current episode.
- Does not automatically affect other episodes.

### canon-candidate
- May affect long-term continuity.
- Must be registered in `canon/open-questions.md`.

### canon-approved
- User explicitly approved the candidate.
- Not complete until synchronized into the required files.

### canon-confirmed
- Written into canon.
- Required continuity files updated.
- `meta/change-log.md` updated.
- `canon/open-questions.md` candidate marked `promoted`.

### merge-needed
- Two or more candidates, or one candidate and canon, overlap.
- The conflict cannot be solved by choosing only one side.

### merge-plan
- A preserve/override/discard map exists.
- The merged result is written out, but not yet approved.

### merge-approved
- User approved the merge plan.
- Not complete until synchronized into canon, continuity, logs, and open-question statuses.

## Canon Update Transaction

Use this sequence for any canon-level change:

1. Detect whether the new material changes canon.
2. If it changes canon, create or update a candidate in `canon/open-questions.md`.
3. Classify the candidate type and affected files.
4. Check conflicts against canon, continuity, style, final, episodes, and drafts.
5. Ask the user for confirmation before changing canon.
6. If approved, update the target canon file.
7. Update related continuity files if knowledge, object location, emotional state, or unresolved hooks changed.
8. Record the change in `meta/change-log.md`.
9. Record the reason in `meta/decision-log.md` when the rationale affects future writing.
10. Mark the open question as `promoted` and list the files updated.

Do not call the change complete until steps 6-10 are done.

## Canon Merge Transaction

Use this when the user wants one candidate to overwrite another while preserving selected parts, or when a new candidate partially replaces existing canon.

1. Identify all involved items:
   - primary candidate or requested new version
   - older open questions
   - existing canon facts
   - affected continuity, episode, final, and style files
2. Create a conflict group in `canon/open-questions.md`.
3. Set status to `merge-needed`.
4. Build a merge plan with three explicit maps:
   - Preserve map: what survives from the older version.
   - Override map: what the new version replaces.
   - Discard map: what must not survive.
5. Write the resulting merged fact in plain language.
6. Check the merged fact against canon, continuity, style, final, episodes, and drafts.
7. Ask the user to approve the merge plan before editing canon.
8. If approved, update target canon files with the merged fact.
9. Update related continuity files.
10. Mark replaced open questions as `superseded` and link the conflict group.
11. Mark the winning or merged candidate as `merged-promoted`.
12. Record old value, new value, preserved details, discarded details, and affected files in `meta/change-log.md`.
13. Record the reason for the merge in `meta/decision-log.md` when the rationale affects future writing.

Do not use vague language such as "combine both." Always specify what is preserved, overridden, and discarded.

## Changes That Require Confirmation

- New or changed character identity, motive, secret, death, survival, or faction.
- New or changed relationship.
- New or changed world rule, ability mechanism, curse mechanism, death mechanism, or monster rule.
- New or changed key timeline event.
- New or changed key prop location, function, owner, or symbolic meaning.
- Early explanation of an unresolved hook or mystery.
- A change that makes an existing final episode inconsistent with canon.

## Conflict Handling

If current task conflicts with canon:

1. Name the conflict.
2. Explain the affected files.
3. Ask whether to treat the request as:
   - a temporary draft experiment
   - a canon candidate
   - a confirmed canon change
   - a merge request that overrides some facts while preserving others
4. Do not modify canon until the user confirms.

If an open question conflicts with another open question:

1. Create a conflict group in `canon/open-questions.md`.
2. Do not ask only "which one wins" if the user's intent suggests partial preservation.
3. Offer a merge plan with:
   - primary version
   - preserved details
   - overridden details
   - discarded details
   - resulting merged fact
4. Ask the user to approve or revise the merge plan.
5. Promote only after the merge is approved.

If two canon files conflict:

1. Stop before writing long-form output.
2. Report both conflicting facts and file locations.
3. Ask which fact is authoritative, or place the issue in `canon/open-questions.md`.

If final conflicts with canon:

- Canon wins as fact authority.
- Final may need revision, but final does not rewrite canon automatically.

If drafts or discarded material conflicts with canon:

- Ignore it unless the user explicitly asks to revive or compare it.
