# Lab 7 – Testing, Debugging and Code Review with Claude Code

**Course:** Claude Code for Developers  
**Project:** Visit Summary Service  
**Language:** Python  
**Framework:** FastAPI  
**Database:** SQLite  
**Testing:** pytest and FastAPI TestClient  
**Estimated duration:** 60–75 minutes  
**Level:** Fundamental to Intermediate

---

## 1. Lab overview

In this lab, you will continue working on the **Visit Summary Service** developed in Lab 4. The development team has reported that the API fails for certain input conditions. You will use Claude Code in VS Code to reproduce the problem, analyze test failures, identify root causes, improve test coverage, review code quality and prepare Git delivery notes.

You will follow a disciplined engineering workflow:

1. Inspect the existing project and its tests.
2. Introduce a controlled regression so a test fails.
3. Run the test and inspect the failure output.
4. Ask Claude Code to diagnose the root cause before changing code.
5. Fix the defect and verify the correction.
6. Generate tests for CRUD operations, invalid inputs and edge cases.
7. Perform a code review and prepare a Git commit message and pull request description.

> **Important:** Use synthetic data only. Do not enter real patient information, protected health information (PHI), production credentials or confidential iPatientCare data into prompts, test fixtures, logs or source files. Do not log consultation transcripts or full request bodies.

### Learning objectives

By the end of this lab, you should be able to:

- Reproduce a backend defect using a failing automated test.
- Read pytest assertion output and Python tracebacks.
- Use Claude Code to investigate likely root causes without immediately changing files.
- Generate meaningful unit and API tests for positive, negative and boundary scenarios.
- Keep tests isolated from the developer's normal SQLite database.
- Review code for correctness, maintainability, security and separation of concerns.
- Use Git to inspect changes and prepare a commit message and pull request description.

---

## 2. Scenario and application under test

The Visit Summary Service stores structured draft notes created from synthetic consultation information. The API accepts data from a client and supports creating, listing, retrieving, updating and deleting visit-summary records. It does not diagnose patients or make clinical decisions.

### API contract from the previous backend lab

| Method | Endpoint | Expected success status | Purpose |
|---|---|---:|---|
| `POST` | `/api/visits` | `201 Created` | Create a visit-summary draft |
| `GET` | `/api/visits` | `200 OK` | List visit summaries |
| `GET` | `/api/visits/{visit_id}` | `200 OK` | Retrieve a record |
| `PUT` | `/api/visits/{visit_id}` | `200 OK` | Update a record |
| `DELETE` | `/api/visits/{visit_id}` | `204 No Content` | Delete a record |
| `GET` | `/health` | `200 OK` | Check service availability |

The validation contract established in the previous lab includes:

- `patient_reference` is required and uses a synthetic identifier such as `DEMO-001`.
- Required text fields must not be blank or whitespace-only.
- Text fields have reasonable maximum lengths.
- `status` is restricted to `draft` or `accepted`.
- A record that does not exist returns `404 Not Found`.
- Invalid request data returns `422 Unprocessable Entity`.
- Unexpected server errors must not expose stack traces, SQL statements, local file paths, credentials or transcript content to API clients.

If the implementation in your repository uses slightly different field names, first ask Claude Code to inspect the actual API contract. Keep the existing contract stable during this lab unless a change is explicitly approved.

### Example synthetic request

```json
{
  "patient_reference": "DEMO-001",
  "consultation_transcript": "Synthetic demo transcript: The demo patient reports fever and cough for three days.",
  "chief_complaint": "Fever and cough",
  "symptoms": "Fever, cough and mild fatigue",
  "assessment": "Demo assessment entered for training purposes",
  "plan": "Demo plan entered for training purposes",
  "status": "draft"
}
```

---

## 3. Prerequisites and environment check

You should already have the Visit Summary Service project from Lab 4, including:

- FastAPI application and CRUD endpoints.
- Controller, service, Pydantic model and repository layers.
- SQLite persistence.
- Centralized validation and exception handling.
- Environment-based configuration.
- Initial pytest tests.

Open the existing `visit-summary-api` folder in VS Code. Do not create a new project for this lab.

### Step 1 – Open the project in VS Code

From PowerShell:

```powershell
cd path\to\visit-summary-api
code .
```

