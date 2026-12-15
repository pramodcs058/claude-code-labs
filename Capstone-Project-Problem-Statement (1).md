# Capstone Project – QuickKart Order History Enhancement

**Challenge:** Deliver an Azure DevOps work item end to end using Claude Code and the Azure DevOps MCP Server  
**Suggested duration:** 2–3 hours  
**Level:** Fundamental to Intermediate  
**Working mode:** Individual or pairs  
**Primary tools:** Claude Code, Visual Studio Code, Git, Azure DevOps Boards, Azure Repos and Azure DevOps MCP Server

---

## 1. Your challenge

You are a developer working on the QuickKart e-commerce application. Your team manages requirements, source code, pull requests and delivery tracking through an Azure DevOps Organization.

Your challenge is to take an assigned Azure Boards work item and deliver the requested enhancement using **Claude Code integrated with the Azure DevOps MCP Server**.

You are expected to complete the software development lifecycle (SDLC), from understanding the requirement to implementing, testing, reviewing and submitting the change through a pull request. You must use Azure DevOps MCP to obtain the work-item context and perform the relevant Azure DevOps activities. Use Claude Code's local workspace capabilities to explore and modify the codebase, run tests and prepare the change for review.

This is an implementation challenge, not a prompt-copying exercise. You must make engineering decisions, inspect Claude Code's suggestions, validate the generated code and provide evidence that the acceptance criteria have been met.

## 2. Business context

QuickKart is an e-commerce application that allows customers to browse products and place orders. The customer support team receives frequent enquiries from customers who want to review previous purchases and check the details of a particular order.

The product owner has requested an **Order History** capability so that signed-in customers can review their previous orders without contacting customer support.

The development team has created a work item in Azure Boards. You must retrieve the work item assigned to you, understand its acceptance criteria and implement the enhancement in the existing QuickKart repository.

## 3. Problem statement

QuickKart customers currently do not have a convenient way to review their previous purchases within the application. They need an Order History experience that displays orders associated with the currently signed-in customer and allows them to inspect the details of an individual order.

Your task is to enhance the existing QuickKart application by implementing the Order History functionality described in your assigned Azure Boards work item. The solution must follow the current application architecture, coding conventions, security model and technology stack.

### Sample user story

> **As a signed-in QuickKart customer, I want to view my previous orders and open an order to see its details, so that I can review my purchase history without contacting customer support.**

The trainer may assign a work item with a different title or additional acceptance criteria. **The actual Azure Boards work item assigned to you is the source of truth.** Do not replace its requirements with this sample story.

### Sample acceptance criteria

Use these criteria only when they are part of your assigned work item or when the trainer has approved them for the challenge:

1. A customer can open an Order History page from the application navigation.
2. The page displays orders associated with the currently signed-in customer.
3. Each order summary displays an order number, order date, status and order total.
4. A customer can select an order and view its line items, quantities, unit prices and subtotal/total.
5. A helpful empty state is displayed when the customer has no orders.
6. Loading and API failure states are handled without leaving the page in a broken state.
7. The interface is responsive and uses accessible labels, headings, buttons and status messages.
8. The implementation follows the existing application architecture and coding conventions.
9. Automated tests cover the main success paths and important failure or boundary cases.
10. A pull request is prepared and linked to the assigned Azure Boards work item.

---

## 4. Challenge requirements – Complete the SDLC

You must complete each phase below. Choose appropriate Claude Code capabilities and use the Azure DevOps MCP Server wherever Azure DevOps context or operations are required.

### Challenge 1 – Retrieve and understand the assigned requirement

- Connect Claude Code to the correct Azure DevOps Organization through the Azure DevOps MCP Server.
- Retrieve the work item assigned to you.
- Review its title, description, user story, acceptance criteria, priority, state, iteration, dependencies and related links where available.
- Summarize the business requirement in your own words.
- Identify ambiguity, assumptions, dependencies and questions that require clarification.
- Map each acceptance criterion to one or more engineering tasks.

