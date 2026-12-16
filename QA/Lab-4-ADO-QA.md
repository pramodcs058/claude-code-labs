# Lab 4 – QA Engineering with Claude Code, Azure DevOps MCP, and Git

## Lab at a glance

| Item | Details |
|---|---|
| **Audience** | QA engineers, test analysts, SDETs, and developers supporting quality engineering |
| **Duration** | 30–45 minutes |
| **Tools** | Claude Code in VS Code, Azure DevOps organization/project, Azure DevOps MCP server, Git, and the team's project repository |
| **Working style** | Prompt-driven, repository-aware, human-reviewed |
| **Primary outcome** | Retrieve work items assigned to the signed-in participant, create scenario-based test cases, commit the test-case document, and push a branch to the participant's repository |

## 1. Business scenario

Your team manages product requirements and delivery work in Azure Boards. A QA engineer needs to understand the work assigned to them, interpret the user story and acceptance criteria, identify positive and negative test scenarios, and maintain test documentation alongside the application source code.

In this lab, you will use **Claude Code** to work across two sources of context:

1. **Azure DevOps through MCP** – retrieve assigned work items and inspect their descriptions, acceptance criteria, status, and related items.
2. **The local Git repository** – understand the project's structure and conventions, create QA artefacts, review the change, and push it to a remote branch.

The goal is not to let AI invent requirements or blindly modify the repository. Claude Code should use the actual work-item content and repository conventions, identify uncertainty, and ask for human review where needed.

## 2. Learning objectives

By completing this lab, participants will be able to:

- Use Claude Code to inspect the current repository and discover available Azure DevOps MCP capabilities.
- Retrieve Azure Boards work items assigned to the signed-in user.
- Analyse a user story, feature, bug, and acceptance criteria before designing tests.
- Generate structured, traceable test cases for a selected scenario.
- Review test coverage and identify requirement gaps, ambiguity, and edge cases.
- Store test cases in the repository using its existing documentation conventions.
- Use Git to review, commit, and push the test artefact on a feature branch.
- Produce a concise hand-off or pull-request summary for the QA and development teams.

## 3. Prerequisites and setup

Before starting, confirm the following:

- Claude Code is installed and working in VS Code.
- You have opened the **root folder of your project repository** in VS Code.
- The repository is cloned locally and has a configured Git remote.
- You can authenticate to your Azure DevOps organization and project.
- The Azure DevOps MCP server is configured in Claude Code and authorized to access the required organization/project.
- Your Git identity and remote authentication are configured so you can push a branch.
- You have at least one work item assigned to your Azure DevOps identity. A user story or product backlog item with acceptance criteria is ideal.

> **Important:** MCP tool names and available operations depend on the Azure DevOps MCP server and its configuration. Ask Claude Code to inspect the tools that are actually available. Do not assume a tool exists merely because it is mentioned in this lab.

### Repository and Azure DevOps placeholders

Use these values when a prompt asks you to provide context:

| Placeholder | Example / instruction |
|---|---|
| `<ADO_ORGANIZATION>` | Your Azure DevOps organization name |
| `<ADO_PROJECT>` | Your Azure DevOps project name |
| `<REPOSITORY>` | The repository currently open in VS Code |
| `<WORK_ITEM_ID>` | ID of the selected work item, for example `12345` |
| `<BRANCH_NAME>` | `qa/test-cases-<WORK_ITEM_ID>` |

Never paste a Personal Access Token, password, client secret, or other credential into a prompt or repository file. Use the approved authentication mechanism configured for your MCP server and Git client.

## 4. End-to-end workflow

```mermaid
flowchart TD
    A[Open project in VS Code] --> B[Verify Claude Code and ADO MCP]
    B --> C[Fetch work items assigned to me]
    C --> D[Select a work item and inspect details]
    D --> E[Analyse scenario and acceptance criteria]
    E --> F[Generate test cases and traceability]
    F --> G[Review gaps and improve test coverage]
    G --> H[Save test cases in the repository]
    H --> I[Review Git diff and validate artefacts]
    I --> J[Create commit on a feature branch]
    J --> K[Push branch to remote]
    K --> L[Prepare PR summary for review]
```

## 5. Lab execution

### Task 1 – Verify the project and MCP environment (3–5 minutes)