Replace `path\to\visit-summary-api` with the actual location of the project. If the `code` command is unavailable, open VS Code and select **File → Open Folder**.

### Step 2 – Activate the Python virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If the virtual environment does not exist, create it and install the project dependencies:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Command explanation:**

- `py -3 -m venv .venv` creates a project-local Python virtual environment.
- `Activate.ps1` activates that environment in the current PowerShell session.
- `pip install -r requirements.txt` installs the packages recorded by Lab 4, including FastAPI, Uvicorn, pytest and httpx.

### Step 3 – Verify Python, pytest and Claude Code

```powershell
python --version
python -m pytest --version
claude --version
```

The standalone `claude` command is optional when you use the authenticated Claude Code VS Code extension. Open the Claude Code panel and confirm that it is working in the `visit-summary-api` workspace.

### Step 4 – Check the existing project and Git state

```powershell
Get-ChildItem
python -m pytest -q
 git status --short
```

`Get-ChildItem` lists the project files. `python -m pytest -q` runs the current test suite in quiet mode. `git status --short` shows modified, staged and untracked files.

If the test suite is already failing, record the baseline failures before continuing. Do not assume that a failure introduced in this lab caused an existing failure.

### Checkpoint 1

Confirm that:

- The correct `visit-summary-api` folder is open in VS Code.
- The virtual environment is active.
- The existing test suite runs and its baseline result is recorded.
- Claude Code can inspect the current workspace.
- No real patient data or secrets are present in the project.

---

## 4. Ask Claude Code to understand the existing tests

**Suggested time: 5–8 minutes**

Before changing anything, ask Claude Code to map the current test coverage to the API contract.

### Prompt 1 – Analyze the existing test suite

```text
Act as a senior Python test engineer.

Inspect the Visit Summary Service project and its existing pytest tests.

Explain:
1. Where the tests are located.
2. Which tests exercise the API through FastAPI TestClient.
3. Which tests exercise service or repository behavior directly.
4. How the test database is configured.
5. Whether tests use an isolated temporary SQLite database.
6. Which API contract scenarios are not yet tested.

Map the existing tests to these operations:
- Create a visit summary
- List visit summaries
- Retrieve a visit summary by ID
- Update a visit summary
- Delete a visit summary
- Validate request fields
- Handle unknown IDs
- Handle unexpected errors

Do not modify any files. Show a concise test coverage matrix and
reference the relevant test files and functions.
```

### What to review

Check whether the tests:

- Assert status codes as well as response content.
- Verify the generated record ID and timestamps where applicable.
- Use a temporary database rather than the normal local database.
- Avoid depending on the order in which tests execute.
- Avoid real patient information and sensitive data in test output.

**Why this matters:** Claude Code should inspect the real repository before proposing tests. This prevents it from creating duplicate tests or making assumptions about fixture names and project structure.

---

## 5. Introduce a deliberately failing test

**Suggested time: 8–10 minutes**

In this exercise, you will create a test that captures a valid input condition. Then you will introduce a temporary regression in the application so that the test fails. This gives you a reproducible issue to investigate.

### Step 1 – Add a test for a valid synthetic patient reference

The API contract permits an identifier such as `DEMO-001`. Ask Claude Code to add a focused test using the project's existing fixture and test conventions.

**Prompt 2 – Add a focused regression test**

```text
Inspect the existing tests and add one API regression test named
`test_create_visit_accepts_demo_reference` for creating a visit summary
with the valid synthetic patient reference DEMO-001.

Test requirements:
- Reuse the existing FastAPI TestClient fixture and test database fixture.
- Submit a valid synthetic visit-summary payload.
- Assert that POST /api/visits returns 201.
- Assert that the response contains patient_reference = DEMO-001.
- Assert that the response contains a generated record ID.
- Do not use real patient data.
- Do not duplicate an existing test.

Do not change application code. Show the test you added and explain
what behavior it protects.
```

Review the new test. Confirm that the fixture is using a temporary SQLite database.

### Step 2 – Run the new test before introducing the bug

Use the actual test file and test function name generated in your project. For example:

