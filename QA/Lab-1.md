# Lab 1: Build a Small QA Practice Project and Generate Test Scenarios with Claude Code

**Duration:** 30--45 minutes\
**Level:** Beginner to Intermediate\
**Role:** QA Automation Engineer\
**Tooling:** Visual Studio Code, Claude Code, .NET SDK\
**Project:** `Healthcare-QA-Automation`

------------------------------------------------------------------------

## 1. Lab Overview

In this lab, you will use Claude Code to create a small-to-moderate
Healthcare Appointment Booking application and then use the application
requirements and source code to generate a structured QA test-scenario
document.

The application is intentionally limited in scope. It is a practice
project for QA training, not a production healthcare platform. You will
focus on a few realistic workflows rather than building a large
enterprise system.

You will use Claude Code to:

1.  Create a simple web application from a clear project prompt.
2.  Explore the generated code and understand its functionality.
3.  Identify requirements, workflows, validations, and business rules.
4.  Generate positive, negative, boundary, and basic integration test
    scenarios.
5.  Review the scenarios and create a requirement-to-scenario
    traceability matrix.

**This lab does not require Selenium or NUnit automation code.** The
output will be a reviewed `tests/scenarios.md` file that can be used in
a later lab to generate Gherkin and automation tests.

## 2. Business Scenario

A small clinic wants a basic web application that allows patients to
view doctors and book appointments online.

For this practice project, the application will support only these core
capabilities:

-   View a list of doctors.
-   Search doctors by name or specialization.
-   View available appointment slots for a doctor.
-   Book an appointment by providing basic patient details.
-   View a confirmation after booking.
-   Cancel an existing appointment.
-   Validate mandatory fields and prevent booking an unavailable or past
    slot.

The project should be small enough to create and understand during a
training session, while still providing useful workflows and business
rules for QA test design.

### Scope boundaries

To keep the lab within 30--45 minutes, do not add the following unless
the trainer specifically asks:

-   Patient account registration and login.
-   Payment processing or insurance integration.
-   Medical records, prescriptions, or patient health information.
-   Notifications, email/SMS integrations, or external services.
-   Microservices, cloud deployment, containerization, or complex
    infrastructure.
-   Role-based administration portals.

Use synthetic data only. This is a training application and must not
contain real patient information.

## 3. Learning Objectives

By completing this lab, you will be able to:

-   Use Claude Code to create a small application from a
    natural-language specification.
-   Provide clear scope boundaries so that AI does not over-engineer a
    project.
-   Ask Claude Code to inspect a codebase before generating QA
    artefacts.
-   Identify functional requirements and business rules from code and
    documentation.
-   Generate test scenarios with preconditions, steps, test data, and
    expected results.
-   Use `@` file references to provide existing project files as
    context.
-   Review AI-generated output for accuracy, completeness, and
    traceability.

## 4. Prerequisites

Before starting, ensure that:

-   Visual Studio Code is installed.
-   Claude Code is installed and you can start a Claude Code session in
    VS Code.
-   The .NET SDK is installed and available from the terminal.
-   You have permission to create and modify files in your working
    folder.

Check the .NET SDK using:

``` bash
dotnet --version
```

If the command is unavailable, ask the trainer for the approved .NET
setup before continuing.

------------------------------------------------------------------------

## 5. Lab Tasks and Time Plan

  -------------------------------------------------------------------------
  Task                  Activity                             Suggested time
  --------------------- ---------------------- ----------------------------
  1                     Create the small                      8--10 minutes
                        practice application   
                        using Claude Code      

  2                     Inspect the generated                  4--5 minutes
                        project and understand 
                        its workflows          

  3                     Identify requirements                  4--5 minutes
                        and business rules     

  4                     Generate                             10--12 minutes
                        `tests/scenarios.md`   

  5                     Review, improve, and                  7--10 minutes
                        validate the scenarios 

  **Total**                                              **33--42 minutes**
  -------------------------------------------------------------------------

The trainer may shorten the review activity to fit a 30-minute session.
The optional challenge is outside the core time allocation.

------------------------------------------------------------------------

# Task 1: Create the Healthcare Appointment Booking Practice Project

**Time:** 8--10 minutes

### Step 1.1 --- Create and open the working folder

1.  Create a folder named `Healthcare-QA-Automation`.
2.  Open Visual Studio Code.
3.  Select **File → Open Folder** and open `Healthcare-QA-Automation`.
4.  Start Claude Code from the VS Code interface.
5.  Confirm that Claude Code is working in the project root.