Open Claude Code from the repository root and run the following prompt.

**Prompt 1: Environment discovery**

```text
Act as a senior QA automation engineer assisting me with this repository.

First, inspect the current project without changing any files.

1. Identify the repository root, primary application/module structure, languages,
   frameworks, build tools, and test frameworks.
2. Identify existing test folders, test naming conventions, test data locations,
   and any QA or contribution documentation.
3. Check which Azure DevOps MCP tools and operations are currently available
   in this Claude Code session. Group the available capabilities into:
   - Identity / organization / project discovery
   - Work item retrieval and search
   - Work item updates or comments
   - Test case management, if supported
   - Pull request or repository operations, if supported
4. Confirm whether the configured MCP connection can access my Azure DevOps
   organization and project. Use the configured connection; do not ask me to
   paste credentials.
5. Do not create, edit, delete, commit, or push anything.

Return a concise environment readiness report. Clearly identify anything that
could not be verified. Do not invent MCP tools or project details.
```

**Expected output:** Repository overview, test-framework discovery, available MCP capabilities, and any setup blockers.

**Checkpoint:** Do not proceed to the Azure Boards tasks until the MCP connection is available. If it is unavailable, resolve the connection using your organization's approved setup instructions. Do not simulate retrieved work items.

### Task 2 – Retrieve work items assigned to you (4–6 minutes)

**Prompt 2: Fetch my assigned work items**

```text
Use the Azure DevOps MCP tools available in this session to retrieve work items
assigned to the currently authenticated Azure DevOps user.

Organization: <ADO_ORGANIZATION>
Project: <ADO_PROJECT>

Requirements:
1. Resolve the current authenticated user's identity through the available
   Azure DevOps MCP capability, if supported. Do not assume my display name.
2. Retrieve my assigned work items that are not in a completed/closed state.
   Include the work item ID, title, type, state, priority, area path, iteration,
   assigned-to identity, and relevant tags when available.
3. Include user stories/product backlog items, bugs, and tasks where available.
4. Return a compact table grouped by work item type.
5. For each item, provide a link to the Azure DevOps work item if the MCP
   response provides enough information to construct or return a valid link.
6. Do not modify any work item.
7. Report the query/filter used and any limitations in the returned data.

If the current identity cannot be resolved, stop and ask me for the exact
Azure DevOps identity to use. Do not silently query another user's work items.
```

**Expected output:** A list of active or otherwise non-completed work items assigned to the participant.

**Checkpoint:** Select one user story/product backlog item that has a meaningful scenario and acceptance criteria. Record its ID as `<WORK_ITEM_ID>`.

### Task 3 – Inspect and understand the selected work item (3–5 minutes)

**Prompt 3: Analyse the selected work item**

```text
Retrieve the complete available details for Azure DevOps work item
<WORK_ITEM_ID> from project <ADO_PROJECT> using the configured MCP connection.

Inspect the work item and, where supported, its relevant parent, child,
related, or linked work items. Focus on:
- Title and work item type
- Description / user story
- Acceptance criteria
- Business rules and validation rules
- Dependencies and linked items
- Comments or discussion that clarify expected behaviour
- Current state, priority, tags, and area/iteration context

Then produce:
1. A plain-language summary of the user/business need.
2. The actor, goal, and expected business outcome.
3. A numbered list of explicit requirements extracted from the work item.
4. A list of assumptions, ambiguities, contradictions, and missing information.
5. A list of testable acceptance criteria, preserving the source wording where
   useful and assigning stable labels such as AC-01, AC-02, and AC-03.
6. A list of related work items that may affect the test scope.

Separate facts found in Azure DevOps from your interpretations. Do not invent
business rules. Do not update the work item.
```

**Expected output:** A requirement analysis that distinguishes source facts from assumptions and identifies testable acceptance criteria.

**Checkpoint:** Review the analysis. Correct any misunderstanding before asking Claude Code to generate test cases.

### Task 4 – Generate detailed test cases for the scenario (6–8 minutes)

**Prompt 4: Design functional test cases**

