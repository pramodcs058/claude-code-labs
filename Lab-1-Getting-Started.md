# Lab 1 – Getting Started and Codebase Exploration with Claude Code

**Course:** Claude Code for Developers – iPatientCare  
**Duration:** 30–45 minutes  
**Level:** Fundamental to Intermediate  
**IDE:** Visual Studio Code  
**Demo project:** Visit Summary Starter  
**Technology:** Node.js (built-in modules only; no third-party packages required)

---

## 1. Lab overview

In this lab, you will configure Claude Code in Visual Studio Code and use it as an agentic coding assistant to create and understand a small application. You will then ask Claude Code to add a feature, diagnose and fix a deliberately introduced bug, run tests, and generate project documentation.

The demo uses a small **Visit Summary** application inspired by the training scenario. It contains only synthetic demonstration data. It does not connect to an electronic health record, call a real AI summarization service, or make clinical decisions.

### Business scenario

iPatientCare wants a starter application that allows a developer to explore synthetic consultation records and generate a structured draft visit summary for clinician review. The first version will expose a few REST endpoints. In later labs, the application can be extended with a richer backend, a React review screen, additional tests and secure development practices.

### Learning objectives

By the end of this lab, you will be able to:

1. Install and open the Claude Code extension in VS Code.
2. Authenticate Claude Code and open a project workspace.
3. Ask Claude Code to explain an unfamiliar codebase without modifying it.
4. Create a small project from a natural-language requirement.
5. Ask Claude Code to implement a focused feature and review the resulting diff.
6. Reproduce, investigate and fix a simple bug.
7. Run the application and its tests from the VS Code terminal.
8. Generate and review `README.md` and API documentation.

### Time plan

| Activity | Target time |
|---|---:|
| Set up Claude Code in VS Code | 5 min |
| Create the Visit Summary Starter project | 8 min |
| Explore and explain the codebase | 5 min |
| Add a feature | 7 min |
| Introduce, diagnose and fix a bug | 7 min |
| Generate documentation and verify | 5–8 min |
| **Total** | **37–40 min** |

The instructor can shorten the project creation step by preparing the starter project in advance. Participants should still run the prompts and inspect the generated files.

---

## 2. Prerequisites and preparation

### Participant prerequisites

- Basic familiarity with one programming language.
- Basic familiarity with Visual Studio Code.
- A working internet connection.
- Access to an eligible Claude account or an organization-approved Claude provider.
- Node.js installed locally (Node.js 20 or later is recommended for this exercise).

### Required software

| Software | Purpose | Validation |
|---|---|---|
| Visual Studio Code | IDE | `code --version` (optional) |
| Claude Code extension | AI coding agent | Visible Claude Code panel in VS Code |
| Node.js | Run the demo application | `node --version` |
| npm | Run project scripts | `npm --version` |
| Git (recommended) | Track and inspect changes | `git --version` |

> **Important:** The Claude Code VS Code extension includes its own Claude Code runtime for the editor panel. You do not need to install the Claude Code CLI separately to complete this lab. The CLI is an optional addition for terminal-based workflows.

### Healthcare data safety

Use only the synthetic names and sample content in this lab. Do not paste real patient information, protected health information (PHI), credentials, access tokens, production logs or proprietary records into Claude Code. Work only in the training project folder and review file changes and terminal commands before approving them.

---

## 3. Set up Claude Code in Visual Studio Code

### Step 1 – Open Visual Studio Code

1. Launch Visual Studio Code.
2. Confirm that VS Code is up to date. The current Claude Code documentation lists VS Code **1.94.0 or later** as the minimum requirement; use a current supported version where possible.
3. Make sure you can access the Extensions view.

### Step 2 – Install the Claude Code extension

1. Open the **Extensions** view:
   - Windows/Linux: `Ctrl + Shift + X`
   - macOS: `Cmd + Shift + X`
2. Search for **Claude Code**.
3. Select the extension published by **Anthropic**.
4. Select **Install**.
5. When installation completes, reload VS Code if prompted.

You can also open the extension directly from the [Visual Studio Marketplace – Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code).

### Step 3 – Open the Claude Code panel

Use either method:

- Select the Claude Code icon (orange starburst) in the VS Code editor title bar or activity/status area, depending on the current VS Code layout; or
- Open the Command Palette (`Ctrl + Shift + P` on Windows/Linux or `Cmd + Shift + P` on macOS), search for **Claude Code**, and choose the command to open the panel.

For a guided first-time tour, run **Claude Code: Open Walkthrough** from the Command Palette.

### Step 4 – Sign in

