# Lab 4 – Backend Development with Claude Code

**Project:** Visit Summary Service  
**Language:** Python  
**Framework:** FastAPI  
**Database:** SQLite  
**Estimated duration:** 75–90 minutes  
**Level:** Fundamental to Intermediate

---

## 1. Lab overview

In this lab, you will use Claude Code in VS Code to build a backend REST API for the **Visit Summary Service**. The API will manage structured visit-summary drafts using a clear separation of concerns:

- **Controller layer:** receives HTTP requests, validates request models and returns HTTP responses.
- **Service layer:** implements application/business rules and coordinates operations.
- **Model layer:** defines the structure and validation rules for request and response data.
- **Repository/data-access layer:** reads and writes records in SQLite.

You will then improve the API with input validation, consistent exception handling and environment-based configuration. Finally, you will ask Claude Code to generate or update unit and API tests, run them, and review the results.

> **Healthcare data safety:** Use synthetic demo records only. Never enter real patient information, protected health information (PHI), production credentials, or confidential iPatientCare data into Claude Code, prompts, test fixtures, logs or this exercise.

### Learning objectives

By the end of this lab, you should be able to:

1. Ask Claude Code to analyze a backend requirement and propose an implementation plan before editing files.
2. Generate a Python CRUD API with controller, service, model and repository layers.
3. Use FastAPI and Pydantic to define API contracts and validate incoming data.
4. Add consistent error handling and configurable application settings.
5. Generate and run tests for successful operations, invalid inputs and error conditions.
6. Review AI-generated code rather than accepting changes without inspection.

## 2. Scenario

iPatientCare needs a small backend service to manage draft visit summaries created from **synthetic consultation information**. A clinician-facing review screen will be integrated in a later exercise. For this lab, focus on the backend API only.

The API must allow a client to:

- Create a visit-summary draft.
- List all saved summaries.
- Retrieve one summary by its ID.
- Update a draft.
- Delete a summary.

The service stores structured information supplied by the client. It does not diagnose a patient, recommend treatment, or independently generate clinical decisions.

### Proposed API endpoints

| Method | Endpoint | Description | Expected success status |
|---|---|---|---:|
| `POST` | `/api/visits` | Create a visit-summary draft | `201 Created` |
| `GET` | `/api/visits` | List visit summaries | `200 OK` |
| `GET` | `/api/visits/{visit_id}` | Retrieve one summary | `200 OK` |
| `PUT` | `/api/visits/{visit_id}` | Update a summary | `200 OK` |
| `DELETE` | `/api/visits/{visit_id}` | Delete a summary | `204 No Content` |
| `GET` | `/health` | Check service availability | `200 OK` |

### Example visit-summary payload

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

The API should generate the record ID and timestamps. Use only fictional references such as `DEMO-001`.

---

## 3. Prerequisites and tools

| Requirement | Details |
|---|---|
| Python | Python 3.10 or later |
| Editor | Visual Studio Code |
| AI coding assistant | Claude Code VS Code extension or Claude Code CLI |
| API framework | FastAPI |
| ASGI server | Uvicorn |
| Database | SQLite (included with Python) |
| Testing | pytest and FastAPI TestClient |
| Terminal | PowerShell on Windows, or a compatible terminal |

Before starting, confirm that Python and Claude Code are available. In the VS Code terminal, run:

```powershell
python --version
claude --version
```

If the `claude` command is not recognized, you can still use the Claude Code VS Code extension if it is installed and authenticated. To install the standalone CLI on Windows, use Anthropic's official installation instructions: <https://code.claude.com/docs/en/overview>.

---

## 4. Create the Python project

### Step 1 – Create and open the project folder

In PowerShell:

```powershell
mkdir visit-summary-api
cd visit-summary-api
code .
```

If the `code` command is unavailable, open VS Code manually and select **File → Open Folder**. Choose the `visit-summary-api` folder.

### Step 2 – Create and activate a virtual environment

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run the following command for the current user, then activate the environment again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