```text
Act as an experienced QA lead. Based only on the retrieved Azure DevOps work
item <WORK_ITEM_ID>, its acceptance criteria, and the repository context,
design a thorough set of functional test cases.

Cover applicable scenarios across:
- Positive / happy path
- Negative and invalid-input cases
- Boundary and limit conditions
- Required-field and data-validation rules
- State transitions and business-rule combinations
- Authorization / role-based access, where relevant
- Error handling and recovery
- Regression risks and important integration points
- Accessibility, usability, or compatibility checks where relevant to the feature

For every test case, provide:
- Test Case ID (format: TC-<WORK_ITEM_ID>-001, increment sequentially)
- Test title
- Requirement / acceptance criterion reference (AC-01, AC-02, etc.)
- Test type (functional, negative, boundary, security, integration, regression,
  accessibility, or other applicable type)
- Priority (P0/P1/P2/P3) with a brief rationale
- Preconditions
- Test data (use safe, clearly identified sample data)
- Numbered execution steps
- Expected result for each important outcome
- Automation suitability (Yes / No / Candidate) and reason

Rules:
1. Every explicit acceptance criterion must be covered by one or more test cases.
2. Include negative and boundary scenarios only where supported by the feature's
   behaviour; label any proposed scenario that needs product-owner confirmation.
3. Do not invent endpoints, screens, roles, data fields, or business rules.
4. Avoid duplicate test cases. Keep steps reproducible and results observable.
5. Highlight missing information rather than disguising assumptions as facts.

Present the test cases in a structured Markdown table or clearly separated
sections. Finish with a requirement-to-test traceability matrix and a list of
open questions for the product owner or developer.
Do not write any files yet.
```

**Expected output:** Detailed test cases, coverage of acceptance criteria, and a traceability matrix.

**Checkpoint:** Check that every test has an observable expected result and can be executed by another tester. Ask Claude Code to revise weak or duplicate cases before saving them.

### Task 5 – Review test quality and coverage (3–5 minutes)

**Prompt 5: QA review of generated test cases**

```text
Review the proposed test cases for Azure DevOps work item <WORK_ITEM_ID> as
an independent QA reviewer.

Evaluate:
1. Acceptance-criteria coverage and traceability.
2. Missing positive, negative, boundary, and error-handling scenarios.
3. Duplicate, overlapping, vague, or non-deterministic test cases.
4. Preconditions and test data completeness.
5. Whether each expected result is specific, measurable, and observable.
6. Whether test priority reflects business risk and user impact.
7. Whether any test depends on an assumption not confirmed by the work item.
8. Which tests are good candidates for automation and why.

Return:
- Defects in the test design, with the affected Test Case IDs.
- Recommended changes.
- New test cases, if genuinely needed, using the next available IDs.
- An updated coverage matrix.
- Open questions that must be clarified by the product owner or developer.

Do not remove a valid scenario merely to reduce the test count. Do not modify
Azure DevOps or repository files.
```

**Expected output:** Reviewed test cases with improved coverage and a list of unresolved questions.

### Task 6 – Save test cases in the repository (3–5 minutes)

The preferred location is the repository's existing QA/test documentation structure. If no convention exists, use the suggested structure below.

```text
<repository-root>/
└── test-cases/
    ├── README.md
    └── ADO-<WORK_ITEM_ID>-test-cases.md
```

**Prompt 6: Create the test-case artefact**

```text
Create a Markdown test-case document for Azure DevOps work item
<WORK_ITEM_ID> in this repository.

Before writing:
1. Re-check the repository's existing documentation and QA conventions.
2. Prefer an existing test-case folder and naming convention if one exists.
3. If no suitable location exists, create:
   test-cases/ADO-<WORK_ITEM_ID>-test-cases.md
4. Do not overwrite an existing file. If the target already exists, inspect it
   and ask me how to proceed before replacing or merging content.

The document must include:
- Work item ID, title, type, project, and source link when available
- Business scenario and scope
- Requirements and acceptance criteria (AC-01, AC-02, ...)
- Preconditions and test environment notes
- Test cases with all agreed fields and execution steps
- Requirement-to-test traceability matrix
- Automation candidates
- Assumptions, exclusions, dependencies, and open questions
- Review date or generated-on date only if the environment provides a reliable date

Use the latest QA-reviewed test cases, not an earlier draft. Keep the language
clear and execution-ready. Do not add credentials, tokens, personal data, or
production secrets. Do not change application code or Azure DevOps work items.
After writing, show me the exact file path and a concise summary of its contents.
```

