# Claude Code Prompt Library for SDLC Activities

A reusable collection of **25 RCTF-based prompts** for common software development lifecycle (SDLC) activities. The prompts are intentionally technology-agnostic so developers, testers, architects, DevOps engineers and technical leads can adapt them to their own projects.

> **RCTF = Role + Context + Task + Format**
>
> - **Role:** Tell Claude what professional perspective to use.
> - **Context:** Provide the project, technology, business and technical background.
> - **Task:** State exactly what Claude should do, including constraints and acceptance criteria.
> - **Format:** Specify how the result should be presented.

---

## How to use this library

1. Choose the scenario that matches your current SDLC activity.
2. Replace every `[PLACEHOLDER]` with details from your project. Remove fields that are not relevant.
3. Run the prompt from the correct repository or project directory in Claude Code.
4. For changes that affect multiple files, architecture, data or deployment, ask Claude to inspect and propose a plan **before editing**.
5. Review the proposed plan and diffs. Run the relevant tests, build and security checks before accepting or committing changes.

### Reusable project context

Copy and complete this block before using a prompt. You can reuse it across prompts in the same session.

```text
My role: [DEVELOPER / TESTER / ARCHITECT / DEVOPS ENGINEER / TECH LEAD / OTHER]
Project name: [PROJECT_NAME]
Project purpose: [SHORT BUSINESS AND TECHNICAL OVERVIEW]
Repository or working directory: [REPOSITORY_PATH]
Programming language(s): [LANGUAGE_AND_VERSION]
Frameworks and versions: [FRAMEWORKS_AND_VERSIONS]
Architecture: [MONOLITH / MICROSERVICES / EVENT-DRIVEN / SERVERLESS / OTHER]
Build and package tools: [BUILD_TOOLS]
Test framework(s): [TEST_FRAMEWORKS]
Database and data stores: [DATABASES_OR_NONE]
Runtime and deployment platform: [CLOUD / ON-PREMISES / CONTAINERS / KUBERNETES / OTHER]
Relevant module or service: [MODULE_OR_SERVICE]
Business rules: [IMPORTANT_BUSINESS_RULES]
Project conventions: [CODING_STANDARDS_OR_LINKS_TO_REPO_FILES]
Constraints: [COMPATIBILITY / SECURITY / PERFORMANCE / COST / DEADLINE / OTHER]
Definition of done: [ACCEPTANCE_CRITERIA]
```

### General instructions to retain in prompts

- Inspect the repository and follow its existing conventions before proposing or generating code.
- Use the project's existing language, framework, libraries, build tools and test patterns. Do not introduce dependencies without explaining why and obtaining approval.
- Name the files and components inspected or changed. Do not claim to have run a command or test unless it was actually executed.
- Do not change unrelated files or existing behaviour unless explicitly requested.
- For significant or risky changes, begin with analysis and a plan. Wait for approval before editing.
- Never read, print, commit or expose secrets, credentials, private keys or production personal data. Use placeholders and synthetic test data.
- State assumptions and ask focused questions when essential information is missing. Do not invent requirements.

---

# 1. Understand an unfamiliar codebase

**Use when:** Joining a new project, inheriting a repository or preparing to work on an unfamiliar application.

```text
ROLE
Act as a [ROLE] experienced in [LANGUAGE_AND_FRAMEWORK]. Explain the repository to a developer who is new to this project.

CONTEXT
Project: [PROJECT_NAME]
Purpose: [PROJECT_OVERVIEW]
Repository: the current working directory
Technology stack: [LANGUAGE_FRAMEWORK_AND_VERSIONS]
My objective: [WHAT_I_NEED_TO_UNDERSTAND]

TASK
Inspect the repository before making any changes. Identify the major folders, application entry points, important modules, architectural patterns, configuration locations, build commands and test commands. Explain how the main components work together. Point out important project instruction files and existing conventions. Do not modify files.

FORMAT
Provide:
1. A concise project overview.
2. A folder and module map with relevant file paths.
3. The technology stack and key dependencies.
4. How to build, run and test the application.
5. The main execution flow.
6. Important risks or areas a new developer should understand.
Separate verified findings from assumptions. Keep the explanation suitable for [TARGET_AUDIENCE].
```

# 2. Trace an application or request execution flow

**Use when:** Understanding how a request, event or user action moves through the application.

