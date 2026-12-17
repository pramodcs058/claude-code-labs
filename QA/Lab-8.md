# Lab 8 – Govern AI-Generated QA Assets and Integrate Them into Azure DevOps CI/CD

**Module:** 7 – Governance and CI/CD Integration  
**Duration:** 30 minutes  
**Tools:** Claude Code, VS Code, Azure DevOps MCP Server, Git, existing project repository, Azure Pipelines (YAML)  
**Scenario:** iPatientCare – a sample healthcare application  
**Data policy:** Use synthetic data only. Never use real patient data, PHI, credentials, access tokens, or production logs in prompts, tests, pipeline variables, or artifacts.

---

## 1. Lab objective

Use Claude Code to take AI-generated QA assets from earlier labs and prepare them for controlled execution in an Azure DevOps CI pipeline. Participants will review the generated tests, define governance checks, add or improve a pipeline YAML file, and produce a QA governance summary.

By the end of this lab, participants should be able to:

- Review AI-generated test code for correctness, maintainability, security, and traceability.
- Define CI quality gates for automated tests and test coverage.
- Integrate the existing automation suite into an Azure Pipelines YAML workflow.
- Prevent secrets and sensitive healthcare data from entering logs or published artifacts.
- Report meaningful QA measures such as pass rate, coverage, and escaped-defect risk.

## 2. Business scenario

The iPatientCare team has used Claude Code to generate test scenarios, synthetic test data, and automation scripts for patient registration and appointment scheduling. Before these assets are adopted by the team, the QA lead wants a governed CI workflow that:

1. Runs the existing automated tests when a pull request is created or updated.
2. Fails the build when mandatory checks fail.
3. Publishes safe test results and coverage reports.
4. Does not expose secrets or patient information in logs or artifacts.
5. Keeps AI-generated code subject to human review before it is merged.

**Your role:** Act as the QA automation engineer responsible for proposing and implementing the first version of these controls.

## 3. Prerequisites

- Azure DevOps organization is already connected to Claude Code through the configured MCP Server.
- The project repository is cloned and opened in VS Code.
- Participants can access the relevant Azure DevOps project and repository.
- At least one automation test or test artifact from an earlier lab is available. If not, use the repository's existing sample tests; do not invent a framework or replace the project's conventions.
- Git is configured. Work on a feature branch, not directly on `main` or the default branch.

## 4. Expected deliverables