**Expected output:** A test-case Markdown file stored in the repository.

### Task 7 – Validate the artefact and repository changes (3–4 minutes)

**Prompt 7: Validate the saved test documentation**

```text
Validate the test-case document created for Azure DevOps work item
<WORK_ITEM_ID>.

Check that:
- All test case IDs are unique and sequential.
- Every acceptance criterion maps to at least one test case, or is explicitly
  marked as requiring clarification.
- All test cases contain preconditions, test data where applicable, steps,
  and expected results.
- The document has no broken Markdown tables, empty sections, or placeholders
  that should have been populated from the work item.
- No secrets, tokens, credentials, or sensitive production data are present.
- The file follows the repository's existing conventions.

Compare the document with the source work item again if MCP access is available.
Report validation findings and fix only documentation defects that are clearly
safe to correct. Do not alter application code or Azure DevOps data.
Finally, show the changed-file list and Git diff summary. Do not commit or push.
```

**Expected output:** A validated artefact and a focused Git diff containing only the intended QA documentation changes.

### Task 8 – Create a feature branch, commit, and push (4–6 minutes)

> **Git safety:** Push the QA document on a new feature branch. Never push directly to `main`, `master`, or a protected branch. Never use force push. Do not include unrelated local changes.

**Prompt 8A: Prepare the branch and commit**

```text
Prepare the reviewed test-case document for a Git commit.

1. Inspect the current branch, Git status, configured remotes, and recent
   commit-message conventions.
2. Preserve any unrelated pre-existing changes. Do not stage them.
3. Create and switch to branch:
   qa/test-cases-<WORK_ITEM_ID>
   If the branch already exists, inspect it and ask me before reusing it.
4. Stage only the reviewed test-case document and any directly required QA
   index file that was created as part of this lab.
5. Show the staged file list and full staged diff.
6. Check for secrets and accidental unrelated changes.
7. Propose a commit message such as:
   test(qa): add test cases for ADO-<WORK_ITEM_ID>

Do not commit until I review and explicitly approve the staged changes.
Do not push yet.
```

After reviewing the staged diff, approve the commit in Claude Code.

**Prompt 8B: Push the approved branch**

```text
The local commit for Azure DevOps work item <WORK_ITEM_ID> has been reviewed
and approved.

Before pushing:
1. Confirm the current branch is qa/test-cases-<WORK_ITEM_ID>.
2. Confirm the commit contains only the intended QA artefacts.
3. Confirm the configured remote points to my intended repository.
4. Confirm the working tree does not contain unrelated changes.

Then push this branch to the configured remote using the normal safe push
operation. Do not force-push and do not push to a protected/default branch.
If authentication fails, stop and explain the issue; do not request that I paste
credentials into the conversation.

After a successful push, report the remote, branch name, commit ID, and the
files included. Provide a pull-request URL only if the Git provider returns a
valid URL or the URL can be reliably obtained from available repository data.
```

**Expected output:** A remote branch containing the reviewed test-case document. The participant should verify the branch in the Git hosting platform.

### Task 9 – Prepare a pull-request / QA hand-off summary (2–3 minutes)

**Prompt 9: Generate the PR summary**

```text
Prepare a concise pull-request description for the QA test-case document
created for Azure DevOps work item <WORK_ITEM_ID>.

Include:
- Summary of the work item and the QA artefact added
- Test design approach and scenario categories covered
- Acceptance criteria covered and traceability outcome
- Automation candidates identified
- Assumptions, exclusions, and open questions
- Validation performed
- Relevant Azure DevOps work item reference
- Any follow-up required from the developer or product owner

Use only verified information from the work item, repository, and Git changes.
Do not claim that tests were executed or automated unless that actually happened.
Do not create the pull request unless I explicitly ask you to do so.
```

**Expected output:** A review-ready PR description that links the test documentation to its Azure Boards requirement.

## 6. Additional QA challenges

Complete one or more of these challenges if time permits. Use the same discover → analyse → generate → review → save → validate workflow.

### Challenge A – Analyse all assigned bugs and propose regression coverage

