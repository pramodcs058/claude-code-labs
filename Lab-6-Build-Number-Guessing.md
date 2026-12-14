# Lab 6 – Build a Reactive Number Guessing Game Using Claude Code

**Platform:** Claude Code for VS Code  
**Frontend:** React, HTML and CSS  
**Build tool:** Vite  
**Suggested duration:** 45–60 minutes  
**Level:** Fundamental to Intermediate

---

## 1. Lab Overview

In this lab, you will use **Claude Code** to design and build a responsive, browser-based Number Guessing Game with React. You will work with Claude Code from the VS Code extension to explore a project, understand requirements, plan a solution, generate and modify multiple files, validate the application, debug an issue and refactor the UI into reusable components.

The key learning is how to build a **reactive application**. In React, a change to application state causes the relevant UI to update. For example, when a player submits a guess, the feedback, attempt count, score and game status should update without manually changing the HTML DOM.

### What you will learn

By the end of this lab, you will be able to:

1. Use Claude Code from its VS Code extension to work with a project.
2. Ask Claude Code to inspect an existing React project and explain its structure.
3. Use clear, requirement-driven prompts and a plan-before-edit workflow.
4. Generate a working React application across multiple files.
5. Use React state to create a reactive user experience.
6. Add input validation, accessible labels and basic error handling.
7. Refactor the UI into reusable components and create consistent styling.
8. Ask Claude Code to diagnose and fix a bug, then verify the result.

---

## 2. Scenario: Number Guessing Game

Build a browser-based game in which the application selects a random number and the player tries to guess it.

### Core requirements

- Generate a random whole number between **1 and 100**, inclusive.
- Allow the player to enter a guess and submit it.
- Display **Too Low**, **Too High** or **Correct Guess** feedback.
- Track and display the number of attempts.
- Provide a Restart Game action that starts a new game.
- Prevent further guesses after the player wins until a new game starts.
- Validate empty, non-numeric, non-integer and out-of-range input.
- Use a responsive layout that works on desktop and mobile screens.
- Use React state for game data and UI updates. Do not manipulate the DOM directly.

### Additional features to explore

- Difficulty levels: Easy (1–50), Medium (1–100) and Hard (1–500).
- Score starting at 100 points, reducing by 5 for each incorrect guess. Do not allow the score to go below zero.
- A top-five leaderboard stored in browser `localStorage`.
- Dark mode, a countdown timer, sound effects or theme selection.

The additional features can be completed as stretch activities if time is limited.

---

## 3. Prerequisites

Ensure the following are available before starting:

- Visual Studio Code (VS Code).
- Claude Code VS Code extension installed and signed in.
- Node.js and npm.
- A modern browser such as Microsoft Edge or Google Chrome.
- Basic familiarity with HTML, CSS and JavaScript.
- Basic understanding of React is helpful, but not mandatory.

### Check Node.js and npm

Open a VS Code terminal using **Terminal → New Terminal** and run:

```powershell
node --version
npm --version
```

**Explanation:**

- `node --version` displays the installed Node.js version.
- `npm --version` displays the installed Node Package Manager version.
- Use a Node.js version supported by the current Vite release. The Vite guide currently specifies Node.js **20.19+ or 22.12+**. If your version is older, install a supported Node.js release before continuing.