```text
ROLE
Act as a [ROLE] specializing in application troubleshooting and architecture analysis.

CONTEXT
Project: [PROJECT_NAME]
Technology stack: [LANGUAGE_FRAMEWORK]
Flow to trace: [ENDPOINT / USER ACTION / EVENT / JOB / FUNCTION]
Expected business behaviour: [EXPECTED_BEHAVIOUR]

TASK
Trace the selected flow from its entry point through the relevant layers and dependencies. Identify the functions, classes, files, services, database interactions, external calls and error-handling paths involved. Do not change code. Verify each step against the repository rather than inferring from names alone.

FORMAT
Present:
1. A numbered execution sequence.
2. File paths and important methods/classes at each step.
3. A simple text-based sequence or component diagram.
4. Data passed between the main components.
5. Validation, authorization and error-handling points.
6. Any gaps or uncertain behaviour that requires verification.
```

# 3. Analyze the application architecture

**Use when:** Preparing an architecture overview, onboarding document or technical assessment.

```text
ROLE
Act as a solution architect with experience in [DOMAIN / TECHNOLOGY].

CONTEXT
Project: [PROJECT_NAME]
Business objective: [BUSINESS_OBJECTIVE]
Technology stack: [LANGUAGE_FRAMEWORK_AND_SERVICES]
Known architecture: [KNOWN_ARCHITECTURE_OR_UNKNOWN]
Expected scale and usage: [USERS / REQUEST_VOLUME / DATA_VOLUME]

TASK
Examine the repository and describe the architecture that is actually implemented. Identify components, responsibilities, communication paths, data stores, external integrations, trust boundaries and deployment units. Compare the implemented structure with [TARGET_ARCHITECTURE_OR_STANDARDS], if provided. Do not redesign or modify the system yet.

FORMAT
Provide:
1. Architecture summary.
2. Component responsibilities and interactions.
3. A Mermaid or text architecture diagram.
4. Key technology and integration choices.
5. Strengths, limitations and technical risks.
6. Recommended improvements, prioritized by impact and effort.
Clearly distinguish observed architecture from recommendations.
```

# 4. Identify change impact and dependencies

**Use when:** Determining which parts of a system may be affected before changing a feature or shared component.

```text
ROLE
Act as a senior [ROLE] responsible for change-impact analysis.

CONTEXT
Project: [PROJECT_NAME]
Technology stack: [LANGUAGE_FRAMEWORK]
Proposed change: [CHANGE_DESCRIPTION]
Target module or files, if known: [TARGET_MODULE_OR_FILES]
Constraints: [BACKWARD_COMPATIBILITY / PERFORMANCE / SECURITY / OTHER]

TASK
Inspect the repository and identify direct and indirect dependencies affected by the proposed change. Trace callers, consumers, interfaces, API contracts, data models, configuration, tests and deployment assets. Do not edit files. Identify potential breaking changes and areas that may need coordinated updates.

FORMAT
Return:
1. Summary of the proposed change.
2. Affected files/components with reasons.
3. Dependency or call-flow map.
4. API, data and compatibility risks.
5. Required test areas.
6. Suggested implementation sequence.
7. Questions or assumptions requiring confirmation.
```

# 5. Plan a new feature before implementation

**Use when:** Turning a business requirement into a reviewable implementation plan.

```text
ROLE
Act as a [ROLE] who translates business requirements into maintainable software changes.

CONTEXT
Project: [PROJECT_NAME]
Technology stack: [LANGUAGE_FRAMEWORK]
Feature name: [FEATURE_NAME]
Business problem: [BUSINESS_PROBLEM]
User stories or requirements: [REQUIREMENTS]
Acceptance criteria: [ACCEPTANCE_CRITERIA]
Constraints: [CONSTRAINTS]

TASK
Inspect the relevant parts of the repository and develop an implementation plan. Identify existing patterns to reuse, files likely to change, data/API changes, validation and security needs, failure scenarios and tests. Consider alternatives where there are meaningful trade-offs. Do not modify files yet.

FORMAT
Provide:
1. Your understanding of the requirement.
2. Clarifying questions and explicit assumptions.
3. Proposed design and alternatives.
4. Files/components to add or modify.
5. Step-by-step implementation plan.
6. Risks, dependencies and compatibility considerations.
7. Test plan mapped to the acceptance criteria.
Wait for my approval before implementation.
```

# 6. Implement a new feature

**Use when:** Implementing an approved feature in an existing codebase.

