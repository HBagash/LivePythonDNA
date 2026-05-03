# Question Bank and Privacy Phase Plan for Claude

This project is currently a single-page `index.html` app. It has:

- A hard-coded `QUESTIONS` array with `mc`, `tf`, and `fill` question types.
- Student name prompt, remembered via `localStorage.studentName`.
- Active class set by the teacher in Firestore at `config/activeClass`.
- Submissions saved locally in `localStorage.quizSubmissions` and to Firestore `quizSubmissions`.
- Admin dashboard opened with Shift + d, e, v and a password.
- Dashboard filters by date/class, topic mastery, question difficulty, CSV export, PDF print export, data manager import/export for submission backups.

The goal is to evolve this into a teacher-friendly question-bank and Do Now creator while tightening student data protection.

## Phase 1: Stabilise the Existing Data Model

Purpose: Make future work safer by documenting and normalising the current shapes before adding authoring tools.

Tasks:

1. Add small helper functions near the current question/submission code:
   - `normalizeQuestion(raw, index)`
   - `validateQuestion(raw)`
   - `getQuestionId(q, index)`
   - `normalizeSubmission(raw)`
2. Keep compatibility with the existing `QUESTIONS` objects:
   - `type`
   - `topic`
   - `text`
   - `options`
   - `answer`
   - `accepted`
   - `display`
   - `placeholder`
3. Introduce optional metadata without breaking old questions:
   - `id`
   - `title`
   - `subtopic`
   - `difficulty`
   - `tags`
   - `createdAt`
   - `updatedAt`
4. Store `questionId` in `perQuestion` submissions as well as the existing `qIndex`.
5. Keep all existing dashboard calculations working with old submissions that only have `qIndex`.

Acceptance checks:

- The current quiz still renders all 10 existing questions.
- Submitting still creates local and Firebase submissions.
- Admin dashboard still shows topic mastery and question difficulty.
- Old backups still import without failing.

## Phase 2: Privacy-First Student Identity

Purpose: Stop storing full names and make `John D.` style display the default everywhere.

Tasks:

1. Replace raw full-name storage with a derived identity object:
   - `studentId`: generated stable local ID, not based on the full name.
   - `firstName`: first name only.
   - `lastInitial`: uppercase single letter if supplied.
   - `displayName`: `First L.` or just `First`.
2. Update name prompt copy:
   - Ask for first name and surname initial, or accept a full name but immediately discard the full surname.
   - Do not keep the full typed value in `localStorage`.
3. Replace `localStorage.studentName` with a privacy-safe key, for example `studentIdentity`.
4. Update submissions:
   - Store `studentId`, `firstName`, `lastInitial`, `displayName`.
   - Stop storing `studentName` for new submissions.
   - Preserve compatibility by deriving display from old `studentName` if present.
5. Update all UI/export/report code to use a single helper:
   - `getStudentDisplayName(submissionOrIdentity)`
6. Update CSV/PDF/JSON exports so they do not expose full surnames.
7. Update deduplication:
   - Prefer `studentId + classCode`.
   - Fall back to normalised display name for old submissions.
8. Update delete/detail lookup functions so they work with `studentId` where available and old `studentName` where not.

Acceptance checks:

- New submissions never include a full surname in localStorage, Firestore, CSV, PDF, or JSON export.
- Existing historical submissions still render.
- Dashboard hide-names toggle still works, but default stored data is already minimised.
- Student report filename uses `displayName` or `studentId`, not a full name.

## Phase 3: Question Bank Storage

Purpose: Move from hard-coded quiz content to a reusable JSON question bank.

Recommended storage:

- Local browser storage key: `questionBank`.
- Firestore collection later: `questionBanks` or `questions`, but start local-first for speed.
- Keep a fallback `DEFAULT_QUESTION_BANK` copied from the current `QUESTIONS`.

Question schema:

```json
{
  "schemaVersion": 1,
  "id": "python-syntax-001",
  "title": "Identify a syntax error",
  "topic": "Syntax Errors",
  "subtopic": "",
  "type": "mc",
  "difficulty": "easy",
  "tags": ["python", "basics"],
  "text": "Which of the following lines contains a <strong>syntax error</strong>?",
  "options": ["<code>print(\"Hi\")</code>", "<code>print(\"Hi\"</code>", "<code>x = int(\"5\")</code>", "<code># A comment</code>"],
  "answer": 1,
  "accepted": [],
  "display": "",
  "placeholder": "",
  "createdAt": "2026-04-29T00:00:00.000Z",
  "updatedAt": "2026-04-29T00:00:00.000Z"
}
```

Tasks:

1. Rename runtime use from direct `QUESTIONS` access to `activeQuestions`.
2. Load questions in this order:
   - current assignment/Do Now if one exists
   - saved question bank selection
   - default built-in bank
3. Add `loadQuestionBank()`, `saveQuestionBank(bank)`, `exportQuestionBank()`, `importQuestionBank(file)`.
4. Validate imports before saving:
   - required: `type`, `topic`, `text`
   - `mc`: `options` must have at least 2 items and `answer` must be a valid index
   - `tf`: `answer` must be boolean
   - `fill`: `accepted` must be a non-empty array and `display` should exist
5. Show readable validation errors, grouped by question number/id.

Acceptance checks:

- Existing quiz works when no saved bank exists.
- Importing valid question JSON updates the bank.
- Invalid question JSON does not overwrite the current bank.
- Exported JSON can be imported again.

## Phase 4: Teacher Question Bank UI

Purpose: Let teachers preview, create, edit, duplicate, delete/archive, import, and export questions inside the admin area.

Tasks:

1. Add a new admin tab or toolbar action: `Question Bank`.
2. Build a bank list with:
   - search by question text/title
   - filter by topic
   - filter by type
   - filter by difficulty
   - filter by tag
3. Add preview panel:
   - render the question using the same visual style as the student quiz
   - show correct answer and accepted answers
4. Add editor modal:
   - common fields: title, topic, subtopic, type, difficulty, tags, text
   - `mc` fields: options and correct option selector
   - `tf` fields: true/false correct answer
   - `fill` fields: accepted answers, display answer, placeholder
5. Add actions:
   - create new
   - save changes
   - duplicate
   - archive/delete
   - import JSON
   - export JSON
6. Avoid editing generated/default questions in place unless they are first copied into the saved bank.

Acceptance checks:

- Teacher can create one question of each supported type.
- Teacher can edit a topic and see topic mastery use that topic after submissions.
- Teacher can preview before publishing.
- Import/export buttons are clearly separate from submission backup import/export.

## Phase 5: Do Now Creator and Class Assignment

Purpose: Let the teacher create a Do Now from the bank and assign it to a class.

Recommended assignment schema:

```json
{
  "schemaVersion": 1,
  "id": "donow-2026-04-29-8YCT2",
  "title": "Python Basics Do Now",
  "classCode": "8YCT2",
  "questionIds": ["python-syntax-001", "python-casting-001"],
  "topicFocus": ["Syntax Errors", "Casting"],
  "status": "published",
  "createdAt": "2026-04-29T00:00:00.000Z",
  "publishedAt": "2026-04-29T00:00:00.000Z"
}
```

Tasks:

1. Add a `Do Now Creator` admin view.
2. Let teacher:
   - set title
   - select class
   - select questions from the bank
   - reorder questions
   - preview as student
   - save draft
   - publish
3. Update active class logic so it can optionally point to an active assignment, not only a class label.
4. Student runtime should load the published Do Now for the active class.
5. Submission should include:
   - `assignmentId`
   - `assignmentTitle`
   - `questionBankVersion` or exported snapshot metadata
6. Store enough question snapshot data in each submission to preserve historical accuracy if the bank changes later:
   - question id
   - topic
   - type
   - stripped question text
   - correct answer display

Acceptance checks:

- Teacher can publish different Do Nows for different classes.
- Student submissions are tagged with the correct class and assignment.
- Dashboard can filter by class and eventually by assignment.
- Changing a question after submissions does not corrupt old reports.

## Phase 6: Dashboard Upgrade for Assignments and Mastery

Purpose: Make the dashboard useful once there are multiple Do Nows and a larger question bank.

Tasks:

1. Add assignment filter next to existing date/class filters.
2. Keep topic mastery aggregated by:
   - selected class
   - selected assignment
   - selected date range
3. Add topic/subtopic support:
   - topic mastery remains primary
   - subtopic can appear in detail views when present
4. Add question bank analytics:
   - hardest questions
   - most-used questions
   - topics with low mastery
5. Update CSV/PDF exports to include:
   - class
   - assignment title
   - topic/subtopic
   - privacy-safe display names only

Acceptance checks:

- Existing overview/detail tabs still work.
- Topic mastery still sorts low-to-high.
- Exports do not leak full names.
- Old submissions without assignment IDs are shown as `Legacy Do Now`.

## Phase 7: Backup, Migration, and Guardrails

Purpose: Protect existing data and make the transition manageable.

Tasks:

1. Add a one-time migration path for old local submissions:
   - derive `displayName` from `studentName`
   - remove or ignore full surname in new exports
   - preserve old data only as needed for backwards compatibility
2. Add backup export types:
   - submission backup
   - question bank export
   - assignment export
