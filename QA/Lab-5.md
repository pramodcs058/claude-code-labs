# Lab 5: Synthetic Test Data and Edge Case Generation with Claude Code

**Module:** 4 – Test Data and Edge Case Generation  
**Duration:** 30 minutes  
**Tools:** Claude Code in VS Code, connected Azure DevOps MCP Server, project repository, and the repository's existing test/runtime tools  
**Scenario:** iPatientCare – Appointment Scheduling  
**Level:** Intermediate  

---

## 1. Lab objective

In this lab, participants will use Claude Code to understand an Azure DevOps work item and the related application code, identify the data requirements and business rules, generate synthetic test datasets, and validate those datasets against the rules.

By the end of the lab, participants should be able to:

- Retrieve an assigned Azure DevOps work item through the already-configured MCP connection.
- Extract the fields, constraints, acceptance criteria, and business rules relevant to the selected scenario.
- Generate positive, negative, boundary, and domain-specific synthetic test data.
- Create reusable test-data fixtures in the repository's existing format and conventions.
- Generate or extend automated data-validation tests and execute them.
- Identify missing requirements, invalid data, and edge cases that need clarification.

> **Safety requirement:** Use synthetic data only. Do not copy, generate from, or commit real patient data, protected health information (PHI), production exports, real contact details, or secrets. Every patient identifier and contact value in this lab must be clearly fictitious.

## 2. Business scenario

The iPatientCare application supports appointment scheduling. A QA engineer needs a reliable dataset to validate the scheduling workflow, including successful bookings and cases where the application should reject or flag the submitted data.

Participants must use an assigned Azure DevOps story or requirement related to appointment scheduling, patient registration, or a similar workflow. The Azure DevOps work item and repository are the primary sources of truth for actual application rules.

### Training baseline (use only if the selected work item does not specify the rules)

For a self-contained exercise, use the following illustrative rules. Treat them as **lab assumptions**, not as confirmed iPatientCare product requirements:

1. A booking must reference an existing synthetic patient and a valid provider.
2. An appointment must have a valid date and start time.
3. The appointment must be in the future, evaluated against a fixed test clock rather than the machine's current time.
4. The appointment must fall within the configured clinic operating hours. For this exercise, use 09:00–17:00.
5. Appointment duration must be a positive value. Use 30 minutes as the standard duration unless the work item or repository specifies otherwise.
6. A patient or provider must not have overlapping appointments.
7. Required fields must not be null, empty, or whitespace-only.
8. Invalid input should be rejected with a clear validation result; do not silently modify the submitted data.

If a real work item or codebase rule conflicts with a training baseline rule, follow the work item and codebase. Record the difference in the lab notes.

## 3. Prerequisites

Before starting, confirm that:

- Claude Code is installed and working in VS Code.
- The participant has opened the correct project repository in the VS Code workspace.
- The Azure DevOps organization is already connected through the Azure DevOps MCP Server.
- The participant can read assigned work items and repository files through the configured tools.
- The repository's test framework and relevant commands are discoverable.
- Git is configured for the participant's repository, if the optional commit/push step will be attempted.

Do not spend lab time configuring the MCP server. That connection is assumed to have been completed in the earlier lab.

## 4. Expected repository deliverables

Claude Code should first inspect the repository and follow its existing naming and folder conventions. The following are suggested locations; adapt them to the project rather than creating a competing structure.

```text
<repository-root>/
├── test-data/                         # or the repository's existing fixtures folder
│   └── appointments.synthetic.json
├── tests/                             # use the existing test folder/framework
│   └── test_appointment_data_validation.*
└── docs/
    └── qa/
        └── appointment-test-data-notes.md
```

Expected contents:

| Deliverable | Expected content |
|---|---|
| Synthetic dataset | Valid and invalid appointment records, each with a unique scenario ID and expected outcome |
| Validation tests | Automated checks for schema, required fields, date/time boundaries, duration, and overlap rules where applicable |
| QA notes | Source work item, extracted rules, assumptions, edge-case rationale, validation results, and open questions |

Use the language and test framework already present in the repository. Do not introduce a new framework or dependency unless the participant receives approval.

---

# 5. Lab execution – 30 minutes

## Task 1: Retrieve and understand the requirement (5 minutes)

Use the existing Azure DevOps MCP connection to locate a relevant assigned work item. Select one appointment-scheduling item where possible. If none is available, select a patient-registration item or use the training baseline in this document.

**Prompt 1 – Find an assigned work item**

```text
Use the connected Azure DevOps MCP Server to list the work items assigned to the
currently authenticated user. Show the ID, title, work-item type, state, and
iteration for each result when available.

Identify the work item most relevant to appointment scheduling. Do not modify
any Azure DevOps work item. Ask me to select one if there are multiple suitable
items. If no suitable item exists, tell me that clearly and do not invent an
Azure DevOps work-item ID.
```