```text
Use Azure DevOps MCP to retrieve bugs assigned to the authenticated user in
<ADO_PROJECT> that are not completed. Do not update them.

For each bug, inspect its description, reproduction steps, expected result,
actual result, severity/priority, and related work items where available.
Create a regression-analysis report containing:
- Bug ID and concise summary
- Preconditions and affected component
- Reproduction scenario
- Proposed validation test
- Regression scenarios for nearby or dependent functionality
- Missing diagnostic information
- Suggested automation suitability

Do not invent reproduction steps or claim a bug is fixed. Save the report under
the repository's existing QA documentation convention, or use
qa/reports/assigned-bug-regression-analysis.md if no convention exists.
Do not overwrite an existing file.
```

### Challenge B – Create a requirement-to-test traceability matrix

```text
For Azure DevOps work item <WORK_ITEM_ID>, compare the source acceptance
criteria with the test cases in the repository.

Create a traceability matrix with:
- Acceptance criterion ID and source wording/summary
- Linked Test Case IDs
- Coverage status: Covered / Partially covered / Not covered / Needs clarification
- Risk or gap
- Recommended action

Identify orphan test cases that do not trace to a requirement and requirements
that have no test coverage. Do not alter the source work item. Save the matrix
beside the test-case document without overwriting an existing file.
```

### Challenge C – Generate automation candidates using the existing test framework

```text
Inspect the repository and identify the current automated test framework,
project conventions, fixtures, setup/teardown patterns, and test execution
commands.

For the automation-suitable test cases associated with <WORK_ITEM_ID>:
1. Map each candidate to the existing framework and test folder.
2. Identify required fixtures, mocks, test data, and dependencies.
3. Propose an automation plan with a mapping from Test Case ID to automated
   test name.
4. Implement one small representative test only if the required application
   behaviour, test environment, and fixtures are clear from the repository.
5. Follow existing coding conventions and do not add a new framework or
   dependency without asking me.
6. Run the narrowest relevant test command, report the actual result, and do
   not claim success if the test could not run.

Do not modify production code just to make a test pass. Ask before changing
shared fixtures or configuration.
```

### Challenge D – Analyse acceptance-criteria gaps before development starts

```text
Act as a QA analyst reviewing Azure DevOps work item <WORK_ITEM_ID> before
implementation begins.

Assess whether the story is testable and sufficiently defined. Review the
business goal, actor, scope, acceptance criteria, validation rules, error
handling, permissions, data conditions, dependencies, and non-functional
expectations where relevant.

Return:
- Ambiguous or untestable statements
- Missing acceptance criteria
- Questions for the product owner
- Risks if development proceeds without clarification
- Suggested measurable acceptance criteria, clearly labelled as proposals

Do not update the work item. Do not present proposed criteria as approved
requirements. Save a review report only after showing me the proposed content.
```

### Challenge E – Review a pull request from a QA perspective

```text
Use the available Azure DevOps MCP capabilities to inspect pull request
<PR_ID> in <ADO_PROJECT>, if the connection supports it.

Review the change from a QA perspective:
- Identify changed application areas and affected behaviours.
- Locate related work items and acceptance criteria where available.
- Identify test files added, changed, or missing.
- Compare the implementation scope with the stated requirements.
- Suggest positive, negative, boundary, integration, and regression checks.
- Identify risky areas that may need exploratory testing.

Separate evidence from hypotheses. Reference file paths and changed components.
Do not approve, complete, abandon, or modify the pull request. Do not post
comments unless I explicitly approve the exact comment text.
```

### Challenge F – Create a test execution summary from actual results

```text
Using the test execution results I provide or the test reports available in
this repository, prepare a QA execution summary for work item <WORK_ITEM_ID>.

Include total tests, passed, failed, blocked, and not-run counts only when
those values are present in the source results. List failed tests with their
failure evidence, environment, and linked defect if known. Highlight coverage
limitations and release risks. Do not infer missing counts or claim a test ran
when there is no execution evidence.

Save the report in the existing QA report location without overwriting any
existing report.
```

## 7. Suggested test-case document format

Use this as a reference when reviewing the generated Markdown file.

