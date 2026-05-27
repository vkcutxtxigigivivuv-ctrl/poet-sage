# Workflow

## Phase 0 - Source Collection
- Gather relevant sources for topic, period, genre, visual language, character behavior, dialogue, and worldbuilding.
- Register each source in `sources/00-source-index.md`.
- Assign reliability and use level.

## Phase 1 - Source Extraction
- Extract facts, motifs, scene seeds, character seeds, and language samples.
- Store them under `sources/extracted-notes/`.
- Do not write extracted material directly into canon.

## Phase 2 - Project Brief
- Define target format, audience, genre, episode count, duration, core hook, tone, and boundaries in `00-active-brief.md`.

## Phase 3 - Current Task
- Define what the assistant should do now in `00-current-task.md`.
- Include required files, output format, prohibitions, and temporary assumptions.

## Phase 4 - Story Development
- Develop premise, conflict, character engine, episode arc, and hooks.
- Any project-level fact created here must enter `canon/open-questions.md` first.

## Phase 5 - Structure
- Build episode outline, scene list, and scene objectives.
- Keep working material in `episodes/`.

## Phase 6 - Screenplay Drafting
- Write filmable scenes with visible action and distinct dialogue.
- Use relevant sources, canon, continuity, and style.
- New facts remain draft-only or canon candidates until confirmed.

## Phase 7 - Revision
- Check conflict, pacing, dialogue, visual clarity, continuity, and canon alignment.
- Record proposed fact changes in `canon/open-questions.md`.

## Phase 8 - Memory Sync
- Promote approved canon candidates.
- Resolve conflicts with preserve/override/discard maps.
- Update canon, continuity, change-log, and decision-log.

## Phase 9 - Final Delivery
- Move confirmed deliverables to `final/`.
- Final does not automatically rewrite canon.

## Fast Path
- If the user explicitly asks for exploratory brainstorming or a rough draft, you may skip formal source collection.
- Mark the output as `draft-only`.
- Do not promote new facts to canon without confirmation.