After selecting a work item, ask Claude Code to retrieve its full details.

**Prompt 2 – Extract the requirement and rules**

```text
Retrieve the complete details of Azure DevOps work item <WORK_ITEM_ID>,
including its description, acceptance criteria, discussion, and linked items
when available through the connected MCP tools.

Analyse it for QA test-data design. Extract:
1. Required and optional fields.
2. Field data types, formats, and allowed values.
3. Business rules and validation constraints.
4. Positive, negative, and boundary conditions.
5. Dependencies on patient, provider, clinic, or appointment records.
6. Rules that are ambiguous, missing, or contradictory.

Then inspect the relevant repository files, models, API contracts, validators,
and existing tests to corroborate the rules. Cite the file paths and relevant
symbols you inspected. Separate confirmed requirements from assumptions.
Do not change any files yet.
```

**Checkpoint:** The participant should have a short, evidence-based list of rules. Any rule not supported by the work item or code must be marked as an assumption or an open question.

## Task 2: Design edge cases and synthetic data (8 minutes)

Ask Claude Code to design the dataset before writing it. The dataset should include a useful range of cases, not just many variations of successful records.

**Prompt 3 – Design the test-data matrix**

```text
Using the selected Azure DevOps work item and the repository analysis, design
a test-data matrix for the appointment-scheduling workflow.

Include at least:
- 3 valid/positive scenarios.
- 3 negative scenarios (missing, malformed, or invalid values).
- 3 boundary scenarios (for example, operating-hours boundaries, date
  boundaries, minimum/maximum permitted values, or duration boundaries).
- 2 domain-specific scenarios (for example, patient/provider conflict,
  duplicate booking, or overlapping appointments), where supported by the
  actual requirements.

For every scenario, provide:
- A unique scenario ID.
- The rule or acceptance criterion being tested.
- Input fields and synthetic values.
- Expected outcome: ACCEPT or REJECT.
- A concise reason for the expected outcome.
- Whether the case is based on a confirmed rule or an explicitly labelled
  training assumption.

Use a fixed reference clock for date-related tests so results are deterministic.
Do not use real patient information or real contact details. Do not invent
unsupported business rules without marking them as assumptions.

Show me the proposed matrix for review before creating the files.
```

Review the matrix. Check that it contains valid records as well as deliberately invalid records and that every case has an expected outcome.

**Prompt 4 – Generate the synthetic dataset**

```text
Create the approved appointment test-data matrix as a reusable synthetic
fixture in the repository's existing test-data or fixtures location.

Requirements:
- Follow the repository's existing data format and naming conventions.
- Use clearly fictitious patient IDs such as SYN-PAT-0001 and provider IDs
  such as SYN-PROV-0001.
- Use reserved/example values for email addresses and phone numbers; never use
  real contact details.
- Include a scenario ID, description, input record, expected outcome, and
  expected validation reason for each case.
- Include a fixed reference timestamp or test clock for deterministic date
  validation.
- Keep records independent and easy to identify in test reports.
- Include enough variation to cover the approved edge-case matrix, but avoid
  unnecessary or duplicate records.

Do not change application code, production configuration, or existing test
fixtures. Do not overwrite an existing file. If a suitable fixture already
exists, explain how you will extend it and ask before replacing or changing it.
After creating the fixture, show its path and a brief summary of the scenarios.
```

## Task 3: Validate the dataset against business rules (10 minutes)

The next step is to ensure that the generated data is internally consistent and that each record matches its expected result. Generating data is not sufficient; the dataset must be validated.

**Prompt 5 – Create automated data-validation tests**

```text
Inspect the repository's existing test framework and create automated tests
that validate the synthetic appointment fixture.

Validate, where applicable to the confirmed rules:
1. The fixture can be loaded and parsed.
2. Required fields are present and not blank.
3. Values follow the expected types and formats.
4. Appointment dates and times are evaluated using the fixed test clock.
5. Operating-hours and duration boundaries are handled correctly.
6. Patient/provider references are valid within the synthetic fixture.
7. Overlapping or duplicate bookings are detected when the requirement
   specifies that they must be rejected.
8. Each scenario's actual validation result matches its expected ACCEPT or
   REJECT outcome.

Use the project's existing language, libraries, and test conventions. Reuse
existing validators or test utilities where appropriate. Keep the tests
independent and readable, and do not introduce unnecessary dependencies.

Do not weaken business rules or change expected outcomes merely to make tests
pass. If a rule cannot be validated because required information is missing,
record the limitation and ask for clarification.
Show me the proposed files and test command before executing anything that
changes the application or environment.
```

Review the files and approve the test command. Then run the tests.

