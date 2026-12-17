# Lab 5: Defect Analysis, Root Cause Identification, and Leakage Reduction with Claude Code

**Module:** 5 – Defect Analysis and Leakage Reduction  
**Duration:** 30 minutes  
**Tools:** Claude Code in VS Code, connected Azure DevOps MCP Server, project repository, existing test framework, and available logs/test reports  
**Scenario:** iPatientCare – Patient Registration / Appointment Scheduling  
**Level:** Intermediate  

---

## 1. Lab objective

In this lab, participants will use Claude Code and the already-configured Azure DevOps MCP connection to investigate a high-severity defect. They will correlate the Azure DevOps bug with related requirements, test cases, execution evidence, application logs, and relevant code changes; develop an evidence-based root cause analysis; add a regression test; and identify gaps that may have allowed the defect to escape earlier testing.

By the end of this lab, participants should be able to:

- Retrieve a high-severity Azure DevOps Bug work item and its related work items using MCP.
- Analyse the bug description, reproduction steps, expected and actual results, severity, and acceptance criteria.
- Correlate available logs, test failures, source code, and recent Git changes.
- Separate verified evidence from hypotheses and identify the most likely root cause.
- Generate and execute a focused regression test using the repository's existing automation framework.
- Identify missing test coverage and recommend preventive actions to reduce future defect leakage.
- Produce a concise, traceable defect-analysis report in the repository.

> **Safety and governance:** Use synthetic records and sanitised logs only. Do not use real patient information, PHI, credentials, access tokens, production secrets, or unredacted production logs. Do not modify or close Azure DevOps work items, change application behaviour, or push code without reviewing the proposed changes and obtaining the required approval.

## 2. Business scenario

A high-severity defect has been reported in the iPatientCare workflow. For example, an appointment may be accepted despite a conflicting booking, a required patient field may not be validated, or an API may return an incorrect status for an invalid request.

The participant acts as the QA engineer responsible for investigating the defect and preventing recurrence. The actual Azure DevOps Bug and repository are the sources of truth. The examples in this document are illustrative only; participants must not assume that any example defect exists in their project.

The investigation should answer five questions:

1. **What failed?** Understand the reported behaviour and its impact.
2. **How can it be reproduced?** Identify reliable preconditions, inputs, and steps.
3. **Why did it fail?** Correlate available evidence and identify the root cause.
4. **How do we prevent recurrence?** Add or improve automated regression coverage.
5. **Why did it escape?** Identify the test or process gap and recommend preventive action.

## 3. Prerequisites

Before starting, confirm that:

- Claude Code is working in VS Code and the correct project repository is open.
- The Azure DevOps organization is already connected through the Azure DevOps MCP Server.
- The participant can read Azure DevOps Bug work items and linked items through the available MCP tools.
- The repository contains the relevant application code and, ideally, automated tests, test results, logs, or CI artifacts.
- The participant can run the existing test suite or a focused test command.
- Git is available if the optional branch/commit/push activity is attempted.

Do not spend lab time configuring MCP. This lab assumes the connection was established in an earlier exercise.

## 4. Expected repository deliverables

Claude Code must first inspect the repository and follow its existing folder structure and naming conventions. The following is a suggested structure, not a requirement to create duplicate folders or frameworks.

```text
<repository-root>/
├── tests/                                  # existing automated test location
│   └── regression/                         # use existing convention if present
│       └── test_<defect-scenario>.*
└── docs/
    └── qa/
        └── defect-analysis/
            └── bug-<ADO-ID>-analysis.md
```

| Deliverable | Expected content |
|---|---|
| Defect analysis report | Bug summary, reproduction, impact, evidence reviewed, root cause, confidence, and open questions |
| Regression test | A focused automated test that fails for the defect condition and passes when the expected behaviour is implemented |
| Coverage-gap analysis | Requirement-to-test mapping, missing scenarios, and explanation of how the defect may have escaped |
| Prevention recommendations | Specific test, review, monitoring, or process improvements |

Do not create a new test framework or add dependencies merely for this lab. Reuse the project's existing language, test framework, fixtures, and conventions.

---

# 5. Lab execution – 30 minutes

## Task 1: Retrieve and select a high-severity defect (4 minutes)

Use Azure DevOps MCP to find a Bug assigned to the current user. Prefer an active or recently resolved high-severity defect in patient registration or appointment scheduling. If no suitable assigned Bug exists, search for a high-severity Bug in the current project. If the participant has no permission to query the required fields, use a Bug ID supplied by the facilitator. Never invent a work-item ID.

