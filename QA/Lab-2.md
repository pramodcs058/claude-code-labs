# Lab 2: Generate Gherkin Feature Files with Claude Code

**Duration:** 30--45 minutes\
**Level:** Beginner to Intermediate\
**Role:** QA Automation Engineer\
**Tooling:** Visual Studio Code, Claude Code, Gherkin\
**Project:** `Healthcare-QA-Automation`

------------------------------------------------------------------------

## 1. Lab Overview

In Lab 1, you created a small Healthcare Appointment Booking application
and generated `tests/scenarios.md`. In this lab, you will use Claude
Code to transform selected test scenarios into clear, business-readable
Gherkin feature files.

The objective is to bridge the gap between test design and automation.
You will learn how to:

1.  Review existing test scenarios and select suitable candidates for
    BDD.
2.  Convert test scenarios into Gherkin using `Feature`, `Rule`,
    `Background`, `Scenario`, `Scenario Outline`, `Given`, `When`,
    `Then`, and `And`.
3.  Use examples and data tables appropriately.
4.  Keep each Gherkin scenario focused on one behavior and one
    observable outcome.
5.  Validate feature files against the application behavior and scenario
    catalogue.
6.  Prepare feature files for later automation with C#, NUnit, and
    Selenium.

**Scope:** This lab creates Gherkin feature files only. Do not implement
step definitions or Selenium/NUnit automation in this lab.

## 2. Business Scenario

The clinic's QA team has completed an initial test-scenario catalogue
for the appointment application. The team now wants to express selected
scenarios in Gherkin so that QA engineers, developers, and business
stakeholders can review the expected behavior using a common language.

The application supports these core workflows:

-   View and search doctors.
-   View available appointment slots.
-   Book an appointment.
-   Look up an appointment using its reference.
-   Cancel an appointment.

Use the actual application and `tests/scenarios.md` generated in Lab 1
as the source of truth. Do not introduce functionality that the
application does not implement or document.

## 3. Learning Objectives

By completing this lab, you will be able to:

-   Explain the purpose of Behavior-Driven Development (BDD).
-   Understand the Given--When--Then structure.
-   Convert test scenarios into Gherkin feature files.
-   Use `Scenario Outline` and `Examples` for data-driven behavior.
-   Keep Gherkin readable and independent of implementation details.
-   Review feature files for traceability, ambiguity, and duplication.
-   Prepare a clean feature-file structure for future automation.

## 4. Prerequisites

Before starting, ensure that:

-   Lab 1 has been completed, or the trainer has provided the completed
    practice project.
-   The `Healthcare-QA-Automation` project is open in Visual Studio
    Code.
-   Claude Code is available in the project workspace.
-   `tests/scenarios.md` exists and contains reviewed test scenarios.
-   The application can be run locally, if the environment permits.

Expected input from Lab 1:

``` text
Healthcare-QA-Automation/
├── src/
│   └── Healthcare.App/
├── tests/
│   └── scenarios.md
└── README.md
```

If `tests/scenarios.md` is missing, use the Lab 1 output or ask the
trainer for the prepared file. Do not spend this lab recreating the
entire application or repeating Lab 1.

------------------------------------------------------------------------

## 5. Lab Tasks and Time Plan

  Task        Activity                                                   Suggested time
  ----------- ---------------------------------------------------- --------------------
  1           Understand Gherkin and inspect scenario catalogue               5 minutes
  2           Select scenarios and define feature-file structure              5 minutes
  3           Generate Gherkin feature files                             10--15 minutes
  4           Review and improve Gherkin quality                          7--10 minutes
  5           Validate traceability and deliverables                       3--5 minutes
  **Total**                                                          **30--40 minutes**

------------------------------------------------------------------------

# Task 1: Understand Gherkin and Inspect the Scenario Catalogue

**Time:** 5 minutes

### Step 1.1 --- Understand the Gherkin structure

Gherkin describes application behavior in a structured, readable format.

  -----------------------------------------------------------------------
  Keyword                             Purpose
  ----------------------------------- -----------------------------------
  `Feature`                           Describes a capability or area of
                                      functionality

  `Rule`                              Describes a business rule supported
                                      by the Gherkin version/tooling

  `Background`                        Defines common preconditions for
                                      scenarios in a feature

  `Scenario`                          Describes one example of a behavior

  `Scenario Outline`                  Describes a parameterized scenario
                                      executed with multiple examples

  `Examples`                          Supplies values for a Scenario
                                      Outline

  `Given`                             Establishes the initial context or
                                      precondition

  `When`                              Describes the action or event

  `Then`                              Describes the expected, observable
                                      outcome

  `And` / `But`                       Adds related steps without
                                      repeating the main keyword
  -----------------------------------------------------------------------