1. In the Claude Code panel, select the sign-in option provided by your organization:
   - **Claude.ai subscription** for an eligible Claude subscription; or
   - **Anthropic Console** if your organization uses Console/API billing; or
   - An approved third-party provider or organization gateway, if configured by your administrator.
2. Complete authentication in the browser.
3. Return to VS Code and confirm that the chat panel is ready for a prompt.

A Claude Console account uses API-based billing. Confirm the organization’s access and usage policy before using it. Do not create or paste API keys into source files.

### Step 5 – Confirm workspace trust and edit review

1. Open only a project folder that you trust and are authorized to modify.
2. If VS Code asks whether you trust the authors of the files in the folder, make the decision according to your organization’s policy. Claude Code is not available in VS Code Restricted Mode.
3. For an instructor-led demonstration, use **Manual** edit approval mode where available, so you can inspect proposed changes before accepting them. The extension’s mode labels and defaults may vary by version.
4. Do not approve a terminal command unless you understand what it will do.

**Setup checkpoint:** The Claude Code panel is open, you are signed in, and the VS Code workspace is trusted.

### Optional – Install the Claude Code CLI

This is not required for the VS Code extension lab. Install the CLI only if you also want to launch Claude Code from a terminal.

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

For native Windows, Git for Windows is recommended when you want Claude Code to use Git Bash for its Bash-based tool. Without it, the Windows shell integration can use PowerShell. Follow the official setup guidance for your organization’s environment.

---

## 4. Create the Visit Summary Starter project

### Step 1 – Create and open a project folder

Create a folder named `visit-summary-starter` in your training workspace.

For example, from a terminal:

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

### Step 2 – Ask Claude Code to create the application

Open the Claude Code panel and submit the following prompt. This prompt deliberately describes the required project structure, behavior and constraints so that Claude Code creates a focused starter project rather than an over-engineered application.

**Prompt 1 – Create the project**

```text
Act as a senior JavaScript developer. Create a small project named
Visit Summary Starter in the currently opened folder.

Business context:
This is a training prototype for reviewing synthetic consultation
records. It must not use real patient data, external AI services,
production systems or a database.

Technical constraints:
- Use Node.js and CommonJS modules.
- Use only Node.js built-in modules; do not add third-party packages.
- Use the built-in node:test and node:assert modules for tests.
- Keep the implementation small and suitable for a 30-minute demo.

Create this structure:

visit-summary-starter/
  package.json
  src/
    server.js
    visitService.js
  test/
    visitService.test.js

Application requirements:
1. Start an HTTP server on port 3000.
2. GET /health returns JSON: { "status": "ok" }.
3. GET /api/visits returns a list of two synthetic visits.
4. GET /api/visits/:id returns one visit or a 404 JSON response.
5. POST /api/visits/:id/summary returns a structured draft summary
   for an existing visit or a 404 JSON response.
6. A draft summary contains visitId, patientLabel, chiefComplaint,
   symptoms, assessment, plan and status="DRAFT".
7. Store the sample visits in memory in visitService.js. Use numeric
   IDs 1001 and 1002, labels such as Demo Patient A and Demo Patient B,
   fictional consultation details, and a status field. Set the first
   visit status to READY and the second visit status to REVIEWED. Each
   visit should include chiefComplaint, symptoms, assessment and plan.
8. Correctly handle unknown routes and malformed requests with JSON
   error responses.
9. Add npm scripts named "start" and "test".
10. Add tests for listing visits, finding a visit by ID (including a
    string ID such as "1001" received from an HTTP route), returning no
    result for an unknown ID, and creating a structured draft summary.

Implementation guidance:
- Keep HTTP routing in src/server.js and visit data/business logic
  in src/visitService.js.
- Export service functions so they can be tested independently.
- Convert the URL ID to a number when looking up a numeric visit ID.
- Do not log consultation transcript text or summary content.
- Do not add authentication, a database, a frontend or any real
  clinical decision-making logic in this lab.

Before finishing:
- Show me the planned files and a short implementation plan.
- Create the files after presenting the plan.
- Run npm test and fix any test failures.
- Explain how to start the server and test each endpoint.
- Do not overwrite unrelated files in the workspace.
```

### Step 3 – Review the files created by Claude Code

Use the VS Code Explorer to inspect the generated files. Ask Claude Code to explain important design decisions before moving on.

**Prompt 2 – Explain the generated project**

```text
Explain the project you just created as if you are onboarding
another developer.

Cover:
1. The purpose of each folder and file.
2. The application entry point.
3. How an HTTP request reaches the service layer.
4. How the sample visit data is stored and retrieved.
5. How the draft summary is constructed.
6. How the tests validate the service functions.
7. How to run the application and tests.

Trace the execution flow for:
POST /api/visits/1001/summary

Do not modify any files. Refer to the actual code in this workspace.
```