**Prompt 1 – Find a suitable Azure DevOps Bug**

```text
Use the already-connected Azure DevOps MCP Server to find Bug work items
assigned to the currently authenticated user in the current project.

Return the work-item ID, title, state, assigned-to value, severity, priority,
area path, iteration path, and created/changed dates when those fields are
available.

Prioritise a high-severity Bug related to patient registration or appointment
scheduling. If there are multiple suitable Bugs, show the candidates and ask
me to select one. If there is no assigned Bug, search the current project for
an appropriate high-severity Bug and clearly identify that it is not assigned
to me.

Do not create, edit, comment on, transition, or close any Azure DevOps work
item. Do not invent IDs or field values. Tell me which fields or relationships
are unavailable through the connected MCP tools.
```

After selecting a Bug, retrieve its complete details and related items.

**Prompt 2 – Build the defect context**

```text
Retrieve Azure DevOps Bug <BUG_ID> using the connected MCP Server.

Collect the available:
- Description and reproduction steps.
- Expected result and actual result.
- Severity, priority, state, area path, and iteration path.
- Discussion or history relevant to the defect.
- Linked user stories, features, requirements, tasks, test cases, and related Bugs.
- Any linked pull requests, builds, or test runs, if exposed by the available tools.

Summarise the defect in plain language. Identify the affected user journey,
preconditions, inputs, and business rules. List missing or ambiguous information
as questions; do not fill gaps with assumptions.

Do not modify Azure DevOps. Keep the Bug ID and source links/references in the
summary so the investigation remains traceable.
```

**Checkpoint:** The participant has selected a real project Bug and can explain its reported behaviour, expected behaviour, severity, and related requirement.

## Task 2: Collect evidence and investigate root cause (8 minutes)

Ask Claude Code to inspect the repository and available evidence. Evidence can include application code, validators, API handlers, recent commits, automated tests, test reports, and sanitised logs. Availability depends on the repository and MCP permissions.

**Prompt 3 – Evidence-led technical investigation**

```text
Investigate Azure DevOps Bug <BUG_ID> using the work-item context already
retrieved. Work in read-only investigation mode first.

Inspect the repository for the affected workflow. Identify relevant:
- API endpoints, controllers, services, validators, and data models.
- UI components or client-side validation, if relevant.
- Existing unit, API, integration, and UI tests.
- Test fixtures and test-data builders.
- Sanitised application logs, stack traces, test reports, or CI outputs available
  in the workspace.
- Recent Git commits and diffs related to the affected files, where useful.

Trace the reported behaviour through the code. Correlate each finding with an
exact file path, symbol, test name, log excerpt, commit, or Azure DevOps item.
Do not claim that you inspected logs, builds, test runs, or linked items that
are not available.

Create an evidence table with:
1. Observation.
2. Source/evidence reference.
3. What it confirms.
4. What it does not prove.

Separate verified facts, plausible hypotheses, and unanswered questions.
Do not change application code or tests in this step.
```

**Prompt 4 – Root cause analysis**

```text
Based only on the evidence collected for Bug <BUG_ID>, prepare a structured
root cause analysis.

Include:
1. Defect statement and user/business impact.
2. Preconditions and minimal reproduction sequence.
3. Expected versus actual behaviour.
4. Technical failure point and the most likely root cause.
5. Contributing factors (for example, missing validation, an unhandled state,
   incorrect error handling, a data condition, concurrency, or a test gap),
   but only where supported by evidence.
6. Evidence supporting and contradicting each hypothesis.
7. Confidence level: high, medium, or low, with justification.
8. Additional logs, test results, or clarification needed to confirm the cause.

Do not state a hypothesis as a confirmed root cause. If the available evidence
is insufficient, say so and list the next diagnostic action. Do not change any
files or Azure DevOps work items.
```

**Checkpoint:** The participant can explain the most likely root cause and point to evidence. A confident-sounding explanation without supporting evidence does not pass this checkpoint.

## Task 3: Add and run a regression test (10 minutes)

The regression test should capture the precise failure condition. It should fail when the defect is present and pass when the expected behaviour is correctly implemented. Do not modify production/application code just to make the new test pass.

**Prompt 5 – Identify the missing test coverage**

```text
Review the existing tests related to Bug <BUG_ID> and its linked requirement.

Identify:
- Which acceptance criterion or business rule is affected.
- Which existing tests cover the normal path.
- Which negative, boundary, state-transition, data, or integration scenario
  is missing or insufficient.
- At which test level the defect should be caught (unit, API, integration,
  UI, or end-to-end) and why.
- Whether the current tests assert the important outcome, status code, error
  message, persisted state, or side effect.

Create a requirement-to-test coverage table. Recommend the smallest useful set
of regression tests that would have detected this defect before release.
Do not assume that a test exists unless you find it in the repository or linked
Azure DevOps records. Do not edit files yet.
```