3. Label importers clearly so a question bank file cannot be mistaken for a submission backup.
4. Add schema/version fields to exported JSON.
5. Add confirmation before destructive actions.
6. Add basic smoke-test checklist in comments or docs:
   - create/edit question
   - import/export bank
   - publish Do Now
   - submit as student
   - view dashboard
   - export CSV/PDF/JSON

Acceptance checks:

- No existing local data is deleted automatically.
- Backups are readable JSON.
- Wrong JSON file type is rejected with a clear message.
- Teacher can recover by importing a prior backup.

## Phase 8: Teacher UX Polish for Question Authoring and Do Now Creation

Purpose: Make the question bank and Do Now creator easier to understand day-to-day. Phase 7 made the system safer; this phase should make it feel obvious for a teacher who is trying to build a quick starter activity under time pressure.

Main problems to solve:

- Creating a Do Now still feels confusing.
- Creating a new question feels too much like filling in a database form.
- Questions already have stable IDs internally, but the UI does not make those IDs visible enough to help teachers identify or search for questions.
- Finding questions in a larger bank is not easy enough.
- There is too much explanatory text in the Question Bank, Question Editor, and Do Now Creator modals.

Tasks:

1. Surface stable question IDs in the teacher UI:
   - show each question's `id` in the Question Bank list rows
   - show the `id` in the Question Bank preview panel
   - show the `id` in Do Now Creator bank rows and selected-question rows
   - show the `id` in student-preview mode for the teacher only, not on the real student quiz unless there is a clear teacher need
   - keep IDs visually quiet, for example as a small monospace chip
2. Improve search and filtering:
   - make Question Bank search include `id`, `title`, `topic`, `subtopic`, `tags`, and stripped question text
   - make Do Now Creator search include `id`, `title`, `topic`, `subtopic`, `tags`, and stripped question text
   - consider adding quick filter chips or select filters inside Do Now Creator for topic/type/difficulty if it does not make the modal feel heavier
   - when no results match, show a short useful empty state that mentions clearing filters/search
3. Rework the Question Editor so it feels like editing the student question:
   - keep the same underlying fields and validation, but present a live student-style preview beside or above the fields
   - render the prompt, MC options, true/false buttons, or fill input using the same visual language as the student quiz
   - update the preview as the teacher types
   - make the correct answer visible in the teacher preview without making it look like part of the student-facing question
   - show the question ID field as read-only: existing ID when editing, `Auto-generated on save` for new questions
4. Reduce copy and clutter:
   - replace long modal descriptions with short labels, for example:
     - Question Bank: `Find, preview, and manage reusable questions.`
     - Question Editor: `Edit the fields and check the student preview.`
     - Do Now Creator: `Choose questions, preview them, then save or publish.`
   - remove repeated helper text where the control itself is clear
   - keep warnings only where the action is destructive or changes what students see
5. Make Do Now Creator workflow clearer:
   - split the modal visually into three obvious steps: details, choose questions, review/publish
   - rename pane headings if useful:
     - `Question Bank` -> `Available Questions`
     - `This Do Now` -> `Selected Questions`
   - make the selected-question list show order, ID, title/text, topic, type, and remove/reorder controls
   - add a clear selected count near the publish button
   - keep `Preview as student` prominent, because it is the teacher's confidence check
6. Improve question identification in reports/admin views where useful:
   - include question ID in per-question detail tables, CSV export rows, and PDF question difficulty rows if space allows
   - keep the human-readable Q number, but do not rely on it as the identifier
7. Preserve existing data behavior:
   - do not regenerate IDs for existing questions
   - do not change the exported schema except by adding visible/UI usage of existing IDs
   - keep all existing import/export guardrails from Phase 7

Acceptance checks:

- A teacher can find a question by pasting its ID into Question Bank search.
- A teacher can find the same question by ID inside Do Now Creator.
- New-question creation shows a live preview that resembles the student card.
- Editing an existing question shows its stable ID and does not allow accidental ID changes.
- Do Now Creator can be understood without reading a paragraph of instructions.
- Existing question-bank import/export, assignment export/import, student submission, and dashboard views still work.

## Implementation Notes

- Keep changes scoped inside `index.html` until the single-file app becomes too painful. A later refactor can split CSS/JS/data into separate files.
- The current file contains mojibake characters in comments/UI strings from encoding issues. Avoid spreading those strings into new code; use plain ASCII in new additions unless fixing the encoding as its own task.
- Do not rely on array index alone for question analytics once the bank exists. Use stable `questionId`, with `qIndex` only as a legacy fallback.
- Keep Firestore optional. The app already falls back to localStorage, so new question-bank features should work locally first.
- For data protection, treat `displayName` as the maximum student identifier shown or exported: `John D.` not `John Doe`.
