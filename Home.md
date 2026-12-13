# FireFlake

FireFlake is a Flutter app for planning a novel with the Snowflake writing method; it is not a Snowflake database app. This roadmap is based on the current code in `src/fireflake`.

## Already in place

- Project creation, listing, opening, deletion, and local JSON storage.
- Project information and global author settings.
- Screens for all nine Snowflake steps.
- Basic character editing and scene creation, editing, deletion, and reordering.
- Responsive layout helpers and a Windows build workflow.

The main gaps are that some writing data is not actually retained, the Step 8 and Step 9 scene lists are separate, save failures can go unnoticed, and the promised final-document export is not implemented.

## Coding-session tasks

### Phase 1. Save the complete Step 3 protagonist worksheet (completed)

1. Extend the project data model and JSON format to represent Step 3's backstory elements, motivations, goal, conflict, epiphany, and final backstory elements.
2. Load those values into the Step 3 form when a project is opened.
3. Save the form back to the selected project, updating its protagonist instead of adding a duplicate character on each save.
4. Update Step 7 to display the saved character worksheet rather than only the limited name/description fields.
5. Add model serialization and form/persistence tests, including loading older project files that do not contain the new fields.

**Done when:** Step 3 survives save, close, and reopen without losing or duplicating data.

### Phase 2. Connect planned scenes to drafted scenes (completed)

**Synchronization decision:** Step 8 scene names are the ordered source of truth and map to Step 9 `Scene.id` values. On opening a legacy project, existing Step 9 scenes are matched by name to plans; unmatched plans become new scenes, and unmatched existing scenes are appended so their names and summaries are not lost. Thereafter, Step 8 reconciles matching names first; a renamed scene in the same position keeps its chapter and summary, while additions, removals, and reordering are reflected in Step 9. Step 9 changes keep the Step 8 names/order in sync. New scenes receive a chapter placeholder and an empty summary for the writer to complete.

1. Decide and document how Step 8's `pendingScenes` become Step 9's `Scene` entries; retain existing scene names and summaries during the transition.
2. Make Step 9 show or create entries from the Step 8 plan so users do not have to enter the same scenes twice.
3. Keep additions, edits, deletions, and reordering synchronized with the selected project and its saved copy.
4. Test the full flow from entering a scene in Step 8 through editing and reopening it in Step 9.

**Done when:** the planned and detailed scene lists stay consistent across saves and reloads.

### Phase 3. Make project storage safe and predictable (completed)

1. Stop relying on title-derived filenames as project identity; handle duplicate titles, filename collisions, and title changes without overwriting or orphaning projects.
2. Validate project creation and renaming, including duplicate titles and invalid word counts.
3. Make JSON writes resilient to interruption and add a format version/migration path for existing project files.
4. Replace silent skipping of malformed project files with a visible, recoverable error path that does not prevent other valid projects from loading.
5. Add storage tests for round trips, migration, collisions, rename, and malformed files.

**Done when:** project files remain recoverable and distinct through normal edits and failures.

### Phase 4. Make saving and recovery clear to the writer (completed)

**Delivered:** writes are serialized without restoring stale state; editing project information preserves writing; all editable writing steps await disk writes and report failures; the UI shows save status and prompts before discarding unsaved edits; scene deletion/reordering is persisted. Regression tests cover disk reload, restored fields, save failures, and the unsaved-navigation prompt.

1. Route save operations through one consistent state/persistence path so every step saves the same current project, characters, and scenes.
2. Await save completion before showing success; show an actionable error if saving fails.
3. Add a visible saving/saved/unsaved state and protect unsaved edits when leaving a project.
4. Choose and implement a recovery policy (for example, save edits automatically or prompt before discarding them) and apply it consistently to all nine steps.
5. Test failures and navigation with unsaved edits.

**Done when:** the UI never reports a successful save before the data is on disk, and writers can recover or keep unsaved work.

### Phase 5. Export the finished outline/manuscript (completed)

**Delivered:** writers can export UTF-8 Markdown from an open project. The export
formats project and author details, Steps 1–9, protagonist and cast information,
and ordered scenes; blank optional fields are omitted and paragraph breaks and
Markdown-sensitive text are preserved. Export saves pending step drafts first,
uses a platform save dialog, and reports cancellation and write failures.

1. Ship UTF-8 Markdown (`.md`) as the first export format; defer PDF and word-processor formats.
2. Generate sections in Snowflake order: project title/subtitle/target word count; author name, bio, and email; Steps 1–6; Step 7's saved protagonist worksheet and cast details; and Step 8/9 scenes in their current order, including chapter and any non-empty narrative summary. Omit blank optional fields and sections.
3. Keep document generation as a pure formatter over the selected saved project and current author settings, preserving paragraph breaks and escaping Markdown-sensitive text where needed.
4. Add an Export action for an open project, use a platform file-save dialog (for example, `file_selector`) to choose the `.md` destination, and report write/cancel outcomes clearly.
5. Test exact section ordering, empty fields, Unicode and Markdown special characters, multiline paragraphs, scene order, and file-save errors.
6. Update the README with the supported Markdown contents and export workflow.

**Done when:** a writer can export a complete, correctly ordered project without copying text manually.

### Phase 6. Finish the project-management and writing UX

1. Add clear loading, empty, and error states to the project list and project-opening flow.
2. Make project selection stable when the list refreshes or changes.
3. Review all nine steps for clear labels, consistent terminology, validation, and navigation; correct visible typos and inconsistent language.
4. Check keyboard use, small-window layouts, and accessible labels/controls on the supported desktop target.
5. Add widget tests for the most important create, open, edit, and delete flows.

**Done when:** common writing tasks work clearly with mouse and keyboard and do not depend on unexplained state or silent failures.

### Phase 7. Establish regression checks and release documentation

1. Add automated tests for the project model, storage, state management, and critical writing flows.
2. Run formatting, analysis, tests, and a Windows build; resolve issues introduced by the completed work.
3. Update CI to run checks on pushes and pull requests as well as manual runs.
4. Update the README with current setup, supported platforms, local data location/backup guidance, and export limitations.

**Done when:** contributors can verify changes automatically and users can understand how to install, use, export, and back up their work.