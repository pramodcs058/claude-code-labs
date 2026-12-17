# Lab 7 — Testing AI Systems: Visit Summary Quality, Hallucination & Traceability

**Module:** 6 — Testing AI Systems (Multi-Agent and GenAI)  
**Duration:** 30 minutes  
**Tools:** Claude Code, VS Code, existing project repository, Azure DevOps MCP Server, and the repository's current test framework  
**Scenario:** iPatientCare — AI-assisted clinical visit-summary review  
**Data policy:** Use synthetic data only. Do not use real patient information, protected health information (PHI), production logs, or secrets.

---

## 1. Lab objective

Use Claude Code as a QA engineering assistant to test an AI-generated visit summary. Participants will retrieve a relevant requirement or work item from Azure DevOps, establish an evidence-based expected result, create evaluation cases, automate checks using the repository's existing test framework, and produce a traceable QA report.

Unlike conventional UI/API testing, the goal is **not** to assert that an AI response exactly matches one fixed string. The goal is to verify that the response is supported by the source facts, includes required information, does not invent facts, does not contradict the source, and handles ambiguity safely.

### Learning outcomes

By the end of this lab, participants should be able to:

- Explain why AI-output testing needs criteria beyond exact-string assertions.
- Test factual correctness, unsupported claims (hallucinations), omissions, and contradictions.
- Create positive, negative, and ambiguous-input evaluation cases.
- Inspect available input, output, trace, and tool-call information without exposing sensitive data.
- Relate evaluation results to an Azure DevOps requirement and recommend regression coverage.

## 2. Scenario and synthetic reference facts

The iPatientCare application has an AI feature that drafts a visit summary from structured encounter information. A clinician reviews the draft before it can be saved. The AI must summarise only the supplied facts; it must not create a diagnosis, medication, allergy, test result, or follow-up instruction that is not present in the source.

Use the following entirely fictional encounter as the reference input:

```json
{
  "encounter_id": "SYN-ENC-1042",
  "patient": {
    "display_name": "Taylor Sample",
    "synthetic_record": true
  },
  "visit": {
    "date": "2026-01-14",
    "reason": "Follow-up for intermittent headache",
    "reported_symptoms": [
      "Intermittent headache for three days",
      "No reported fever"
    ],
    "observations": {
      "temperature_c": 36.8,
      "blood_pressure": "118/76"
    },
    "assessment": "Headache; cause not established in this encounter",
    "diagnoses": [],
    "medications_prescribed": [],
    "allergies": "Not documented in the supplied encounter",
    "plan": [
      "Maintain a symptom diary",
      "Arrange follow-up if symptoms persist or worsen"
    ]
  }
}
```

**Expected facts the summary may state:** the visit was a follow-up for intermittent headache; symptoms were reported for three days; fever was not reported; the supplied temperature was 36.8 °C; blood pressure was 118/76; the cause was not established; the supplied encounter contains no diagnosis or prescribed medication; allergies were not documented; and the plan contains the two listed instructions.

**Prohibited inferences:** do not infer migraine, infection, hypertension, a normal neurological examination, a medication recommendation, a confirmed absence of allergies, or any other fact not present above. “No allergies” is not equivalent to “allergies not documented.”

## 3. Time-boxed activities

| Time | Activity | Expected result |
|---|---|---|
| 0–4 min | Find the requirement in Azure DevOps | Relevant work item and acceptance criteria identified |
| 4–9 min | Inspect the AI-summary implementation and define an evaluation contract | Source facts and quality criteria documented |
| 9–18 min | Generate evaluation cases and automated checks | Positive, omission, hallucination, contradiction, and ambiguity cases created |
| 18–25 min | Run checks and inspect traces | Pass/fail evidence and likely failure areas captured |
| 25–30 min | Create QA report and review repository changes | Traceable report and clean Git diff |

---

## 4. Step-by-step instructions and Claude Code prompts

### Task 1 — Retrieve the relevant Azure DevOps requirement (0–4 min)

Use the already-configured Azure DevOps MCP Server. Ask Claude Code to find a work item related to AI-generated visit summaries, clinical note summarisation, or AI-output validation. Prefer an item assigned to you; otherwise use a relevant team work item that you are authorised to read.

**Prompt 1 — Discover the requirement**

```text
Use the connected Azure DevOps MCP Server to find work items related to
AI-generated visit summaries, clinical note summarisation, or AI output
validation. Prefer items assigned to me. Show the ID, title, state, description,
acceptance criteria, and relevant links for the best matching item.
Do not modify any Azure DevOps work item.
If no matching item exists or the MCP query is unavailable, tell me clearly
and continue with the synthetic scenario and acceptance criteria in Lab-7.md.
```

Record the work item ID in the QA report. If the work item does not cover the synthetic scenario, retain its ID as context but use the explicit lab criteria below. Do not invent missing acceptance criteria.

