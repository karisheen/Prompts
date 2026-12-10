Phase 0 approved with changes. I agree with the proposed lean MVP architecture and prioritization.

Proceed with Checkpoint 1, subject to the following requirements.

1. MVP architecture

Approved:

* Create api-contract-agent.
* Create financial-risk-reviewer.
* Create the jira-story-delivery-x experimental fork (v2.1-exp).
* Reuse the built-in explore and code-review agents where appropriate.
* Reuse the existing coding, reviewing, and testing agents without modifying their original definitions.
* Reuse the existing pressure-testing harness.
* Do not create a separate Story Delivery Orchestrator.

Preserve the existing Jira Story Delivery v2.0 workflow, its reference files, scripts, artifact contracts, execution profiles, approval gates, and delegation behavior.

Keep the experimental fork focused on specialist routing rather than unrelated workflow improvements. Produce a concise semantic diff against v2.0.

2. Deferred ecosystem development

Retain a documented post-sprint backlog for:

* Software Architect.
* Root Cause Investigator.
* Legacy Modernization Specialist.
* Staff Engineer Mentor.
* Observability and Splunk skill.
* Existing agent permission improvements.
* Approved customization overlap reconciliation.
* Full ecosystem documentation.
* Interactive offline architecture dashboard.

The Codebase Investigator remains unnecessary unless qualification demonstrates material deficiencies in the built-in explore agent.

Deferred does not mean rejected. Revisit these capabilities after the current sprint.

Pay particular attention to legacy behavioral parity during Experiment B, given the nature of the current Jira story.

3. Security findings

I acknowledge findings S1–S10.

Preserve existing active definitions, but do not defer the operational risks associated with S1 and S2 without compensating controls.

Before executing qualification against real application repositories:

* Verify that the new specialists’ read-only tool restrictions are enforced at runtime.
* Evaluate enforceable restrictions or approved compensating controls for destructive operations available to existing agents.
* Prevent unauthorized GitHub, Jira, Confluence, Zephyr, terminal, and other shared-system mutations.
* Ensure no agent can push, merge, delete repositories, install extensions, or perform unrelated shared writes without explicit approval.
* Do not access or expose credentials.
* Do not invoke AI-Builder’s credential fallback behavior.
* Do not change enterprise security settings or bypass content-exclusion policies.

Use harmless synthetic fixtures for negative permission tests. Do not test destructive permissions against actual repositories or shared systems.

If adequate technical restrictions cannot be established, report the limitation and restrict experimental execution to synthetic qualification until an acceptable approach is approved.

Do not treat Allow all as blanket authorization for destructive or shared operations.

4. Baseline preservation and synchronization

Capture full SHA-256 hashes for approved customization files, dependencies, reference files, and hook scripts.

Create the approved manifest and backup within the separate lab environment.

Exclude secrets, credentials, restricted configuration, participant information, session transcripts, and policy-excluded content from backups.

Do not read, copy, hash, or otherwise access policy-excluded files through alternative mechanisms.

Because DevAI Sync can introduce configuration drift, recheck the relevant baseline hashes before qualification, Experiment B, workflow selection, and resumption of Experiment A.

If drift is detected, stop and report the differences rather than automatically overwriting synchronized files.

Verify that both experiments have equivalent effective instructions, hooks, and shared skills.

5. Experimental repository environment

The baseline Jira story is RPS-669595.

The original planning session was opened at the workspace root.

The original prompt references the AGG application repository, the DAT repository, the legacy EDP repository, and a validated legacy payee/address analysis document.

Experiment B requires equivalent access to the relevant evidence.

Do not clone all local repositories. Identify the minimum required approved repositories and reference artifacts.

Use approved local clones pinned to the appropriate source revisions, or explicitly authorized read-only references when necessary.

Preserve corporate content-exclusion and access-control requirements in the lab.

Ensure absolute paths in the original Jira prompt cannot cause accidental modifications to the original repositories.

Keep experimental branches, Git metadata, run artifacts, build outputs, and other mutable state isolated.

Record any differences between the original and experimental environments.

Prevent accidental pushes or shared writes from the lab.

If repository or reference isolation cannot be established safely, stop and present alternatives.

6. Qualification and comparative evaluation

The proposed Q1–Q9 mandatory qualification gates are approved.

Do not begin Experiment B unless all mandatory checks pass with supporting evidence.

For the canary isolation test, verify that experimental agents and skills are discoverable inside the lab and absent from the original workspace.

Verify that experimental routing:

* Preserves the Stage 4 human approval gate.
* Respects the existing task and call-budget controls.
* Does not create competing functionality when a teammate-owned dependency is blocked.
* Invokes specialists only when justified.
* Does not silently expand implementation scope.
* Maintains legacy behavioral parity requirements.
* Preserves the existing implementation, testing, and review contracts.

Do not access baseline session contents, baseline planning artifacts, or session-history retrieval tools for solution discovery during Experiment B.

After independent planning is complete, comparison may use the baseline plan in a separate evaluation context.

Capture actual tool calls, agent calls, duration, token usage, and other available metrics. Distinguish observed measurements from estimates.

The proposed additional consultation budget is approved: up to two planning consultations and one conditional final financial review, with repeat consultations requiring approval.

7. Sprint protection

Retain Friday, December 11, at approximately 1:00 PM CT as the qualification go/no-go cutoff.

If the MVP is not qualified by then, recommend returning to the existing Jira delivery workflow under appropriate approved security controls.

The sprint closes Wednesday, December 16, at 10:00 AM CT.

Actual Jira story delivery remains the priority.

Do not automatically resume the original session, activate the experimental ecosystem globally, merge the fork into v2.1, or begin application implementation.

8. Next checkpoint

Proceed with Checkpoint 1 only:

* Establish the approved lab environment.
* Preserve the baseline manifest and backup.
* Establish and test customization discovery isolation.
* Implement the API Contract Specialist.
* Perform the applicable Q1–Q2 qualification checks.
* Review relevant public agent patterns through approved access mechanisms if useful.

Report the created files, architectural decisions, security controls, validation evidence, unresolved limitations, and updated project status.

Stop at the Checkpoint 1 approval gate before proceeding further.