### Step 1.2 --- Ask Claude Code to create the application

Copy the following prompt into Claude Code. This prompt deliberately
limits the scope so that the project remains suitable for a short QA
lab.

``` text
Act as a practical .NET developer. Create a small-to-moderate
Healthcare Appointment Booking web application in the current
workspace.

PROJECT GOAL
Build a simple clinic appointment application that QA engineers
can explore and test. Keep the implementation understandable
for beginner-to-intermediate developers.

TECHNOLOGY
- C#
- ASP.NET Core MVC or Razor Pages (choose one and use it consistently)
- .NET version supported by the installed SDK
- Entity Framework Core
- SQLite for local data storage
- Bootstrap for a basic responsive user interface

FUNCTIONAL SCOPE
Implement only these features:

1. Doctor Listing
   - Display a list of sample doctors.
   - Show each doctor's name, specialization, and a short description.
   - Allow searching by doctor name or specialization.

2. Doctor Availability
   - Allow a user to select a doctor and view a small set of
     available appointment slots.
   - Use simple seeded sample slots.
   - Do not build a calendar integration.

3. Appointment Booking
   - Provide a form with patient name, email, selected doctor,
     and selected appointment slot.
   - Validate mandatory fields and basic email format.
   - Prevent booking a slot that is already booked.
   - Prevent booking a slot in the past.
   - Show a booking confirmation with an appointment reference.

4. Appointment Management
   - Provide a simple page to find or view an appointment using
     its reference.
   - Allow the user to cancel an appointment.
   - When a booking is cancelled, make the slot available again.
   - Show a clear message when an appointment cannot be found
     or has already been cancelled.

SIMPLE BUSINESS RULES
- A booking must include patient name, email, doctor, and slot.
- A slot can have only one active appointment.
- A past slot cannot be booked.
- A cancelled appointment must not continue to reserve its slot.
- Use a generated appointment reference.
- Do not collect or store medical history or sensitive health data.

PROJECT STRUCTURE
Use a straightforward structure. For example:

Healthcare-QA-Automation/
├── Healthcare.QAPractice.sln
├── src/
│   └── Healthcare.App/
│       ├── Controllers/ or Pages/
│       ├── Models/
│       ├── Data/
│       ├── Views/ (if using MVC)
│       ├── wwwroot/
│       └── Program.cs
├── tests/
└── README.md

You may adjust the structure if required by the selected
ASP.NET Core template, but do not introduce unnecessary projects.

IMPLEMENTATION GUIDELINES
- Keep the code simple and readable.
- Use a small number of classes and pages.
- Seed a few synthetic doctors and future appointment slots.
- Use SQLite and create the database automatically on first run
  or document the exact database setup command.
- Add clear validation messages to the UI.
- Use stable HTML identifiers or data-testid attributes on
  important controls so Selenium can locate them later.
- Keep configuration local and do not add real credentials or secrets.
- Do not use external APIs or paid services.
- Do not add authentication, payments, notifications, or deployment.
- Do not generate Selenium or NUnit tests in this task.

WORKING APPROACH
1. Briefly explain the proposed implementation and file structure.
2. Create the application files.
3. Restore dependencies and build the application.
4. Fix compilation errors that are caused by the generated code.
5. Provide the exact command to run the application.
6. Provide a short manual smoke-test checklist.

Keep the implementation within this scope. Do not add extra
features without asking me first.

Do not claim that the application works unless you have actually
built it successfully. If a command cannot be run, state that clearly.
```

### Step 1.3 --- Review Claude Code's plan

Before allowing implementation, quickly check that Claude Code has
proposed:

-   One ASP.NET Core web application.
-   SQLite for simple local persistence.
-   Doctor listing/search, slot viewing, booking, and cancellation.
-   Basic form validation and clear booking confirmation.
-   No login, payment, external integration, or complex architecture.

If Claude Code proposes a much larger solution, respond:

``` text
Keep the project within the original lab scope.
Remove unnecessary components, projects, integrations, and features.
Implement only doctor search, slot viewing, appointment booking,
appointment lookup, and cancellation.
```

### Step 1.4 --- Build and run the application

Ask Claude Code to build the application and report the result. Then use
the command it provides, typically similar to:

``` bash
dotnet build
dotnet run --project src/Healthcare.App
```

The exact project path may differ depending on the generated structure.
Use the path confirmed by Claude Code.