Create or update the following in the repository (adapt paths to the project's conventions):

```text
qa-governance/
  AI-Generated-Test-Review.md
  QA-Quality-Gates.md
  CI-QA-Governance-Report.md

.azure-pipelines/
  qa-validation.yml   # or update the repository's existing pipeline YAML
```

The pipeline file must fit the repository's actual language, test framework, package manager, and test commands. Do not add a second pipeline if an equivalent pipeline already exists; inspect and improve the existing one instead.

---

## 5. Hands-on activities – 30 minutes

### Task 1 – Discover the repository and retrieve the QA work item (4 minutes)

Use the existing Azure DevOps MCP connection and ask Claude Code to identify the relevant requirement or QA automation work item. Then inspect the repository to discover its actual test framework and current pipeline configuration.

**Prompt 1 – Work item and repository discovery**

```text
Using the Azure DevOps MCP connection, find the work item assigned to me that
relates to QA automation, test execution, CI/CD, or the iPatientCare patient
registration/appointment workflow. Show its ID, title, description, acceptance
criteria, state, and relevant links.

Then inspect this repository and report:
- application language and build/package tooling;
- test framework and existing test command(s);
- location of automated tests and test data;
- existing Azure Pipelines YAML files;
- current test-results or coverage-report configuration.

Do not modify files or run commands that change the repository. If no matching
work item is found, tell me what search criteria were used and continue the
repository review without fabricating a work item.
```

**Checkpoint:** You can identify the requirement, test command, test location, and existing pipeline (or confirm that none exists).

### Task 2 – Review AI-generated tests and define governance gates (7 minutes)

Ask Claude Code to review the automation code generated in earlier labs. The review should check requirement traceability, useful assertions, negative and boundary coverage, deterministic behaviour, maintainability, and data/security risks.

**Prompt 2 – AI-generated test code review**

```text
Act as a senior QA automation reviewer. Review the existing automated tests
related to the selected Azure DevOps work item.

Evaluate:
1. Traceability to the work item's acceptance criteria.
2. Positive, negative, boundary, and failure-path coverage.
3. Assertions: do they verify business outcomes rather than only that a page
   or endpoint responded?
4. Test isolation, repeatability, cleanup, and flaky-test risks.
5. Duplicated logic, hard-coded values, brittle selectors, and maintainability.
6. Use of synthetic test data only; flag any possible PHI, credentials, tokens,
   or sensitive values in source files, fixtures, screenshots, and logs.

Return a review table with finding, severity, evidence (file and line where
available), recommended correction, and whether it blocks merge. Do not change
files yet. Do not claim a check passed unless you inspected evidence for it.
```

**Prompt 3 – Quality gate proposal**

```text
Based on the repository and the test review, propose a small set of enforceable
CI quality gates for this project. Include:
- build or static validation, where applicable;
- automated test execution;
- test-result publication;
- coverage measurement and an appropriate threshold only if the repository
  already has a baseline or the team has supplied a target;
- handling of failed, skipped, and flaky tests;
- secret and sensitive-data checks;
- human approval/review for AI-generated test code.

For every gate, state its purpose, pass/fail condition, evidence produced, and
whether it should block a pull request. Do not invent a coverage baseline.
Save the agreed proposal to qa-governance/QA-Quality-Gates.md after showing it
for review.
```

**Checkpoint:** The proposed gates are measurable and based on the repository's real test setup. A human reviews the proposal before saving it.

### Task 3 – Add or update the Azure Pipelines QA workflow (10 minutes)

Have Claude Code create or modify a pipeline YAML using the commands and paths discovered in Task 1. The pipeline should run on pull requests and relevant branch updates, execute the existing automation tests, publish test results, and publish coverage only when configured. It must not print secrets or include sensitive data in artifacts.

**Prompt 4 – Generate a repository-specific pipeline**

```text
Create or update the Azure Pipelines YAML for the QA quality gates we reviewed.

First explain the proposed YAML changes and identify the file to be changed.
Then implement a minimal pipeline that:
- runs for pull requests targeting the repository's default branch and for
  updates to the team's agreed QA branches;
- uses an appropriate agent and runtime for this repository;
- installs dependencies using the repository's existing package manager;
- runs the existing test command (do not substitute a different framework);
- publishes test results even when tests fail, where supported;
- publishes coverage only if the project already generates a valid report;
- returns a failing pipeline result when mandatory test/build gates fail;
- avoids echoing environment variables, credentials, tokens, or patient data;
- publishes only reviewed, non-sensitive reports and artifacts.

Do not add real credentials or hard-code secrets. Use Azure DevOps secret
variables or a secure variable group only when the application genuinely needs
them, and reference them without printing their values. Do not weaken existing
branch policies or approval requirements. Do not run a deployment.

After editing, explain each stage and list any Azure DevOps UI configuration
that a project administrator must complete separately. Do not claim the
pipeline has run successfully unless it has actually been executed.
```

**Prompt 5 – Validate the pipeline and data-handling controls**

```text
Review the pipeline YAML and all files it will execute or publish.

Check for:
- valid YAML structure and Azure Pipelines task syntax;
- correct paths, runtime versions, and commands for this repository;
- appropriate trigger and pull-request configuration;
- test-result and coverage publishing behaviour;
- unsafe shell tracing or commands that could print environment variables;
- secrets, tokens, connection strings, real patient information, or sensitive
  data in source, fixtures, logs, screenshots, and artifacts;
- accidental publication of .env files, local configuration, raw datasets,
  or unfiltered logs;
- missing failure handling or quality gates that silently pass.

Fix only clear issues within the lab scope. Report anything that requires an
administrator or pipeline permission. Do not access production systems or
print secret values. Summarize each validation as PASS, FAIL, or NOT VERIFIED
with evidence.
```

**Checkpoint:** The YAML reflects the real repository. No secrets or real patient data have been added. Any permissions, branch policies, service connections, or variable groups that require an administrator are documented rather than assumed.

### Task 4 – Measure QA effectiveness and prepare the governance report (6 minutes)

**Prompt 6 – QA metrics and governance report**

```text
Prepare qa-governance/CI-QA-Governance-Report.md using only evidence available
from the repository, Azure DevOps work item, and any test run actually performed.

Include:
- work item ID/title and acceptance-criteria traceability;
- test files and scenarios included in the CI workflow;
- test execution summary: passed, failed, skipped, and not run (do not invent
  counts);
- coverage result and report location, or state NOT AVAILABLE;
- quality gates and their current status;
- review findings and unresolved risks;
- sensitive-data and secret-handling checks;
- pipeline permissions or administrator actions still required;
- recommendations for the next iteration.

Distinguish measured results from proposed targets. If the pipeline has not
run, clearly label execution metrics as NOT RUN. Do not include raw patient
records, credentials, tokens, or sensitive log excerpts.
```

**Checkpoint:** The report distinguishes verified evidence, proposed controls, and checks that remain unverified.

### Task 5 – Git review and hand-off (3 minutes)

**Prompt 7 – Prepare changes for review**

```text
Review the complete Git diff for this lab. Confirm that only the intended
pipeline and qa-governance files changed, no secrets or real patient data were
added, and no unrelated application code was modified.

Show the status and diff summary. Recommend a descriptive feature-branch
commit message and draft a pull-request description with:
- purpose and linked work item;
- pipeline and quality-gate changes;
- tests or validations actually performed;
- evidence and reports added;
- limitations, risks, and administrator actions required.

Do not commit, push, create a pull request, or merge until I explicitly approve
those actions.
```

After reviewing the diff, participants may create a feature branch, commit, and push according to their team's normal process. Do not push directly to the default branch.

---

## 6. Completion checklist

- [ ] Relevant Azure DevOps work item identified through MCP, or the unsuccessful search documented.
- [ ] Repository test framework, commands, and existing pipeline inspected.
- [ ] AI-generated test review completed with evidence and severity.
- [ ] QA quality gates documented and reviewed by a human.
- [ ] Azure Pipelines YAML added or updated using the repository's actual test commands.
- [ ] Test-result and coverage publication configured where supported.
- [ ] Secret and sensitive-data handling reviewed; synthetic data only.
- [ ] Governance report created without fabricated metrics.
- [ ] Git diff reviewed; changes remain on a feature branch for human approval.

## 7. Evaluation criteria

| Evaluation area | Expected evidence |
|---|---|
| Test governance | Review findings are specific, evidence-based, and traceable to requirements. |
| CI/CD integration | Pipeline uses the repository's existing test tooling and fails on mandatory failures. |
| Quality measurement | Pass/fail, skipped, coverage, and not-run states are reported accurately. |
| Security and privacy | No real PHI, secrets, tokens, or unsafe artifacts are introduced. |
| Human oversight | AI-generated code and pipeline changes are reviewed before commit/merge. |
| Documentation | Quality gates and governance report are present and understandable. |

## 8. Optional challenge – Pull Request QA gate

Use the Azure DevOps MCP connection to inspect an open pull request associated with the selected work item. Ask Claude Code to review the diff for missing tests, acceptance-criteria gaps, unsafe test data, exposed secrets, and changes that could weaken existing quality gates. Generate a **PR QA Review** in `qa-governance/PR-QA-Review.md` with evidence and recommendations. Do not approve, complete, or merge the pull request.

## 9. Key learning takeaway

Claude Code can accelerate the creation and review of QA assets, but AI-generated tests must remain traceable, repeatable, secure, and subject to human review. A governed CI pipeline turns those assets into repeatable quality checks and provides evidence that the team can use to make release decisions.