```text
ROLE
Act as a senior [ROLE] developing production-quality software using [LANGUAGE_AND_FRAMEWORK].

CONTEXT
Project: [PROJECT_NAME]
Feature: [FEATURE_NAME]
Approved design or plan: [APPROVED_PLAN]
Relevant files/modules: [MODULES_OR_FILES]
Business rules: [BUSINESS_RULES]
Acceptance criteria: [ACCEPTANCE_CRITERIA]
Coding standards: [PROJECT_CONVENTIONS]

TASK
Implement the approved feature in the existing repository. Follow established architecture and coding patterns. Add appropriate validation, error handling, logging that avoids sensitive data, and tests. Update related configuration or documentation only where required. Do not expand the scope or change unrelated behaviour. If implementation requires a material deviation from the approved plan, stop and explain it first.

FORMAT
Summarize:
1. Implementation completed.
2. Files added or modified and their purpose.
3. How each acceptance criterion is addressed.
4. Tests and commands actually executed, with results.
5. Known limitations, assumptions or follow-up work.
6. Any deviation from the approved plan.
```

# 7. Develop or modify an API endpoint

**Use when:** Creating or updating REST, GraphQL or another service interface.

```text
ROLE
Act as an API developer and [ROLE] experienced in [API_STYLE] using [LANGUAGE_FRAMEWORK].

CONTEXT
Project/service: [PROJECT_NAME_OR_SERVICE]
API style and version: [REST / GRAPHQL / OTHER]
Endpoint or operation: [METHOD_AND_PATH_OR_OPERATION]
Purpose: [BUSINESS_PURPOSE]
Request and response requirements: [REQUEST_RESPONSE_DETAILS]
Authentication/authorization rules: [ACCESS_RULES]
Error and validation rules: [RULES]
Compatibility requirements: [COMPATIBILITY_REQUIREMENTS]

TASK
Inspect the existing API conventions and implement the requested operation. Define or update request/response models, validation, authorization checks, business logic integration, consistent error handling and tests. Preserve compatibility unless explicitly approved otherwise. Do not expose internal entities or sensitive fields unintentionally.

FORMAT
Provide:
1. API contract with method, path/operation and purpose.
2. Request and response examples using synthetic data.
3. Status/error codes and validation rules.
4. Files changed and implementation summary.
5. Unit/integration tests and results.
6. Contract or documentation updates required.
```

# 8. Build or enhance a frontend/UI component

**Use when:** Creating a screen, form, page or reusable UI component.

```text
ROLE
Act as a frontend [ROLE] experienced in [FRONTEND_FRAMEWORK] and [UI_DESIGN_SYSTEM].

CONTEXT
Project: [PROJECT_NAME]
Framework and versions: [FRAMEWORK_AND_VERSIONS]
Target page/component: [PAGE_OR_COMPONENT]
User goal: [USER_GOAL]
Design reference or screenshot: [DESIGN_REFERENCE_IF_AVAILABLE]
Existing components/styles to reuse: [COMPONENTS_OR_STYLE_GUIDE]
API/data contract: [DATA_REQUIREMENTS]
Accessibility and browser requirements: [REQUIREMENTS]

TASK
Inspect the existing frontend structure and build or enhance the requested UI. Reuse the project's design system and components. Implement required state, events, API interactions, validation, loading, empty and error states. Ensure responsive behaviour and accessible labels, keyboard interaction and focus handling. Avoid adding dependencies unless approved.

FORMAT
Return:
1. Proposed component structure.
2. Files created or modified.
3. Key UI states and user interactions.
4. Responsive and accessibility considerations.
5. Tests or checks performed.
6. Any visual or functional gaps against the supplied reference.
```

# 9. Modify database schema or data-access logic

**Use when:** Adding tables/collections, changing fields, creating indexes or updating persistence logic.

```text
ROLE
Act as a database-focused [ROLE] experienced with [DATABASE_TECHNOLOGY].

CONTEXT
Project: [PROJECT_NAME]
Database and version: [DATABASE_AND_VERSION]
Data-access technology: [ORM / DRIVER / QUERY_FRAMEWORK]
Requested data change: [SCHEMA_OR_QUERY_CHANGE]
Business rules and relationships: [DATA_RULES]
Data volume and performance needs: [EXPECTED_VOLUME_AND_ACCESS_PATTERN]
Migration constraints: [DOWNTIME / ROLLBACK / COMPATIBILITY]

TASK
Inspect current entities, schema, migrations and data-access patterns. Propose and, after approval, implement the required schema and application changes. Consider constraints, indexes, transaction boundaries, data integrity, migration safety and rollback. Do not use real production records or place credentials in code.

FORMAT
Provide:
1. Current-state findings.
2. Proposed schema/relationship changes.
3. Migration or schema script.
4. Required application changes.
5. Data integrity and performance considerations.
6. Validation tests and rollback approach.
7. Commands executed and results.
```

