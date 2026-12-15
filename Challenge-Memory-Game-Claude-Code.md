# Lab – Build a Web-Based Memory Match Arena Using Claude Code

**Technology:** Python, Flask, HTML, CSS, JavaScript  
**Development environment:** VS Code + Claude Code  
**Suggested duration:** 75–105 minutes  
**Level:** Fundamental to Intermediate  
**Challenge reference:** [GH-300 – Challenge.md](https://github.com/pramodcs058/GH-300/blob/main/Challenge.md)

---

## 1. Lab objective

Use Claude Code to develop the **Web Application (Task 3)** of the Memory Match Arena challenge. Participants will inspect the existing game engine, plan the web architecture, build a Flask application, connect the browser UI to the game engine, test the game and generate project documentation.

The challenge defines Memory Match Arena as a card-based game in which players flip cards to find matching pairs. It specifies 4×4, 6×6 and 8×8 grids; random placement of pairs; a two-card-per-turn rule; matched cards remaining face up; unmatched cards flipping back after a delay; and completion when all pairs are matched.

The web version must run in a browser, reuse the core engine without changing its game rules, preserve game state correctly, support delayed mismatch handling, detect completion and provide a basic responsive UI.

### Learning outcomes

By completing this lab, participants will be able to:

1. Use Claude Code in VS Code to understand an existing codebase.
2. Apply plan-first prompting before asking Claude Code to modify files.
3. Separate reusable game logic from the Flask routes and browser UI.
4. Build a web interface that calls the core engine through API endpoints.
5. Handle game state, invalid moves and mismatch delays.
6. Use Claude Code to generate tests, debug defects and create documentation.

---

## 2. Game requirements

### Mandatory game mechanics

| Requirement | Expected behaviour |
|---|---|
| Grid sizes | Player can select 4×4, 6×6 or 8×8. |
| Card pairs | Each symbol appears exactly twice. |
| Randomization | Cards are shuffled for each new game. |
| Turn system | A player can reveal no more than two unmatched cards in a turn. |
| Match | Matching cards remain face up and are marked as matched. |
| Mismatch | Non-matching cards remain visible briefly and then turn face down. |
| Completion | The game ends when all pairs are matched. |
| Browser UI | Game runs in a browser with interactive cards. |
| State | A refresh must not unexpectedly lose the current game while the server is running. |
| Responsive layout | The card grid adapts to common desktop and mobile viewport widths. |

### Mandatory theme

For this lab, use **Countries & Flags** as the card theme. Use a local list of country names and flag symbols; do not depend on an external API. This keeps the exercise self-contained and avoids network dependency during the training.

### Architecture rule

The UI must call the core game engine. **Do not put game rules in JavaScript, HTML or Flask route handlers.** The UI can manage presentation and the mismatch delay, but the engine must validate moves, identify matches, update scores and detect completion.

If the console or desktop version from an earlier challenge task already exists, reuse its core engine as-is. Do not rewrite it just to fit the web UI. If the participant is starting from a clean folder, ask Claude Code to create and test a reusable core engine first, then use that same module from the web application.

---

## 3. Prerequisites

Ensure the following are available:

- Windows 10/11, macOS or Linux.
- Python 3.10 or later.
- VS Code.
- Claude Code extension configured in VS Code, or Claude Code CLI available in the VS Code terminal.
- Basic Python, HTML, CSS and JavaScript knowledge.
- Git (recommended).

### Verify Python

Open the VS Code terminal (**Terminal → New Terminal**) and run:

```powershell
py --version
```

If the `py` launcher is unavailable, try:

```powershell
python --version
```

**Explanation:** Confirms that Python is installed and available from the terminal.

### Verify Claude Code

If using the CLI, run:

```powershell
claude --version
```

**Explanation:** Displays the installed Claude Code CLI version. If the command is unavailable but the VS Code extension is installed and authenticated, open Claude Code from the VS Code activity bar and continue using the extension.

---

## 4. Create the project workspace

### Step 1 – Create and open the folder

In PowerShell:

```powershell
mkdir memory-match-arena-web
cd memory-match-arena-web
code .
```

**Command explanation:**

- `mkdir memory-match-arena-web` creates the project folder.
- `cd memory-match-arena-web` moves the terminal into that folder.
- `code .` opens the current folder in VS Code.

Open Claude Code from the VS Code activity bar. Confirm that its working directory is the `memory-match-arena-web` project.

### Step 2 – Create and activate a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If the activation script is blocked in the current PowerShell session, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

**Command explanation:**

- `py -m venv .venv` creates an isolated Python environment in `.venv`.
- `Activate.ps1` activates that environment for the current terminal.
- The execution-policy command changes policy only for the current PowerShell process; it does not permanently change the machine-wide policy.

For macOS/Linux, use:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3 – Install Flask

```powershell
python -m pip install --upgrade pip
python -m pip install Flask
python -m pip freeze > requirements.txt
```

**Command explanation:**

- `python -m pip install --upgrade pip` updates the package installer inside the active environment.
- `python -m pip install Flask` installs the Flask web framework.
- `python -m pip freeze > requirements.txt` records installed package versions so the environment can be recreated.

Check that Flask is installed:

```powershell
python -m flask --version
```

---

## 5. Understand the existing project before coding

### Step 4 – Ask Claude Code to inspect the workspace

Start with an analysis-only prompt. Do not ask Claude Code to create or modify files before it explains the requirements and plan.

**Prompt 1 – Requirement analysis and project inspection**

```text
Act as a senior Python and full-stack developer.

We need to implement the Web Application (Task 3) of the
Memory Match Arena challenge described in the supplied
Challenge.md requirements.

First inspect the current workspace and any existing game-engine
files. Do not modify any files yet.

Explain:
1. What files and modules already exist.
2. Where the core game rules are implemented.
3. How a new game is initialized.
4. How a card flip is validated.
5. How matching and mismatching pairs are handled.
6. How the game determines that all pairs are matched.
7. Which existing functions or classes the Flask app should call.

The web application must reuse the existing core engine without
changing its game rules. Identify any integration gaps and propose
an implementation plan.

If no core engine exists, say so and propose a separate,
testable core-engine module before proposing the web layer.
Do not write code yet.
```

**What participants should learn:** Claude Code can inspect the repository, trace program flow and identify reusable components before making changes.

**Checkpoint:** Participants should be able to point out the core-engine file and explain how the web layer will call it.

> **Important:** If the earlier console or desktop challenge project is in a different folder, open that project or copy the reusable engine module into this workspace first. Preserve its game rules. If the engine uses different method names from the examples below, ask Claude Code to adapt the Flask integration to the actual methods rather than forcing the engine to match a sample interface.

---

## 6. Define the target project structure

### Step 5 – Ask Claude Code to propose the architecture

Use the plan mode available in your Claude Code version, or explicitly request a plan before implementation.

**Prompt 2 – Plan the web application**

```text
Prepare a step-by-step implementation plan for the web version
of Memory Match Arena.

Use:
- Python and Flask for the web server.
- The existing reusable game engine for all game rules.
- HTML for the page structure.
- CSS for a responsive card grid and card-flip appearance.
- JavaScript fetch() calls to communicate with Flask endpoints.

Requirements:
- Support 4x4, 6x6 and 8x8 grids.
- Use the Countries & Flags theme with local sample data.
- Shuffle pairs for every new game.
- Allow only two unmatched card flips per turn.
- Keep matched cards face up.
- Flip mismatched cards back after a short delay.
- Show moves, matched pairs and game-completion status.
- Provide a New Game / Reset option.
- Preserve the active game when the browser page is refreshed
  while the Flask development server remains running.

Keep game rules in the core engine. Flask should expose the
engine through API endpoints. JavaScript should handle rendering,
button interactions and the visual delay only.

List the files to create or update, the responsibility of each
file, the API endpoints, the state-management approach and the
validation plan. Do not implement until I approve the plan.
```

### Suggested project structure

Ask Claude Code to use this structure, while retaining the name and location of any existing core-engine module:

```text
memory-match-arena-web/
│
├── app.py                       # Flask app and API routes
├── memory_engine.py             # Reusable game logic (reuse existing engine)
├── requirements.txt             # Python dependencies
├── README.md                    # Project setup and usage
├── .gitignore                   # Ignore virtual environment and cache files
│
├── templates/
│   └── index.html               # Game page
│
├── static/
│   ├── css/
│   │   └── style.css            # Responsive layout and card styling
│   └── js/
│       └── game.js              # UI events and API calls
│
└── tests/
    └── test_memory_engine.py    # Core-engine tests (reuse or extend)
```

**File responsibilities:**

| File | Responsibility |
|---|---|
| `memory_engine.py` | Owns game rules, state transitions, validation, matching and completion detection. |
| `app.py` | Creates the Flask app, manages the browser session and exposes API endpoints. |
| `templates/index.html` | Defines the page, grid-size selector, score area and card container. |
| `static/css/style.css` | Controls responsive layout, card appearance, animations and focus states. |
| `static/js/game.js` | Calls the API, renders the returned state and schedules the mismatch-resolution request. It must not decide whether cards match. |
| `tests/test_memory_engine.py` | Validates game-engine behaviour independently of the browser. |
| `README.md` | Documents setup, run commands, gameplay and project structure. |

**Checkpoint:** Review the architecture. Ensure there is no second copy of the game rules in `app.py` or `game.js`. Approve the plan before implementation.

---

## 7. Create or verify the reusable core engine

### Step 6 – Ensure the core engine supports the web workflow

If you already have a tested engine from Task 1 or Task 2, skip engine creation and ask Claude Code to verify that it exposes the operations needed by the web app. Do not change the existing game rules.

If starting from a clean workspace, use this prompt to create the core engine before building the web UI.

**Prompt 3 – Create a reusable and testable core engine (only if needed)**

```text
Create a reusable Python game-engine module for Memory Match Arena.

Keep all game rules in this module. Do not add Flask, HTML,
CSS or browser-specific code to it.

Requirements:
1. Support grid sizes 4x4, 6x6 and 8x8 only.
2. Create exactly grid_size * grid_size cards.
3. Each symbol must occur exactly twice.
4. Shuffle card positions for each new game.
5. Track card IDs, symbols, matched status and revealed status.
6. Permit only two unmatched cards to be revealed in a turn.
7. Keep matching cards revealed and mark them as matched.
8. For a mismatch, keep both cards revealed until an explicit
   resolve_mismatch operation is called by the application.
9. Reject invalid card IDs, selecting the same card twice,
   selecting an already matched card and additional flips while
   a mismatch is pending.
10. Track moves, matched pairs, total pairs and completion status.
11. Use Countries & Flags sample data stored locally in the module.
12. Keep the state serializable so the web layer can store it.

Provide clear functions or methods for:
- Creating a new game.
- Flipping a card.
- Resolving a pending mismatch.
- Returning a safe public game state that does not reveal the
  symbols of face-down cards.

Generate or update unit tests for valid moves, invalid moves,
matching pairs, mismatching pairs, grid validation and completion.
Run the tests and report the results.
```

### Core-engine design notes

The exact function names may differ depending on the pre-existing engine. The web layer needs equivalent operations:

- `new_game(grid_size)` – initializes and shuffles a new board.
- `flip_card(state, card_id)` – validates a flip and updates the state.
- `resolve_mismatch(state)` – turns the two unmatched cards face down after the UI delay.
- `public_state(state)` – returns only the information the browser is allowed to display.

**Security and fairness check:** The API must not send the symbol/name of a face-down card to the browser. Otherwise, a participant could inspect the browser's network response and see the full deck.

Run the tests before proceeding:

```powershell
python -m unittest discover -s tests -v
```

**Command explanation:** `unittest discover` searches the `tests` folder for test modules and runs the test cases. `-v` displays each test name and its result.

**Checkpoint:** The engine tests pass. The engine can create all three board sizes, reject invalid moves and identify game completion without any Flask dependency.

---

## 8. Build the Flask web application

### Step 7 – Implement Flask routes and session handling

**Prompt 4 – Build the Flask backend**

```text
Implement the Flask backend for Memory Match Arena.

Before editing, confirm the actual function/class names and
state format exposed by the existing core engine. Integrate with
those APIs; do not duplicate or rewrite game rules.

Create these routes:

1. GET /
   - Render templates/index.html.

2. POST /api/game
   - Accept JSON containing grid_size.
   - Validate that the size is 4, 6 or 8.
   - Create a new game by calling the core engine.
   - Store the active game against the browser session.
   - Return the safe public game state.

3. GET /api/game
   - Return the current game's safe public state.
   - Return a clear error if no game has been started.

4. POST /api/game/flip
   - Accept JSON containing card_id.
   - Call the core engine to process the flip.
   - Return the updated safe public state and a clear result
     such as first_card, match, mismatch or invalid_move.

5. POST /api/game/resolve-mismatch
   - Call the core engine to resolve a pending mismatch.
   - Return the updated safe public game state.

Implementation requirements:
- Use the core engine for all game-rule decisions.
- Validate request JSON and handle malformed input.
- Return suitable HTTP status codes and readable error messages.
- Keep each browser's game separate from other browser sessions.
- Preserve the game through a page refresh while the server
  process is running.
- Do not expose hidden card symbols in API responses.
- Keep the code readable and add comments where useful.
- Read the Flask secret key from an environment variable and
  clearly mark any local fallback as development-only.

For this workshop demo, an in-memory server-side dictionary
keyed by a random session ID is acceptable. Explain that this
storage is for a single-process local demo: it is lost when the
server restarts and is not suitable for multi-worker production.
Do not claim that it is persistent database storage.

After implementation, explain the route flow and run a basic
backend validation.
```

### Expected API behaviour

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Loads the game page. |
| `POST` | `/api/game` | Starts or resets a game with the selected grid size. |
| `GET` | `/api/game` | Retrieves the current browser session's game state. |
| `POST` | `/api/game/flip` | Requests a card flip. |
| `POST` | `/api/game/resolve-mismatch` | Resolves a mismatch after the delay. |

**Session-state note:** For this local lab, server-side in-memory state linked to a Flask session is a straightforward demonstration. It survives a browser refresh while that server process is running. It does not survive a server restart. A production multi-instance application should use shared server-side storage such as Redis or a database.

### Step 8 – Run and inspect the backend

Ask Claude Code to check the implementation and dependencies, then run:

```powershell
python -m pip install -r requirements.txt
python app.py
```

**Command explanation:**

- `python -m pip install -r requirements.txt` installs the packages listed in the dependency file.
- `python app.py` starts the Flask development server if the app is configured with an `app.run(...)` entry point.

If Claude Code configures the application to be launched through the Flask CLI instead, use the command it documents, for example:

```powershell
python -m flask --app app run --debug
```

**Command explanation:** `--app app` tells Flask to load the application from `app.py`; `run` starts the development server; `--debug` enables development-time debugging and automatic reload. Do not use Flask debug mode in production.

Open the local URL printed in the terminal, commonly:

```text
http://127.0.0.1:5000
```

**Checkpoint:** The Flask app starts without errors and the home page loads in the browser.

---

## 9. Build the browser-based game interface

### Step 9 – Create the HTML page

**Prompt 5 – Generate the game page**

```text
Create templates/index.html for Memory Match Arena.

Include:
- Game title: Memory Match Arena.
- A short instruction explaining how to play.
- A grid-size selector with 4x4, 6x6 and 8x8 options.
- A New Game button.
- A game board container.
- A score panel showing moves, matched pairs and total pairs.
- A status area for messages such as Match found, Try again
  and You won.

Load static/css/style.css and static/js/game.js using Flask's
url_for('static', filename=...).
Use semantic HTML and accessible labels. Use buttons for cards
so they can be reached with a keyboard.
Do not put any game rules or matching logic in the HTML.
```

### Step 10 – Create responsive styling

**Prompt 6 – Generate CSS**

```text
Create static/css/style.css for the Memory Match Arena UI.

Requirements:
- Clean, modern game layout.
- Responsive card grid for 4x4, 6x6 and 8x8.
- Cards should have a clear face-down and face-up appearance.
- Use a simple flip or reveal transition.
- Matched cards should look visually distinct.
- Provide visible keyboard-focus styles.
- Maintain readable text and sufficient contrast.
- Fit desktop, tablet and mobile viewport widths.
- Avoid hard-coded grid dimensions that only work for 4x4.

The JavaScript will set the board's grid column count based on
server state. CSS must support that dynamic layout.
```

### Step 11 – Implement browser interactions

The JavaScript should only manage browser interaction and rendering. The server-side core engine remains the authority for card validation, matching and completion.

**Prompt 7 – Connect JavaScript to the API**

```text
Create static/js/game.js to connect the browser UI to the
Flask API.

Requirements:
1. On page load, request the current game state. If there is no
   current game, start a 4x4 game.
2. When New Game is clicked, send the selected grid size to
   POST /api/game.
3. Render the board using the safe public state returned by the
   server. Face-down cards must not contain hidden symbols in
   the browser data.
4. When a card is clicked, send its card_id to
   POST /api/game/flip.
5. Render the returned state and update moves, matched pairs
   and status messages.
6. When the server reports a mismatch, temporarily disable card
   interaction, wait approximately 900 milliseconds, call
   POST /api/game/resolve-mismatch and render the new state.
7. Do not decide in JavaScript whether two cards match. The
   engine response is authoritative.
8. Prevent rapid repeated clicks while an API request is in
   progress. The backend must also reject invalid moves.
9. When the game is complete, display a clear completion message.
10. Handle API/network errors and show a readable message.
11. Use textContent or safe DOM APIs for text rather than
    injecting untrusted values with innerHTML.

Keep the code organized into small functions such as:
- loadGameState()
- startNewGame()
- renderGame(state)
- handleCardClick(cardId)
- resolveMismatchAfterDelay()
- updateStatus(message)

Explain how each function works after implementation.
```

**Why is the delay in JavaScript?** The browser controls when the two revealed cards are shown to the player and when it asks the server to resolve a mismatch. The engine still owns the game state and validates that no extra card can be flipped while the mismatch is pending. The delay is a presentation/timing concern, not a matching rule.

**Checkpoint:** The page displays a selectable grid, clickable cards and score information. New Game resets the board.

---

## 10. Test the complete web game

### Step 12 – Run through the acceptance checklist

Use the browser and verify each item.

| Test | Steps | Expected result |
|---|---|---|
| Start a 4×4 game | Select 4×4 and click New Game. | 16 cards are displayed as 8 pairs. |
| Start a 6×6 game | Select 6×6 and click New Game. | 36 cards are displayed as 18 pairs. |
| Start an 8×8 game | Select 8×8 and click New Game. | 64 cards are displayed as 32 pairs. |
| Random shuffle | Start the same grid size more than once. | Card positions are shuffled for each new game. |
| First flip | Click one face-down card. | The selected card is revealed. |
| Match | Find and flip a matching pair. | Both cards stay face up and matched-pair count increases. |
| Mismatch | Flip two different cards. | Both remain visible briefly, then turn face down. |
| Two-card rule | Try clicking a third card before mismatch resolution. | The move is rejected or the UI remains temporarily locked. |
| Invalid move | Try selecting a matched or already revealed card. | The engine rejects the move and state remains valid. |
| Refresh | Refresh the browser during an active game. | Current game is restored while the server remains running. |
| Reset | Click New Game. | A new shuffled board is created and counters reset. |
| Completion | Match every pair. | A completion message is displayed and no further flips are accepted. |
| Responsive layout | Resize to a narrow mobile width. | Cards remain visible and usable without horizontal overflow. |

### Step 13 – Ask Claude Code to test and review

**Prompt 8 – Generate or update automated tests**

```text
Review the existing tests for the Memory Match Arena core engine.

Generate or update unit tests for:
- 4x4, 6x6 and 8x8 board creation.
- Exactly two occurrences of every symbol.
- Randomized card order across new games (avoid a flaky test;
  test the shuffle operation or use a controlled random seed).
- Valid first and second flips.
- Matching pair remains matched.
- Mismatch remains pending until resolve_mismatch is called.
- Additional flip is rejected while mismatch is pending.
- Invalid card IDs and duplicate card selection are rejected.
- Game completion is detected after all pairs are matched.

Also add Flask route tests if practical. Test API validation,
missing game state, safe public-state output and invalid requests.

Run the tests and report:
1. Tests passed.
2. Tests failed.
3. Defects found.
4. Recommended fixes.

Do not weaken or remove a test just to make the suite pass.
```

Run the tests from the VS Code terminal. The project may use `unittest` or `pytest`, depending on the existing test setup. For `unittest`:

```powershell
python -m unittest discover -s tests -v
```

If Claude Code added `pytest` to `requirements.txt`, use:

```powershell
python -m pytest -v
```

**Command explanation:** Runs the automated test suite and prints individual test outcomes. Use the test runner already selected for the project; do not install both frameworks unless there is a clear reason.

### Step 14 – Debug a deliberately introduced issue

Ask Claude Code to inspect a real failure from the browser or test output. If the application is working perfectly, use this controlled exercise: temporarily change the mismatch delay in `game.js` to an excessively long value or break the API path, then ask Claude Code to diagnose it.

**Prompt 9 – Debug systematically**

```text
The Memory Match Arena web application is not behaving as expected.

Observed issue:
[Paste the browser console error, terminal output or exact
steps that reproduce the issue.]

Investigate the problem systematically:
1. Reproduce or trace the reported failure.
2. Identify the component responsible: browser UI, Flask route,
   session-state handling or core engine.
3. Explain the root cause before changing files.
4. Propose the smallest safe correction.
5. Implement the approved correction.
6. Run relevant automated tests and describe the result.

Do not rewrite the application or duplicate game rules in the UI.
```

**Trainer discussion:** Ask participants why the game rules belong in the engine, why the browser must not receive hidden card symbols, and why both the client and server should guard against rapid or invalid clicks.

---

## 11. Generate project documentation

### Step 15 – Generate README.md

**Prompt 10 – Create project documentation**

```text
Create or update README.md for Memory Match Arena.

Include:
1. Project overview and objective.
2. Game rules and supported grid sizes.
3. Technology stack.
4. Project folder structure and responsibilities.
5. Python virtual-environment setup for Windows and macOS/Linux.
6. Dependency installation commands.
7. Application run command.
8. Local browser URL.
9. API endpoint summary with request examples.
10. How game state is maintained and the limitations of the
    in-memory development storage.
11. How to run automated tests.
12. Current limitations and possible future enhancements.

Do not claim that the application uses a database, persistent
production storage, multiplayer or a leaderboard unless those
features actually exist in the code.

Check every command and endpoint against the current project.
```

### Step 16 – Final Claude Code review

**Prompt 11 – Final quality review**

```text
Perform a final review of the Memory Match Arena web project.

Check the implementation against the GH-300 Challenge.md
Task 3 acceptance criteria:
- Browser-based application.
- Existing core engine reused without changing its game rules.
- Interactive card flipping.
- Correct session/game-state handling.
- Mismatch delay and resolution.
- Game-completion detection.
- Responsive UI.

Also check:
- No game rules duplicated in JavaScript or Flask routes.
- Face-down card symbols are not exposed by API responses.
- Invalid moves and malformed requests are handled.
- Tests pass.
- README commands match the project.

Classify findings as Critical, Important or Minor.
Do not modify files. Provide a concise review report with
file names and suggested corrections.
```

---

## 12. Run commands – Quick reference

Run these commands from the project root with the virtual environment activated.

| Command | Purpose |
|---|---|
| `py --version` | Check Python version on Windows. |
| `py -m venv .venv` | Create a virtual environment. |
| `.\.venv\Scripts\Activate.ps1` | Activate the environment in PowerShell. |
| `python -m pip install Flask` | Install Flask. |
| `python -m pip freeze > requirements.txt` | Record installed dependencies. |
| `python app.py` | Start the app if `app.py` has an `app.run()` entry point. |
| `python -m flask --app app run --debug` | Start using the Flask CLI. |
| `python -m unittest discover -s tests -v` | Run standard-library unit tests. |
| `python -m pytest -v` | Run pytest tests, if pytest is configured. |

To stop the development server, press **Ctrl + C** in the terminal.

---

## 13. Final deliverables

At the end of the lab, participants should have:

- [ ] A Flask application that opens in a browser.
- [ ] 4×4, 6×6 and 8×8 selectable grids.
- [ ] Countries & Flags card theme using local data.
- [ ] Randomly shuffled card pairs.
- [ ] Two-card-per-turn validation enforced by the core engine.
- [ ] Matched cards that remain face up.
- [ ] Mismatched cards that flip back after a delay.
- [ ] Moves, matched-pair count and completion status.
- [ ] New Game / Reset functionality.
- [ ] Game state restored after a page refresh while the local server is running.
- [ ] Responsive browser UI.
- [ ] Automated tests for the core game logic.
- [ ] README.md with setup, execution and test instructions.

---

## 14. Optional enhancements (only after all mandatory criteria pass)

These are optional ideas, not requirements for the core challenge:

1. Add a countdown timer and display elapsed time.
2. Store the best score locally in the browser.
3. Add sound effects with a mute option.
4. Add a difficulty selector or additional visual themes.
5. Add a leaderboard backed by a database.
6. Add multiplayer support.
7. Integrate an external API for dynamic card content.

Do not start these enhancements until the required web-game acceptance criteria are complete.

---

## 15. Trainer notes

### Recommended delivery approach

1. **Explain the challenge (5–10 min):** Discuss the game mechanics and the progressive Console → Desktop → Web approach in the source challenge.
2. **Inspect and plan (10–15 min):** Demonstrate Claude Code repository exploration and plan-first prompting.
3. **Build the web backend (20–25 min):** Generate Flask routes and integrate the reusable engine.
4. **Build the UI (20–25 min):** Generate HTML, CSS and JavaScript, then run the app.
5. **Test and debug (15–20 min):** Validate matching, mismatching, state and completion behaviour.
6. **Document and review (5–10 min):** Generate README and run the final Claude Code review.

### Questions to ask participants

- Why should the core game engine be separate from Flask and JavaScript?
- Why should the API hide the symbols of face-down cards?
- What prevents a third card from being selected while a mismatch is pending?
- What is the difference between browser UI state and authoritative game state?
- Why does an in-memory store not qualify as production persistence?
- How did plan-first prompting help reduce unnecessary changes?

### Scope reminder

This lab implements the **web stage (Task 3)** of the source challenge. The source challenge also expects console and desktop versions as earlier progressive stages. Those stages are not recreated here; their reusable core engine should be carried forward into the web application. The source identifies Flask, Streamlit or an optional frontend framework as valid web implementation choices. This lab selects Flask with HTML/CSS/JavaScript to make the browser interactions and API flow explicit.

---

## Reference

- [GH-300 repository – Challenge.md](https://github.com/pramodcs058/GH-300/blob/main/Challenge.md)
- [Flask Documentation – Quickstart](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Python Documentation – venv](https://docs.python.org/3/library/venv.html)
