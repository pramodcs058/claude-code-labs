# Lab 3: Build UI Automation Tests with C#, NUnit, Selenium WebDriver, and Claude Code

**Duration:** 30--45 minutes\
**Level:** Beginner to Intermediate\
**Role:** QA Automation Engineer\
**Tooling:** Visual Studio Code, Claude Code, C#, NUnit, Selenium
WebDriver\
**Project:** `Healthcare-QA-Automation`

------------------------------------------------------------------------

## 1. Lab Overview

In Lab 1, you created a small Healthcare Appointment Booking application
and generated `tests/scenarios.md`. In Lab 2, you converted selected
scenarios into Gherkin feature files.

In this lab, you will use Claude Code to create a lightweight C# UI
automation test project using **NUnit, Selenium WebDriver, and the Page
Object Model (POM)**. You will automate a small number of important
end-to-end UI workflows against the practice application.

The focus is on a maintainable starting framework---not a large
enterprise automation platform.

By the end of this lab, you will:

1.  Inspect the application's UI and identify stable element locators.
2.  Create a C# NUnit test project.
3.  Add Selenium WebDriver dependencies.
4.  Build a small Page Object Model.
5.  Automate selected appointment workflows.
6.  Execute the tests and use Claude Code to investigate failures.

**Important:** This lab uses the Gherkin feature files from Lab 2 as a
behavioral reference. It does not implement Cucumber/SpecFlow bindings.
The NUnit tests will automate the same business behaviors directly
through Selenium.

## 2. Business Scenario

The clinic wants confidence that patients can use the appointment
application successfully. The QA team has selected a few high-value
browser workflows for automation.

The practice application supports:

-   Viewing and searching doctors.
-   Viewing available appointment slots.
-   Booking an appointment.
-   Looking up an appointment using its reference.
-   Cancelling an appointment.

The automation will focus on a small representative set:

1.  Verify that the doctor list is displayed.
2.  Search for a doctor, where search is implemented.
3.  Book an available appointment using valid synthetic patient data.
4.  Verify that a booking confirmation/reference is displayed.
5.  Cancel the appointment and verify the resulting status or slot
    availability.

Do not automate every scenario in this session. Prioritize a few
reliable end-to-end tests and establish a repeatable framework
structure.

## 3. Learning Objectives

By completing this lab, you will be able to:

-   Ask Claude Code to inspect UI pages and controls before writing
    tests.
-   Create and configure a C# NUnit test project.
-   Install and use Selenium WebDriver.
-   Apply Page Object Model to separate locators/actions from test
    assertions.
-   Use stable element identifiers such as `data-testid`.
-   Run tests using the .NET CLI.
-   Diagnose common Selenium failures with Claude Code.
-   Keep test data synthetic and avoid brittle automation patterns.

## 4. Prerequisites

Before starting, ensure that:

-   Lab 1 practice application is available.
-   Lab 2 feature files exist under `tests/features/`, or the trainer
    has provided them.
-   Visual Studio Code and Claude Code are available.
-   .NET SDK is installed.
-   A supported browser (preferably Microsoft Edge or Chrome) is
    installed.
-   The application can be started locally.

Check the SDK:

``` bash
dotnet --version
```

Check the application project path and run instructions in `README.md`.
The application may use a different project path or startup command
depending on how it was generated.

### Expected input structure

``` text
Healthcare-QA-Automation/
├── src/
│   └── Healthcare.App/
├── tests/
│   ├── scenarios.md
│   └── features/
│       ├── doctor-search.feature
│       ├── appointment-booking.feature
│       └── appointment-cancellation.feature
└── README.md
```

The actual feature-file names may differ. Use the files that exist in
your project.

------------------------------------------------------------------------

## 5. Lab Tasks and Time Plan

  ------------------------------------------------------------------------
  Task                  Activity                            Suggested time
  --------------------- --------------------- ----------------------------
  1                     Start the application                 5--7 minutes
                        and inspect UI        
                        locators              

  2                     Create NUnit test                     5--7 minutes
                        project and add       
                        Selenium packages     

  3                     Create Page Objects                 10--15 minutes
                        and UI tests with     
                        Claude Code           

  4                     Run tests and debug                  7--10 minutes
                        failures              

  5                     Review framework and                  3--5 minutes
                        deliverables          

  **Total**                                             **30--44 minutes**
  ------------------------------------------------------------------------

