# NIST 800-53 Control Testing and Remediation Review

**Dickson Akingbemisola · GRC portfolio · December 12, 2026**

A read-only assessment of three selected control objectives using the public [Microsoft Cloud Risk Register repository](https://github.com/Akingbemisolab/microsoft-cloud-risk-register/tree/ed86cf9097766c914673300acb00728b40611c52) as the test environment. I compared observed repository evidence with explicitly defined pass criteria rather than inferring that a control worked from its description.

| Test | Result | Evidence |
| --- | --- | --- |
| **CM-8: Artifact inventory** | **Pass for this snapshot** | All 4 expected files were present with no extra files. |
| **SI-7: File integrity** | **Pass for this snapshot** | All 4 published files matched the original package by SHA-256. |
| **CM-3: Change approval** | **Not demonstrated** | The upload was traceable to commit `ed86cf9`, but public evidence did not establish independent approval or an authorized exception. |

## Open the project

- [Assessment report](assessment.md): scope, test criteria, results and remediation.
- [Excel workbook](NIST_Control_Testing_Workbook.xlsx): control test matrix, evidence register, and editable retest tracker.
- [Evidence manifest](evidence-manifest.csv): the four filenames, expected and observed hashes, and pinned links.

The [NIST SP 800-53 Rev. 5 controls catalog](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) informed the mappings. [SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) informed the use of explicit criteria and recorded evidence. These are scoped portfolio tests, not a formal compliance conclusion. No GitHub settings, private evidence, or repository files were changed.
