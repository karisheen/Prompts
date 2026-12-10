Checkpoint 1 approved with changes. Proceed with Checkpoint 2.

The reported Q1–Q2 qualification results, baseline preservation, API Contract Specialist, and lab guard are accepted as the current foundation.

1. Financial Systems Risk Reviewer

Implement the financial-risk-reviewer as proposed.

Maintain:

* Explicit read-only tool allowlists.
* No subagent delegation.
* Evidence-backed findings.
* Clear separation of general software quality from financial and business-rule correctness.
* No invention of regulatory, tax, retirement-plan, or undocumented business requirements.

Prioritize financial transaction integrity, retry safety, idempotency, per-record failure isolation, cancellation propagation, sensitive-data handling, behavioral parity, and downstream integration failures.

Verify its actual runtime tool restrictions using the same harmless qualification methodology used for the API Contract Specialist.

2. Security-only guard

Stage the proposed security-only user-level guard outside active discovery paths for separate approval.

Do not activate it yet.

Preserve the original customization definitions and paused Jira session.

Document:

* Differences between the lab guard and proposed user-level guard.
* Runtime coverage across parent agents and subagents.
* Potential conflicts with existing hooks.
* Interaction with Allow all and terminal auto-approval.
* Expected impact on the original workflow.
* Rollback and verification procedures.

Treat the pattern-based guard as defense in depth, not a complete security boundary.

Do not assume that normal approval prompts provide a second layer of protection when automatic approvals are enabled.

Do not modify global settings or activate new user-level hooks without explicit approval.

3. Experiment B repository environment

The legacy EDP repository referenced in the original Jira prompt is rps-edp-package, not rps-edp-dime.

The DiME repository’s uncommitted changes and stash are unrelated to this experiment. Leave them untouched.

The intended lab environment includes:

* AGG at the proposed baseline source revision.
* DAT at the proposed source revision, subject to baseline equivalence verification.
* rps-edp-package at the appropriate legacy reference revision.
* The original validated legacy analysis document, if copying is permitted.

Before creating repository copies, verify that the proposed lab location and access mechanisms preserve all applicable corporate content-exclusion and access-control policies.

Do not assume that preserving a GitHub fetch URL guarantees equivalent policy enforcement.

If policy equivalence cannot be established through approved mechanisms, stop repository setup and report the limitation. Continue synthetic agent qualification independently.

Ensure:

* Original repositories remain unchanged.
* Experimental working trees and Git metadata are independent.
* Push operations are disabled.
* Legacy and reference repositories remain read-only to experimental agents.
* Original absolute paths are rewritten to approved lab equivalents.
* Baseline plan artifacts and session transcripts are not accessible to Experiment B.
* No credentials, excluded content, or unrelated working-tree changes are copied.
* No upstream fetch or branch update silently changes the pinned evaluation revision.

Record source revisions, working-tree states, and reference artifact hashes where permitted.

4. Qualification and checkpoint

Preserve all nine mandatory qualification gates and the Friday 1 PM CT go/no-go cutoff.

Recheck baseline configuration drift after completing Checkpoint 2.

Report:

* Created files.
* Financial Risk Reviewer design.
* Actual tool permissions.
* Qualification evidence.
* Security guard staging status.
* Experiment B environment status.
* Outstanding risks and limitations.

Stop at the Checkpoint 2 approval gate. Do not begin the experimental workflow fork, activate user-level changes, resume Experiment A, or begin application implementation without approval.

Question 6:
Yes, conditional on verifying corporate content-exclusion and access-control policy equivalence. Follow the repository setup constraints in my notes. If equivalence cannot be established, defer repository setup and continue synthetic qualification.