### Step 1.2 --- Compare a test scenario with Gherkin

A test scenario from the scenario catalogue might say:

-   Title: Book an available appointment slot.
-   Preconditions: A doctor has an available future slot.
-   Steps: Enter patient details, select the doctor and slot, and
    submit.
-   Expected result: The appointment is created and a reference is
    displayed.

The same behavior can be expressed in Gherkin:

``` gherkin
Feature: Appointment booking

  Scenario: Patient books an available appointment slot
    Given a doctor has an available future appointment slot
    When the patient submits a booking with valid details
    Then the appointment should be created
    And a booking reference should be displayed
```

The Gherkin describes behavior, not the internal implementation. Avoid
statements such as "the controller calls the repository" or "the
database method returns true".

### Step 1.3 --- Ask Claude Code to inspect the existing scenarios

Enter this prompt:

``` text
@tests/scenarios.md

I am preparing BDD feature files for the Healthcare Appointment
Booking application.

Analyze the scenario catalogue and summarize:
1. The application features/modules.
2. The available scenario IDs under each module.
3. The high-priority scenarios.
4. Scenarios that are suitable for Gherkin.
5. Scenarios that need clarification before being expressed in Gherkin.

Do not modify any files.
Do not invent missing requirements.
Keep the summary concise.
```

**Checkpoint:** You should have a clear view of the scenarios available
for conversion.

------------------------------------------------------------------------

# Task 2: Select Scenarios and Define the Feature Structure

**Time:** 5 minutes

For this lab, create a manageable set of feature files rather than
converting every scenario.

### Step 2.1 --- Select scenarios

Choose approximately 8--12 scenarios from the catalogue, covering these
workflows:

1.  Doctor search.
2.  Viewing available slots.
3.  Successful appointment booking.
4.  Missing or invalid booking details.
5.  Attempting to book an unavailable slot.
6.  Booking a past slot.
7.  Looking up an appointment using a valid reference.
8.  Looking up an unknown appointment reference.
9.  Cancelling an active appointment.
10. Attempting to cancel an already cancelled appointment.
11. Verifying that a cancelled slot becomes available again.

The exact scenarios must exist in, or be traceable to,
`tests/scenarios.md`. If a behavior is not supported by the application,
mark it as needing clarification instead of creating a false
expectation.

### Step 2.2 --- Ask Claude Code to propose the feature-file structure

``` text
@tests/scenarios.md

Propose a simple Gherkin feature-file structure for this project.

Group the selected scenarios into these feature areas:
- Doctor search
- Appointment availability
- Appointment booking
- Appointment lookup
- Appointment cancellation

For each proposed feature file, list the scenario IDs that it will contain.

Do not create files yet.
Avoid creating one feature file per individual test scenario.
Keep the structure small and easy for a QA team to maintain.
```

A suitable structure is:

``` text
tests/
├── scenarios.md
└── features/
    ├── doctor-search.feature
    ├── appointment-availability.feature
    ├── appointment-booking.feature
    ├── appointment-lookup.feature
    └── appointment-cancellation.feature
```

The final structure may be adjusted to match the actual modules and
scenarios.

**Checkpoint:** Review the proposed grouping. Feature files should
represent business capabilities, not individual UI pages or automation
classes.

------------------------------------------------------------------------

# Task 3: Generate Gherkin Feature Files

**Time:** 10--15 minutes

### Step 3.1 --- Generate the feature files

Use this prompt:

``` text
@tests/scenarios.md

Create Gherkin feature files under tests/features/ for the
Healthcare Appointment Booking application.

Create feature files for:
1. Doctor search
2. Appointment availability
3. Appointment booking
4. Appointment lookup
5. Appointment cancellation

Convert approximately 8–12 high-priority scenarios from
tests/scenarios.md. Use the scenario IDs in comments or tags
so each Gherkin scenario can be traced to its source scenario.

GHERKIN GUIDELINES
- Use one clear Feature description per file.
- Use business-readable language.
- Use Given for preconditions.
- Use When for the action.
- Use Then for observable outcomes.
- Use And or But where needed.
- Use Background only when multiple scenarios genuinely share
  the same preconditions.
- Use Scenario Outline and Examples when the same behavior
  must be checked with multiple data values.
- Use a Data Table only when a step needs a structured set
  of related input values.
- Keep scenarios independent and avoid relying on execution order.
- Avoid UI selectors, CSS classes, database table names,
  controller names, and implementation-specific details.
- Avoid vague steps such as "the application works correctly".
- Do not combine several unrelated behaviors into one scenario.

TRACEABILITY
- Preserve the original scenario IDs, such as TS-001.
- Do not invent requirement IDs.
- If the source scenario has unclear expected behavior, mark it
  as needing clarification rather than guessing.

SCOPE
- Use only behaviors supported by the application or documented
  requirements.
- Do not create step definitions or automation code.
- Do not add new application features.

After creating the files:
1. List the files created.
2. List the source scenario IDs covered by each file.
3. List any scenarios excluded and explain why.
4. Identify assumptions or open questions.
```

