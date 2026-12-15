# Claude Code – Common and Useful Slash Commands

**Audience:** Developers learning Claude Code  
**Use with:** Claude Code in the VS Code extension or terminal  
**Purpose:** A practical reference to 30 commands for project setup, development, context management, integrations, debugging and code review.

> **Important:** Type these commands at the Claude Code prompt, not in a normal PowerShell or operating-system terminal. Availability and behavior can vary by Claude Code version, interface, account plan, organization settings and enabled integrations. Type `/` in Claude Code to see the commands available in your current session. If a command is unavailable, check the current official command reference linked at the end of this file.

## 1. Project setup and development workflow

### 1. `/help`

**Purpose:** Displays help information and the commands available in the current Claude Code session.

**Example:**

```text
/help
```

**When to use:** When learning Claude Code or when you are unsure which commands are available.

### 2. `/init`

**Purpose:** Analyzes the project and creates a starter `CLAUDE.md` file containing useful project context and instructions.

**Example:**

```text
/init
```

**When to use:** At the beginning of work in a repository. Review the generated `CLAUDE.md` and correct any assumptions before relying on it.

### 3. `/memory`

**Purpose:** Opens memory and project-instruction management. It can help edit `CLAUDE.md`, manage auto memory, and view saved memory entries.

**Example:**

```text
/memory
```

**When to use:** When you want Claude Code to follow persistent project conventions, such as naming standards, test commands or architecture rules.

### 4. `/plan`

**Purpose:** Enters Plan Mode so Claude Code can investigate a task and propose an implementation plan before making changes.

**Example:**

```text
/plan Add pagination and filtering to the Visit Summary API
```

**When to use:** Before a feature spanning multiple files, a refactoring task, a database change or a potentially risky fix. Review the plan before asking Claude to implement it.

### 5. `/model`

**Purpose:** Opens the model picker or switches to a specified model. Available choices depend on the account and environment.

**Example:**

```text
/model
```

**When to use:** When you want to select a different available model for a task. Use the picker to see the models enabled for your account.

### 6. `/effort`

**Purpose:** Adjusts the reasoning effort level where supported by the selected model. Supported levels vary by model and version.

**Example:**

```text
/effort high
```

**When to use:** Use a higher effort level for complex debugging, architecture analysis or code review. Use the default or a lower level for routine edits.

### 7. `/config`

**Purpose:** Opens Claude Code configuration options. In supported interfaces it can also set a configuration value directly.

**Examples:**

```text
/config
/config verbose=true
```

**When to use:** To inspect or adjust personal Claude Code preferences. **Interface note:** The interactive `/config` screen is a terminal-interface feature; the VS Code extension may require you to use its settings UI or the appropriate settings file instead.

### 8. `/permissions`

**Purpose:** Opens permission management for reviewing or changing which tools and commands Claude Code may run, must ask about, or must deny.

**Example:**

```text
/permissions
```

**When to use:** Before allowing repeated terminal commands or access to sensitive folders. Keep permissions limited to what the project requires; do not broadly approve destructive commands.

### 9. `/status`

**Purpose:** Shows session status information such as the Claude Code version, selected model, account and connection details, and relevant configuration sources.

**Example:**

```text
/status
```

**When to use:** When checking which model or configuration is active, or investigating an account or connectivity issue.

### 10. `/doctor`

**Purpose:** Runs a setup checkup to diagnose installation, configuration, extension and project-instruction issues. It can propose fixes for you to review.

**Example:**

```text
/doctor
```

**When to use:** When Claude Code fails to start correctly, the VS Code integration is not behaving as expected, or project instructions/settings are not loading.

## 2. Integrations and extensibility

### 11. `/mcp`

**Purpose:** Opens the MCP server manager and displays configured Model Context Protocol connections. It can also manage connection state and authentication.

**Examples:**

```text
/mcp
/mcp reconnect all
```