Reference: [Vite – Getting Started](https://vite.dev/guide/)

---

## 4. Set Up Claude Code in VS Code

> These steps use the Claude Code VS Code extension. You do not need to run the `claude` command from PowerShell to use the extension.

1. Open VS Code.
2. Press **Ctrl + Shift + X** to open Extensions.
3. Search for **Claude Code**.
4. Confirm that the publisher is **Anthropic**, then select **Install**.
5. Open the Command Palette using **Ctrl + Shift + P**.
6. Search for **Claude Code: Open in New Tab** and select it. You can also use the Claude icon in the editor if it is visible.
7. Sign in using the Claude subscription or Anthropic Console option available to you.
8. Once the Claude Code panel opens, type a simple question and confirm that Claude can respond.

**Important:** The VS Code extension includes its own Claude Code runtime. A separate terminal CLI installation is optional. If `claude --version` is not recognized in PowerShell, you can still use the VS Code extension; install the standalone CLI only when you specifically need the terminal command.

Reference: [Claude Code – Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)

### How to work with Claude Code during this lab

- Enter all development prompts in the Claude Code panel.
- Ask Claude to inspect or plan before requesting implementation.
- Review proposed edits and diffs before accepting them.
- Read commands before allowing Claude to run them.
- Run the application yourself and validate the visible behavior.
- Do not accept a change merely because Claude says it is complete; verify it in the browser.

---

## 5. Task 1 – Create the React Project

### Step 1: Create a Vite React application

In the VS Code terminal, run:

```powershell
npm create vite@latest number-guessing-game -- --template react
```

**Explanation:**

- `npm create vite@latest` runs the latest Vite project scaffolding tool.
- `number-guessing-game` is the new project folder name.
- `-- --template react` passes the React template option to the Vite scaffolder.

If the command asks for confirmation to install `create-vite`, accept it. If it presents interactive choices, select the React JavaScript template.

### Step 2: Move into the project directory

```powershell
cd number-guessing-game
```

**Explanation:** `cd` changes the terminal's current directory to the newly created project folder. Run subsequent npm commands from this folder.

### Step 3: Install project dependencies

```powershell
npm install
```

**Explanation:** Installs the packages listed in `package.json` and creates the `node_modules` folder. This includes React and the Vite development tooling required to run the application.

### Step 4: Open the project in VS Code

If you created the project from a terminal outside VS Code, run:

```powershell
code .
```

**Explanation:** Opens the current folder (`.`) in VS Code. If you are already working in the correct VS Code window, use **File → Open Folder** and select `number-guessing-game` instead.

### Expected starter structure

Vite creates a starter application similar to this:

```text
number-guessing-game/
├── index.html
├── package.json
├── vite.config.js
├── public/
└── src/
    ├── App.jsx
    ├── App.css
    ├── index.css
    └── main.jsx
```

The exact starter files can vary slightly by Vite template version.

---

## 6. Task 2 – Explore and Understand the Project with Claude Code

Before asking Claude Code to generate code, ask it to understand the project. This demonstrates how Claude Code can inspect files and explain an unfamiliar codebase.

### Prompt 1 – Project exploration (read-only)

Paste this prompt into the Claude Code panel:

```text
I am building a Number Guessing Game using React and Vite.

First, inspect the existing project. Do not modify any files.

Explain:
1. The purpose of the important folders and files.
2. The role of index.html, src/main.jsx and src/App.jsx.
3. How React is loaded and how the application is rendered in the browser.
4. How CSS files are connected to the React application.
5. How the Vite development server works.
6. Which files should contain the game logic, reusable UI components and styles.

Keep the explanation suitable for a developer who is new to React.
```

### Discuss the response

Ask participants to identify:

- `index.html` – the browser entry HTML file used by Vite.
- `src/main.jsx` – the JavaScript entry point that mounts the React application.
- `src/App.jsx` – the main application component.
- CSS files – application styling.
- `package.json` – project metadata, dependencies and npm scripts.

### Prompt 2 – Understand React state and reactivity

```text
Explain how React state can be used to build this Number Guessing Game.

Describe the state variables we may need for:
- The target number
- The player's current input
- Feedback shown after each guess
- Number of attempts
- Current score
- Selected difficulty
- Whether the player has won

Explain how changing state causes React to update the UI.
Do not modify the project.
```

**Trainer discussion:** Explain that React state is the source of truth for changing game data. The UI is rendered from that state. Participants should avoid direct DOM operations such as `document.getElementById(...).innerHTML = ...` for normal React UI updates.

---

## 7. Task 3 – Plan the Application Before Editing

Use a plan-first workflow. Ask Claude Code to propose a design before allowing it to create or modify files.

### Prompt 3 – Prepare an implementation plan

```text
Act as a senior React developer.

I want to build a responsive Number Guessing Game in this project.

Requirements:
- Generate a random integer between 1 and 100, inclusive.
- Allow a player to enter and submit a guess.
- Display Too Low, Too High or Correct Guess feedback.
- Track the number of attempts.
- Provide a Restart Game button.
- Validate empty input, non-numeric input, decimal values and values outside the allowed range.
- Disable guessing after the player wins.
- Use React state for all changing game data.
- Use reusable React components and separate game utility functions where appropriate.
- Use HTML, CSS and React only; do not add a backend.

Before editing any files:
1. Propose the component structure.
2. Identify the files to create or modify.
3. Explain the state variables and how data will flow between components.
4. Describe the validation and error-handling approach.
5. Define the acceptance criteria.

Do not edit files until I review the plan.
```

Review the proposed design with participants. Ask Claude Code to clarify anything unclear. Once the plan is acceptable, ask it to implement the core application.

---

## 8. Task 4 – Generate the Core Number Guessing Game

### Prompt 4 – Build the application

```text
Implement the approved plan for the Number Guessing Game.

Core functionality:
1. Generate a random whole number from 1 to 100, inclusive.
2. Provide a numeric input for the player's guess.
3. Provide a Submit Guess button.
4. Show Too Low when the guess is lower than the target.
5. Show Too High when the guess is higher than the target.
6. Show a success message when the guess is correct.
7. Increment the attempt count for each valid submitted guess.
8. Provide a Restart Game button that resets the target number, input,
   feedback, attempt count and game status.
9. Prevent further submissions after a correct guess.

Implementation requirements:
- Use React functional components and React state.
- Keep game calculations in small utility functions where appropriate.
- Do not manipulate the DOM directly.
- Use semantic HTML elements.
- Keep components readable and avoid unnecessary dependencies.
- Do not add a backend or database.

Create or update all required files. After implementation, explain the
important files and how state flows through the application.
```

### Expected game behavior

| Player action | Expected application response |
|---|---|
| Enters a number below the target | Displays Too Low |
| Enters a number above the target | Displays Too High |
| Enters the target number | Displays Correct Guess and ends the round |
| Submits a valid guess | Increments the attempt count |
| Selects Restart Game | Resets the game and generates a new target |
| Tries to guess after winning | Submission remains disabled until restart |

---

## 9. Task 5 – Add Form Validation, Accessibility and Error Handling

A reactive application must handle invalid input clearly and make its controls usable for different users.

### Prompt 5 – Improve validation and accessibility

```text
Review the Number Guessing Game and improve its input validation,
accessibility and basic error handling.

Validation requirements:
- Do not accept an empty guess.
- Accept whole numbers only.
- Reject decimal values and non-numeric values.
- Reject values below 1 or above the current maximum.
- Show a clear validation message near the input.
- Do not increment the attempt count for invalid input.
- Clear or update the validation message appropriately when the player
  enters a new value or submits a valid guess.

Accessibility requirements:
- Add a visible label associated with the guess input.
- Use semantic buttons and headings.
- Make feedback and validation messages available to screen readers
  using an appropriate aria-live region.
- Ensure all controls can be used with a keyboard.
- Provide visible focus styles and sufficient text/background contrast.
- Do not use color alone to communicate Too High, Too Low or success.

Error handling:
- Handle unexpected or invalid state safely.
- Show a user-friendly message instead of silently failing.
- Keep the game usable after a validation error.

Review the implementation and explain the improvements.
```

### Verify

1. Submit the form with no value.
2. Enter letters or symbols.
3. Enter a decimal such as `12.5`.
4. Enter `0` and `101`.
5. Enter a valid whole number.
6. Use Tab, Shift+Tab and Enter to navigate and submit.

Confirm that invalid guesses do not increase the attempt count.

---

## 10. Task 6 – Refactor the UI into Reusable React Components

The initial implementation may place most of the UI in `App.jsx`. Ask Claude Code to refactor it into reusable components while preserving the game behavior.

### Suggested component structure

```text
src/
├── components/
│   ├── GameHeader.jsx
│   ├── DifficultySelector.jsx
│   ├── GuessForm.jsx
│   ├── FeedbackMessage.jsx
│   ├── GameStats.jsx
│   └── Leaderboard.jsx
├── utils/
│   └── game.js
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

The `DifficultySelector` and `Leaderboard` components are used in the optional enhancement tasks. They may be added when those features are implemented.

### Prompt 6 – Component refactoring and styling consistency

```text
Refactor the Number Guessing Game UI into reusable React components.

Create suitable components for:
- GameHeader: game title and short instructions.
- GuessForm: guess input and Submit Guess action.
- FeedbackMessage: Too Low, Too High, success and validation messages.
- GameStats: attempts and score.
- RestartGameButton: restart action.

Requirements:
- Keep the main App component focused on coordinating state and components.
- Pass required data and event handlers through props.
- Keep the game logic in utility functions where appropriate.
- Avoid duplicating markup and styling.
- Use consistent spacing, colors, typography, button styles and border radius.
- Keep the layout responsive on mobile and desktop.
- Preserve all working functionality and validation behavior.

After refactoring, explain each component's responsibility and the props
it receives. Run a production build and fix any errors introduced.
```

### Expected outcome

The application should have a clear component structure. A change to React state should update the relevant component automatically. The player should not need to refresh the page to see feedback or updated statistics.

---

## 11. Task 7 – Improve the User Interface

Ask Claude Code to polish the application so that it looks like a small, finished web game.

### Prompt 7 – Responsive UI enhancement

```text
Improve the visual design of the Number Guessing Game.

Requirements:
- Create a centered game card with a clean, modern design.
- Use a subtle gradient or attractive page background.
- Make the guess input and primary button easy to identify.
- Style success, warning and validation feedback consistently.
- Add hover and focus states to interactive controls.
- Use responsive CSS for mobile, tablet and desktop layouts.
- Ensure readable font sizes and adequate spacing.
- Avoid excessive animations and visual clutter.

Keep the styles in CSS files and preserve the existing React component
structure and application behavior.
```

Run the application and inspect it at desktop and mobile widths.

---

## 12. Task 8 – Run and Test the Application

### Start the development server

In the VS Code terminal, run:

```powershell
npm run dev
```

**Explanation:** Runs the Vite development server using the `dev` script in `package.json`. Vite displays a local URL, commonly `http://localhost:5173/`.

1. Open the URL printed in the terminal.
2. Play the game using different guesses.
3. Verify feedback and attempt tracking.
4. Test the input validation cases.
5. Restart and confirm that the game resets.
6. Resize the browser to check responsive behavior.
7. Check that the browser console has no application errors.

### Build the application

Stop the development server with **Ctrl + C**, then run:

```powershell
npm run build
```

**Explanation:** Runs the Vite production build. It checks that the application can be compiled for deployment and writes the production output to the `dist` folder.

A successful build is a useful verification checkpoint, but it does not replace manual testing of the game behavior.

---

## 13. Task 9 – Add Difficulty Levels (Enhancement)

Add this feature if time permits.

### Requirements

| Level | Number range |
|---|---:|
| Easy | 1–50 |
| Medium | 1–100 |
| Hard | 1–500 |

The player should select a difficulty before starting or restarting a round. The displayed range, random target generation and input validation must use the selected difficulty.

### Prompt 8 – Difficulty selection

```text
Add difficulty levels to the Number Guessing Game.

Easy: 1 to 50
Medium: 1 to 100
Hard: 1 to 500

Requirements:
- Add a reusable DifficultySelector React component.
- Show the current minimum and maximum number for the selected level.
- Generate a new target within the selected range.
- Validate guesses using the selected range.
- When the difficulty changes, start a fresh round and reset the
  input, feedback, attempt count, score and win status.
- Keep difficulty selection accessible by keyboard.
- Do not duplicate game logic for each difficulty.

Explain how the selected difficulty flows into the game logic.
```

---

## 14. Task 10 – Add Score Tracking (Enhancement)

### Requirements

- Start each round with 100 points.
- Deduct 5 points for every incorrect valid guess.
- Do not deduct points for invalid input.
- Do not allow the score to become negative.
- Display the current score.
- Display the final score when the player wins.
- Reset the score when a new round starts.

### Prompt 9 – Scoring system

```text
Add a scoring system to the game.

Requirements:
- Start with 100 points for every new round.
- Deduct 5 points after each incorrect valid guess.
- Do not deduct points for invalid input.
- Keep the minimum score at zero.
- Display the current score in the GameStats component.
- Display a final score message when the player wins.
- Reset the score on restart or when difficulty changes.

Use React state and keep the scoring logic separate from the UI.
Add or update tests if a test framework is already configured.
```

---

## 15. Task 11 – Add a Leaderboard with Browser Local Storage (Enhancement)

### Requirements

- Store the top five scores in browser `localStorage`.
- Sort scores from highest to lowest.
- Display the leaderboard in the UI.
- Retain scores after refreshing the browser.
- Handle missing, invalid or unreadable stored data gracefully.

### Prompt 10 – Leaderboard

```text
Add a leaderboard to the Number Guessing Game.

Requirements:
- Save a player's score when a round is completed successfully.
- Store the top five scores in browser localStorage.
- Sort entries in descending order of score.
- Display the leaderboard using a reusable Leaderboard component.
- Store the difficulty, score, attempts and completion date for each entry.
- Load the leaderboard when the application starts.
- Handle missing, malformed or unavailable localStorage data without
  crashing the application.
- Do not save an unsuccessful or unfinished round.

Keep storage logic separate from the presentation components.
Explain how the leaderboard persists after a browser refresh.
```

**Note:** `localStorage` is browser storage, not a secure database. Use it only for this demonstration game; do not store confidential information.

---

## 16. Task 12 – Debug a Bug Using Claude Code

This exercise demonstrates how Claude Code can investigate a defect, explain its cause, modify code and verify the fix.

### Introduce a controlled bug

Ask participants to locate the random-number utility function. Temporarily use an incorrect formula similar to this:

```javascript
Math.floor(Math.random() * (max - min)) + min;
```

This formula excludes the maximum value. For example, the game may never generate `100` when the range is 1–100.

### Prompt 11 – Investigate the bug

```text
There is a bug in the random target number generation.

The game should generate an integer between the selected minimum and
maximum values, including both boundaries. However, the maximum value
is never generated.

Please:
1. Find the random-number generation logic.
2. Explain the root cause of the issue.
3. Explain the difference between an inclusive and exclusive upper bound.
4. Propose a correction before editing the code.

Do not modify files until I approve the proposed fix.
```

After discussing the diagnosis, ask Claude Code to fix it:

```text
Implement the approved fix.

Ensure the random number function supports any valid minimum and maximum
and includes both boundary values.

Review all places where this function is used, including each difficulty.
Add a small verification or test for the boundary calculation if the
project has a test setup. Explain how I can verify the fix.
```

**Trainer explanation:** For an inclusive integer range, the range width must include the final value. Participants should understand the reason for the correction rather than simply copying a replacement formula.

---

## 17. Task 13 – Refactor and Review the Application

### Prompt 12 – Final code review

```text
Perform a code review of the Number Guessing Game.

Review for:
- Correct React state usage and data flow.
- Component reusability and separation of concerns.
- Input validation and error handling.
- Accessibility labels, keyboard usage and live feedback.
- Responsive CSS and consistent styling.
- Correct random number range and game rules.
- Score and leaderboard behavior, if implemented.
- Unnecessary code, duplicated logic and console errors.

First provide a prioritized review report. Do not make changes yet.
```

Discuss the findings. Then ask Claude Code to implement only the fixes approved by the group.

### Generate project documentation

```text
Create or update the README.md for this Number Guessing Game.

Include:
1. Project overview and features.
2. Technologies used.
3. Prerequisites.
4. Commands to install dependencies and run the application.
5. Application folder structure.
6. Explanation of the main React components.
7. Game rules, difficulty levels and scoring system.
8. How the leaderboard uses localStorage, if implemented.
9. Known limitations.

Keep the documentation aligned with the actual implementation.
Do not claim that features exist unless they are present in the code.
```

---

## 18. Challenge Exercise – Further Enhancements

For participants who complete the main lab early, ask Claude Code to implement one or more of the following:

1. **Dark Mode:** Add a theme toggle and remember the preference in `localStorage`.
2. **Countdown Timer:** Add a configurable time limit and end the round when time expires.
3. **Sound Effects:** Play subtle sounds for correct, incorrect and completed guesses, with a mute option.
4. **Theme Selection:** Allow the player to switch between two or three visual themes.
5. **Best Score:** Display the player's best result and persist it across browser refreshes.

### Suggested challenge prompt

```text
Enhance the Number Guessing Game with a dark mode toggle and a
countdown timer.

Before implementation:
- Inspect the current architecture.
- Explain which components and state variables need changes.
- Identify how the features will interact with restart and difficulty.
- Propose an implementation plan.

After I approve the plan, implement the features without breaking
existing game functionality. Add accessible labels and handle timer
cleanup correctly when a game restarts or finishes.
```

---

## 19. Final Validation Checklist

Use this checklist before declaring the lab complete.

### Core application

- [ ] Application starts using `npm run dev`.
- [ ] A random number is generated within the configured range.
- [ ] Too Low, Too High and Correct Guess feedback work.
- [ ] Attempts are counted correctly.
- [ ] Restart resets the game.
- [ ] Further guesses are disabled after winning.

### Reactive UI and quality

- [ ] React state drives all changing game information.
- [ ] The UI updates without a page refresh.
- [ ] Components are reusable and responsibilities are clear.
- [ ] Invalid input is rejected with a helpful message.
- [ ] Labels, keyboard navigation and accessible feedback are present.
- [ ] Layout works on desktop and mobile screens.
- [ ] No unexpected browser console errors are present.
- [ ] `npm run build` completes successfully.

### Enhancements, if implemented

- [ ] Difficulty selection changes the allowed number range.
- [ ] Score calculation is correct.
- [ ] Top-five leaderboard persists after refresh.
- [ ] Stored data errors do not crash the application.

---

## 20. Discussion Questions

1. How is Claude Code different from inline code completion tools?
2. How did Claude Code explore and explain the Vite React project?
3. Why was it useful to request a plan before asking Claude Code to edit files?
4. What makes the application reactive?
5. How does React state flow from the main component to child components?
6. Why should the game logic be separated from the UI components?
7. How did Claude Code diagnose the random-number boundary bug?
8. Why should developers review generated changes and test the application themselves?

---

## 21. Key Takeaways

- Claude Code can inspect a project, explain its architecture and make multi-file changes.
- Clear, contextual prompts improve the quality of generated code.
- Plan-before-edit workflows help developers review an approach before implementation.
- React state enables reactive UI updates without direct DOM manipulation.
- Reusable components improve maintainability and styling consistency.
- Validation, accessibility and error handling are part of a complete application.
- Claude Code can assist with debugging and refactoring, but developers must verify the result.
- Human review remains essential when accepting AI-generated changes.

---

## Lab Completion

Congratulations! You have built a responsive Number Guessing Game using **Claude Code, React, HTML and CSS**. You have explored an existing project, used structured prompts to generate features, built a reactive interface, improved accessibility, refactored components, debugged a defect and generated project documentation.

**You have now experienced an end-to-end AI-assisted frontend development workflow with Claude Code.**

---

## References

- [Claude Code – Overview](https://code.claude.com/docs/en/overview)
- [Claude Code – Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)
- [Vite – Getting Started](https://vite.dev/guide/)
- [React – Quick Start](https://react.dev/learn)