**Prompt 6 – Generate the targeted regression automation**

```text
Now create a focused regression test for Azure DevOps Bug <BUG_ID>.

Before editing:
- Follow the repository's existing test framework and naming conventions.
- Reuse existing fixtures, helpers, setup, and assertion patterns.
- Confirm the proposed file path and test approach.
- Do not introduce a new framework or dependency.

The test must:
- Reproduce the defect condition using synthetic test data.
- Assert the expected business behaviour, not just that the request completed.
- Include a clear test name that references the scenario and Bug ID where
  appropriate.
- Be deterministic and independent of production data or external systems.
- Avoid printing sensitive values into test output.

Implement only the regression test and any strictly necessary test fixture.
Do not change application code, weaken existing assertions, or alter the
original Bug work item. Show me the diff after editing.
```

Run the narrowest relevant test first, then any broader suite that time permits.

**Prompt 7 – Execute and interpret the regression test**

```text
Identify the exact command to run the new regression test using this
repository's existing test framework. Run the focused test and report:
- Command executed.
- Test name(s) and result.
- Assertion or failure details, if any.
- Whether the result supports the defect reproduction and expected behaviour.
- Any environment, setup, or dependency issue that prevented execution.

If the test fails because the application still has the defect, report that
result honestly. Do not change application code to force a pass. Do not mark
the Azure DevOps Bug as fixed or resolved.
```

**Checkpoint:** A regression test exists in the correct project convention, and its execution result is recorded accurately. If the test cannot run, the reason and the command attempted must be documented.

## Task 4: Identify leakage patterns and create the QA report (5 minutes)

Use the work item and repository evidence to explain why the defect may have escaped. Avoid claiming a production leakage trend from a single Bug. Look for related defects only where Azure DevOps provides enough accessible records.

**Prompt 8 – Defect leakage and prevention analysis**

```text
Perform a defect leakage and prevention analysis for Bug <BUG_ID>.

First, inspect available related Bugs in the same component, area path, or
workflow through Azure DevOps MCP. Look for recurring patterns such as:
- The same business rule failing in different workflows.
- Repeated validation or boundary-condition defects.
- Missing negative or integration tests.
- A gap between acceptance criteria and test scenarios.
- Regression tests that do not assert the relevant business outcome.
- Monitoring or logging gaps that delay detection.

For every pattern, cite the supporting Bug IDs or repository evidence. If only
one defect is available, limit the conclusion to this case and do not claim a
trend or calculate a leakage rate.

Recommend practical corrective and preventive actions. Classify each as:
- Immediate: regression test or test-data correction.
- Short term: broader test coverage or code-review improvement.
- Longer term: CI quality gate, monitoring, or process improvement.

For each recommendation, state the owner role (for example, QA, developer,
DevOps, or product owner) and how effectiveness can be verified.
```

**Prompt 9 – Generate the final defect-analysis report**

```text
Create a Markdown report for Bug <BUG_ID> in the repository's existing QA
 documentation location. Suggested path:

docs/qa/defect-analysis/bug-<BUG_ID>-analysis.md

The report must include:
1. Bug summary and Azure DevOps reference.
2. Affected workflow and business impact.
3. Reproduction steps and expected/actual behaviour.
4. Evidence reviewed, including exact repository paths and available test/log
   references.
5. Root cause, contributing factors, confidence, and unresolved questions.
6. Regression test added, its path, command, and actual execution result.
7. Requirement-to-test coverage gap table.
8. Related defect patterns, only when supported by evidence.
9. Corrective and preventive actions with suggested owner roles.
10. A short QA conclusion and remaining risks.

Clearly label facts, assumptions, and recommendations. Do not include PHI,
credentials, tokens, raw sensitive logs, or unsupported claims. Do not edit the
Azure DevOps Bug. Show me the final report path and Git diff/stat.
```

**Checkpoint:** A reviewer can trace the report from the Azure DevOps Bug to the evidence, regression test, execution result, and prevention action.

## Task 5: Review changes and prepare hand-off (3 minutes)

**Prompt 10 – QA review before hand-off**