When activated, the terminal prompt should show `(.venv)`.

### Step 3 – Create the dependency file

Create a file named `requirements.txt` with the following content:

```text
fastapi
uvicorn[standard]
pytest
httpx
```

Install the packages:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> `sqlite3` is part of Python's standard library; no separate database driver is required for this lab.

### Step 4 – Create the starter structure with Claude Code

Open the Claude Code panel in VS Code. Confirm that the opened workspace is the `visit-summary-api` folder.

Start by asking Claude Code to inspect the empty project and propose a structure. Do not ask it to implement the whole API immediately.

**Prompt 1 – Plan the project structure**

```text
We are building a Python backend called Visit Summary Service for a
healthcare software training exercise.

Use FastAPI, Pydantic, SQLite through Python's built-in sqlite3 module,
Uvicorn and pytest.

Propose a clean structure with separate:
- controller/API route layer
- service/business logic layer
- Pydantic model/schema layer
- repository/data-access layer
- configuration and database modules
- tests

The API will provide create, list, get-by-ID, update and delete operations
for visit-summary drafts.

Use synthetic training data only. Do not add real patient information,
credentials, external AI calls or clinical decision-making logic.

First show the proposed folder structure and explain the responsibility
of each file. Do not create or modify files yet.
```

Review Claude Code's proposal. Check that responsibilities are separated and that SQLite is used through parameterized SQL statements.

**Prompt 2 – Create the project scaffold**

```text
Create the approved project structure for the Visit Summary Service.

Add the Python packages and starter files needed for:
- FastAPI application entry point
- visit-summary controller/router
- visit-summary service
- Pydantic request and response models
- SQLite repository/data access
- application configuration
- database initialization
- exception definitions/handlers
- pytest tests

Create a requirements.txt containing fastapi, uvicorn[standard],
pytest and httpx.

Add a .gitignore that excludes .venv/, __pycache__/, .pytest_cache/,
*.pyc, local SQLite database files and .env files.

Do not add real patient data or secrets. After creating the files,
show the folder tree and explain the purpose of each module.
```

### Checkpoint 1

Confirm that the project structure exists and that `requirements.txt` is present. Review every generated file before continuing.

A possible structure is:

```text
visit-summary-api/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── exceptions.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── visit_summary.py
│   ├── controllers/
│   │   ├── __init__.py
│   │   └── visit_controller.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── visit_service.py
│   └── repositories/
│       ├── __init__.py
│       └── visit_repository.py
│
├── tests/
│   ├── __init__.py
│   └── test_visits.py
│
├── data/                 # Local SQLite database; ignored by Git
├── .gitignore
├── requirements.txt
└── README.md
```

The exact names may vary slightly if Claude Code proposes an equally clear structure. Keep the layer responsibilities separate.

---

## 5. Build the CRUD API

**Suggested time: 25–30 minutes**

### Step 1 – Ask Claude Code to analyze the API requirement

Use this prompt before requesting implementation:

```text
Analyze the Visit Summary Service requirement and the current project.

Design the CRUD API for a visit-summary draft.

For each endpoint, specify:
- HTTP method and route
- request fields
- response fields
- success status code
- possible error status codes

Explain how the controller, service, model and repository layers
will interact. Use SQLite for persistence and Pydantic models for
API request/response validation.

Do not modify files yet. Identify any assumptions you need to make.
```

Discuss the proposed design. In particular, confirm that the controller does not contain SQL queries and that database operations are not placed directly in the route handlers.

### Step 2 – Define the data model

Ask Claude Code to implement the Pydantic models.

**Prompt – Create the model layer**

```text
Implement the Pydantic models for Visit Summary.

The create/request model should support:
- patient_reference: synthetic identifier such as DEMO-001
- consultation_transcript: synthetic transcript text
- chief_complaint
- symptoms
- assessment
- plan
- status: draft or accepted; default to draft

Create a response model that also includes:
- id
- created_at
- updated_at

Use appropriate types, field descriptions and validation constraints.
Do not put database queries in the model classes.
Add examples only with fictional DEMO references.
Explain the models after implementation.
```