**What to point out as the instructor**

- `server.js` is the HTTP entry point. It receives requests, identifies the route and returns JSON responses.
- `visitService.js` contains the sample data and business operations. Keeping this separate makes the service easier to test.
- `visitService.test.js` checks service behavior without requiring the HTTP server to be started.
- `package.json` defines the commands used to start the app and run tests.
- Claude Code can inspect multiple files and explain how they work together; the developer should still verify explanations against the actual implementation.

**Checkpoint:** Participants can identify the entry point, service module, tests and request flow.

---

## 5. Run the application and inspect its behavior

Open the integrated terminal in VS Code (**Terminal → New Terminal**).

### Step 1 – Run the tests

```bash
npm test
```

Expected result: the test runner reports that the visit service tests pass. The exact output format depends on the Node.js version.

### Step 2 – Start the application

```bash
npm start
```

Expected terminal message: the server is listening on port `3000`.

Keep this terminal running. Open a second terminal or use a browser to test the endpoints.

### Step 3 – Test the GET endpoints

Open these URLs in a browser:

```text
http://localhost:3000/health
http://localhost:3000/api/visits
http://localhost:3000/api/visits/1001
```

Expected behavior:

- `/health` returns an `ok` status.
- `/api/visits` returns two synthetic visit records.
- `/api/visits/1001` returns Demo Patient A's visit.

### Step 4 – Test draft summary generation

**Windows PowerShell:**

```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://localhost:3000/api/visits/1001/summary" |
  ConvertTo-Json -Depth 5
```

**macOS/Linux (curl):**

```bash
curl -X POST http://localhost:3000/api/visits/1001/summary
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

Run npm test and report the files changed and test results.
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
http://localhost:3000/api/visits
http://localhost:3000/api/visits?status=READY
http://localhost:3000/api/visits?status=ready
http://localhost:3000/api/visits?status=UNKNOWN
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

Stop the server (`Ctrl + C`). Open `src/visitService.js` and locate the function that retrieves a visit by ID.

The working implementation should convert the route parameter to a number, similar to:

```javascript
return visits.find((visit) => visit.id === Number(id)) ?? null;
```

For demonstration purposes, temporarily change it to:

```javascript
return visits.find((visit) => visit.id === id) ?? null;
```

This introduces a type mismatch: the stored IDs are numbers, while URL path parameters arrive as strings.

Save the file.

### Step 2 – Reproduce the bug

Run the tests:

```bash
npm test
```

The test that passes a string ID should now fail, or the endpoint should fail to find a valid visit. Start the server again and test:

```text
http://localhost:3000/api/visits/1001
```

The list endpoint may still work, while the detail endpoint incorrectly returns 404. This contrast helps isolate the issue to lookup by ID.

### Step 3 – Ask Claude Code to investigate before editing

**Prompt 5 – Debug the issue**

```text
A valid visit ID is returning 404 from GET /api/visits/1001.
The visit appears in GET /api/visits.

Investigate the issue in the current codebase.

1. Trace the route parameter from server.js to visitService.js.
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
an ID represented as a URL string, such as "1001".

Run the complete test suite and explain why the fix works.
Do not change unrelated files.
```

Retest:

```text
http://localhost:3000/api/visits/1001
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
   - Technology and prerequisites
   - Project folder structure
   - Installation and run instructions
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
- [ ] The `visit-summary-starter` folder is open as the active workspace.
- [ ] Claude Code created the expected source and test files.
- [ ] Participant can explain the entry point and service layer.
- [ ] The application starts on port 3000.
- [ ] The health, list, detail and summary endpoints work.
- [ ] The status-filter feature works with and without a query parameter.
- [ ] The deliberately introduced ID bug was diagnosed and fixed.
- [ ] `npm test` passes after the fix.
- [ ] `README.md` and `docs/API.md` were generated and reviewed.
- [ ] All data used in the exercise is synthetic.

### Expected final project structure

```text
visit-summary-starter/
├── package.json
├── README.md
├── docs/
│   └── API.md
├── src/
│   ├── server.js
│   └── visitService.js
└── test/
    └── visitService.test.js
```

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

Use the official Anthropic documentation for the latest setup instructions and UI changes:

- [Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)
- [Claude Code setup and system requirements](https://code.claude.com/docs/en/setup)
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Claude Code extension in the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)

> UI labels, available modes and minimum version requirements can change as the extension is updated. Use the official documentation if the installed version differs from the steps in this handout.