```powershell
python -m pytest -v tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

**Command explanation:**

- `python -m pytest` starts pytest using the active Python environment.
- `-v` displays each selected test name and result.
- `tests/test_visits.py` selects the test file. Adjust the path if your project uses a different name.
- `-k demo_reference` selects tests whose names contain the expression `demo_reference`.

The new test should pass before the deliberate regression is added.

### Step 3 – Ask Claude Code to introduce a controlled regression

For training purposes only, make the valid `DEMO-001` reference fail model validation. Keep the test expectation unchanged.

**Prompt 3 – Introduce a temporary validation bug**

```text
For this debugging exercise, introduce one controlled temporary bug.

Change only the patient_reference validation so that the valid value
DEMO-001 is incorrectly rejected. Keep the documented API contract
and the regression test unchanged.

Do not modify the test. Do not modify any unrelated validation rules.
Show the exact file and line you changed, explain the temporary bug,
and do not make any other changes.
```

Review the diff and confirm that only the intended validation logic changed. If Claude Code changes other files, revert those unrelated changes before proceeding.

### Step 4 – Run the test and capture the failure

```powershell
python -m pytest -v tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

Expected observation: the test fails because the API returns a validation response such as `422` instead of the expected `201`.

The exact message depends on the Pydantic validator and the implementation in your repository.

### Checkpoint 2

You should now have:

- A regression test that passed before the bug was introduced.
- One intentional application-code regression.
- A repeatable failing test that exposes the regression.

Do not leave the deliberate bug in the final project.

---

## 6. Debug the failure with Claude Code

**Suggested time: 10–12 minutes**

The goal is to diagnose the failure before asking Claude Code to modify code. Do not simply prompt, “Fix the bug.”

### Step 1 – Inspect the pytest output

Run pytest with a detailed traceback:

```powershell
python -m pytest -vv --tb=long tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

**Command explanation:**

- `-vv` displays detailed test names and output.
- `--tb=long` displays a longer traceback for the failure.
- The selected test path and `-k` expression narrow the output to the relevant regression test.

For a shorter traceback, use:

```powershell
python -m pytest -v --tb=short tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

Look for:

- The test function that failed.
- The assertion that failed.
- The expected status code and the actual status code.
- The response body returned by the API.
- The file and line referenced in the traceback.

A pytest assertion failure is not necessarily an unhandled application exception. Use the traceback and assertion output to identify where the observed behavior differs from the expected behavior.

### Step 2 – Ask Claude Code to analyze the failure

Paste the relevant pytest output into Claude Code, or ask it to inspect the most recent test result.

**Prompt 4 – Root-cause analysis (diagnose only)**

```text
The Visit Summary API regression test is failing.

Analyze the failing test output and inspect the relevant application code.

Identify:
1. The failing test and assertion.
2. The expected response and the actual response.
3. The file and function responsible for the behavior.
4. The execution path from the API controller to the Pydantic model.
5. The exact validation rule causing the valid DEMO-001 value to be rejected.
6. The smallest safe correction.

Separate facts visible in the test output from your hypotheses.
Do not modify any files yet. Explain the root cause first.
```

### Step 3 – Review the diagnosis

Check whether Claude Code has correctly identified:

- The API request reaches the expected endpoint.
- The request is rejected during Pydantic/model validation.
- The valid identifier `DEMO-001` is being rejected by the temporary rule.
- The defect is in validation logic, not in SQLite or the repository.

Ask Claude Code to explain the validation expression or validator in plain language if needed.

### Step 4 – Approve and apply the fix

After reviewing the root-cause explanation, use this prompt:

```text
Implement the approved fix for the patient_reference validation bug.

Requirements:
- Restore acceptance of the valid synthetic reference DEMO-001.
- Preserve rejection of malformed identifiers.
- Do not weaken unrelated validation rules.
- Do not change the API endpoint contract.
- Add or retain regression coverage for both valid and invalid references.

Show the diff and explain why the fix resolves the failure.
Do not remove or weaken the regression test.
```

### Step 5 – Re-run the regression test

```powershell
python -m pytest -v tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

Expected result: the regression test passes again.

### Optional – Inspect application logs during a live API failure

Start the API in a separate terminal:

```powershell
python -m uvicorn app.main:app --reload
```

This runs the local FastAPI application with automatic reload when source files change. Observe the terminal while making a request through Swagger UI at `http://127.0.0.1:8000/docs`.

Do not add transcript text, patient references, full request bodies or credentials to logs. For an unexpected `500` response, inspect server-side diagnostics locally while ensuring the API response does not expose internal details.