**Evidence required:** Work item ID, requirement summary, acceptance-criteria checklist and identified assumptions/questions.

### Challenge 2 – Explore the existing application

- Clone or open the QuickKart repository assigned by the trainer.
- Use Claude Code to understand the project structure, application architecture and technology stack.
- Trace the relevant frontend, backend, API, service and data-access flows.
- Identify existing authentication and authorization patterns.
- Locate the test projects and determine the correct build and test commands.
- Use Azure DevOps MCP to inspect repository or branch context where useful.

**Evidence required:** Brief architecture summary, relevant file/component list and the execution flow related to the assigned work item.

### Challenge 3 – Evaluate options and prepare an implementation plan

Use Claude Code's planning capabilities before editing code.

- Compare at least two implementation approaches that fit the existing application.
- Explain the advantages, limitations, impact and risks of each approach.
- Select the smallest maintainable solution that satisfies the work item.
- Prepare an implementation plan that lists files/components to be created or changed.
- Map the plan to acceptance criteria.
- Identify the tests, documentation and security checks required.
- Review and approve the plan before implementation.

**Evidence required:** Selected approach, brief rationale, implementation plan and acceptance-criteria-to-task mapping.

### Challenge 4 – Implement the assigned work item

- Create a dedicated feature branch using the team's naming convention.
- Use Claude Code to implement the approved plan in small, reviewable increments.
- Reuse the application's existing components, API clients, services, data models and conventions wherever appropriate.
- Implement the required frontend, backend and data changes, as applicable to the work item.
- Handle loading, empty, invalid-input and failure states where relevant.
- Preserve existing authentication and authorization behavior.
- Review generated code and diffs as you work.
- Avoid unrelated refactoring and unnecessary dependencies.

**Evidence required:** Running feature, feature branch and a summary of the main source-code changes.

### Challenge 5 – Test, debug and improve quality

- Identify the project's existing unit-test, integration-test, lint, type-check and build commands.
- Generate or update automated tests for the assigned work item.
- Cover acceptance criteria, normal flows, boundary conditions, invalid input and relevant failure paths.
- Execute the tests and record the actual results.
- Use Claude Code to analyze any test failures or stack traces.
- Identify the root cause before applying a fix.
- Add regression coverage for defects that are corrected.
- Review the implementation for maintainability, security, accessibility and consistency with the existing architecture.

**Evidence required:** Test commands, actual test output/results, defects found and corrected, and a brief code-quality review summary.

### Challenge 6 – Update documentation

- Update the relevant README or technical documentation where the feature changes application behavior, setup or API contracts.
- Document how to run or verify the feature, if needed.
- Include only behavior and configuration confirmed by the implementation.
- Record known limitations, assumptions or follow-up items.

**Evidence required:** Documentation files changed and a short summary of the updates.

### Challenge 7 – Prepare Git changes for review

- Inspect the working tree and complete Git diff.
- Check for unrelated changes, debug code, generated files, secrets and incomplete work.
- Ask Claude Code to review the diff and identify potential issues.
- Generate a concise, meaningful commit message that references the Azure Boards work item according to the team's convention.
- Commit and push the reviewed changes to your feature branch.

**Evidence required:** Branch name, commit ID/message and push confirmation.

### Challenge 8 – Create the pull request using Azure DevOps MCP

Use Claude Code and the Azure DevOps MCP Server to prepare the pull request.

Your PR title and description must accurately explain:

- What changed and why.
- Which work item is being addressed.
- Which acceptance criteria have been implemented.
- Important frontend, backend or data-layer changes.
- Tests executed and their actual results.
- Security, accessibility or compatibility considerations, where relevant.
- Known limitations, risks or follow-up work.

Before creating the PR, verify the organization, project, repository, source branch, target branch, title and description. Review the proposed PR details and obtain approval before the MCP write operation.