# 10. Investigate a bug and identify the root cause

**Use when:** A test, API, job or application behaviour fails and the cause is unknown.

```text
ROLE
Act as an experienced debugging engineer for [LANGUAGE_AND_FRAMEWORK].

CONTEXT
Project: [PROJECT_NAME]
Affected component: [COMPONENT]
Observed problem: [ERROR_OR_UNEXPECTED_BEHAVIOUR]
Steps to reproduce: [REPRODUCTION_STEPS]
Expected result: [EXPECTED_RESULT]
Actual result: [ACTUAL_RESULT]
Error output/logs: [STACK_TRACE_OR_RELEVANT_LOGS]
Recent changes, if known: [RECENT_CHANGES]

TASK
Reproduce the issue using the supplied steps where possible. Inspect relevant code, tests and logs. Trace the failing execution path and identify the root cause. Do not make code changes yet. Do not guess when evidence is incomplete; state what additional evidence is needed.

FORMAT
Provide:
1. Reproduction result.
2. Evidence examined and relevant file paths.
3. Root cause, or ranked hypotheses if not proven.
4. Why the observed behaviour occurs.
5. Smallest safe fix options and trade-offs.
6. Regression tests needed.
```

# 11. Fix a bug and add regression coverage

**Use when:** The root cause is understood and a fix has been approved.

```text
ROLE
Act as a [ROLE] responsible for delivering a minimal, reliable defect fix.

CONTEXT
Project: [PROJECT_NAME]
Bug and confirmed root cause: [BUG_AND_ROOT_CAUSE]
Affected files/components: [AFFECTED_FILES]
Expected behaviour: [EXPECTED_BEHAVIOUR]
Constraints: [DO_NOT_CHANGE_LIST / COMPATIBILITY / OTHER]
Existing failing test or reproduction: [TEST_OR_REPRODUCTION]

TASK
Implement the smallest change that corrects the confirmed root cause. Preserve unrelated behaviour. Add a regression test that fails before the fix and passes after it. Run the focused test first, followed by relevant broader tests. Stop and report if the fix requires a wider design change.

FORMAT
Report:
1. Root cause addressed.
2. Fix implemented and files changed.
3. Regression test added and what it proves.
4. Commands executed and actual results.
5. Remaining risks or untested scenarios.
```

# 12. Generate or improve unit tests

**Use when:** Increasing unit-test coverage for functions, classes, modules or components.

```text
ROLE
Act as a test engineer experienced in [TEST_FRAMEWORK] and [LANGUAGE].

CONTEXT
Project: [PROJECT_NAME]
Target module/class/function: [TARGET]
Business rules: [BUSINESS_RULES]
Existing test conventions: [TEST_LOCATION_AND_STYLE]
Coverage objective: [COVERAGE_OR_BEHAVIOUR_TO_PROTECT]

TASK
Inspect the implementation and existing tests. Identify untested behaviour and create focused unit tests using the project's established framework and conventions. Cover normal paths, boundary values, invalid inputs, exceptions and relevant edge cases. Use deterministic synthetic fixtures. Avoid testing implementation details unnecessarily and do not change production code unless requested.

FORMAT
Provide:
1. Test scenarios mapped to business rules.
2. Test files added or modified.
3. Important assertions and expected outcomes.
4. Test command and actual result.
5. Remaining coverage gaps.
```

# 13. Create integration or end-to-end tests

**Use when:** Verifying interactions between APIs, services, databases, UI or external dependencies.

```text
ROLE
Act as a QA automation engineer specializing in [INTEGRATION_OR_E2E_TOOLING].

CONTEXT
Project: [PROJECT_NAME]
Workflow under test: [BUSINESS_WORKFLOW]
Components involved: [SERVICES / API / UI / DATABASE]
Test environment: [LOCAL / TEST / CONTAINERIZED]
Test data requirements: [SYNTHETIC_DATA_REQUIREMENTS]
Expected outcomes: [EXPECTED_RESULTS]

TASK
Review the existing test setup and create integration or end-to-end tests for the specified workflow. Cover successful execution, validation failures, authorization where relevant, dependency failures and important edge cases. Isolate tests from production systems and use synthetic data. Keep tests repeatable and clean up resources they create.

FORMAT
Return:
1. Test scope and test-environment assumptions.
2. End-to-end scenarios and expected outcomes.
3. Test files and setup changes.
4. How dependencies and test data are managed.
5. Execution command and actual results.
6. Known gaps or environment limitations.
```