### Checkpoint 3

Confirm that the valid-reference test passes after the fix and malformed references remain rejected. Keep the failing-test output or a short root-cause note for the final review.

---

## 7. Generate additional unit and API tests

**Suggested time: 12–15 minutes**

Now ask Claude Code to expand test coverage across the API contract. The purpose is not simply to maximize the test count; each test should protect an observable behavior or business rule.

### Step 1 – Request a test plan

**Prompt 5 – Create a test coverage plan**

```text
Inspect the current Visit Summary API implementation and tests.

Create a test plan covering:
- Controller/API behavior using FastAPI TestClient
- Service behavior and business rules
- Repository behavior where direct tests are appropriate
- Pydantic validation
- Error handling

For each proposed test, include:
1. Test name
2. Scenario
3. Input or setup
4. Expected status/result
5. Layer being tested

Prioritize missing CRUD, invalid-input, boundary and not-found cases.
Do not modify files yet. Do not propose tests that duplicate existing coverage.
```

### Step 2 – Generate or update pytest tests

**Prompt 6 – Add meaningful edge-case tests**

```text
Generate or update pytest tests for the Visit Summary Service
using the test plan we reviewed.

Use the existing test structure and fixtures. Cover the following
scenarios where they are not already tested:

CRUD behavior:
1. Create a valid visit-summary draft and verify its ID and fields.
2. List records and verify a created record is present.
3. Retrieve an existing record by ID.
4. Update an existing record and verify the changed fields.
5. Delete an existing record and verify it is no longer available.

Validation and edge cases:
6. Reject a request with a missing required field.
7. Reject a blank or whitespace-only required field.
8. Reject a malformed patient_reference.
9. Accept the valid synthetic reference DEMO-001.
10. Reject an unsupported status value.
11. Reject text that exceeds the configured maximum length.
12. Return 404 when retrieving an unknown ID.
13. Return 404 when updating an unknown ID.
14. Return 404 when deleting an unknown ID.
15. Verify that an invalid request returns a safe validation response.

Test-quality requirements:
- Use pytest and FastAPI TestClient.
- Use a temporary SQLite database for tests.
- Do not access the developer's normal local database.
- Keep tests independent and repeatable.
- Use only synthetic DEMO references and content.
- Assert status codes and important response fields.
- Use pytest parametrization for similar validation cases where it
  improves readability.
- Do not delete, skip or weaken a test merely to make the suite pass.

After implementation, list the tests added or updated and explain
which requirement each test verifies. Do not change application
behavior unless a test reveals a confirmed defect; report such a
defect separately before fixing it.
```

### Step 3 – Execute the full test suite

```powershell
python -m pytest -v
```

This runs all tests and displays each test result.

For a concise summary:

```powershell
python -m pytest -q
```

To stop after the first failure:

```powershell
python -m pytest -x -v
```

To rerun only the tests that failed in the previous run:

```powershell
python -m pytest --lf -v
```

**Command explanation:**

- `-x` stops at the first failure, which can make an initial debugging pass quicker.
- `--lf` runs the last-failed tests recorded by pytest.
- `-v` provides readable test-level output.

### Step 4 – Ask Claude Code to analyze any remaining failures

```text
The full pytest suite has completed.

Inspect the test output and classify each failure as one of:
- Application defect
- Incorrect test expectation
- Test fixture or database-isolation problem
- Environment or dependency problem

For each failure, identify the relevant test, assertion, source file
and likely root cause. Recommend the smallest safe next step.

Do not modify files yet. Do not remove, skip or weaken failing tests.
```

Resolve confirmed defects only after reviewing the diagnosis. Rerun the full suite after every approved fix.

### Step 5 – Verify test isolation

Ask Claude Code to inspect the test fixtures:

```text
Review the pytest fixtures and database setup.

Verify that:
- Tests use a temporary SQLite database or an isolated test database.
- Test data is cleaned up or isolated between tests.
- Tests do not depend on execution order.
- Tests do not modify the normal local visits.db file.
- No real patient data, credentials or transcript content is logged.

Report any problem and propose a minimal correction.
Do not modify files until I approve the changes.
```

### Checkpoint 4

The test suite should pass. Confirm that the deliberate regression is fixed and that the expanded tests cover successful CRUD operations, invalid input, edge conditions and unknown IDs.

