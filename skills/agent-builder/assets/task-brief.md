# AI job completion record

<!-- Use for any AI job. Fill the plan before execution, update it during work,
and complete the verification, evidence, and unresolved fields at handoff.
Keep detail proportional to the job; do not invent artifacts for non-file work. -->

**Task:**
The bounded work requested, including any explicit exclusions.

**User-visible outcome:**
What the user can see or do when the task succeeds.

**Acceptance criteria:**
Observable pass conditions derived from the user's request. Identify required
criteria and any optional follow-ups; do not silently weaken the criteria.

**Expected files:**
Expected file paths, artifacts, or changes to existing files. Use `None` or
`Not applicable` for work that does not produce files.

**Dependencies and assumptions:**
Confirmed inputs, access, services, and prerequisites, followed by assumptions
and how material assumptions will be checked. Existing authorization stays valid.

**Verification:**
Map each required acceptance criterion to a check. Before work, record the plan;
at handoff, record the actual check, result, and any limits. Distinguish passed,
failed, blocked, and not run. Verify the user-visible behavior where applicable.

**Evidence of completion:**
References to actual outputs: file paths, check results, relevant redacted logs,
release links, image digests, endpoints, or confirmed external state. Evidence
must support the specific claim; a planned action or attempted command is not
proof of success.

**Unresolved issues:**
Remaining unmet criteria, failed or unrun required checks, blockers, uncertainties,
and required next actions. Record who or what can resolve each material blocker
when known. Write `None` only when no required work or material uncertainty remains.