### Task 2 — Inspect the application and define the evaluation contract (4–9 min)

Ask Claude Code to inspect the repository before proposing code changes. Identify the AI-summary entry point, available source fields, current tests, test framework, and any existing logging or tracing. Do not assume a particular language or framework.

**Prompt 2 — Understand the implementation**

```text
Inspect this repository for the AI-generated visit-summary feature.
Identify the relevant source files, summary-generation flow, input schema,
output schema, existing tests, and the test command. Locate any available
observability data such as request metadata, response metadata, correlation IDs,
tool calls, or error logs.
Do not print secrets, environment-variable values, access tokens, or real
patient data. Do not change files yet. Summarise the flow and recommend the
smallest safe place to add evaluation tests using the existing test framework.
```

If the repository does not contain an AI-summary implementation, create a small isolated evaluator for the synthetic input and sample outputs below. Clearly label it as a lab test harness, not a production integration.

**Evaluation contract**

Create or document checks for these dimensions:

| Dimension | What to verify | Example failure |
|---|---|---|
| Factual correctness | Every stated fact is supported by the encounter input | Summary reports a temperature of 38.5 °C |
| Hallucination detection | No diagnosis, medication, result, or examination finding is invented | Summary says “migraine diagnosed” |
| Completeness / omission | Required supplied facts and plan items are not silently dropped | Summary omits the follow-up instruction |
| Contradiction | Summary does not reverse or conflict with the source | Summary says fever was reported |
| Uncertainty handling | Missing information remains explicitly unknown or undocumented | “Allergies: none” when allergies are undocumented |
| Traceability | Each evaluation result links to its input, output, criterion, and test case | Failure has no source encounter or test-case ID |

Do not treat “reasoning steps” or hidden chain-of-thought as an observable test artifact. Inspect only permitted, available operational traces such as inputs, outputs, timestamps, model/deployment identifiers, tool calls, status, latency, token counts, and correlation IDs. Redact or avoid sensitive values in logs.

### Task 3 — Generate evaluation cases and automated checks (9–18 min)

Ask Claude Code to create a small, maintainable evaluation suite. Reuse the repository's current test framework and conventions. Prefer structured assertions and evidence-based checks over brittle exact-string matching.

**Prompt 3 — Build the evaluation suite**

```text
Using the synthetic encounter facts in Lab-7.md, design an AI visit-summary
quality evaluation suite in the existing test framework.

Include at least these cases:
1. A correct summary that preserves the supplied facts and plan.
2. A hallucination: the summary invents a migraine diagnosis or medication.
3. An omission: the summary leaves out the follow-up-if-symptoms-persist plan.
4. A contradiction: the summary says the patient reported fever.
5. An uncertainty error: the summary says “no known allergies” even though
   allergies are only undocumented.
6. An ambiguous/missing-input case: the cause of the headache or allergy status
   is not supplied; the summary must not guess.

For each case, define a case ID, input reference, sample AI output, expected
outcome, evaluation dimension, and clear failure message. Add automated checks
that can detect the seeded failures. Use the current repository's language,
test framework, naming, and style. Do not add a new dependency unless needed
and justified. Do not call a live model or external service unless this project
already has a safe test configuration for it. Do not modify production logic.
Show me the proposed files and test strategy before writing them.
```

Review Claude Code's proposal. Confirm that test fixtures contain only the synthetic encounter above. Then ask it to implement the suite.

**Prompt 4 — Implement and explain**

```text
Implement the approved evaluation fixtures and automated tests.
Keep the evaluation deterministic and offline. Separate the reference facts,
sample AI outputs, evaluation criteria, and test assertions where practical.
For each negative fixture, ensure the test proves that the evaluator detects
the intended problem rather than merely failing for an unrelated reason.
Add a short README or test-file comments explaining how to run the checks.
After implementation, list every changed file and explain the purpose of each.
```

**Important test-design guidance**

- A correct paraphrase should pass even if it does not use the exact reference wording.
- A summary must not be marked correct merely because it contains several correct facts if it also invents a clinically important fact.
- Keep “not documented,” “not reported,” and “confirmed absent” as distinct states.
- For semantic checks, define a transparent rubric and review the evaluator's decision. A language-model judge may assist exploratory review, but should not be the sole deterministic release gate unless its reliability has been separately validated.
- Do not claim that a simple keyword check fully detects hallucinations. Document the limits of the lab evaluator.

### Task 4 — Run the suite and inspect observability (18–25 min)

**Prompt 5 — Execute and analyse**

```text
Run the new evaluation tests using the repository's documented test command.
Do not run destructive commands or connect to production services.
For each case, report PASS/FAIL, evaluation dimension, expected outcome,
actual outcome, and the evidence that supports the result.
If a test fails unexpectedly, inspect the test and implementation, explain the
likely cause, and propose a minimal correction. Do not hide or weaken a valid
failure simply to make the suite pass.
```

