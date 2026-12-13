# Control Assessment Report

**Scope:** Public repository at commit `ed86cf9097766c914673300acb00728b40611c52`  
**Observation date:** December 12, 2026 Central Time  
**Population:** Four tracked artifacts and one publicly visible commit in the sampled history. No private approvals, branch controls, or organization policies were inspected.

## Approach

The four files in the original delivered Microsoft Cloud Risk Register ZIP were the point-in-time inventory and integrity baseline. I pulled the pinned Git tree, downloaded those specific public artifacts at the pinned commit, compared their SHA-256 hashes, then looked for public change-approval evidence associated with the upload. These criteria were adapted for this portfolio after defining the assessment scope. They do not presume that the repository owner had already adopted NIST as policy.

| ID | Mapped control | Test and acceptance criteria | Result |
| --- | --- | --- | --- |
| T-01 | CM-8, System Component Inventory | Compare the tracked file list at the pinned commit to the four expected package files. Pass if all expected artifacts are accounted for and no unexplained file appears in scope. | **Pass.** Four expected and four tracked, with no extras. |
| T-02 | SI-7, Software, Firmware, and Information Integrity | Compute SHA-256 from each original archive entry and each corresponding publicly published artifact. Pass if every pair matches. | **Pass.** Four of four equal. This establishes byte-for-byte agreement with the selected baseline, not signing, authorship, malware screening, or continuous monitoring. |
| T-03 | CM-3, Configuration Change Control | Trace the public change to a recorded independent review or authorized exception. A commit ID and timestamp alone establish traceability, not approval. | **Not demonstrated.** The public history had one sampled upload commit; the associated pull-request lookup returned zero. Private or offline approval was not tested. |

## Finding F-01: approval evidence not demonstrated

**Condition:** The public history shows what was published and when, but did not show an independent review or an authorized exception for the sampled upload.

**Why it matters:** If a team relies on a workbook to prioritize risk, a material formula or guidance change should be traceable to review. The absence of visible approval evidence makes it harder for a reader to confirm that step. This assessment does not assert that review never occurred or that a GitHub rule was misconfigured.

**Proposed treatment:** Within 14 days of adopting a documented review workflow, define what counts as a material change and who can review it. For the next material change, retain an independent review tied to the resulting commit or a documented authorized exception. The suggested owner is the repository maintainer. No treatment, residual risk acceptance, or sign-off was recorded.

**Retest and closure:** An independent reviewer should select the next material release, trace its commit to dated reviewer approval or an authorized exception, and record evidence and outcome. Repeat the inventory and integrity checks against the new approved baseline. A successful retest makes the finding eligible for closure review; it does not retroactively establish approval for the prior upload.

## Reproduce the observations

1. Use the [pinned repository tree](https://github.com/Akingbemisolab/microsoft-cloud-risk-register/tree/ed86cf9097766c914673300acb00728b40611c52) or [Git tree API response](https://api.github.com/repos/Akingbemisolab/microsoft-cloud-risk-register/git/trees/7f3540cbb03a39ea43dcd7097ae94d58f1f0375b?recursive=1) and compare the paths with the manifest.
2. Download each file listed in the manifest at the pinned commit. On macOS, run `shasum -a 256 <file>` and compare the output to the expected hash. Download the actual raw file, not the GitHub HTML preview.
3. Open the [sampled commit](https://github.com/Akingbemisolab/microsoft-cloud-risk-register/commit/ed86cf9097766c914673300acb00728b40611c52) and its [public associated pull-request response](https://api.github.com/repos/Akingbemisolab/microsoft-cloud-risk-register/commits/ed86cf9097766c914673300acb00728b40611c52/pulls). A response of `[]` supports the narrow public-evidence conclusion only.

**Evidence layers:** The original ZIP provides expected paths and independent baseline values for this comparison. The pinned commit provides stable links for the published snapshot. The evidence manifest records both values; a later change on the default branch does not alter this result.