**When to use:** When connecting Claude Code to approved external tools or data sources, or when an MCP server is disconnected or needs authentication. Only connect trusted servers and review the permissions they request.

### 12. `/agents`

**Purpose:** Entry point for working with subagents. Use it to explore or manage specialized agents; depending on the version, Claude may guide you to define or edit agent files under `.claude/agents/`.

**Example:**

```text
/agents
```

**When to use:** When you want to delegate a bounded task, such as asking a code-review agent to inspect tests while the main session works on documentation. Exact interaction can differ by Claude Code version.

### 13. `/skills`

**Purpose:** Lists skills available to Claude Code, including relevant built-in, project and plugin-provided skills.

**Example:**

```text
/skills
```

**When to use:** To discover reusable workflows for code review, testing, documentation or other development tasks. The list depends on the skills installed and enabled in the environment.

### 14. `/plugin`

**Purpose:** Opens plugin management. Supported subcommands include listing, installing, enabling and disabling plugins.

**Examples:**

```text
/plugin
/plugin list
```

**When to use:** When you need an approved plugin that contributes skills or integrations. Follow your organization's plugin and security approval process.

### 15. `/hooks`

**Purpose:** Displays configured hooks that can run in response to Claude Code events.

**Example:**

```text
/hooks
```

**When to use:** To inspect automation such as running a formatter after edits or executing a validation command at a defined point in the workflow. Review hook scripts carefully because they can execute commands on your machine.

## 3. Context and session management

### 16. `/context`

**Purpose:** Shows how the current context window is being used, including content that may be consuming a large amount of context.

**Example:**

```text
/context
```

**When to use:** When a long coding session becomes less focused or you want to understand what is taking up context. Some versions support `/context all` for a more detailed breakdown.

### 17. `/compact`

**Purpose:** Summarizes the current conversation to free context while retaining the important information needed to continue.

**Example:**

```text
/compact Preserve the API requirements, files changed, test failures and pending tasks
```

**When to use:** Before continuing a long task when the conversation has accumulated substantial code, logs or discussion. Give focus instructions so important decisions are retained in the summary.

### 18. `/clear`

**Purpose:** Starts a new conversation with empty conversation context. Project instructions and configured memory can still be loaded for the new session.

**Example:**

```text
/clear
```

**When to use:** When the current task is complete and you want to start an unrelated task without carrying the previous conversation forward. Use `/compact` instead when you need to continue the same task.

### 19. `/resume`

**Purpose:** Reopens a previous conversation by name or ID, or displays the session picker.

**Example:**

```text
/resume
```

**When to use:** When returning to work from an earlier Claude Code session. Select the appropriate project/session from the picker.

### 20. `/rename`

**Purpose:** Gives the current conversation a meaningful name so it is easier to identify later.

**Example:**

```text
/rename Visit Summary API – test and debug
```

**When to use:** At the start of a substantial task or after the session has a clear purpose. Meaningful names make `/resume` easier to use.

### 21. `/branch`

**Purpose:** Creates a branch of the current conversation so you can explore an alternative approach without losing the original conversation.

**Example:**

```text
/branch Try a repository pattern refactor
```

**When to use:** When you want to compare implementation approaches. **Important:** This branches the Claude Code conversation; do not assume it creates or switches a Git branch in your source repository.

### 22. `/btw`

**Purpose:** Asks a side question about the current session without adding that question to the main conversation history.

**Example:**

```text
/btw What does HTTP 422 mean in FastAPI?
```

**When to use:** For a quick clarification that should not distract from the main development task.

### 23. `/copy`

**Purpose:** Copies the most recent assistant response to the clipboard. A number can select an earlier response.

**Examples:**

```text
/copy
/copy 2
```

**When to use:** When you need to copy generated code, a summary or an explanation into another editor or document. In some interfaces, a selector appears when the response contains multiple code blocks.

### 24. `/export`

**Purpose:** Exports the current conversation as plain text. You can provide a filename or use the save/copy dialog where supported.