**Prompt 6 – Execute and analyse the validation**

```text
Run the relevant automated tests for the synthetic appointment dataset using
the repository's documented test command.

Report:
- Total tests executed, passed, and failed.
- Scenario IDs associated with failures.
- The input condition that caused each failure.
- Whether the failure indicates an invalid fixture, a test defect, an
  implementation defect, or an unresolved requirement.
- The smallest recommended correction.

Do not silently edit the data, assertions, or application code. Explain the
root cause and propose a correction first. After I approve a correction,
apply it and rerun the relevant tests.
```

**Checkpoint:** The participant should have an executable validation suite and a clear pass/fail report. A failed test is useful evidence; it must not be hidden by changing the expected result without justification.

## Task 4: Document, review, and save the results (5 minutes)

**Prompt 7 – Produce QA notes and review the changes**

```text
Create or update a QA note for this lab using the repository's documentation
conventions. Include:
- Azure DevOps work-item ID and title.
- Confirmed business rules and their source.
- Training assumptions and unresolved questions.
- Synthetic dataset file path and scenario count by category.
- Validation test file path and command used.
- Test execution summary and any failures or limitations.
- A short recommendation for additional data coverage.

Then review all changes made during this lab. Check for real patient data,
production data, credentials, tokens, secrets, personal contact details, and
unnecessary files. Confirm that all patient records are synthetic.

Show me the Git diff and a concise change summary. Do not commit or push until
I explicitly approve.
```

After reviewing the diff, participants may complete the optional Git activity:

**Optional Prompt – Commit and push the lab artefacts**

```text
Prepare the reviewed synthetic test-data, validation tests, and QA notes for
version control.

1. Check the current branch and working-tree status.
2. Create a descriptive feature branch, for example:
   qa/lab-5-synthetic-appointment-data
3. Stage only the files created or changed for this lab.
4. Show the staged diff and proposed commit message.
5. Wait for my approval before committing or pushing.
6. After approval, commit and push the branch to the configured remote.
7. Provide the branch name, commit ID, and pushed file list.

Do not push directly to the main or protected branch. Do not create or merge a
pull request unless I explicitly request it.
```

---

## 6. Expected outcome / submission checklist

At the end of 30 minutes, participants should be able to demonstrate the following:

- [ ] Retrieved and selected a relevant assigned Azure DevOps work item using MCP.
- [ ] Extracted the data fields, acceptance criteria, and business rules.
- [ ] Distinguished confirmed rules from assumptions and open questions.
- [ ] Designed positive, negative, boundary, and domain-specific scenarios.
- [ ] Generated a reusable synthetic appointment dataset.
- [ ] Created automated checks to validate the generated data.
- [ ] Executed the validation tests and analysed the results.
- [ ] Added QA notes and reviewed the Git diff.
- [ ] Kept all data synthetic and free from PHI, secrets, and production records.
- [ ] Optionally committed and pushed the approved artefacts on a feature branch.

**Minimum submission:** One synthetic dataset, one automated data-validation test file (or an extension to an existing test suite), and one QA note documenting the source rules, assumptions, and validation outcome.

## 7. Bonus challenges (after the 30-minute lab)

Choose one challenge if time permits:

1. **Data variation at scale:** Generate a larger deterministic dataset with controlled variations. Explain how duplicate and conflicting records are prevented or intentionally introduced for negative testing.
2. **Patient registration edge cases:** Create synthetic records covering missing mandatory fields, invalid date formats, age boundaries, invalid identifiers, and duplicate-registration conditions where supported by requirements.
3. **Appointment conflict testing:** Generate a set of appointments for multiple synthetic patients and providers, including overlapping and non-overlapping time slots. Validate conflict detection.
4. **Data minimisation review:** Ask Claude Code to inspect the fixtures and recommend removal of fields that are not needed for the tests.
5. **Reusable data factory:** Create a small reusable fixture factory or builder that produces deterministic synthetic records, while keeping scenario-specific expected outcomes explicit.
6. **Coverage gap analysis:** Compare the test-data matrix with the acceptance criteria and report rules that still have no positive, negative, or boundary coverage.

## 8. Important instructions for participants

- Treat Azure DevOps work items and repository code as the source of truth; do not invent requirements.
- Label every training assumption clearly and record unanswered questions for the product owner or analyst.
- Keep generated data deterministic so that tests produce repeatable results.
- Do not use real patient details, PHI, production exports, credentials, or secrets in prompts, fixtures, logs, or commits.
- Review Claude Code's proposed file changes and commands before execution.
- Do not overwrite existing fixtures or modify application behaviour as part of this data-generation lab without approval.
- Do not commit or push until the Git diff has been reviewed and explicitly approved.

---

**End of Lab 5 – Synthetic Test Data and Edge Case Generation**