```text
Review all changes made during this lab as a senior QA reviewer.

Check:
- The regression test is linked to the correct defect scenario.
- The test follows existing framework conventions and is deterministic.
- The test asserts the expected business rule and would detect recurrence.
- No production code or unrelated files were changed.
- No real patient data, PHI, secrets, or sensitive logs were introduced.
- The report distinguishes evidence from assumptions and records actual test
  execution results.
- The report identifies a specific coverage gap and measurable prevention
  action.

Run relevant formatting, linting, or test checks only if those commands already
exist in the project. Show git status and the complete diff summary. Do not
commit, push, create a pull request, or update Azure DevOps without my explicit
approval.

Finally, prepare a concise QA hand-off summary containing Bug ID, root cause
(or current hypothesis), regression test, execution result, coverage gap, and
recommended next action.
```

If the team workflow requires it and the participant has approval, they may create a feature branch, commit the reviewed test/report, and push it for a pull request. The push is optional and is not required to complete the 30-minute lab.

---

## 6. Suggested time allocation

| Task | Activity | Time |
|---|---|---:|
| 1 | Retrieve and select a high-severity Azure DevOps Bug | 4 min |
| 2 | Collect evidence and perform root cause analysis | 8 min |
| 3 | Identify the coverage gap, create and run a regression test | 10 min |
| 4 | Analyse leakage patterns and create the QA report | 5 min |
| 5 | Review changes and prepare the QA hand-off | 3 min |
| **Total** |  | **30 min** |

## 7. Acceptance criteria – participant submission

The lab is complete when the participant can demonstrate:

- [ ] A real Azure DevOps Bug was retrieved through the existing MCP connection.
- [ ] The defect's linked requirement and relevant repository code/tests were inspected where accessible.
- [ ] Evidence, hypotheses, root cause, and unresolved questions are clearly distinguished.
- [ ] At least one focused regression test was added using synthetic data and existing project conventions.
- [ ] The test was executed, or the reason it could not be executed was documented.
- [ ] A coverage-gap and leakage-prevention analysis was prepared without unsupported trend claims.
- [ ] A Markdown report was saved in the repository and reviewed for sensitive information.
- [ ] Git changes were inspected; commit/push was performed only with explicit approval.

## 8. Optional extension challenges

These are additional exercises if participants finish early or use the lab in a longer workshop.

### Challenge A – Analyse recurring defects

```text
Using Azure DevOps MCP, find up to five related Bugs in the same component or
workflow as <BUG_ID>. Compare their symptoms, root causes, severity, and
available test coverage. Identify repeated failure patterns and recommend a
shared regression test strategy. Cite each Bug ID and do not infer a trend from
insufficient evidence.
```

### Challenge B – Improve the regression suite

```text
Review the test suite around the affected module. Identify duplicate, flaky,
weakly asserted, or missing tests. Propose a prioritised improvement plan with
risk, expected value, and estimated effort. Do not delete or rewrite tests
without showing the rationale and obtaining approval.
```

### Challenge C – Prepare a CI quality-gate recommendation

```text
Based on the new regression test, inspect the repository's existing CI
pipeline. Recommend where this test should run (for example, pull request,
post-deployment, or nightly). Describe the required command, dependencies,
report output, and failure policy. Do not modify the pipeline in this challenge.
```

### Challenge D – Review a defect-fix pull request

```text
For the pull request linked to <BUG_ID>, if available through Azure DevOps MCP,
review the changed files against the Bug's acceptance criteria and regression
test. Look for missing negative cases, inadequate assertions, unintended
side effects, and tests that do not reproduce the original failure. Provide
review comments as recommendations only; do not submit comments or approve
or reject the pull request.
```

---

## 9. Instructor guidance and important notes

- This lab builds on the earlier exercises where participants connected Azure DevOps through MCP, retrieved work items, and generated automation code. Do not repeat the MCP setup.
- The central skill is **evidence-led defect investigation**, not asking Claude Code to guess a root cause from a Bug title.
- MCP capabilities and permissions vary. Claude Code must clearly report unavailable work-item links, test runs, builds, logs, or pull-request data rather than fabricating evidence.
- A single Bug can demonstrate a case-specific coverage gap; it cannot establish a statistically meaningful defect leakage trend. Trend analysis requires multiple comparable defects and reliable release/test data.
- Keep the investigation read-only until the participant reviews and approves file changes. Never update Bug state, add Azure DevOps comments, approve a PR, or push code automatically.
- For the iPatientCare scenario, use synthetic data only. Sanitise logs and test reports before placing them in the repository or sharing them with Claude Code.

**Expected outcome:** Participants use Claude Code with Azure DevOps MCP to move from a reported high-severity defect to a traceable root cause analysis, an executable regression test, a coverage-gap assessment, and practical recommendations to reduce future defect leakage.