### Step 3 – Implement the repository layer

The repository is responsible for SQLite operations. Ask Claude Code to use parameterized SQL and to create the table when the application initializes.

**Prompt – Create the repository**

```text
Implement the SQLite repository for Visit Summary records.

Requirements:
- Use Python's built-in sqlite3 module.
- Create the visit_summaries table if it does not exist.
- Implement create, list_all, get_by_id, update and delete operations.
- Use parameterized SQL for every query.
- Store timestamps in a consistent ISO 8601 format.
- Do not log consultation transcript text or other record content.
- Keep database operations out of the controller and service layers.
- Make the database path configurable; do not hardcode a machine-specific path.

Add sensible connection cleanup and handle database errors safely.
Explain how the repository methods work.
```

### Step 4 – Implement the service layer

The service layer applies business rules and calls the repository.

**Prompt – Create the service**

```text
Implement the Visit Summary service layer.

It must provide methods to:
- create a visit summary
- list visit summaries
- get a visit summary by ID
- update a visit summary
- delete a visit summary

The service must call the repository rather than execute SQL directly.
If a requested record does not exist, raise a dedicated
VisitNotFoundError (or an equivalent domain exception).

Keep the service independent of FastAPI Request and Response objects.
Do not log transcript content. Add clear type hints and docstrings.
```

### Step 5 – Implement the controller and application entry point

**Prompt – Create the controller and wire the application**

```text
Implement the FastAPI controller/router for the Visit Summary API
and register it in the application entry point.

Create these endpoints:
- POST /api/visits
- GET /api/visits
- GET /api/visits/{visit_id}
- PUT /api/visits/{visit_id}
- DELETE /api/visits/{visit_id}
- GET /health

Use the Pydantic request and response models.
The controller must call the service layer; it must not execute SQL.
Return 201 for successful creation, 200 for successful reads/updates,
204 for successful deletion, 404 when a record is not found, and
422 for invalid request data.

Add useful endpoint summaries and response descriptions so that
FastAPI generates clear OpenAPI documentation.
Keep application startup and database initialization clear and safe.
```

### Checkpoint 2 – Review the architecture

Ask Claude Code to explain the request flow:

```text
Trace the execution flow for POST /api/visits.
Explain how the request moves through the controller, model,
service and repository layers, and how the response returns to the client.
Name the files and important functions involved.
Do not modify any files.
```

You should be able to explain the following flow:

```text
HTTP Client
    |
    v
FastAPI Controller / Router
    |
    v
Pydantic Request Model
    |
    v
Visit Summary Service
    |
    v
Visit Summary Repository
    |
    v
SQLite Database

Response travels back through the service/controller to the client.
```

---

## 6. Run and verify the API

### Step 1 – Start the application

From the project root, with the virtual environment activated:

```powershell
python -m uvicorn app.main:app --reload
```

The service should be available at:

- API base URL: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- Health check: `http://127.0.0.1:8000/health`

Keep the server terminal running. Open the Swagger UI in a browser and expand the endpoints.

### Step 2 – Create a visit summary

In Swagger UI, open `POST /api/visits`, select **Try it out**, and submit this synthetic payload:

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

Expected result: `201 Created`, with a generated ID and timestamps. Note the returned `id` for the next operations.

### Step 3 – Test the remaining CRUD operations

Use Swagger UI to perform these operations:

1. `GET /api/visits` – confirm the new record appears.
2. `GET /api/visits/{visit_id}` – retrieve it by its returned ID.
3. `PUT /api/visits/{visit_id}` – change the status to `accepted` or update the synthetic plan.
4. `DELETE /api/visits/{visit_id}` – delete the record.
5. `GET /api/visits/{visit_id}` – confirm the API now returns `404 Not Found`.

### Optional – Use PowerShell to create a record