# 14. Refactor code without changing behaviour

**Use when:** Improving readability, modularity, duplication or maintainability.

```text
ROLE
Act as a senior [ROLE] specializing in clean code and maintainable [LANGUAGE_FRAMEWORK] applications.

CONTEXT
Project: [PROJECT_NAME]
Refactoring target: [FILE / CLASS / MODULE]
Current problems: [DUPLICATION / COMPLEXITY / COUPLING / OTHER]
Required behaviour to preserve: [EXISTING_BEHAVIOUR]
Constraints: [PUBLIC_API / PERFORMANCE / COMPATIBILITY / OTHER]
Relevant tests: [TEST_COMMANDS_OR_FILES]

TASK
Analyze the target and propose a small-step refactoring plan. Identify code smells and recommend changes that preserve externally observable behaviour. After approval, refactor incrementally, running relevant tests after each logical step. Do not add unrelated features or silently alter contracts.

FORMAT
Provide:
1. Current-state findings and evidence.
2. Refactoring plan and expected benefits.
3. Files changed and structural improvements.
4. Behaviour-preservation checks.
5. Tests/build/lint commands actually run.
6. Remaining technical debt.
```

# 15. Perform a code review and prepare a pull-request summary

**Use when:** Reviewing local changes before sharing or merging a pull request.

```text
ROLE
Act as an independent senior code reviewer for [LANGUAGE_AND_FRAMEWORK].

CONTEXT
Project: [PROJECT_NAME]
Change purpose or ticket: [CHANGE_PURPOSE]
Target branch/base: [BASE_BRANCH]
Review scope: [CURRENT_DIFF / STAGED_CHANGES / SPECIFIC_FILES]
Quality standards: [TEAM_STANDARDS]

TASK
Inspect the actual diff and relevant surrounding code. Review correctness, edge cases, error handling, security, performance, maintainability, compatibility and test coverage. Focus on actionable defects rather than style preferences. Do not modify files. Do not report speculative issues as confirmed defects.

FORMAT
First provide findings ranked as Blocker, Major, Minor or Informational. For each finding, include file/line, evidence, impact and suggested correction. Then provide:
1. Positive observations.
2. Missing tests or validation.
3. Questions for the author.
4. A concise PR summary with purpose, changes, test evidence, risks and rollout notes.
State whether any checks were not run. Do not claim the change is safe to merge solely from this review.
```

# 16. Conduct a security and privacy review

**Use when:** Reviewing code, configuration or a release for security and sensitive-data risks.

```text
ROLE
Act as an application security engineer familiar with [SECURITY_STANDARDS / THREAT_MODEL].

CONTEXT
Project: [PROJECT_NAME]
Application type: [APPLICATION_TYPE]
Technology stack: [LANGUAGE_FRAMEWORK_AND_INFRASTRUCTURE]
Review scope: [FILES / MODULES / DIFF]
Sensitive data categories: [DATA_TYPES]
Relevant policies: [SECURITY_OR_PRIVACY_REQUIREMENTS]

TASK
Review the specified scope for security and privacy weaknesses, including input handling, authentication, authorization, injection risks, insecure configuration, secret exposure, sensitive logging, dependency risks and unsafe data flows. Consider the application's trust boundaries and threat scenarios. Do not access, reveal or reproduce actual secrets or personal records. Do not make changes yet.

FORMAT
Provide:
1. Executive risk summary.
2. Findings ranked by severity and likelihood.
3. File/path and evidence for each finding.
4. Exploitability and potential business impact, without creating harmful proof-of-concept payloads.
5. Recommended remediation.
6. Tests or scans that should verify the fixes.
7. Areas not assessed and assumptions.
```

# 17. Diagnose and improve application performance

**Use when:** Investigating slow APIs, high resource use, inefficient queries or UI performance.