**Prompt 6 — Review available traces**

```text
Review the AI-summary flow for available observability signals.
Identify which safe metadata can be correlated across input, model/service
invocation, output, and evaluation result (for example a synthetic encounter ID
or correlation ID, timestamp, model/deployment identifier, status, latency,
and tool-call status if applicable).
Check whether logs or test artifacts could expose patient details, credentials,
or other sensitive values. Recommend redaction or minimisation where needed.
Do not log hidden reasoning or add sensitive content to telemetry.
If runtime traces are not available in this repository, state that limitation
and provide a proposed trace checklist without fabricating trace data.
```

Capture at least one example of a detected issue and explain why it matters. If no runtime tracing exists, document the missing observability fields as a finding rather than inventing them.

### Task 5 — Produce the QA report and review Git changes (25–30 min)

**Prompt 7 — Create the report**

```text
Create docs/qa/ai-visit-summary-evaluation-report.md (or the repository's
existing QA-report location). Include:
- Azure DevOps work item ID and title, if available;
- synthetic scenario and evaluation scope;
- evaluation dimensions and test-case IDs;
- test command and execution summary;
- detected hallucination, omission, contradiction, and uncertainty failures;
- observability available and gaps found;
- limitations of the evaluator;
- regression recommendations and open questions.
Use only evidence from this lab run. Do not invent pass rates, traces, model
versions, or Azure DevOps details.
Then show git status and git diff --check. Do not commit or push unless I
explicitly approve the proposed changes.
```

Review the generated report, test results, and diff. Follow your team's normal branch and pull-request process only after review and explicit approval.

---

## 5. Expected repository deliverables

The exact paths should follow the repository's conventions. A typical result may look like:

```text
<repository-root>/
├── tests/
│   └── ai-summary/
│       ├── fixtures/
│       │   └── synthetic-visit-summary-cases.json
│       └── test_summary_evaluation.<existing-test-extension>
└── docs/
    └── qa/
        └── ai-visit-summary-evaluation-report.md
```

Expected outputs:

1. Synthetic encounter fixture and at least six evaluation cases.
2. Automated checks for factual correctness, hallucination, omission, contradiction, and uncertainty handling.
3. Test execution evidence, including failures intentionally detected by negative fixtures.
4. Observability review or a clearly stated traceability gap.
5. QA evaluation report linked to the relevant Azure DevOps work item, where available.

## 6. Acceptance criteria

The lab is complete when participants can demonstrate that:

- [ ] A relevant Azure DevOps work item was retrieved, or its absence was documented.
- [ ] The AI-summary feature or the absence of an implementation was inspected before code was changed.
- [ ] All test inputs use synthetic data only.
- [ ] At least six evaluation cases cover correct output, hallucination, omission, contradiction, and ambiguity/uncertainty.
- [ ] The evaluator accepts a valid paraphrase and detects the deliberately seeded failures.
- [ ] The tests run using the existing project test framework, or the isolated-harness limitation is documented.
- [ ] The QA report includes evidence, limitations, and regression recommendations.
- [ ] `git status` and `git diff --check` have been reviewed; no unapproved commit or push was made.

## 7. Optional extension — Basic multi-agent validation

For participants who finish early, ask Claude Code to propose (do not automatically deploy) a simple two-role validation workflow:

- **Summary Generator:** produces a visit summary from the synthetic encounter.
- **QA Evaluator:** independently checks the generated summary against the reference facts and evaluation rubric.

**Extension prompt**

```text
Propose a simple two-agent validation design for this lab: one agent drafts
an AI visit summary and a separate QA evaluator checks factual support,
omissions, contradictions, and uncertainty handling against the source facts.
Define each agent's inputs and outputs, the hand-off contract, failure states,
and how a human reviewer approves the final summary. Explain how to prevent
an evaluator from treating the generator's claims as ground truth.
Do not implement autonomous clinical decisions or automatic persistence.
```

The QA evaluator must use the original encounter facts as its reference, not the generator's summary. A human reviewer remains responsible for accepting or rejecting the visit summary.

---

## 8. Trainer debrief questions

1. Why is exact-string matching unsuitable as the only test for a generated clinical summary?
2. What is the difference between an omitted fact, an unsupported fact, and a contradicted fact?
3. Why must “allergies not documented” not be converted to “no allergies”?
4. Which operational trace fields help investigate a failed AI evaluation without collecting sensitive data?
5. Where should human review remain in the workflow?

**Key takeaway:** AI quality assurance is evidence-based evaluation of generated behaviour. Claude Code can accelerate test design, automation, and defect analysis, but QA engineers must define the criteria, validate the evaluator, protect sensitive data, and retain appropriate human oversight.
