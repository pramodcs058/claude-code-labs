# Lab 1 – Getting Started and Codebase Exploration with Claude Code (Python)

**Course:** Claude Code for Developers – iPatientCare  
**Duration:** 30–45 minutes  
**Level:** Fundamental to Intermediate  
**IDE:** Visual Studio Code  
**Demo project:** Visit Summary Starter  
**Technology:** Python 3.10+ (Python standard library only; no third-party packages required)

---

## 1. Lab overview

In this lab, you will configure Claude Code in Visual Studio Code and use it as an agentic coding assistant to create and understand a small Python application. You will then ask Claude Code to add a feature, diagnose and fix a deliberately introduced bug, run tests, and generate project documentation.

The demo uses a small **Visit Summary** application inspired by the training scenario. It contains only synthetic demonstration data. It does not connect to an electronic health record, call a real AI summarization service, or make clinical decisions.

### Business scenario

iPatientCare wants a starter application that allows a developer to explore synthetic consultation records and generate a structured draft visit summary for clinician review. The first version will expose a few REST-style HTTP endpoints. In later labs, the application can be extended with a richer backend, a React review screen, additional tests and secure development practices.

### Learning objectives

By the end of this lab, you will be able to:

1. Install and open the Claude Code extension in VS Code.
2. Configure Python in VS Code and open a project workspace.
3. Ask Claude Code to explain an unfamiliar codebase without modifying it.
4. Create a small Python project from a natural-language requirement.
5. Ask Claude Code to implement a focused feature and review the resulting diff.
6. Reproduce, investigate and fix a simple bug.
7. Run the Python application and its tests from the VS Code terminal.
8. Generate and review `README.md` and API documentation.

### Time plan

| Activity | Target time |
|---|---:|
| Set up Claude Code and Python in VS Code | 5–7 min |
| Create the Visit Summary Starter project | 8–10 min |
| Explore and explain the codebase | 4–5 min |
| Add a feature | 5–7 min |
| Introduce, diagnose and fix a bug | 5–7 min |
| Generate documentation and verify | 4–6 min |
| **Total** | **31–42 min** |

The instructor can shorten the project creation step by preparing the starter project in advance. Participants should still run the prompts and inspect the generated files.

---

## 2. Prerequisites and preparation

### Participant prerequisites

- Basic familiarity with programming concepts and at least one programming language.
- Basic familiarity with Visual Studio Code.
- A working internet connection.
- Access to an eligible Claude plan or an organization-approved Claude provider.
- Python 3.10 or later installed locally.

### Required software

| Software | Purpose | Validation |
|---|---|---|
| Visual Studio Code | IDE | `code --version` (optional) |
| Claude Code extension | AI coding agent | Claude Code panel visible in VS Code |
| Python 3.10+ | Run the demo application and tests | `python --version` or `py --version` on Windows |
| Python extension for VS Code | Python interpreter selection and editor support | Python extension published by Microsoft is installed |
| Git (recommended) | Track and inspect changes | `git --version` |

> **Note:** This lab uses only Python standard-library modules. No `pip install` command is required. A virtual environment is recommended to keep the project isolated, even though the lab has no third-party dependencies.

### Healthcare data safety

Use only the synthetic names and sample content in this lab. Do not paste real patient information, protected health information (PHI), credentials, access tokens, production logs or proprietary records into Claude Code. Work only in the training project folder and review file changes and terminal commands before approving them.

---

## 3. Set up Claude Code and Python in Visual Studio Code

### Part A – Set up Claude Code

#### Step 1 – Open Visual Studio Code

1. Launch Visual Studio Code.
2. Confirm that VS Code is version **1.94.0 or later**.
3. Make sure you can access the Extensions view.

#### Step 2 – Install the Claude Code extension

1. Open the **Extensions** view:
   - Windows/Linux: `Ctrl + Shift + X`
   - macOS: `Cmd + Shift + X`