```powershell
$body = @{
    patient_reference = "DEMO-002"
    consultation_transcript = "Synthetic transcript for the second demo record."
    chief_complaint = "Cough"
    symptoms = "Dry cough for two days"
    assessment = "Demo assessment"
    plan = "Demo plan for training"
    status = "draft"
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/visits" `
  -ContentType "application/json" `
  -Body $body
```

---

## 7. Add validation, exception handling and configuration improvements

**Suggested time: 15–20 minutes**

### Step 1 – Review the existing implementation

Ask Claude Code to review the project before changing it.

**Prompt – Identify improvement areas**

```text
Review the Visit Summary API implementation.

Inspect these areas:
1. Validation of request fields
2. Handling of missing visit IDs
3. Handling of malformed or invalid requests
4. Consistency of error response bodies
5. SQLite connection and database error handling
6. Hardcoded configuration values
7. Logging practices and possible exposure of transcript content

Create a prioritized list of issues and recommended improvements.
Do not modify files yet. Reference the relevant file names.
```

Review the report and agree on the changes before implementation.

### Step 2 – Improve request validation

Ask Claude Code to implement suitable validation in the Pydantic models.

**Suggested validation rules**

| Field | Example validation |
|---|---|
| `patient_reference` | Required; match a synthetic format such as `DEMO-001` |
| `consultation_transcript` | Required; non-empty; apply a reasonable maximum length |
| `chief_complaint` | Required; non-empty; apply a reasonable maximum length |
| `symptoms` | Optional or required according to the agreed API contract; limit length |
| `assessment` | Optional or required according to the agreed API contract; limit length |
| `plan` | Optional or required according to the agreed API contract; limit length |
| `status` | Restrict to `draft` or `accepted` |

**Prompt – Add validation**

```text
Improve validation for the Visit Summary request models.

Implement the agreed validation rules:
- Reject blank or whitespace-only required strings.
- Validate patient_reference against a synthetic DEMO identifier format.
- Apply maximum lengths to text fields.
- Restrict status to draft or accepted.
- Return clear validation messages that do not repeat or expose
  the full consultation transcript.

Add tests for valid values, missing fields, blank values,
invalid identifiers, invalid status and oversized text.
Keep validation in the model/schema layer where appropriate.
Explain each change.
```

### Step 3 – Add centralized exception handling

The controller should not repeat custom error formatting in every endpoint. Ask Claude Code to implement consistent exception handlers.

**Prompt – Improve exception handling**

```text
Improve exception handling across the Visit Summary API.

Requirements:
- Use a dedicated VisitNotFoundError for missing records.
- Map that exception to HTTP 404.
- Handle request validation errors consistently with HTTP 422.
- Handle unexpected server errors with a safe generic HTTP 500 response.
- Do not return stack traces, SQL statements, local file paths,
  credentials or transcript content to API clients.
- Keep detailed diagnostic information out of client-facing responses.
- Do not log consultation transcript content.

Centralize handlers in an appropriate module and avoid duplicated
try/except blocks in every route. Add or update tests for each case.
```

### Step 4 – Improve configuration management

Configuration should not be scattered or tied to one developer's machine. Ask Claude Code to centralize settings and support environment variables.

**Suggested settings**

| Setting | Example default | Purpose |
|---|---|---|
| `APP_NAME` | `Visit Summary Service` | API title |
| `APP_ENV` | `development` | Runtime environment label |
| `DATABASE_PATH` | `data/visits.db` | SQLite database location |
| `LOG_LEVEL` | `INFO` | Logging level |

**Prompt – Centralize configuration**

```text
Review and improve application configuration.

Create one configuration module that reads settings from environment
variables, with safe development defaults for:
APP_NAME, APP_ENV, DATABASE_PATH and LOG_LEVEL.

Requirements:
- Do not hardcode an absolute path for the database.
- Ensure the parent directory for a local SQLite database exists
  before opening the database.
- Keep local .env files and database files out of Git.
- Do not put credentials or real patient data in configuration.
- Document the supported settings in README.md.
- Make it straightforward for tests to use a temporary database path.

Update the application to use the centralized settings and explain
how to override a setting in PowerShell.
```