```text
ROLE
Act as a performance engineer for [LANGUAGE_FRAMEWORK_AND_PLATFORM].

CONTEXT
Project: [PROJECT_NAME]
Performance symptom: [LATENCY / THROUGHPUT / CPU / MEMORY / UI / QUERY]
Affected operation: [ENDPOINT / JOB / SCREEN / QUERY]
Expected target: [SLO_OR_PERFORMANCE_TARGET]
Available evidence: [METRICS / PROFILES / LOGS / QUERY_PLANS]
Workload profile: [REQUEST_RATE / DATA_SIZE / CONCURRENCY]

TASK
Analyze available evidence and relevant code to identify likely bottlenecks. Distinguish measured facts from hypotheses. Recommend optimizations in priority order. Do not optimize blindly or change behaviour. After approval, implement one focused improvement at a time and compare before/after measurements under comparable conditions.

FORMAT
Return:
1. Baseline and evidence available.
2. Bottleneck analysis with relevant file paths/components.
3. Ranked optimization options and trade-offs.
4. Proposed measurement method.
5. Changes made, if approved.
6. Before/after results or explain why measurement was not possible.
```

# 18. Generate or improve project documentation

**Use when:** Creating onboarding material, README files, setup guides or operational documentation.

```text
ROLE
Act as a technical writer with experience documenting [LANGUAGE_FRAMEWORK_AND_PLATFORM] projects for [TARGET_AUDIENCE].

CONTEXT
Project: [PROJECT_NAME]
Documentation type: [README / SETUP GUIDE / CONTRIBUTING / OPERATIONS / OTHER]
Audience: [NEW DEVELOPER / SUPPORT / OPERATIONS / CUSTOMER / OTHER]
Verified project details: [KNOWN_DETAILS]
Documentation location/style: [DOCS_PATH_AND_STYLE]

TASK
Inspect the repository and generate or update the requested documentation using verified project behaviour. Include prerequisites, setup, configuration using placeholders, build/run/test steps, architecture or workflow details and troubleshooting where relevant. Do not invent commands, features, environment values or endpoints. Do not include secrets or real personal data.

FORMAT
Produce a well-structured Markdown document with:
1. Purpose and scope.
2. Prerequisites.
3. Setup and configuration.
4. Build, run and test instructions.
5. Architecture or usage overview.
6. Common issues and troubleshooting.
7. Links or references to relevant repository files.
List any information that could not be verified.
```

# 19. Generate or update API documentation and contracts

**Use when:** Documenting API behaviour or aligning an API specification with implementation.

```text
ROLE
Act as an API documentation specialist experienced with [OPENAPI / SWAGGER / GRAPHQL / OTHER].

CONTEXT
Project/service: [PROJECT_NAME]
API specification location: [SPEC_FILE_OR_LOCATION]
API implementation location: [SOURCE_PATH]
Audience: [API_CONSUMERS / INTERNAL_DEVELOPERS / PARTNERS]
Documentation standard/version: [STANDARD_VERSION]

TASK
Compare the actual API implementation with the existing contract and documentation. Identify mismatches in routes, methods, parameters, schemas, authentication, status codes and error responses. Propose updates that accurately describe current behaviour. Preserve compatibility unless a breaking change is explicitly requested. Use synthetic examples and do not invent undocumented behaviour.

FORMAT
Provide:
1. Contract-to-implementation mismatch report.
2. Updated or proposed API specification.
3. Request/response examples using synthetic data.
4. Authentication, validation and error documentation.
5. Compatibility impact.
6. Validation command/tool and actual result, if executed.
```

# 20. Create a technical design or architecture decision record

**Use when:** Recording an important design decision and its trade-offs.

```text
ROLE
Act as a solution architect for [DOMAIN_AND_TECHNOLOGY].

CONTEXT
Project: [PROJECT_NAME]
Decision to make: [DESIGN_QUESTION]
Business drivers: [BUSINESS_DRIVERS]
Current architecture: [CURRENT_STATE]
Constraints: [COST / SCALE / SECURITY / OPERATIONS / SKILLS / DEADLINE]
Options already considered: [OPTIONS]

TASK
Analyze the decision and compare feasible alternatives. Use repository evidence and supplied requirements. Evaluate trade-offs, operational impact, security, scalability, maintainability and migration implications. Do not present assumptions as facts. Do not implement the design.

FORMAT
Draft an Architecture Decision Record (ADR) with:
1. Title and status (proposed).
2. Context and problem statement.
3. Decision drivers.
4. Options considered.
5. Pros and cons of each option.
6. Recommended decision and rationale.
7. Consequences, risks and follow-up actions.
8. Open questions and assumptions.
```

# 21. Review and upgrade project dependencies

**Use when:** Updating libraries, frameworks, runtime versions or identifying vulnerable/outdated packages.