```markdown
# Test Cases – ADO-<WORK_ITEM_ID>: <WORK_ITEM_TITLE>

## Work item overview
- Project:
- Work item type:
- Work item ID:
- Source link:
- Scope:

## Requirements and acceptance criteria
| AC ID | Acceptance criterion | Source / notes |
|---|---|---|
| AC-01 | ... | ... |

## Test cases
### TC-<WORK_ITEM_ID>-001 – <Test title>
- **Acceptance criteria:** AC-01
- **Test type:** Functional
- **Priority:** P1
- **Automation suitability:** Candidate – reason
- **Preconditions:** ...
- **Test data:** ...

**Steps and expected results**
| Step | Action | Expected result |
|---|---|---|
| 1 | ... | ... |

## Traceability matrix
| Acceptance criterion | Test Case IDs | Coverage |
|---|---|---|
| AC-01 | TC-... | Covered |

## Assumptions and open questions
- ...

## Automation candidates
- ...
```

## 8. Completion criteria

The primary lab is complete when you can demonstrate all of the following:

- [ ] Claude Code can inspect the current repository.
- [ ] The Azure DevOps MCP connection is verified and the available tools are identified.
- [ ] You retrieved work items assigned to the authenticated Azure DevOps user.
- [ ] You selected one work item and inspected its description and acceptance criteria.
- [ ] You generated positive, negative, and boundary test cases where applicable.
- [ ] You reviewed test quality and created an acceptance-criteria traceability matrix.
- [ ] You saved the QA document in the repository without overwriting existing work.
- [ ] You reviewed the Git diff and confirmed that no unrelated files or secrets were staged.
- [ ] You committed the approved changes on a feature branch.
- [ ] You pushed the branch and can show it in the remote repository.
- [ ] You generated a concise PR / QA hand-off summary.

## 9. Expected deliverables

At the end of the lab, each participant should have:

1. A list of work items assigned to their Azure DevOps identity.
2. An analysed user story / product backlog item with explicit acceptance criteria and open questions.
3. A set of detailed test cases with unique IDs and requirement traceability.
4. A QA test-case document committed in the project repository.
5. A remote feature branch containing the approved document.
6. A pull-request description or QA hand-off summary.

Suggested final repository structure (adapt it to existing project conventions):

```text
<repository-root>/
├── test-cases/
│   ├── README.md
│   └── ADO-<WORK_ITEM_ID>-test-cases.md
└── qa/
    └── reports/
        └── assigned-bug-regression-analysis.md   # Optional challenge output
```

## 10. Troubleshooting and safe-use guidance

| Issue | What to do |
|---|---|
| Azure DevOps MCP tools are not visible | Check that the correct MCP server is configured, enabled, and authorized in Claude Code. Re-check the server's setup guide and restart/reload the Claude Code session if required. |
| Authentication or permission error | Confirm that the signed-in identity has access to the organization, project, work items, and repository. Do not paste tokens into prompts. |
| No work items are returned | Confirm the active Azure DevOps identity, project, assignment, and state filters. Ask the participant to verify the work item in Azure Boards. Do not fabricate results. |
| Work item has no acceptance criteria | Ask Claude Code to list clarification questions and proposed criteria separately. Do not treat proposed criteria as approved requirements. |
| Test cases are too generic | Provide the relevant business rules, valid/invalid examples, roles, and expected behaviour from the approved requirements. Ask for observable expected results and traceability. |
| Repository has no test-case folder | Ask Claude Code to inspect conventions first. Use the suggested `test-cases/` path only when no existing convention applies. |
| Git push is rejected | Check remote URL, branch permissions, branch policies, and authentication. Do not force-push or bypass repository policies. |
| Claude Code proposes destructive or broad changes | Stop and narrow the task. Review the proposed diff and authorize only the intended file operations. |

### QA and repository safety rules

- Treat Azure DevOps work items and repository files as the source of truth; do not invent requirements.
- Keep the initial Azure DevOps activities read-only. This lab does not require updating or closing work items.
- Do not expose credentials, secrets, customer data, or production data in prompts or generated files.
- Review generated test cases before saving them. AI-generated test cases are proposals until reviewed by the QA team.
- Do not overwrite files or stage unrelated changes.
- Commit and push only to a participant-owned or authorized feature branch.
- Never force-push or bypass branch policies.
- Do not claim tests were executed, passed, or automated unless there is actual execution evidence.

---

**Lab outcome:** Use Claude Code as a repository-aware QA assistant that connects requirement analysis in Azure DevOps with practical test design, traceability, version-controlled QA documentation, and a reviewable Git contribution.