If the application or browser setup is not ready, use the trainer's
prepared running application and spend the session on the test framework
and automation.

------------------------------------------------------------------------

# Task 1: Start the Application and Inspect UI Locators

**Time:** 5--7 minutes

### Step 1.1 --- Start the web application

Open a VS Code terminal at the project root. Use the startup command
documented in the project's README. A typical command may look like:

``` bash
dotnet run --project src/Healthcare.App
```

Use the actual project path generated in Lab 1. Wait for ASP.NET Core to
print the local application URL, for example:

``` text
Now listening on: http://localhost:5000
```

The port may be different. Use the exact URL printed by your
application.

Open the URL in your browser and check that the application loads.

### Step 1.2 --- Inspect the main UI workflows

Manually explore:

1.  Doctor listing page.
2.  Doctor search control.
3.  Doctor availability/slot selection.
4.  Appointment booking form.
5.  Booking confirmation.
6.  Appointment lookup and cancellation, if implemented.

Record the visible labels and controls. Do not guess element IDs or
selectors.

### Step 1.3 --- Ask Claude Code to inspect automation locators

Enter this prompt:

``` text
Act as a Senior C# Selenium Automation Engineer.

Inspect the Healthcare Appointment Booking application's
Razor/MVC views, HTML, and related UI code.

Identify the UI elements required to automate these workflows:
1. Doctor listing and search
2. Viewing doctor appointment slots
3. Booking an appointment
4. Reading the booking confirmation/reference
5. Looking up and cancelling an appointment

For each element, report:
- Page or view
- Business purpose
- Preferred locator
- Actual id, name, or data-testid value from the source
- Whether the locator is stable

Prefer id, name, or data-testid attributes.
Avoid XPath based on complex page layout and avoid fragile CSS selectors.

Do not modify any files.
If a suitable stable locator is missing, identify the element and
recommend a simple data-testid attribute to add.
Do not invent selectors that are not present in the source.
```

### Step 1.4 --- Add stable identifiers if required

If Claude Code identifies missing stable locators, ask it to add only
the required `data-testid` attributes to the relevant UI elements.

Use:

``` text
Add stable data-testid attributes to the UI controls needed for
the selected Selenium workflows.

Keep the existing UI behavior and styling unchanged.
Use clear names such as:
- doctor-search
- doctor-result
- appointment-slot
- patient-name
- patient-email
- book-appointment
- booking-reference
- appointment-reference
- cancel-appointment

Use only identifiers that correspond to real controls in this application.
Do not add controls or functionality that do not already exist.
Summarize the files changed.
```

Review the changes before proceeding.

**Checkpoint:** You know the application's local URL and have identified
stable locators for the selected workflows.

------------------------------------------------------------------------

# Task 2: Create the NUnit Test Project and Add Selenium

**Time:** 5--7 minutes

### Step 2.1 --- Ask Claude Code to plan the test project

Use this prompt:

``` text
I need a small C# UI automation test project for the
Healthcare Appointment Booking application.

Use:
- C#
- NUnit
- Selenium WebDriver
- Page Object Model
- .NET CLI

Inspect the existing solution and propose the smallest suitable
test project structure under tests/.

The project should include:
- A NUnit test project
- Pages folder for Page Object classes
- Tests folder for NUnit test classes
- A simple WebDriver setup/teardown fixture
- A central place for the application base URL

Do not add API testing, reporting platforms, dependency injection,
containerization, parallel execution, or complex framework layers.

First show the proposed structure and package references.
Do not modify files until I approve the plan.
```

Review the plan. Keep it simple.

### Step 2.2 --- Create the NUnit project

After approving the plan, ask Claude Code to create the project. A
typical .NET CLI command is:

``` bash
dotnet new nunit -n Healthcare.UI.Tests -o tests/Healthcare.UI.Tests
```

The command may differ if the solution already contains a test project.
Do not create a duplicate project.

Add the project to the solution if the solution file exists:

``` bash
dotnet sln add tests/Healthcare.UI.Tests/Healthcare.UI.Tests.csproj
```

