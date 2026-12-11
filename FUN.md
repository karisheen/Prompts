Additional requirements:

* Verify the correction against the cited legacy source and the approved exact-parity requirement. If any explicit business decision conflicts, stop for clarification.
* Distinguish a missing saved-address row from an actual Data API failure.
* Preserve per-record failure isolation, cancellation propagation, and safe logging.
* Test that a successful state lookup takes precedence over the previously saved state ID.
* Verify conditional DA-3 calls without introducing duplicate or unnecessary lookups.
* Follow the existing Jira Story Delivery v2.0 repair and verification workflow.
* Update the affected specification, task briefs, ledger, and verification evidence.
* Repeat independent specification and quality reviews against the repaired patch, then run full regression testing and final verification.
* Keep T003 and the outstanding live tests blocked.
* Preserve the deferred generated-client logging security finding for separate remediation and internal review.
* Do not commit, push, create PRs, or update Jira or Confluence without explicit approval.

Return the updated final delivery report and stop for commit approval.