Example PowerShell configuration for the current terminal session:

```powershell
$env:APP_ENV = "development"
$env:LOG_LEVEL = "INFO"
$env:DATABASE_PATH = "data/visits.db"
```

Restart the application after changing environment variables.

### Step 5 – Review secure logging

Ask Claude Code to check that logs contain operational details only, such as request completion, error category or correlation ID. Logs must not contain consultation transcripts, patient references, credentials or full request bodies.

**Prompt – Security-focused review**

```text
Perform a focused review of logging and error handling.

Check that no code logs:
- consultation transcript content
- full request or response bodies
- credentials or environment variable values that may be secrets
- database connection details containing sensitive information

Recommend fixes and implement only the approved changes.
Show the changed files and explain the security impact.
```

### Checkpoint 3

Verify that:

- Invalid request data is rejected with `422`.
- A valid but unknown ID returns `404`.
- Unexpected errors return a safe `500` response.
- Configuration values are not scattered through the application.
- No transcript content is written to application logs.

---

## 8. Generate and run unit tests

**Suggested time: 15–20 minutes**

### Step 1 – Ask Claude Code to review test coverage

```text
Inspect the Visit Summary API and its existing tests.

Create a test plan for the controller, service and repository behavior.
Identify missing test cases for CRUD operations, validation,
not-found behavior and exception handling.
Do not modify files yet. Show the proposed test cases and
which layer each test exercises.
```

### Step 2 – Generate or update tests

```text
Generate or update pytest tests for the Visit Summary API.

Cover at least these scenarios:

CRUD success cases:
1. Create a visit summary and verify the response and generated ID.
2. List records and verify the created record is present.
3. Retrieve an existing record by ID.
4. Update an existing record and verify the changed values.
5. Delete an existing record and verify it is removed.

Validation and error cases:
6. Reject a missing required field.
7. Reject a blank required string.
8. Reject an invalid patient_reference.
9. Reject an unsupported status.
10. Return 404 when retrieving an unknown ID.
11. Return 404 when updating or deleting an unknown ID.
12. Verify the expected response for invalid request data.

Testing requirements:
- Use pytest and FastAPI TestClient.
- Use a temporary SQLite database for tests.
- Do not use the developer's normal local database in tests.
- Keep tests independent and repeatable.
- Do not use real patient information.
- Assert status codes and important response fields.

Run the tests, report the results, and identify any failures.
Do not delete or weaken tests just to make the test suite pass.
```

### Step 3 – Execute the test suite

In the VS Code terminal:

```powershell
python -m pytest -v
```

For a concise summary:

```powershell
python -m pytest -q
```

Review the output. A successful run should report all tests as passed. The exact number of tests depends on the implementation.

### Step 4 – Use Claude Code to investigate a failing test

If a test fails, do not immediately ask Claude Code to change the code. First ask it to diagnose the failure.

```text
One or more tests are failing.

Analyze the test output and identify:
1. The failing test and assertion
2. The likely root cause
3. Whether the problem is in the controller, service,
   model, repository or test setup
4. The smallest safe correction

Do not modify any files yet. Explain your diagnosis first.
```

After reviewing its explanation, ask it to implement the approved fix and rerun the tests.

### Checkpoint 4

Confirm that the tests cover the main CRUD paths and important invalid-input and not-found scenarios. Inspect the test fixtures to ensure they use an isolated temporary database.

---

## 9. Generate API documentation

Ask Claude Code to update the project documentation based on the implementation, not assumptions.

**Prompt – Update README.md**

```text
Review the implemented Visit Summary API and update README.md.

Include:
- Project overview and scope
- Technology stack
- Folder structure and layer responsibilities
- Prerequisites and virtual environment setup
- Dependency installation commands
- Configuration settings and defaults
- How to start the API
- Swagger and ReDoc URLs
- CRUD endpoint table
- Synthetic example request and response
- How to run the test suite
- Important security and synthetic-data rules

Ensure that every command and endpoint matches the actual code.
Do not include real patient data, credentials or machine-specific paths.
```

