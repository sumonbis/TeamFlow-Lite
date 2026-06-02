# TeamFlow Lite Tutorial Prompts

## Prompt 1 — Codebase Exploration

Explore this TeamFlow Lite Flask project.

Do not modify code yet.

Return:
1. main files and their roles
2. how a new task is created
3. where tasks are stored
4. how tasks are displayed
5. what validation already exists
6. likely files to modify for task completion, priority, and validation improvements

---

## Prompt 2 — Task Completion Design

Design the smallest change to add task completion to TeamFlow Lite.

Do not implement yet.

Return:
1. database/schema change
2. route change
3. template change
4. CSS change
5. tests or manual checks needed
6. possible regression risks

---

## Prompt 3 — Task Completion Implementation

Implement task completion in the smallest safe way.

Requirements:
- add a completed/done field for each task
- show completed tasks differently in the UI
- add a button or form action to mark a task as completed
- keep existing task creation behavior working
- avoid unrelated changes

After editing, summarize exactly which files changed.

---

## Prompt 4 — Task Priority Planning

Plan the smallest change to add priority to TeamFlow Lite.

Requirements:
- priorities are Low, Medium, and High
- new tasks can be created with a priority
- existing tasks should still display safely
- priority should be visible in the task list

Do not implement yet.

Return:
1. files to modify
2. data model change
3. form/template change
4. test/manual check plan

---

## Prompt 5 — Task Priority Implementation

Implement task priority in TeamFlow Lite.

Requirements:
- add priority choices: Low, Medium, High
- store priority with each task
- display priority in the task list
- use Medium as the default if appropriate
- validate that only allowed priority values are accepted
- avoid unrelated refactoring

After implementation, list changed files and how to manually test the feature.

---

## Prompt 6 — Test Planning

Plan a concise test list for TeamFlow Lite.

Do not write tests yet.

Cover:
1. task creation (normal, empty, duplicate-looking)
2. task completion (toggle on and off)
3. task priority (each level, invalid value)

Return one short test name per behavior.

---

## Prompt 7 — Generate Pytest Tests

Generate pytest tests for TeamFlow Lite.

Use Flask's test_client. Cover only the behavior we built — not the framework, not third-party libraries.

Test list:

1. Task creation
   - a normal task appears on the homepage after creation
   - an empty title is rejected with a flash error
   - a duplicate-looking title is rejected after normalization

2. Task completion
   - first POST to /toggle/<id> marks the task complete
   - second POST to /toggle/<id> returns it to incomplete

3. Task priority
   - a task created with priority=High shows the High badge
   - a task created with priority="Critical" is rejected or normalized
     (do not silently store "Critical")

Constraints:
- one test per behavior, named after what it verifies
- a fresh temporary database per test
- no fixtures beyond what pytest provides
- no tests against framework code

After generating, return:
- the file path of the test file
- the command to run the tests
- which test, if any, currently fails

---

## Prompt 8 — Structured Debugging

A pytest test is failing.

Failing test name:
<paste test name>

Assertion error:
<paste the AssertionError or traceback>

Debug systematically. Return:
1. one-sentence root cause hypothesis
2. exact file and line(s) responsible
3. smallest possible fix — show the diff, not a rewrite
4. why this fix passes the failing test without breaking the others
5. the exact command to verify, for example pytest -v

Do not refactor unrelated code.
Do not add new tests.
Do not add logging "just to debug".
Do not propose dependency upgrades.

---

## Prompt 9 — Maintenance Code Review

Review the TeamFlow Lite changes since the baseline.

Files to consider: app.py, templates/index.html, static/styles.css, and the test file.

For each comment, return in this exact format:
- File and line range
- One-sentence problem statement
- One-sentence suggested change
- Severity: blocker / important / nit

Focus areas:
- task completion (toggle correctness, persistence, idempotency)
- priority handling (validation, default value, NULL safety for old rows)
- title validation (normalization, error messaging)
- database migrations (ALTER TABLE defaults, backwards compatibility)
- template logic (no dead branches, no duplicated conditionals)

Hard limits:
- do not rewrite code
- do not propose broad redesigns or new features
- maximum 10 comments
- no style nitpicks (formatting, type hints) unless they hide a bug

---

## Prompt 10 — Safe Refactoring

Pick ONE refactor from the code review marked "important" or "nit".

Quote the original comment first, then apply the refactor.

Constraints:
- preserve current behavior — all existing tests must still pass
- one refactor only
- under 20 lines changed
- no new features, no broad cleanup
- keep the Flask app beginner-friendly

Return:
1. the chosen comment, quoted verbatim
2. why this refactor is safe — what does NOT change
3. the diff
4. the exact command to verify, for example pytest -v
5. a one-sentence summary of the maintainability improvement

---

## Prompt 11 — Approve Refactor

Apply the approved refactor only.

Restrictions:
- preserve current behavior
- do not add or modify features
- avoid broad cleanup

After editing, summarize:
1. files changed
2. why the refactor is safe
3. how to verify behavior did not change