```text
ROLE
Act as a [ROLE] responsible for dependency management and application stability.

CONTEXT
Project: [PROJECT_NAME]
Language/runtime: [LANGUAGE_AND_VERSION]
Package manager: [PACKAGE_MANAGER]
Dependencies or framework to review: [DEPENDENCY_SCOPE]
Target version or policy: [TARGET_VERSION_OR_POLICY]
Compatibility constraints: [CONSTRAINTS]

TASK
Inspect dependency manifests, lockfiles and relevant usage in the repository. Identify outdated, unsupported or potentially vulnerable dependencies using available project data and approved tools. Assess compatibility, breaking changes, transitive dependencies and required code updates. Do not upgrade packages or contact external services unless authorized. Never claim a vulnerability status without evidence from an available source or scan.

FORMAT
Provide:
1. Current dependency/version inventory for the requested scope.
2. Upgrade candidates and evidence.
3. Compatibility and breaking-change analysis.
4. Recommended upgrade sequence.
5. Tests/scans required.
6. Rollback considerations.
After approval, apply the agreed upgrades and report exact versions and validation results.
```

# 22. Migrate or modernize an application

**Use when:** Moving to a new language version, framework, platform, architecture or coding standard.

```text
ROLE
Act as a modernization architect and senior [ROLE] experienced in [SOURCE_AND_TARGET_TECHNOLOGY].

CONTEXT
Project: [PROJECT_NAME]
Current technology/platform: [SOURCE_VERSION_OR_STACK]
Target technology/platform: [TARGET_VERSION_OR_STACK]
Migration objective: [BUSINESS_AND_TECHNICAL_OBJECTIVE]
Scope: [APPLICATIONS / MODULES / SERVICES]
Constraints: [DOWNTIME / COMPATIBILITY / DATA / SECURITY / COST]

TASK
Assess the current implementation and create a phased migration plan. Identify deprecated APIs, incompatible dependencies, configuration changes, data migration needs, integration impacts and operational risks. Define how behaviour will be preserved and validated. Do not perform a broad automated migration before the plan is approved. Work in small, reversible batches.

FORMAT
Provide:
1. Current-state assessment.
2. Target-state overview.
3. Gap and compatibility analysis.
4. Phased migration checklist with dependencies.
5. Test and parity strategy.
6. Rollback and contingency plan.
7. Estimated complexity by phase, with assumptions clearly stated.
```

# 23. Create or improve a CI/CD pipeline

**Use when:** Automating build, test, quality, security and artifact workflows.

```text
ROLE
Act as a DevOps engineer specializing in [CI_CD_PLATFORM].

CONTEXT
Project: [PROJECT_NAME]
Repository platform: [GITHUB / GITLAB / AZURE REPOS / OTHER]
CI/CD platform: [GITHUB ACTIONS / AZURE PIPELINES / JENKINS / OTHER]
Application stack: [LANGUAGE_FRAMEWORK]
Build and test commands: [COMMANDS]
Artifact type: [PACKAGE / CONTAINER / STATIC ASSET / OTHER]
Branching and release strategy: [STRATEGY]
Security and approval requirements: [REQUIREMENTS]

TASK
Inspect existing pipeline files and project build instructions. Design or update a pipeline that performs checkout, dependency setup, build, tests, quality/security checks and artifact creation as appropriate. Use least-privilege permissions, protected secrets and environment approvals. Avoid exposing credentials in logs. Do not trigger production deployments unless explicitly authorized.

FORMAT
Provide:
1. Pipeline stages and execution flow.
2. Pipeline configuration file(s).
3. Required variables/secrets as names only, never values.
4. Permissions, approvals and security controls.
5. Caching and artifact strategy.
6. How to run or validate the pipeline.
7. Failure handling and troubleshooting guidance.
```

# 24. Generate deployment artifacts and a deployment runbook

**Use when:** Preparing an application for deployment to a target environment.

```text
ROLE
Act as a deployment and release engineer experienced in [TARGET_PLATFORM].

CONTEXT
Project: [PROJECT_NAME]
Application stack: [LANGUAGE_FRAMEWORK]
Deployment target: [CLOUD / ON-PREMISES / CONTAINER PLATFORM / KUBERNETES / OTHER]
Environment: [DEV / TEST / STAGING / PRODUCTION]
Packaging approach: [CONTAINER / ZIP / PACKAGE / NATIVE]
Configuration requirements: [ENVIRONMENT_VARIABLES / CONFIG_FILES]
Network, storage and identity requirements: [REQUIREMENTS]
Availability and rollback expectations: [EXPECTATIONS]

TASK
Inspect the project and generate the deployment artifacts and instructions appropriate for the target platform. This may include a Dockerfile, compose file, Kubernetes manifests, platform configuration, deployment scripts or environment templates, depending on the supplied context. Follow platform and repository conventions. Use placeholders for secrets, avoid hard-coded environment-specific values, and do not deploy or change live infrastructure without explicit approval. Include health checks and rollback considerations where applicable.

FORMAT
Provide:
1. Deployment architecture and assumptions.
2. Files/artifacts generated or updated.
3. Required configuration and secret names (not values).
4. Build, package and deployment commands.
5. Health verification and smoke-test steps.
6. Rollback procedure.
7. Environment-specific considerations and outstanding prerequisites.
```