**Prompt – Review OpenAPI documentation**

```text
Review the FastAPI endpoint definitions and generated OpenAPI schema.

Improve route summaries, descriptions, request/response models
and documented error responses where needed.
Make sure the Swagger UI explains the CRUD endpoints clearly.
Do not change the API behavior merely to improve the documentation.
```

Open `http://127.0.0.1:8000/docs` and review the generated documentation.

---

## 10. Final code review with Claude Code

Before finishing, ask Claude Code to review the complete change set.

```text
Act as a senior Python backend engineer reviewing this training project.

Review the Visit Summary Service for:
- separation of controller, service, model and repository layers
- API contract consistency and HTTP status codes
- validation and exception handling
- parameterized SQL and database connection handling
- environment-based configuration
- secure logging and synthetic-data use
- test coverage and test isolation
- documentation accuracy

First provide findings grouped as Critical, High, Medium and Low.
Do not modify files during the review.
For each finding, reference the file and explain the impact.
```

Review the findings. Ask Claude Code to fix only the issues you approve, then run the full test suite again.

---

## 11. Expected deliverables

At the end of the lab, participants should have:

- [ ] A working FastAPI project with a clear folder structure.
- [ ] Separate controller, service, model and repository layers.
- [ ] SQLite persistence using parameterized SQL.
- [ ] Create, list, retrieve, update and delete API endpoints.
- [ ] Pydantic validation for request data.
- [ ] Centralized exception handling and consistent error responses.
- [ ] Environment-based configuration.
- [ ] Unit/API tests for CRUD, validation and error scenarios.
- [ ] Updated README and Swagger/OpenAPI documentation.
- [ ] A final Claude Code review report.

## 12. Instructor demonstration checklist

| Demonstration | What participants should observe |
|---|---|
| Plan before implementation | Claude Code analyzes the requirement before editing files. |
| Layered API design | Routes, business logic, models and persistence have distinct responsibilities. |
| CRUD implementation | Participants can create, retrieve, update and delete a record. |
| Validation | Invalid and blank values are rejected. |
| Exception handling | Missing records and unexpected errors produce controlled responses. |
| Configuration | Settings can be changed without editing application code. |
| Test generation | Claude Code creates tests and explains their purpose. |
| Test execution | Participants run tests and investigate failures. |
| Code review | Participants inspect and approve AI-generated changes. |

## 13. Troubleshooting

### `python` or `py` is not recognized

Install Python 3.10 or later and enable the option to add Python to PATH during installation. Restart VS Code and verify:

```powershell
py -3 --version
```

### `uvicorn` is not recognized

Confirm that the virtual environment is activated and dependencies are installed. Run Uvicorn through Python:

```powershell
python -m uvicorn app.main:app --reload
```

### `ModuleNotFoundError: No module named 'fastapi'`

Activate the virtual environment and install dependencies:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### The API returns `404 Not Found`

Check that the requested ID exists and that the route path and HTTP method are correct. Use `GET /api/visits` to inspect available records.

### The API returns `422 Unprocessable Entity`

Check the JSON body, required fields, field types and validation rules in the request model. Use the response details in Swagger UI to identify the invalid field.

### SQLite database or path errors

Check the `DATABASE_PATH` setting and ensure that the application can create the parent directory. Stop the server before manually moving or deleting the local demo database.

### Tests are using the wrong database

Inspect the test fixture and dependency overrides. Tests should use a temporary database path and must not modify the developer's normal local database.

---

## 14. Key takeaways

Claude Code can accelerate backend development, but the developer remains responsible for the design and quality of the result. Use it to analyze requirements, propose a layered architecture, implement API operations, improve validation and error handling, generate tests and review documentation. Always inspect generated changes, run the application and tests, and keep all healthcare training data synthetic.

**Connection to the next lab:** The backend API created here can be consumed by the React review screen in the frontend development lab. Keep the API contract and endpoint names stable, and retain the project for the remaining Visit Summary Service exercises.