### Step 2.3 --- Add Selenium dependencies

Ask Claude Code to add compatible package references:

``` text
Add the NuGet dependencies required for a basic Selenium NUnit
test project.

Use:
- Selenium.WebDriver
- Selenium.Support, if needed by the selected Selenium version

Use the current compatible package versions for this project's
target framework.

Do not add unrelated packages.
Restore the project and report any package or compatibility errors.
```

Claude Code may use `dotnet add package` commands. Review the package
names and target framework before accepting.

**Checkpoint:** The NUnit test project exists and its dependencies
restore successfully.

------------------------------------------------------------------------

# Task 3: Create Page Objects and UI Tests

**Time:** 10--15 minutes

### Step 3.1 --- Generate the basic WebDriver fixture

Use this prompt:

``` text
Create a simple NUnit WebDriver fixture for the
Healthcare.UI.Tests project.

Requirements:
- Use NUnit [SetUp] and [TearDown].
- Create one WebDriver instance for each test.
- Use ChromeDriver or EdgeDriver based on the browser available
  in the training environment.
- Use Selenium's supported driver management behavior for the
  installed package version.
- Read the application base URL from a simple configuration
  setting or a clearly defined constant.
- Set a reasonable implicit wait only if needed; prefer explicit
  waits for dynamic elements.
- Always quit and dispose of the driver in teardown.
- Capture useful failure information if practical, but do not
  add a reporting framework.

Keep the implementation small and readable.
Do not use Thread.Sleep.
Explain how to run the tests.
```

Review the fixture. In particular, verify that the driver is closed even
when a test fails.

### Step 3.2 --- Generate Page Object classes

Ask Claude Code:

``` text
Create a small Page Object Model for the actual application UI.

Create Page Object classes only for pages required by these
workflows:
1. Doctor listing/search
2. Appointment booking
3. Appointment confirmation or appointment lookup/cancellation,
   depending on the application's actual page structure.

Each Page Object should:
- Store locators for its page.
- Expose business-focused methods such as SearchDoctor(),
  SelectAppointmentSlot(), EnterPatientDetails(),
  SubmitBooking(), FindAppointment(), and CancelAppointment()
  where those actions exist.
- Use explicit waits for elements that load dynamically.
- Avoid exposing unnecessary WebDriver implementation details
  to the test classes.

Use the real locators found in the application source.
Do not invent page elements or behavior.
Keep the Page Objects small. Do not create a base-page hierarchy
unless it genuinely reduces duplication.
```

Review the classes and verify that locators match the real HTML.

### Step 3.3 --- Generate a small set of NUnit UI tests

Use this prompt:

``` text
@tests/scenarios.md

Also inspect the Gherkin files under tests/features/.

Create a small set of NUnit Selenium UI tests for the
Healthcare Appointment Booking application.

Automate these representative workflows, if supported by the UI:

TEST 1: Doctor listing
- Open the doctor listing page.
- Verify that doctor information is displayed.

TEST 2: Doctor search
- Search for a doctor by a supported search field.
- Verify that the expected matching result is displayed.

TEST 3: Successful appointment booking
- Select a doctor and an available future slot.
- Enter synthetic patient name and email.
- Submit the booking.
- Verify that a confirmation or appointment reference is displayed.

TEST 4: Appointment cancellation
- Use the appointment reference from a successful booking,
  or create the required booking as part of the test.
- Cancel the appointment.
- Verify the cancellation confirmation or status.

IMPLEMENTATION RULES
- Use NUnit assertions.
- Use the existing Page Object Model classes.
- Use stable id, name, or data-testid locators.
- Use explicit waits for asynchronous UI behavior.
- Do not use Thread.Sleep.
- Use synthetic test data only.
- Avoid hardcoded assumptions about seeded records where possible.
- Do not depend on test execution order.
- Each test must establish its own required data or setup.
- Clean up test-created data where the application supports it.
- Do not create tests for functionality that is not implemented.
- Add comments mapping tests to source scenario IDs where available.

After implementation:
1. List the test classes and test methods created.
2. Map each test to its source TS-xxx scenario ID.
3. Explain how to execute the tests.
4. Identify any scenarios that could not be automated and why.
```