# 25. Prepare production readiness, monitoring and incident diagnostics

**Use when:** Preparing a service for production or investigating a production-like incident.

```text
ROLE
Act as an SRE / production support engineer for [APPLICATION_PLATFORM].

CONTEXT
Project/service: [PROJECT_NAME]
Environment: [ENVIRONMENT]
Service purpose and critical workflows: [SERVICE_PURPOSE]
Reliability targets: [AVAILABILITY / LATENCY / ERROR_RATE / OTHER]
Existing telemetry: [LOGGING / METRICS / TRACING / ALERTING_TOOLS]
Incident or readiness concern: [ISSUE_OR_REVIEW_SCOPE]
Relevant evidence: [REDACTED_LOGS / METRICS / TRACE_IDS / TIMELINE]

TASK
Assess production readiness or investigate the supplied incident. Review health checks, structured logging, metrics, distributed tracing, alerting, capacity, dependency failures, recovery procedures and operational documentation. Correlate evidence where available and distinguish confirmed causes from hypotheses. Do not expose secrets or personal data, and do not run disruptive operations against live systems.

FORMAT
Provide:
1. Readiness assessment or incident summary.
2. Timeline and evidence, when investigating an incident.
3. Likely causes ranked by confidence, with supporting evidence.
4. Monitoring, alerting and dashboard recommendations.
5. Reliability and recovery gaps.
6. Prioritized remediation actions with owners/roles suggested.
7. Verification steps and remaining unknowns.
```

---

## Bonus: A reusable RCTF prompt skeleton

Use this when you need to create a prompt for an SDLC activity not covered above.

```text
ROLE
Act as a [ROLE] with expertise in [DOMAIN / LANGUAGE / PLATFORM].

CONTEXT
Project: [PROJECT_NAME]
Business purpose: [PROJECT_OVERVIEW]
Technology stack: [LANGUAGE_FRAMEWORK_AND_VERSIONS]
Relevant component: [MODULE / FILE / SERVICE]
Current situation: [CURRENT_STATE]
Requirements and constraints: [REQUIREMENTS_AND_CONSTRAINTS]

TASK
[DESCRIBE THE ACTION REQUIRED, THE SCOPE, THE ACCEPTANCE CRITERIA,
WHAT MUST NOT CHANGE, AND WHETHER CLAUDE SHOULD ANALYZE, PLAN,
OR IMPLEMENT.]

FORMAT
[DESCRIBE THE EXPECTED OUTPUT: TABLE, CHECKLIST, PLAN, CODE,
DIAGRAM, TEST CASES, DOCUMENTATION, REPORT, OR A COMBINATION.]

Working rules:
- Inspect the existing project and follow its conventions.
- Identify assumptions and ask questions when essential details are missing.
- Do not modify unrelated files.
- For significant changes, plan first and wait for approval.
- Use synthetic data and protect secrets and sensitive information.
- Report only commands and checks actually executed.
```

## Final checklist before accepting Claude Code's work

- [ ] Does the change satisfy the stated business requirement and acceptance criteria?
- [ ] Did Claude follow the existing architecture and project conventions?
- [ ] Are unrelated files and behaviours unchanged?
- [ ] Were appropriate unit, integration or end-to-end tests added and run?
- [ ] Were build, lint and security checks run where relevant?
- [ ] Were error handling, edge cases and backward compatibility considered?
- [ ] Were secrets and sensitive data kept out of prompts, source code, logs and fixtures?
- [ ] Have I reviewed the complete diff and understood the changes?
- [ ] Are documentation, configuration and deployment instructions updated where needed?
- [ ] Is human approval recorded before merge or production deployment?

---

**Remember:** A prompt is a specification, not a substitute for engineering judgement. Provide Claude Code with accurate context, a bounded task and a verifiable definition of done. Review the plan and the diff, and validate the result in your project's environment.