**Example:**

```text
/export visit-summary-session.txt
```

**When to use:** To retain a record of design discussions, prompts, troubleshooting notes or training demonstrations. Review the export before sharing it; it may contain sensitive information from the conversation.

## 4. Review, debugging and quality improvement

### 25. `/diff`

**Purpose:** Opens a view of the changes in the working tree, including edits made by Claude Code.

**Example:**

```text
/diff
```

**When to use:** After Claude changes files and before accepting or committing the work. Inspect the changed files and look for unrelated modifications.

### 26. `/code-review`

**Purpose:** Runs a code review of the current changes for correctness issues. It can also target a pull request, branch or path. This command is provided as a bundled skill in current releases; `/review` is an alias.

**Examples:**

```text
/code-review
/code-review high
/code-review src/services/visit_service.py
```

**When to use:** Before committing or creating a pull request. Review findings and validate them; do not assume every finding is a real defect. Some options, such as posting comments or cloud review, require additional configuration or access.

### 27. `/security-review`

**Purpose:** Reviews changes on the current branch for potential security vulnerabilities, such as injection risks, authentication issues or data exposure.

**Example:**

```text
/security-review
```

**When to use:** Before merging changes involving APIs, authentication, authorization, input handling, secrets, logging or sensitive data. The review generally uses Git branch differences and may require an `origin` remote.

### 28. `/simplify`

**Purpose:** Reviews recently changed code for opportunities to improve reuse, readability, efficiency and abstraction, and can apply the resulting cleanups. It is a bundled skill in current releases.

**Example:**

```text
/simplify
```

**When to use:** After a feature works and tests pass, but before final review. This is a cleanup activity; use `/code-review` when your primary goal is finding correctness bugs.

### 29. `/verify`

**Purpose:** Uses a bundled workflow to verify a code change by building or running the application and observing the result, rather than relying only on tests or type checks.

**Example:**

```text
/verify Confirm that the Visit Summary API starts and the create, retrieve and update flows work
```

**When to use:** After implementation and tests, to check the application behavior end to end. Availability depends on the bundled skill being present and the project having a runnable workflow.

### 30. `/tasks`

**Purpose:** Displays and helps manage background work in the current session, including delegated tasks and subagents where supported.

**Example:**

```text
/tasks
```

**When to use:** When you have delegated work or started background tasks and need to check whether they are running, finished or require attention.

---

## 5. Suggested command workflow for a development task

The following sequence is a practical starting point for a feature in an existing repository:

```text
/init
/plan Add a search endpoint to the Visit Summary API
```

Review the proposed plan and ask Claude Code to implement it. Then use:

```text
/diff
/verify Run the API and verify the new search endpoint
/code-review
/security-review
```

When the session becomes long:

```text
/context
/compact Preserve implementation decisions, changed files and test results
```

Use `/clear` only when you are ready to start a separate task.

## 6. Important usage guidance

- **Commands are context-sensitive:** use `/` to discover what is available in the current session. A command may be missing because of the version, plan, platform, interface, plugin or organization configuration.
- **Built-in commands and bundled skills are not identical:** some entries are native Claude Code commands; others load a packaged skill or workflow that guides Claude through a task.
- **Commands do not replace prompts:** a command such as `/plan` starts a workflow, but a clear requirement still needs to follow it.
- **Review before approving:** inspect diffs, test the application and verify Claude's claims before committing changes.
- **Protect sensitive information:** do not put real patient data, credentials, access tokens or confidential source code into prompts unless your organization's approved environment and policies explicitly permit it.

## 7. Official references

- [Claude Code – Commands reference](https://code.claude.com/docs/en/commands)
- [Claude Code – How it works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code – Settings](https://code.claude.com/docs/en/settings)
- [Claude Code – Troubleshooting](https://code.claude.com/docs/en/troubleshooting)

*Prepared as a practical training reference. Check the official command reference for the latest command availability and syntax before delivery.*