### Step 3.4 --- Understand the Page Object Model

The expected separation is:

  Layer               Responsibility
  ------------------- --------------------------------------------------
  NUnit test class    Defines test intent and assertions
  Page Object         Encapsulates page locators and user interactions
  WebDriver fixture   Creates and disposes the browser
  Application         Provides the UI behavior under test

For example, a test should express business intent:

``` csharp
[Test]
public void DoctorList_ShouldDisplayDoctors()
{
    doctorPage.Open();
    Assert.That(doctorPage.HasDoctorResults(), Is.True);
}
```

The actual method names and implementation should match the generated
Page Object classes. This example illustrates the separation of
responsibilities; it is not a complete implementation.

**Checkpoint:** You have a small NUnit test suite using Selenium and
Page Objects.

------------------------------------------------------------------------

# Task 4: Execute Tests and Debug Failures

**Time:** 7--10 minutes

### Step 4.1 --- Build the test project

From the project root, run:

``` bash
dotnet build tests/Healthcare.UI.Tests/Healthcare.UI.Tests.csproj
```

Use the actual project path if Claude Code created a different name.

If the build fails, copy the complete error into Claude Code and ask it
to diagnose the root cause before editing files.

### Step 4.2 --- Run the UI tests

Ensure that:

-   The application is running.
-   The configured base URL is correct.
-   The selected browser is installed.
-   The test project has restored successfully.

Run:

``` bash
dotnet test tests/Healthcare.UI.Tests/Healthcare.UI.Tests.csproj
```

Observe the browser as the tests execute. Review the NUnit test summary
in the terminal.

### Step 4.3 --- Debug a failed test using Claude Code

If a test fails, provide the actual failure output:

``` text
The Selenium NUnit test execution has failed.

Analyze the failure output below and inspect the related
test class, Page Object, and application UI code.

Failure output:
[PASTE THE ACTUAL TEST FAILURE HERE]

Investigate possible causes:
1. Incorrect or outdated locator
2. Incorrect application base URL
3. Element not available when the test searches for it
4. Unexpected application validation
5. Test data or slot availability issue
6. Incorrect test expectation
7. Browser or WebDriver configuration issue

Do not immediately rewrite the test.
First explain the likely root cause and identify the relevant file.
Then propose the smallest correction.
Do not use Thread.Sleep as a workaround.
Do not weaken or remove meaningful assertions merely to make
the test pass.
```

Review Claude Code's explanation and approve a focused correction.

### Step 4.4 --- Re-run the affected test

After the correction:

``` bash
dotnet test tests/Healthcare.UI.Tests/Healthcare.UI.Tests.csproj
```

If time is limited, run only the affected test using an NUnit filter
supported by the project:

``` bash
dotnet test tests/Healthcare.UI.Tests/Healthcare.UI.Tests.csproj --filter "FullyQualifiedName~DoctorList"
```

Replace `DoctorList` with the actual test name or a matching part of its
fully qualified name.

**Checkpoint:** Record the actual test result. Distinguish passed,
failed, skipped, and not executed tests. Never report a test as passed
unless it was run successfully.

------------------------------------------------------------------------

# Task 5: Review the Framework and Deliverables

**Time:** 3--5 minutes

### Step 5.1 --- Ask Claude Code for a framework review

``` text
Review the UI automation test project under tests/.

Check:
1. NUnit project configuration and package references.
2. WebDriver setup and teardown.
3. Page Object Model separation.
4. Locator stability.
5. Use of explicit waits.
6. Presence of Thread.Sleep.
7. Test independence and test data assumptions.
8. Quality and usefulness of NUnit assertions.
9. Mapping between automated tests and TS-xxx scenario IDs.

Do not modify files.
Provide a concise review report with high-priority improvements.
Clearly distinguish issues found in code from recommendations.
```

### Step 5.2 --- Review the expected project structure

A possible structure is:

``` text
Healthcare-QA-Automation/
├── src/
│   └── Healthcare.App/
├── tests/
│   ├── scenarios.md
│   ├── features/
│   │   ├── doctor-search.feature
│   │   ├── appointment-booking.feature
│   │   └── appointment-cancellation.feature
│   └── Healthcare.UI.Tests/
│       ├── Pages/
│       │   ├── DoctorPage.cs
│       │   ├── BookingPage.cs
│       │   └── AppointmentPage.cs
│       ├── Tests/
│       │   ├── DoctorTests.cs
│       │   └── AppointmentTests.cs
│       ├── Fixtures/
│       │   └── WebDriverFixture.cs
│       └── Healthcare.UI.Tests.csproj
└── README.md
```

The exact structure and class names may differ. Keep the project
consistent with the files actually generated.

### Expected deliverables

  Deliverable          Expected result
  -------------------- ---------------------------------------------------
  NUnit project        C# test project created and buildable
  Selenium setup       Browser driver setup and teardown
  Page Objects         Small set of classes for actual application pages
  UI tests             Approximately 3--4 representative tests
  Assertions           Meaningful checks of visible application outcomes
  Traceability         Automated tests mapped to `TS-xxx` scenarios
  Execution evidence   Actual build and test results
  Review               Identified framework improvements and limitations

------------------------------------------------------------------------

## 6. Final Review Questions

1.  What is Selenium WebDriver used for?
2.  Why do we use NUnit in a C# automation project?
3.  What problem does the Page Object Model solve?
4.  Why should locators be based on stable IDs or `data-testid`
    attributes?
5.  What is the difference between an implicit wait and an explicit
    wait?
6.  Why should `Thread.Sleep` be avoided?
7.  Why should each UI test be independent?
8.  How does a Gherkin scenario relate to an NUnit test?
9.  Why should test data be controlled and repeatable?
10. Why must the team distinguish a test failure from an application
    defect?

------------------------------------------------------------------------

## 7. Optional Challenge

**If time permits (5--10 additional minutes):**

Ask Claude Code to add one negative UI test for a validation rule that
is actually implemented, such as submitting the booking form with a
missing mandatory field or invalid email.

``` text
Inspect the appointment booking UI and its validation rules.

Select one negative test case from tests/scenarios.md that is
actually supported by the application.

Add one NUnit Selenium test that:
- Starts from a clean application state.
- Submits the form with the selected invalid input.
- Verifies the specific validation message or observable result.
- Uses the existing Page Object Model.
- Maps to the source TS-xxx scenario ID.

Do not change application validation behavior just to make
the test pass.
Run the new test and report the actual result.
```

------------------------------------------------------------------------

## 8. Best Practices and Important Notes

1.  **Inspect before automating:** Confirm that the UI and locators
    exist before generating Selenium code.
2.  **Keep the framework small:** Use only the structure needed for this
    training project.
3.  **Use Page Objects:** Keep UI interaction details out of NUnit test
    methods.
4.  **Prefer stable locators:** Use IDs, names, and `data-testid`
    attributes where available.
5.  **Wait for conditions:** Prefer explicit waits over fixed delays.
6.  **Avoid test dependencies:** Each test should prepare the data it
    needs and should not depend on another test running first.
7.  **Use synthetic data:** Never use real patient information.
8.  **Preserve assertions:** Do not remove meaningful checks simply to
    obtain a green test run.
9.  **Verify execution:** A successful build does not prove that UI
    tests pass.
10. **Use Claude Code as an assistant:** Review generated code,
    understand failures, and approve changes deliberately.

## 9. Lab Completion Criteria

The lab is complete when:

-   [ ] The application is running locally.
-   [ ] UI pages and stable locators have been inspected.
-   [ ] A C# NUnit test project has been created.
-   [ ] Selenium WebDriver dependencies have been added.
-   [ ] WebDriver setup and teardown are implemented.
-   [ ] Page Object classes have been created for selected pages.
-   [ ] Approximately 3--4 UI tests have been generated.
-   [ ] Tests map to source scenario IDs where available.
-   [ ] The project builds successfully, or build blockers are
    documented.
-   [ ] Tests have been executed and actual results recorded.
-   [ ] At least one failure has been investigated if one occurred.
-   [ ] The framework has been reviewed for waits, locators, and test
    independence.

**Expected outcome:** Participants use Claude Code to turn selected QA
scenarios into a small, maintainable C# NUnit and Selenium UI automation
suite using the Page Object Model. The resulting framework provides a
foundation for later labs on API automation, debugging, and CI
execution.