### Step 3.2 --- Understand Scenario Outline and Examples

A `Scenario Outline` is useful when the same behavior is tested with
different input values.

Example:

``` gherkin
Feature: Appointment booking validation

  Scenario Outline: Reject invalid patient email
    Given the patient has selected an available appointment slot
    When the patient submits the booking with email "<email>"
    Then the booking should be rejected
    And an email validation message should be displayed

    Examples:
      | email             |
      | invalid-email     |
      | missing-at.com    |
      |                   |
```

Use this pattern only if the application actually validates these cases
and the expected result is supported by the requirements or
implementation. Adjust the examples to match the application's
validation rules.

### Step 3.3 --- Inspect the generated files

Open the `.feature` files in VS Code.

Check that:

-   Each file has one clear feature.
-   Each scenario describes one behavior.
-   Given, When, and Then steps are understandable.
-   Scenario IDs map to the source catalogue.
-   Examples contain meaningful test values.
-   Expected results are observable.
-   No unsupported behavior has been introduced.

**Checkpoint:** The `tests/features/` folder should contain a small set
of readable Gherkin feature files.

------------------------------------------------------------------------

# Task 4: Review and Improve Gherkin Quality

**Time:** 7--10 minutes

Claude Code can generate syntactically plausible Gherkin that is still
ambiguous, repetitive, or difficult to automate. Review it as a QA
engineer.

### Step 4.1 --- Perform a Gherkin quality review

Use:

``` text
Review all Gherkin files under tests/features/.

Act as a Senior QA Engineer with BDD experience.

For each feature file, review:

1. Feature name and description
2. Scenario clarity
3. Given-When-Then sequence
4. Business readability
5. Observable expected outcomes
6. Scenario independence
7. Appropriate use of Background
8. Appropriate use of Scenario Outline and Examples
9. Duplicate or overlapping scenarios
10. Traceability to tests/scenarios.md

Identify:
- Ambiguous steps
- Multiple actions hidden in one step
- Steps containing implementation details
- Expected results that cannot be verified
- Repeated setup that could be expressed as Background
- Scenario Outlines that should be simple Scenarios, or vice versa
- Missing scenario ID references

Do not modify the files yet.
Return a review report grouped by feature file.
```

### Step 4.2 --- Improve the feature files

Review Claude Code's findings. Then ask it to apply the corrections:

``` text
Apply the approved improvements to all files under tests/features/.

Requirements:
- Preserve valid scenario IDs and traceability.
- Keep the language business-readable.
- Keep scenarios independent.
- Avoid unnecessary Background sections.
- Use Scenario Outline only for genuinely repeated behavior
  with different input data.
- Keep expected outcomes specific and verifiable.
- Do not add unsupported application behavior.
- Do not create step definitions or automation code.

After editing, summarize the improvements made.
```

### Step 4.3 --- Ask Claude Code to explain one feature

Select one generated file and ask:

``` text
@tests/features/appointment-booking.feature

Explain this feature file to a junior QA engineer.

For each scenario:
- Explain the business behavior being validated.
- Identify the precondition.
- Identify the action.
- Explain the expected outcome.
- Identify the corresponding source scenario ID.

Do not change the file.
```

**Checkpoint:** Participants should be able to explain the Gherkin
scenarios without referring to the underlying C# implementation.

------------------------------------------------------------------------

# Task 5: Validate Traceability and Deliverables

**Time:** 3--5 minutes

### Step 5.1 --- Validate the feature files

Use:

``` text
@tests/scenarios.md

Validate all Gherkin files under tests/features/ against
the scenario catalogue.

Check:
1. Every Gherkin scenario has a source scenario ID.
2. Every referenced source scenario ID exists in scenarios.md.
3. The Gherkin expected result matches the source scenario.
4. No unsupported requirements or behaviors have been added.
5. No duplicate scenarios have been introduced.
6. Feature files use valid Gherkin structure and keywords.
7. The selected scenarios cover the key booking workflow.

Report:
- Total feature files
- Total Gherkin scenarios
- Source scenario IDs covered
- Source scenarios not converted
- Traceability issues
- Remaining assumptions

Do not claim that Gherkin syntax has been executed or validated
by a parser unless an actual parser or test runner was used.
```

### Step 5.2 --- Review the final folder structure

Expected output:

``` text
Healthcare-QA-Automation/
├── src/
│   └── Healthcare.App/
├── tests/
│   ├── scenarios.md
│   └── features/
│       ├── doctor-search.feature
│       ├── appointment-availability.feature
│       ├── appointment-booking.feature
│       ├── appointment-lookup.feature
│       └── appointment-cancellation.feature
└── README.md
```

Your exact feature-file names may differ if the generated structure is
more appropriate.

### Expected deliverables

  Deliverable             Expected result
  ----------------------- ----------------------------------------------
  Gherkin feature files   4--5 files grouped by business capability
  Scenario coverage       Approximately 8--12 selected scenarios
  Traceability            Each scenario linked to a `TS-xxx` ID
  Data-driven tests       Scenario Outline used where appropriate
  Review report           Ambiguities, duplicates, and gaps identified
  Validation summary      Coverage and unresolved assumptions reported

------------------------------------------------------------------------

## 6. Final Review Questions

1.  What is BDD, and how does Gherkin support collaboration?
2.  What is the purpose of Given, When, and Then?
3.  What is the difference between a Scenario and a Scenario Outline?
4.  When should Background be used?
5.  Why should Gherkin describe business behavior instead of CSS
    selectors or controller methods?
6.  Why should each scenario be independent?
7.  How do scenario IDs help maintain traceability?
8.  Why must Gherkin expected results be checked against the source
    scenario catalogue?

------------------------------------------------------------------------

## 7. Optional Challenge

**If time permits (5--10 additional minutes):**

Ask Claude Code to identify scenarios that are suitable for data-driven
testing and improve one feature file.

``` text
Review tests/features/appointment-booking.feature.

Identify scenarios that validate the same business rule with
different input values.

Convert only suitable scenarios into Scenario Outline format.
Provide at least three meaningful Examples rows where supported
by the application's validation rules.

Do not combine unrelated behaviors.
Preserve source scenario IDs and traceability.
Explain why Scenario Outline is appropriate for the selected case.
```

As an additional exercise, ask Claude Code to compare the Gherkin
feature files with `tests/scenarios.md` and list any scenario catalogue
entries that still need to be converted.

------------------------------------------------------------------------

## 8. Best Practices and Important Notes

1.  **Start with reviewed scenarios:** Gherkin should be derived from
    agreed requirements and test scenarios, not generated from
    assumptions.
2.  **Write for business and QA readers:** Use domain language such as
    "patient books an appointment" rather than implementation language
    such as "click the submit button".
3.  **Keep scenarios focused:** One scenario should validate one
    behavior or business rule.
4.  **Make outcomes observable:** A Then step should describe something
    that can be verified.
5.  **Use Background sparingly:** Do not hide important preconditions or
    create long setup sequences.
6.  **Use Scenario Outline appropriately:** Use it when the same
    behavior is evaluated with multiple data sets.
7.  **Maintain traceability:** Keep the original `TS-xxx` scenario ID
    associated with each Gherkin scenario.
8.  **Review AI output:** Claude Code may create ambiguous or
    unsupported steps. A QA engineer remains responsible for validating
    them.
9.  **Do not automate prematurely:** This lab creates feature files
    only. Step definitions and Selenium/NUnit bindings belong in a later
    lab.

## 9. Lab Completion Criteria

The lab is complete when:

-   [ ] `tests/scenarios.md` from Lab 1 has been reviewed.
-   [ ] A feature-file structure has been selected.
-   [ ] Gherkin files have been generated under `tests/features/`.
-   [ ] Approximately 8--12 scenarios have been converted.
-   [ ] Given--When--Then structure has been reviewed.
-   [ ] Scenario Outline and Examples have been used where appropriate.
-   [ ] Each Gherkin scenario maps to a source scenario ID.
-   [ ] Ambiguous or unsupported behavior is documented.
-   [ ] The generated feature files have been reviewed and validated.

**Expected outcome:** Participants can use Claude Code to transform a
reviewed QA scenario catalogue into maintainable, business-readable
Gherkin feature files, establishing a clear foundation for the next lab
on C# NUnit and Selenium automation.