---

## 8. Review code quality and maintainability

**Suggested time: 8–10 minutes**

A passing test suite does not guarantee that the implementation is easy to maintain or secure. Use Claude Code as a reviewer, then inspect the actual code changes yourself.

### Step 1 – Request a read-only code review

**Prompt 7 – Review the backend code**

```text
Act as a senior Python backend engineer conducting a code review
of the Visit Summary Service.

Review the changed files and related code for:

1. Correctness and consistency of API behavior.
2. Separation of controller, service, model and repository responsibilities.
3. Input validation and boundary conditions.
4. Exception handling and HTTP status codes.
5. SQLite parameterized queries and connection cleanup.
6. Configuration management and test isolation.
7. Readability, naming, type hints and useful docstrings.
8. Duplicate logic and unnecessary complexity.
9. Sensitive information in logs or error responses.
10. Test quality, independence and meaningful assertions.

Return findings grouped as Critical, High, Medium and Low.
For each finding, include:
- File and function or relevant code location
- What the issue is
- Why it matters
- A recommended correction

Do not modify files. Do not report stylistic preferences as defects.
```

### Step 2 – Review the findings with Claude Code

Discuss findings one at a time. Ask Claude Code to show the relevant code and explain the impact. Approve only the corrections that are justified and within the lab scope.

### Step 3 – Apply approved improvements

```text
Implement only the code-review findings that I approved.

Keep the existing API contract unchanged.
Preserve all existing tests and add coverage for any changed behavior.
Do not introduce unrelated refactoring.

After implementation:
1. Show the files changed.
2. Explain each approved correction.
3. Run the full pytest suite.
4. Report the test results.
```

### Step 4 – Inspect the final code changes

```powershell
git diff --check
git diff --stat
git diff
```

**Command explanation:**

- `git diff --check` checks for whitespace errors and conflict markers.
- `git diff --stat` gives a summary of changed files and line counts.
- `git diff` displays the actual unstaged source changes for review.

If your changes are already staged, use `git diff --cached` to inspect the staged changes.

### Checkpoint 5

Confirm that the approved review findings are resolved, the API contract remains stable, and the full pytest suite still passes.

---

## 9. Generate Git commit messages and pull request descriptions

**Suggested time: 5–8 minutes**

The final step is to prepare the change for team review. Claude Code can summarize the changes, but the developer must verify that the summary matches the actual Git diff.

### Step 1 – Check the working tree

```powershell
git status --short
git diff --stat
```

Review the output. Confirm that no `.venv`, SQLite database, `.env` file, cache directory, credential or unrelated file is included.

If Git has not yet been initialized for this project, initialize it only after confirming that the `.gitignore` excludes local databases, virtual environments and secrets:

```powershell
git init
```

### Step 2 – Ask Claude Code to draft a commit message

**Prompt 8 – Generate a commit message**

```text
Inspect the current Git diff and prepare a concise Git commit message.

The work in this lab includes regression testing, fixing the
patient_reference validation defect, adding API edge-case tests,
and approved code-quality improvements.

Use this format:
<type>: <short summary>

Choose an appropriate type such as test, fix or refactor.
Do not claim changes that are not present in the diff.
Show the proposed message only. Do not run git commit.
```

Example format (use only if it accurately describes your changes):

```text
test: expand visit summary API regression and edge-case coverage
```

### Step 3 – Generate a pull request description

**Prompt 9 – Draft the PR summary**

```text
Based only on the current Git diff and test results, draft a
pull request description for the Visit Summary Service.

Use these sections:

## Summary
Explain the purpose of the change in 2–4 bullets.

## Changes Made
List the important code and test changes.

## Defect Addressed
Explain the patient_reference validation regression and its fix.

## Tests Performed
List the actual pytest commands run and their observed results.
Do not invent test counts or claim tests passed unless the output
confirms it.

## Review Notes
Mention relevant code-quality or security considerations.

## Risks / Follow-up
List any remaining known limitations or follow-up work.

Keep the description concise and suitable for a team pull request.
Do not include synthetic consultation text or sensitive information.
Do not create a pull request or push any code.
```

### Step 4 – Create a Git branch and commit (instructor-guided)

If your project is already under Git version control, create a feature branch:

```powershell
git switch -c lab-7/testing-debugging-code-review
```

Stage only the intended application and test changes. For example:

```powershell
git add app tests README.md
git status --short
```

Review the staged files. Then commit using the approved message:

```powershell
git commit -m "test: expand visit summary API regression and edge-case coverage"
```

**Command explanation:**

- `git switch -c` creates and switches to a new working branch.
- `git add` stages the selected files for the next commit.
- `git status --short` lets you inspect exactly what is staged and what remains unstaged.
- `git commit -m` creates a local commit with the supplied message.

The sample commit message is illustrative. Use the message that accurately reflects your final diff. Do not push to a shared remote or create a pull request unless the instructor or repository owner has authorized it.

---

## 10. Final verification

Run the full test suite one last time:

```powershell
python -m pytest -v
```

Check Git status:

```powershell
git status --short
git log -1 --oneline
```

The first command shows any remaining working-tree changes. The second displays the latest commit in one-line format.

### Final acceptance checklist

- [ ] Existing Visit Summary API project was reused.
- [ ] Baseline test result was recorded.
- [ ] A focused regression test was added for valid `DEMO-001` input.
- [ ] A temporary validation regression was introduced and reproduced.
- [ ] Pytest failure output and traceback were inspected.
- [ ] Claude Code provided a root-cause explanation before editing.
- [ ] The validation defect was fixed without weakening the test.
- [ ] Tests cover CRUD success paths and invalid/edge-case inputs.
- [ ] Tests use an isolated temporary SQLite database.
- [ ] Code review findings were inspected and approved selectively.
- [ ] `git diff --check` completed without whitespace errors.
- [ ] A commit message and PR description were generated from the actual diff.
- [ ] The full test suite passes after the final changes.
- [ ] No real patient data, credentials, local database or virtual environment was committed.

---

## 11. Expected deliverables

At the end of this lab, participants should have:

1. A reproducible regression test for the Visit Summary API.
2. A short root-cause analysis describing the defect and its correction.
3. Expanded pytest coverage for CRUD, validation, not-found and edge cases.
4. A passing test-suite result after the final fix.
5. A Claude Code code-review report with reviewed findings.
6. A Git commit message based on the actual change set.
7. A pull request description with summary, changes, tests and follow-up notes.

---

## 12. Instructor discussion questions

1. Why should a developer reproduce a defect with a test before modifying application code?
2. What is the difference between an assertion failure and an unhandled exception traceback?
3. Why should Claude Code explain the root cause before being asked to fix a bug?
4. What is the difference between an API test using TestClient and a unit test of a service method?
5. Why should tests use a temporary database instead of the developer's normal SQLite database?
6. Can all code-review findings be treated as defects? Why should developers prioritize findings?
7. Why must the Git commit message and PR description be checked against the actual diff and test output?

---

## 13. Troubleshooting

### `ModuleNotFoundError` when running pytest

Activate the virtual environment and reinstall the project dependencies:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### Pytest reports that no tests were found

Check the test file path and naming. By default, pytest discovers files named `test_*.py` or `*_test.py`. Run:

```powershell
python -m pytest --collect-only -q
```

This lists the tests pytest can discover without executing them.

### The API returns `422` for a valid test payload

Inspect the response body and the Pydantic model validators. Compare the submitted JSON field names and values with the current request model and the documented API contract.

### Tests interfere with one another

Review the fixtures and database dependency override. Each test should use an isolated database or a clean transaction strategy. Do not solve test interference by depending on test execution order.

### SQLite database is locked

Stop any running server or process that may be using the same local database. Confirm that tests use a separate temporary database and that repository connections are closed appropriately.

### Test output does not show enough detail

Run a focused test with a long traceback:

```powershell
python -m pytest -vv --tb=long tests/test_visits.py -k test_create_visit_accepts_demo_reference
```

Adjust the test path and keyword to match your project.

---

## 14. Key takeaways

Claude Code can help developers reproduce defects, interpret test output, identify root causes, generate additional tests and review code. It should not replace engineering judgment. Developers must inspect the test setup, understand the diagnosis, approve changes, run the full suite and verify the Git diff before committing.

**Connection to the next exercise:** The Visit Summary Service backend and its test suite are now ready for integration with the React review screen. The API contract, validation rules and test coverage should remain stable as the frontend is connected.
