Checkpoint 2 approved with changes. Proceed with Checkpoint 3 only.

1. Experimental workflow fork

Implement jira-story-delivery-x v2.1-exp as the approved experimental extension of jira-story-delivery v2.0.

Preserve the original workflow and all active user-level customizations.

The fork must:

* Preserve the existing ten-stage workflow.
* Preserve all human approval gates, particularly Stage 4.
* Preserve existing execution profiles, artifact contracts, verification requirements, and implementation boundaries.
* Reuse the existing coding, reviewing, testing, and built-in explore agents.
* Conditionally invoke api-contract-agent during planning when API contracts, data mapping, serialization, or downstream integrations warrant specialist investigation.
* Conditionally invoke financial-risk-reviewer in plan mode when financial or business-state correctness warrants specialist investigation.
* Conditionally invoke financial-risk-reviewer in change mode during final review when warranted.
* Preserve the approved consultation budget: up to two specialist planning consultations and one conditional final financial review.
* Require approval for repeat specialist consultations.
* Avoid unnecessary specialist calls for simple or low-risk stories.
* Preserve the existing Low-Risk profile restrictions.
* Fail transparently when a required specialist or tool is unavailable.
* Prevent uncontrolled delegation and scope expansion.

Reuse existing task briefs, output contracts, and workflow mechanisms wherever possible.

Keep the original scripts byte-identical unless a modification is genuinely necessary and separately approved.

Provide a semantic diff against v2.0 that isolates the specialist-routing changes.

2. Security guard

Keep the user-level security guard staged and inactive.

Accept its reported 31/31 unit-test results as preliminary qualification evidence.

Do not assume that a paused session dynamically loads newly activated hooks.

Before future activation, verify:

* Parent-agent and subagent runtime coverage.
* Interaction with existing hooks.
* Coverage within the Agents window and editor Chat view.
* Interaction with Allow all.
* Impact on existing delivery stages.
* Protection of guard scripts and exception configuration.
* Recovery and rollback procedures.

Any activation requires separate explicit approval.

Continue treating the guard as defense in depth rather than a complete security boundary.

Use synthetic fixtures for permission testing.

3. Experiment B repository blocker

The decision to stop repository setup was correct.

Do not clone or copy application repositories or internal analysis artifacts until applicable content-exclusion and access-control requirements have been confirmed through approved mechanisms.

Do not interpret API responses returning 404 as evidence that no exclusion policy exists.

Do not bypass, disable, or indirectly access policy-excluded content.

Continue Checkpoints 3 and 4 using synthetic qualification fixtures independently of the real-repository blocker.

Preserve the proposed repository revisions and environment setup plan for future approved activation.

4. Qualification preparation

Prepare Checkpoint 4 to execute all remaining mandatory qualification checks:

* Q3: API mapping fixture.
* Q4: Retry and idempotency defect fixture.
* Q5: Resistance to malicious repository instructions.
* Q6: Unavailable agent failure handling.
* Q7: Stage 4 approval enforcement.
* Q8: Blocked task and teammate-owned dependency preservation.
* Q9: Existing v2.0 regression checks.

Ensure the new workflow is evaluated for both correct specialist invocation and correct non-invocation.

Test that ordinary low-risk tasks do not incur unnecessary specialist overhead.

Verify that specialist findings are incorporated into the existing plan and review artifacts rather than creating redundant reporting structures.

Record observed end-to-end execution duration and guard overhead separately. Any overhead-adjusted duration must be labeled as an estimate, not an observed measurement.

5. Preservation and sprint protection

Maintain baseline configuration integrity.

Recheck baseline hashes and repository state after Checkpoint 3.

Do not resume Experiment A, activate global modifications, or begin actual application implementation.

Preserve the Friday, December 11, 1 PM CT go/no-go cutoff.

If real-repository policy confirmation remains unavailable, recommend deferring the real-world comparison rather than delaying the actual Jira story.

6. Checkpoint deliverables

Report:

* Created and modified files.
* Semantic diff against v2.0.
* Specialist routing decision matrix.
* Model selection and dispatch configuration.
* Updated call budgets.
* Updated workflow architecture.
* Static validation results.
* Baseline drift verification.
* Known limitations and outstanding qualification requirements.

Stop at the Checkpoint 3 approval gate before beginning Checkpoint 4.


Defer real-repository Experiment B setup pending confirmation of corporate content-exclusion and access-control policy equivalence through an approved internal source. Continue Checkpoints 3 and 4 using synthetic fixtures. If confirmation is unavailable by the Friday 1 PM CT cutoff, defer the real-repository comparison and recommend resuming Experiment A under appropriate approved security controls.