After PR creation:

- Link the PR to the assigned Azure Boards work item.
- Add a concise work-item progress comment containing the implementation summary, branch, PR reference and test evidence.
- Recommend the appropriate work-item state based on the team's workflow.
- Update the state only after checking that the transition is valid and obtaining approval.
- Do not complete or merge the PR unless the trainer explicitly instructs you to do so.

**Evidence required:** PR ID and URL, PR title and summary, work-item link, progress comment and resulting work-item state.

### Challenge 9 – Inspect pipeline status (if available)

- Use Azure DevOps MCP to inspect the latest CI build associated with your branch or pull request, if a pipeline is configured.
- Record the pipeline name, build ID, branch, status and result.
- Investigate failed checks and summarize the likely cause.
- Do not queue deployments or trigger production actions.

If no pipeline is configured, provide local build, lint and test evidence and state that pipeline validation was not available.

**Evidence required:** Build/pipeline result or documented local validation evidence.

---

## 5. Claude Code capabilities you must explore

Use a range of Claude Code capabilities during the challenge. You do not need to use every capability; select those that add value to the task and be ready to explain why you used them.

| Capability | Challenge expectation |
|---|---|
| VS Code extension | Use Claude Code within the repository workspace and inspect proposed edits. |
| CLI | Where available, launch Claude Code from the repository root and understand the terminal workflow. |
| Plan Mode | Plan the implementation before editing and review the proposed steps. |
| Project instructions (`CLAUDE.md`) | Inspect existing project instructions or propose/update instructions that reflect the repository's real standards. |
| MCP integration (`/mcp`) | Verify the Azure DevOps MCP connection and identify available tools. |
| Context and file references | Direct Claude Code to relevant files and maintain useful context across the task. |
| Permission controls | Review permissions for terminal commands, file edits and Azure DevOps write actions. |
| Diff review | Inspect and validate generated changes before accepting or committing them. |
| Context management | Use appropriate context-management features during a long development session. |
| Code review | Request a read-only review of correctness, maintainability, security and test coverage. |

You should be able to distinguish between:

- **MCP operations:** retrieving or updating work items, inspecting Azure Repos and PR information, linking work items and checking pipeline data, depending on the tools and permissions available.
- **Local workspace operations:** exploring files, editing code, running tests, reviewing diffs and executing Git commands.

MCP does not bypass Azure DevOps permissions. All operations must use the authenticated identity's authorized access.

---

## 6. Technical and security constraints

Your solution must satisfy the following constraints:

1. **Work from the assigned repository.** Do not replace the existing application with a new project or rewrite it in a different technology stack.
2. **Follow the actual work item.** The assigned Azure Boards work item is the source of truth. Do not invent or silently weaken acceptance criteria.
3. **Preserve identity and authorization.** Do not expose another customer's orders by accepting an arbitrary customer ID from the browser. Follow the existing authentication/authorization pattern. If the training starter has no authentication, use only the trainer-approved demo identity or mock-authentication approach and label it as training-only.
4. **Protect secrets.** Do not place PATs, access tokens, passwords, connection strings or credentials in prompts, source files, logs, screenshots, PR descriptions or Git commits.
5. **Use synthetic data.** Do not use production customer information or real payment details.
6. **Review before write actions.** Review and approve Azure DevOps changes such as work-item updates, comments, PR creation and state changes.
7. **Do not bypass governance.** Do not bypass branch policies, required reviewers, security checks or build validations.
8. **No unapproved merge or deployment.** Do not enable automatic PR completion, merge the PR or deploy the application unless the trainer explicitly authorizes it.
9. **Be truthful about validation.** Do not claim that a test, build or pipeline passed unless it was actually executed and the result was observed.
10. **Keep changes focused.** Avoid unrelated refactoring, unnecessary dependencies and broad permissions.

---

## 7. Final submission – What you must present