2. Search for **Claude Code**.
3. Select the extension published by **Anthropic**.
4. Select **Install**.
5. Reload VS Code if prompted.

You can also open the extension from the [Visual Studio Marketplace – Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code).

#### Step 3 – Open the Claude Code panel

Use either method:

- Select the Claude Code icon (orange starburst) in the VS Code editor title bar; or
- Open the Command Palette (`Ctrl + Shift + P` on Windows/Linux or `Cmd + Shift + P` on macOS), search for **Claude Code**, and choose the command to open the panel.

For a guided first-time tour, run **Claude Code: Open Walkthrough** from the Command Palette.

#### Step 4 – Sign in

1. In the Claude Code panel, select the sign-in option provided by your organization:
   - **Claude.ai subscription** for an eligible paid Claude plan; or
   - **Anthropic Console** if your organization uses Console/API billing; or
   - An approved third-party provider or organization gateway, if configured by your administrator.
2. Complete authentication in the browser.
3. Return to VS Code and confirm that the chat panel is ready for a prompt.

A Claude Console account uses API-based billing. Confirm the organization's access and usage policy before using it. Do not create or paste API keys into source files.

#### Step 5 – Confirm workspace trust and edit review

1. Open only a project folder that you trust and are authorized to modify.
2. If VS Code asks whether you trust the authors of the files in the folder, make the decision according to your organization's policy. Claude Code is not available in VS Code Restricted Mode.
3. Review the current Claude Code edit/approval mode. For an instructor-led demonstration, use a mode that lets you inspect proposed edits before accepting them, where available. Some current versions may start in Auto mode; check the mode selector and extension settings.
4. Do not approve a terminal command unless you understand what it will do.

**Claude Code setup checkpoint:** The Claude Code panel is open, you are signed in, and the VS Code workspace is trusted.

### Part B – Set up Python in VS Code

#### Step 6 – Verify Python installation

Open **Terminal → New Terminal** in VS Code.

**Windows PowerShell:**

```powershell
py --version
```

You can also try:

```powershell
python --version
```

**macOS/Linux:**

```bash
python3 --version
```