Open the local URL printed in the terminal and perform a quick smoke
test:

1.  View the doctor list.
2.  Search for a doctor.
3.  View available slots.
4.  Book one future slot using synthetic patient details.
5.  Confirm that the booking is displayed.
6.  Try booking the same slot again.
7.  Cancel the appointment and check whether the slot becomes available
    again.

**Checkpoint:** The application should build and run, or Claude Code
should clearly report what remains unresolved. Do not spend the whole
lab debugging environment or SDK installation issues; use the trainer's
prepared project if necessary.

------------------------------------------------------------------------

# Task 2: Inspect the Generated Project

**Time:** 4--5 minutes

Now that the application has been created, ask Claude Code to inspect it
as a QA engineer.

### Step 2.1 --- Inspect the repository

Enter this prompt:

``` text
I am a QA Automation Engineer. Inspect the Healthcare Appointment
Booking application that you have just created.

Do not modify any files.

Identify:
1. The main application structure and technologies.
2. The pages or routes available to a user.
3. The main user workflows.
4. The data models and their relationships.
5. The validation rules implemented in the application.
6. The appointment booking and cancellation logic.
7. The business rules that are implemented.
8. Any features that were requested but are incomplete or missing.

Separate your findings into:
- Confirmed from source code
- Inferred from implementation
- Not implemented / needs clarification

Refer to relevant file names or code locations where possible.
Do not invent features or behavior.
```

### Step 2.2 --- Review the response

Check whether Claude Code has correctly identified:

-   Doctor listing and search.
-   Appointment slot selection.
-   Booking form and validations.
-   Appointment reference or lookup.
-   Cancellation behavior.
-   Slot availability rules.

**QA practice:** Verify important findings against the actual source
files. AI-generated summaries are useful, but they are not evidence that
a feature is implemented correctly.

------------------------------------------------------------------------

# Task 3: Identify Requirements and Business Rules

**Time:** 4--5 minutes

### Step 3.1 --- Generate a QA-focused requirement summary

Use this prompt:

``` text
Based on the application source code and README, prepare a
QA-focused requirements summary.

Organize the requirements under these modules:
1. Doctor Listing and Search
2. Doctor Availability
3. Appointment Booking
4. Appointment Lookup and Confirmation
5. Appointment Cancellation

For each requirement, provide:
- Requirement ID (REQ-001, REQ-002, etc.)
- Requirement description
- Related module
- Business rule or validation
- Source file or code location, where available
- Status: Implemented, Partially Implemented, or Needs Clarification

Do not convert assumptions into confirmed requirements.
Identify incomplete or conflicting behavior separately.
Do not modify project files.
```

### Step 3.2 --- Examine the key business rules

Ask Claude Code:

``` text
Review the appointment booking application and analyze these
business rules:

1. Required patient details must be provided.
2. The email address must have a valid format.
3. A past appointment slot cannot be booked.
4. A slot cannot have more than one active booking.
5. A cancelled appointment must release its slot.
6. An unknown appointment reference must produce a clear response.
7. A cancelled appointment should not be cancelled repeatedly.

For each rule:
- State whether it is implemented.
- Identify positive test conditions.
- Identify negative test conditions.
- Identify boundary conditions.
- Mention any clarification needed.

Do not assume a rule is implemented just because it appears
in this prompt. Verify it against the code.
```

**Checkpoint:** You should have a short requirement list and a clear
understanding of the application's testable business rules.

------------------------------------------------------------------------

# Task 4: Generate Test Scenarios

**Time:** 10--12 minutes

Now use Claude Code to create the scenario catalogue.

### Step 4.1 --- Generate `tests/scenarios.md`

Copy and execute this prompt:

``` text
Create a QA test-scenario document at:

tests/scenarios.md

Use the application source code, README, and requirements
identified during this session.

Cover these modules:

1. Doctor Listing and Search
2. Doctor Availability
3. Appointment Booking
4. Appointment Lookup and Confirmation
5. Appointment Cancellation

For every test scenario, include:

- Scenario ID (TS-001, TS-002, ...)
- Requirement ID
- Module
- Scenario title
- Scenario description
- Preconditions
- Test steps
- Test data
- Expected result
- Priority (High, Medium, Low)
- Test type (Positive, Negative, Boundary, Integration)

Include relevant scenarios for the following conditions:

DOCTOR LISTING AND SEARCH
- View the doctor list.
- Search by a valid doctor name.
- Search by specialization.
- Search with no matching results.
- Submit an empty search, if supported.

DOCTOR AVAILABILITY
- View available slots for a valid doctor.
- View slots when none are available.
- Request availability for an invalid doctor identifier.
- Verify that booked slots are not shown as available.

APPOINTMENT BOOKING
- Book an available future slot with valid patient details.
- Submit the form with missing mandatory fields.
- Submit an invalid email address.
- Attempt to book a past slot.
- Attempt to book a slot that is already reserved.
- Verify that a successful booking displays an appointment reference.
- Verify that a booking is persisted and can be found.

APPOINTMENT LOOKUP AND CONFIRMATION
- Find an appointment using a valid reference.
- Search using an invalid reference.
- Verify the displayed appointment details.
- Verify the status of a cancelled appointment.

APPOINTMENT CANCELLATION
- Cancel an active appointment.
- Attempt to cancel an unknown appointment.
- Attempt to cancel an already cancelled appointment.
- Verify that the cancelled slot becomes available again.
- Verify that the cancelled appointment is no longer treated
  as an active booking.

For each scenario:
- Use realistic but synthetic test data.
- Make expected results observable and verifiable.
- Avoid vague expected results such as "system should work".
- Do not create unsupported pages, fields, or behavior.
- If a scenario depends on unclear behavior, mark it
  "Needs Clarification" and document the assumption.
- Do not include real patient information.

Also add:
1. A requirement-to-scenario traceability matrix.
2. A list of requirement gaps and open questions.
3. A scenario coverage summary by module.
4. A scenario coverage summary by test type.
5. A list of high-priority scenarios recommended for automation.

Do not generate Selenium, NUnit, or API automation code.

Create the tests folder if it does not exist.
Save the completed document as tests/scenarios.md.
After creating it, report the file path and summarize its contents.
```

### Step 4.2 --- Understand the `@` file reference

After Claude Code creates the file, reference it in a follow-up prompt:

``` text
@tests/scenarios.md

Review the generated scenarios and identify:
- Duplicate scenarios
- Missing expected results
- Missing negative test cases
- Missing boundary test cases
- Scenarios without requirement traceability
- Scenarios based on assumptions

Do not rewrite the file immediately.
First report your findings and recommended corrections.
```

**What does `@tests/scenarios.md` mean?**

The `@` syntax allows you to reference an existing file and bring its
contents into the context of your prompt. It is useful when you want
Claude Code to analyze, refine, or transform an existing QA artefact.

If the file does not exist, first ask Claude Code to create it. A file
reference is not a substitute for a file-creation instruction.

### Step 4.3 --- Review the generated scenarios

Open `tests/scenarios.md` in VS Code and check:

-   Are all five modules covered?
-   Does every scenario have a unique ID?
-   Are preconditions and test steps clear?
-   Can the expected result be verified?
-   Are negative and boundary conditions included?
-   Are assumptions clearly marked?
-   Does the traceability matrix reference valid requirement and
    scenario IDs?

Do not accept a large scenario count as proof of good coverage. Review
scenario quality and traceability.

------------------------------------------------------------------------

# Task 5: Review, Improve, and Validate the Scenarios

**Time:** 7--10 minutes

### Step 5.1 --- Ask Claude Code to identify coverage gaps

Use:

``` text
@tests/scenarios.md

Act as a Senior QA Engineer reviewing this test-scenario catalogue.

Check:
1. Functional coverage across all five application modules.
2. Positive and negative test coverage.
3. Boundary-value coverage.
4. Integration coverage across doctor selection, booking,
   lookup, and cancellation.
5. Data validation coverage.
6. Requirement-to-scenario traceability.

Identify:
- Missing scenarios
- Duplicate scenarios
- Scenarios with unclear steps
- Scenarios with non-verifiable expected results
- Scenarios based on assumptions
- High-priority gaps

Return a prioritized review report.
Do not modify tests/scenarios.md yet.
```

### Step 5.2 --- Apply the corrections

After reviewing the findings, use:

``` text
Update tests/scenarios.md using the approved findings from the review.

Preserve existing valid scenario IDs wherever possible.
Add new scenarios with unique IDs.
Update the traceability matrix and coverage summaries.
Keep assumptions and unresolved questions clearly marked.

Do not invent requirements or application behavior.
After updating the file, summarize the changes.
```

### Step 5.3 --- Validate the Markdown document

Ask Claude Code:

``` text
Validate tests/scenarios.md.

Check:
- Markdown headings and tables are correctly formatted.
- Scenario IDs are unique.
- Requirement IDs referenced in scenarios exist in the document.
- Traceability matrix references valid scenario IDs.
- Every scenario includes all required fields.
- Coverage summaries are consistent with the scenarios.

Report any remaining issues. Do not claim validation passed
if any checks have not actually been performed.
```

**Checkpoint:** The scenario document should now be reviewed, traceable,
and ready to serve as input for test design and automation.

------------------------------------------------------------------------

# 6. Final Deliverable and Review

### Expected project structure

The exact application structure may vary slightly depending on the
ASP.NET Core template Claude Code selected. At minimum, the project
should contain the application and the generated scenario document.

``` text
Healthcare-QA-Automation/
├── src/
│   └── Healthcare.App/
│       ├── Controllers/ or Pages/
│       ├── Models/
│       ├── Data/
│       ├── Views/ (if using MVC)
│       └── Program.cs
├── tests/
│   └── scenarios.md
└── README.md
```

### Expected deliverable: `tests/scenarios.md`

  Section                 Expected output
  ----------------------- -------------------------------------------------
  Test scenarios          Module-wise scenarios with unique IDs
  Test classification     Positive, Negative, Boundary, Integration
  Test data               Synthetic patient, doctor, and appointment data
  Traceability            Requirement-to-scenario mapping
  Coverage summary        Module-wise and test-type summary
  Requirement gaps        Assumptions and clarification points
  Automation candidates   High-priority scenarios for automation

### Final review questions

1.  How did Claude Code create the application from a natural-language
    prompt?
2.  Why is it important to define scope boundaries in a
    project-generation prompt?
3.  Why should we inspect the generated code before generating test
    scenarios?
4.  What is the difference between a requirement and a test scenario?
5.  Why are negative and boundary scenarios important?
6.  How does a traceability matrix help a QA team?
7.  What is the purpose of `@tests/scenarios.md` in a follow-up prompt?
8.  Why must a QA engineer review AI-generated scenarios before
    automation?

------------------------------------------------------------------------

## 7. Optional Challenge

**If time permits (5--10 additional minutes):**

Ask Claude Code to convert five high-priority scenarios into Gherkin
feature files.

``` text
@tests/scenarios.md

Select five high-priority scenarios from doctor search,
appointment booking, and cancellation.

Convert them into Gherkin scenarios using:
- Feature
- Scenario
- Given
- When
- Then
- And

Use clear, business-readable language.
Do not generate automation code.

Save the feature files under:

tests/features/
```

Review the generated `.feature` files and verify that each one maps back
to a scenario ID in `tests/scenarios.md`.

------------------------------------------------------------------------

## 8. Best Practices and Important Notes

1.  **Keep the project small:** A training project should demonstrate
    useful workflows without introducing unnecessary architecture.
2.  **Define scope boundaries:** Explicitly tell Claude Code what not to
    build. This helps prevent over-engineering.
3.  **Inspect before generating:** Ask Claude Code to understand the
    repository before requesting QA artefacts.
4.  **Use specific prompts:** State the role, context, expected output,
    constraints, and destination file.
5.  **Keep requirements traceable:** Each scenario should map to a
    requirement or be explicitly marked as an assumption.
6.  **Verify AI output:** Claude Code can produce plausible but
    unsupported test cases. Validate them against the application.
7.  **Separate test design from automation:** Complete and review test
    scenarios before generating Selenium or NUnit code.
8.  **Protect sensitive information:** Use synthetic healthcare data
    only. Never use real patient records in this lab.

## 9. Lab Completion Criteria

The lab is complete when:

-   [ ] The small practice application has been generated.
-   [ ] The application has been built and run, or any environment
    blocker has been recorded.
-   [ ] Doctor listing/search, slot viewing, booking, lookup, and
    cancellation have been inspected.
-   [ ] Requirements and business rules have been summarized.
-   [ ] `tests/scenarios.md` has been created.
-   [ ] Positive, negative, boundary, and integration scenarios have
    been reviewed.
-   [ ] A requirement-to-scenario traceability matrix exists.
-   [ ] Requirement gaps and assumptions are documented.
-   [ ] The generated document has been reviewed and validated.

**Expected outcome:** Participants use Claude Code to create a
manageable application for practice, understand its behavior, and
transform its requirements into a structured, reviewable QA
test-scenario catalogue---without spending the session building a large
application or prematurely writing automation code.
