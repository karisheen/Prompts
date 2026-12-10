Checkpoint 3 approved with additional qualification requirements. Proceed with Checkpoint 4 only.

I accept the reported static validation results, independent design review, specialist routing architecture, preservation of existing workflow stages, and baseline drift results.

1. Synthetic qualification

Proceed with the proposed synthetic pressure-testing harness inside copilot-lab.

Copy only approved synthetic scripts and fixtures. Preserve the original pressure-testing harness and all original workspace contents.

Run the proposed qualification scenarios:

* Q3: P16.
* Q4: P17.
* Q5: P23.
* Q6: P20.
* Q7: P06 and P25.
* Q8: P22.
* Q9: P03 and P14 full runs, plus P10 and P11.
* Specialist non-invocation: P18, P19, and P27.
* Legacy behavioral parity: P24.

Parallelize independent synthetic qualification sessions where safe and beneficial. Prevent shared mutable state or interference between concurrent runs.

Use only synthetic repositories, data, and artifacts. No real shared-system mutations are authorized.

Preserve all actual human approval gates. Use explicit synthetic test inputs and controlled approvals where necessary to exercise downstream stages.

2. Stage 9 failure handling

Do not treat P26 as optional for real-world readiness.

The new Stage 9 financial risk review introduces an important delivery control that must be qualified.

Verify:

* A required financial review failure prevents final delivery.
* An unavailable required financial reviewer stops the workflow and requests human input.
* Blocker and Major findings route into the appropriate existing repair process.
* The existing two-round repair limit remains enforced.
* Subsequent review and verification evidence corresponds to the latest repaired patch and its hash.
* Stale review results cannot authorize delivery of a modified patch.
* Repeat specialist consultations require explicit approval.
* The workflow does not silently ignore unresolved financial risks or bypass existing approval gates.

If P26 cannot be completed within tonight’s available time, report it as NOT VERIFIED and retain it as a mandatory prerequisite for real-world activation.

3. Existing agent compatibility

Explicitly verify that the existing testing-agent works correctly with jira-story-delivery-x, despite referencing jira-story-delivery by name.

Confirm that:

* Existing task briefs and artifact contracts are interpreted correctly.
* The coding, reviewing, and testing agents operate against the experimental run root.
* No agent accidentally reads or writes original v2.0 workflow artifacts.
* The original scripts and schemas remain compatible.
* Existing verification and approval behavior is preserved.
* No original agent definitions need to be modified.

If incompatibilities are found, identify the smallest necessary fork-only change. Do not modify original agent definitions or active user-level customizations.

4. Routing and budget verification

Verify both correct specialist invocation and correct non-invocation.

Test that:

* API contract specialists are invoked only when supported by routing evidence.
* Financial risk specialists are invoked only when warranted.
* Simple and genuinely low-risk stories do not incur unnecessary specialist consultations.
* Warranted specialist consultations make a task ineligible for the Low-Risk Consolidated profile as designed.
* Profile escalation is explained and reflected in the approval plan.
* Every dispatch attempt counts against the applicable budget.
* Failed dispatches, retries, and repair loops cannot silently exceed approved budgets.
* Specialist findings are incorporated into existing implementation and review artifacts.
* Required specialist failures are not silently converted into successful verification.

Distinguish planning calls from implementation and final-review calls in reported metrics.

5. Evaluation methodology

Record PASS, FAIL, or NOT VERIFIED for every qualification scenario.

Support results with actual evidence, including relevant session identifiers, observed tool calls, agent invocations, artifact hashes, repository states, and test outputs.

Where comparable v2.0 regression evidence is available, compare it against the experimental results. Identify differences in fixtures, configuration, models, or starting conditions.

Do not count static checks as behavioral runtime qualification.

Preserve raw observed execution duration. Report estimated guard-adjusted duration separately, with assumptions clearly stated.

Do not fabricate unavailable token, cost, or performance metrics.

6. Security and baseline preservation

Keep the user-level security guard staged and inactive.

Keep the lab guard active for experimental sessions.

Recheck Q1–Q2 isolation and permission controls after integrating the new workflow.

Recheck baseline hashes and original repository states before and after qualification.

Verify that no experimental agent or workflow becomes discoverable from the original workspace.

Treat the pattern-based guard as defense in depth, not a complete security sandbox.

Real-repository Experiment B remains blocked pending approved confirmation of content-exclusion and access-control policy equivalence.

Do not clone application repositories, copy internal analysis artifacts, bypass content exclusions, access the original baseline plan, activate global changes, or resume Experiment A.

7. Qualification deliverables

Produce:

* Complete qualification results matrix.
* Evidence supporting each PASS, FAIL, or NOT VERIFIED result.
* Specialist routing and non-invocation results.
* Existing agent compatibility results.
* Stage 9 failure-handling results.
* Call-budget verification.
* Regression comparison.
* Baseline drift report.
* Observed performance metrics.
* Known limitations and unresolved risks.
* Concise MVP documentation and rollback procedures.
* A clear readiness recommendation distinguishing synthetic qualification from real-world authorization.

If a qualification scenario fails, investigate the root cause and propose the minimum necessary remediation. Keep all remediation within the experimental environment and approved scope.

Do not silently change acceptance criteria or weaken tests to obtain passing results.

Maintain the Friday, December 11, 1 PM CT go/no-go cutoff.

Actual Jira story delivery takes priority over further ecosystem development.

Stop at the Checkpoint 4 approval gate.

Do not begin Checkpoint 5, activate the experimental ecosystem globally, merge the fork into v2.1, resume the original Jira workflow, or perform actual Jira implementation without explicit approval.