Confirm that the installed version is Python 3.10 or later. If Python is not installed, install a supported Python 3 release from the [official Python downloads page](https://www.python.org/downloads/) and reopen VS Code.

#### Step 7 – Install the Python extension

1. Open the Extensions view (`Ctrl + Shift + X` on Windows/Linux).
2. Search for **Python**.
3. Install the extension published by **Microsoft**.
4. Optionally install **Pylance** for Python language support and IntelliSense.
5. Open the Command Palette and run **Python: Select Interpreter**.
6. Select the Python 3.10+ interpreter installed on your machine. You can select the project virtual environment after creating it in the next section.

**Python setup checkpoint:** The terminal can run Python, and VS Code recognizes a Python interpreter.

### Optional – Install the Claude Code CLI

The Claude Code VS Code extension includes its own Claude Code runtime for the editor panel. **You do not need the standalone CLI to complete this lab.** Install the CLI only if you also want to launch Claude Code from PowerShell or another terminal.

**Windows PowerShell:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**macOS, Linux or WSL:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new terminal and validate:

```bash
claude --version
```

If PowerShell reports that `claude` is not recognized, reopen the terminal first. If the command is still unavailable, check the installer directory and PATH using Anthropic's [installation and troubleshooting guide](https://code.claude.com/docs/en/setup). This CLI check is optional; the VS Code extension can still be used without it.

---

## 4. Create the Visit Summary Starter project

### Step 1 – Create and open a project folder

Create a folder named `visit-summary-starter` in your training workspace.

**Windows PowerShell:**

```powershell
mkdir visit-summary-starter
cd visit-summary-starter
code .
```

**macOS/Linux:**

```bash
mkdir visit-summary-starter
cd visit-summary-starter
code .
```

If the `code` command is not available, open VS Code manually and select **File → Open Folder**, then choose `visit-summary-starter`.

### Step 2 – Create a virtual environment

A virtual environment isolates the Python interpreter and packages for the project. This lab uses no external packages, but creating the environment is a useful development practice.

**Windows PowerShell:**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation for the current session, run the following and then activate the environment again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

When activated, the terminal prompt usually shows `(.venv)`. In VS Code, run **Python: Select Interpreter** and select the interpreter inside the project's `.venv` folder.

### Step 3 – Ask Claude Code to create the application

Open the Claude Code panel and submit the following prompt. It describes the project structure, behavior and constraints so that Claude Code creates a focused Python starter project rather than an over-engineered application.

**Prompt 1 – Create the project**

```text
Act as a senior Python developer. Create a small project named
Visit Summary Starter in the currently opened folder.

Business context:
This is a training prototype for reviewing synthetic consultation
records. It must not use real patient data, external AI services,
production systems or a database.

Technical constraints:
- Use Python 3.10 or later.
- Use only Python standard-library modules; do not add third-party
  packages or create a requirements.txt with dependencies.
- Use unittest for automated tests.
- Use http.server and ThreadingHTTPServer for a lightweight HTTP API.
- Keep the implementation small and suitable for a 30–45 minute demo.

Create this structure:

visit-summary-starter/
  app/
    __init__.py
    server.py
    visit_service.py
  tests/
    test_visit_service.py

Application requirements:
1. Start an HTTP server on 127.0.0.1, port 3000.
2. GET /health returns JSON: {"status": "ok"}.
3. GET /api/visits returns a list of two synthetic visits.
4. GET /api/visits/{id} returns one visit or a 404 JSON response.
5. POST /api/visits/{id}/summary returns a structured draft summary
   for an existing visit or a 404 JSON response.
6. A draft summary contains visitId, patientLabel, chiefComplaint,
   symptoms, assessment, plan and status="DRAFT".
7. Store the sample visits in memory in app/visit_service.py. Use
   numeric IDs 1001 and 1002, labels such as Demo Patient A and
   Demo Patient B, fictional consultation details, and a status field.
   Set the first visit status to READY and the second to REVIEWED.
   Each visit should include chiefComplaint, symptoms, assessment
   and plan.
8. Correctly handle unknown routes and invalid visit IDs with JSON
   error responses.
9. Keep HTTP routing in app/server.py and business logic in
   app/visit_service.py.
10. Export service functions so they can be tested independently.
11. Convert a URL ID (which arrives as a string) to an integer before
    comparing it with the numeric IDs stored in the sample data.
12. Add tests for listing visits, finding a visit by integer ID,
    finding a visit by a string ID such as "1001" received from an
    HTTP route, returning no result for an unknown ID, and creating
    a structured draft summary.
13. Include tests for the JSON response fields and case-insensitive
    visit status filtering only after that feature is requested later.
14. Do not log consultation text or summary content.
15. Do not add authentication, a database, a frontend or any real
    clinical decision-making logic in this lab.

Before finishing:
- Show me the planned files and a short implementation plan.
- Create the files after presenting the plan.
- Run python -m unittest discover -s tests -v and fix any test failures.
- Explain how to start the server and test each endpoint.
- Do not overwrite unrelated files in the workspace.
```

### Step 4 – Review the files created by Claude Code

Use the VS Code Explorer to inspect the generated files. Ask Claude Code to explain important design decisions before moving on.

**Prompt 2 – Explain the generated project**

```text
Explain the Python project you just created as if you are onboarding
another developer.

Cover:
1. The purpose of each folder and file.
2. The application entry point and why it can be run with
   python -m app.server.
3. How an HTTP request reaches the service layer.
4. How the sample visit data is stored and retrieved.
5. How the draft summary is constructed.
6. How unittest validates the service functions.
7. How to activate the virtual environment, run the application
   and execute the tests.

Trace the execution flow for:
POST /api/visits/1001/summary

Do not modify any files. Refer to the actual code in this workspace.
```

**What to point out as the instructor**

- `app/server.py` is the HTTP entry point. It receives requests, identifies the route and returns JSON responses.
- `app/visit_service.py` contains the sample data and business operations. Keeping this separate makes the service easier to test.
- `tests/test_visit_service.py` checks service behavior without requiring the HTTP server to be started.
- `app/__init__.py` marks `app` as a Python package.
- Claude Code can inspect multiple files and explain how they work together; the developer should still verify explanations against the actual implementation.

**Checkpoint:** Participants can identify the entry point, service module, tests and request flow.

---

## 5. Run the application and inspect its behavior

Open the integrated terminal in VS Code (**Terminal → New Terminal**). Make sure the virtual environment is activated and the terminal is at the project root (`visit-summary-starter`).

### Step 1 – Run the tests

```bash
python -m unittest discover -s tests -v
```

On some Windows installations, use `py` instead of `python`:

```powershell
py -m unittest discover -s tests -v
```

Expected result: the test runner reports that the visit service tests pass. The exact output format depends on the Python version.

### Step 2 – Start the application

```bash
python -m app.server
```

On Windows, this also works if `python` is not mapped but the Python launcher is installed:

```powershell
py -m app.server
```

Expected terminal message: the server is listening on `http://127.0.0.1:3000`. Keep this terminal running. Open a second terminal or use a browser to test the endpoints.

### Step 3 – Test the GET endpoints

Open these URLs in a browser:

```text
http://127.0.0.1:3000/health
http://127.0.0.1:3000/api/visits
http://127.0.0.1:3000/api/visits/1001
```

Expected behavior:

- `/health` returns an `ok` status.
- `/api/visits` returns two synthetic visit records.
- `/api/visits/1001` returns Demo Patient A's visit.

### Step 4 – Test draft summary generation

**Windows PowerShell:**

```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:3000/api/visits/1001/summary" |
  ConvertTo-Json -Depth 5
```

**macOS/Linux (curl):**

```bash
curl -X POST http://127.0.0.1:3000/api/visits/1001/summary
```

Expected behavior: the response contains the structured fields and `status` is `DRAFT`.

> This starter simulates the construction of a structured draft from pre-entered synthetic fields. It does not use a language model to interpret a free-text transcript. That AI summarization capability is outside the scope of Lab 1.

---

## 6. Add a new feature with Claude Code

**Requirement:** The development team wants to filter the visit list by status. Add support for:

```text
GET /api/visits?status=READY
```

The endpoint should return only visits whose status matches the supplied filter. When no `status` query parameter is provided, it should continue returning all visits. The feature must be covered by tests.

### Step 1 – Ask for an implementation plan first

**Prompt 3 – Plan the feature**

```text
I need to add a status filter to GET /api/visits.

Requirement:
- GET /api/visits?status=READY returns only visits with status READY.
- Status matching should be case-insensitive.
- If status is not supplied, return all visits as today.
- An unknown status should return an empty list, not an error.
- Add automated tests for the new behavior.

First inspect the existing implementation.
Explain which files need to change and propose a minimal plan.
Do not edit files until I approve the plan.
```

### Step 2 – Review the plan and implement

Discuss the plan with participants. Confirm that it should change only the service, route handling and relevant tests. Then submit:

**Prompt 4 – Implement the feature**

```text
Implement the approved status-filter feature.

Requirements:
- Read the status query parameter from the request URL.
- Pass the filter to the service layer.
- Keep the current behavior when the parameter is absent.
- Compare status values without case sensitivity.
- Add tests for a matching status, a different status,
  an unknown status and no filter.
- Do not refactor unrelated code.

Run python -m unittest discover -s tests -v and report the
files changed and test results.
```

### Step 3 – Review the changes

Ask Claude Code:

```text
Review the changes you made for the status filter.

Check:
1. Does the original GET /api/visits behavior still work?
2. Is status matching case-insensitive?
3. Are all requested cases covered by tests?
4. Were unrelated files changed?

Do not make more changes. Report any concerns.
```

### Step 4 – Verify the new feature

Restart the server if required, then test:

```text
http://127.0.0.1:3000/api/visits
http://127.0.0.1:3000/api/visits?status=READY
http://127.0.0.1:3000/api/visits?status=ready
http://127.0.0.1:3000/api/visits?status=UNKNOWN
```

Expected behavior:

- No query parameter: all visits.
- `READY` or `ready`: only matching visits.
- `UNKNOWN`: an empty JSON array.

**Checkpoint:** Participants have used a plan-first workflow, implemented a focused feature and reviewed the diff.

---

## 7. Introduce, diagnose and fix a bug

This exercise demonstrates how Claude Code can investigate a defect instead of immediately changing code.

### Step 1 – Introduce a controlled bug

Stop the server (`Ctrl + C`). Open `app/visit_service.py` and locate the function that retrieves a visit by ID.

The working implementation should convert the route parameter to an integer before comparing it with the stored numeric ID. It may look similar to:

```python
numeric_id = int(visit_id)
return next(
    (dict(visit) for visit in VISITS if visit["id"] == numeric_id),
    None,
)
```

For demonstration purposes, temporarily remove the conversion and compare the stored integer directly with the incoming route string:

```python
return next(
    (dict(visit) for visit in VISITS if visit["id"] == visit_id),
    None,
)
```

Save the file. Keep any existing invalid-ID handling in place as appropriate.

### Step 2 – Reproduce the bug

Run the tests:

```bash
python -m unittest discover -s tests -v
```

The test that passes a string ID should now fail, or the endpoint should fail to find a valid visit. Start the server again and test:

```text
http://127.0.0.1:3000/api/visits/1001
```

The list endpoint may still work, while the detail endpoint incorrectly returns 404. This contrast helps isolate the issue to lookup by ID.

### Step 3 – Ask Claude Code to investigate before editing

**Prompt 5 – Debug the issue**

```text
A valid visit ID is returning 404 from GET /api/visits/1001.
The visit appears in GET /api/visits.

Investigate the issue in the current Python codebase.

1. Trace the route parameter from app/server.py to
   app/visit_service.py.
2. Inspect the stored ID type and the incoming ID type.
3. Identify the root cause and the exact line responsible.
4. Explain the smallest safe fix.

Do not modify any files yet.
```

Discuss Claude Code's diagnosis. Ask participants to verify the types and the relevant line in the editor.

### Step 4 – Apply the fix and run regression tests

**Prompt 6 – Fix and verify**

```text
Apply the smallest fix for the visit ID lookup bug.

Keep the existing API behavior unchanged.
Add or retain a regression test that calls the service with
an ID represented as an HTTP route string, such as "1001".

Run the complete test suite with:
python -m unittest discover -s tests -v

Explain why the fix works. Do not change unrelated files.
```

Retest:

```text
http://127.0.0.1:3000/api/visits/1001
```

Expected behavior: the visit is returned successfully, and all tests pass.

**Instructor discussion:** Claude Code can inspect code, connect symptoms to implementation details, suggest a minimal patch and run verification commands. Developers must confirm the root cause and inspect the proposed diff rather than accepting every generated change automatically.

---

## 8. Generate project documentation

Ask Claude Code to create documentation based on the actual project files rather than relying only on the original requirement.

**Prompt 7 – Generate README and API documentation**

```text
Review the current implementation and generate developer documentation.

Create or update:
1. README.md
   - Project purpose and scope
   - Python version and prerequisites
   - Project folder structure
   - Virtual environment setup instructions
   - How to run the application
   - How to run tests
   - Available API endpoints with examples
   - Sample synthetic response
   - Known limitations
2. docs/API.md
   - HTTP method and endpoint
   - Purpose of each endpoint
   - Path and query parameters
   - Example requests and responses
   - Relevant success and error status codes

Documentation rules:
- Document only behavior that exists in the code.
- Clearly state that all data is synthetic.
- State that this is a training prototype, not a clinical system.
- Do not claim that an AI model is generating the summary.
- Do not include credentials, secrets or real patient information.
- Do not add third-party dependencies.

After creating the files, compare the documentation with the
implementation and list anything that could not be verified.
```

### Review the generated documentation

Ask Claude Code:

```text
Perform a documentation accuracy check.

Compare README.md and docs/API.md against the current source code.
Identify incorrect commands, missing endpoints, inaccurate
response examples or claims that are not supported by the code.
Do not edit files. Return a concise review checklist.
```

**Checkpoint:** The repository now contains developer-facing documentation that has been checked against the implementation.

---

## 9. Final verification checklist

Before completing the lab, confirm the following:

- [ ] Claude Code extension is installed and authenticated in VS Code.
- [ ] Python 3.10+ is installed and selected in VS Code.
- [ ] The `visit-summary-starter` folder is open as the active workspace.
- [ ] The project virtual environment is created and activated (recommended).
- [ ] Claude Code created the expected source and test files.
- [ ] Participant can explain the entry point and service layer.
- [ ] The application starts on port 3000.
- [ ] The health, list, detail and summary endpoints work.
- [ ] The status-filter feature works with and without a query parameter.
- [ ] The deliberately introduced ID bug was diagnosed and fixed.
- [ ] `python -m unittest discover -s tests -v` passes after the fix.
- [ ] `README.md` and `docs/API.md` were generated and reviewed.
- [ ] All data used in the exercise is synthetic.

### Expected final project structure

```text
visit-summary-starter/
├── .venv/                       # Local virtual environment (not committed)
├── app/
│   ├── __init__.py
│   ├── server.py
│   └── visit_service.py
├── tests/
│   └── test_visit_service.py
├── docs/
│   └── API.md
└── README.md
```

The `docs/` folder and documentation files are generated in Section 8. The `.venv/` folder is created in Section 4 and should normally be excluded from version control.

### Expected skills demonstrated

| Claude Code capability | Where it was used |
|---|---|
| Project creation | Section 4 |
| Repository understanding | Section 4, Prompt 2 |
| Plan-before-edit workflow | Section 6, Prompt 3 |
| Feature implementation | Section 6, Prompt 4 |
| Diff and change review | Sections 6 and 7 |
| Bug investigation | Section 7, Prompt 5 |
| Fix and test verification | Section 7, Prompt 6 |
| Documentation generation | Section 8, Prompt 7 |

---

## 10. Instructor notes and optional discussion

Use the following questions to reinforce that Claude Code is an agentic development tool and not simply a code-completion feature:

1. What did Claude Code inspect before explaining the project?
2. Why did we ask for a plan before allowing feature implementation?
3. Which files changed when the status filter was added? Were all changes necessary?
4. Why did the ID bug affect the detail endpoint but not the list endpoint?
5. What evidence confirmed that the bug was fixed?
6. Why should generated documentation be compared with the actual source code?
7. Which actions should a developer review carefully before approving them?

### Optional extension if time permits

Ask Claude Code to produce a short `docs/architecture.md` containing:

- A component overview.
- A request-flow explanation for `POST /api/visits/1001/summary`.
- A simple Mermaid sequence diagram.
- A list of current limitations and possible next improvements.

Ask Claude Code to base the diagram only on the actual code and verify that every component and interaction exists.

---

## References

Use the official documentation for the latest setup instructions and UI changes:

- [Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)
- [Claude Code setup and system requirements](https://code.claude.com/docs/en/setup)
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Claude Code extension in the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [Python downloads](https://www.python.org/downloads/)
- [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html)
- [Python `http.server` documentation](https://docs.python.org/3/library/http.server.html)

> UI labels, available modes and minimum version requirements can change as the extension is updated. Use the official Anthropic documentation if the installed version differs from the steps in this handout.