At the end of the challenge, submit or demonstrate the following:

| # | Deliverable | Required evidence |
|---:|---|---|
| 1 | Azure DevOps work item | Work item ID, assigned requirement and acceptance criteria summary |
| 2 | Requirement analysis | Assumptions, dependencies and engineering task mapping |
| 3 | Codebase exploration | Architecture summary and relevant file/component flow |
| 4 | Implementation plan | Options considered, selected approach and approved plan |
| 5 | Working feature | Application demonstration against the assigned acceptance criteria |
| 6 | Tests and debugging | Test commands/results, failure analysis and regression tests where applicable |
| 7 | Documentation | README or technical documentation updates |
| 8 | Git delivery | Feature branch and commit reference |
| 9 | Pull request | PR ID, URL, title, description and testing evidence |
| 10 | Azure Boards traceability | PR linked to work item, progress comment and appropriate state |
| 11 | MCP demonstration | Examples of Azure DevOps reads and approved write operations performed through MCP |
| 12 | Reflection | Brief explanation of Claude Code capabilities used and where human review was necessary |

### Final demonstration

Be prepared to present the following sequence to the trainer:

1. Open the assigned Azure Boards work item and explain the business requirement.
2. Demonstrate that Claude Code retrieved the work-item context through Azure DevOps MCP.
3. Explain the repository structure and the implementation option selected.
4. Show the feature running in the QuickKart application.
5. Show the tests and actual execution results.
6. Show the feature branch, commit and pull request.
7. Demonstrate the PR-to-work-item link and work-item progress update.
8. Explain how Claude Code, MCP and human approvals contributed to the delivery.

---

## 8. Evaluation criteria

Your capstone will be evaluated out of 100 marks.

| Assessment area | Marks | What will be evaluated |
|---|---:|---|
| MCP setup and understanding | 15 | Correct connection, authentication, relevant Azure DevOps reads and understanding of permissions |
| Requirement analysis and planning | 15 | Accurate work-item interpretation, acceptance-criteria mapping, options and implementation plan |
| Implementation quality | 25 | Working feature, architecture alignment, focused changes and completion of acceptance criteria |
| Testing and debugging | 15 | Relevant tests, actual execution evidence, root-cause analysis and regression coverage |
| Code quality and security | 10 | Maintainability, validation, authorization, accessibility and safe handling of data |
| Git and PR delivery | 15 | Feature branch, commit, clear PR summary, test evidence and work-item linkage |
| Explanation and demonstration | 5 | Ability to explain the workflow, Claude Code capabilities and MCP interactions |
| **Total** | **100** | |

---

## 9. Definition of done

The challenge is complete only when:

- [ ] The assigned Azure Boards work item has been retrieved and understood.
- [ ] Acceptance criteria have been mapped to implementation and tests.
- [ ] The existing repository has been explored and the solution plan reviewed.
- [ ] The feature has been implemented in a dedicated branch.
- [ ] Automated tests have been added or updated and executed.
- [ ] Relevant code-quality and security checks have been performed.
- [ ] Required documentation has been updated.
- [ ] Changes have been committed and pushed.
- [ ] A pull request has been created with an accurate summary and test evidence.
- [ ] The pull request is linked to the Azure Boards work item.
- [ ] The work item contains an accurate progress update and valid state.
- [ ] The participant can explain which steps used MCP, which used local workspace capabilities and where human approval was required.

---

## 10. Challenge completion

**Your mission is to deliver the assigned QuickKart enhancement from requirement to pull request using Claude Code and the Azure DevOps MCP Server.**

The goal is not to demonstrate how quickly AI can generate code. The goal is to demonstrate that you can use an AI-assisted development workflow responsibly: understand the requirement, make sound engineering decisions, implement and validate the solution, maintain traceability in Azure DevOps and submit a review-ready pull request.

**Complete the challenge, present your evidence and be ready to defend your implementation decisions.**
